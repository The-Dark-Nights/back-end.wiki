# Amazon S3 Image Upload

---

- **S3(Simple Storage Service)**

## Code

---

### application-aws.yml

- yml 파일에 bucket name, region, I AM 사용자의 인증키를 입력해줬습니다.
    - git에 업로드 X

```
cloud:
  aws:
    s3:
      bucket: # AWS S3 bucket name
    credentials:
      access-key: # AWS S3 Access Key
      secret-key: # AWS S3 Secret key
    region:
      static: # AWS S3 bucket region ex) 서울 => ap-northeast-2
    stack:
      auto: false
```

---

### Configuration

```java
...
    @Value("${cloud.aws.credentials.access-key}")
    private String accessKey;

    @Value("${cloud.aws.credentials.secret-key}")
    private String secretKey;

    @Value("${cloud.aws.region.static}")
    private String region;
....
```

- @Value을 사용하여 application-aws.yml에 작성해둔 Access key, region 정보를 가져옵니다.

```java
...
    @Bean
    public AmazonS3Client amazonS3Client(){
        BasicAWSCredentials awsCreds= new BasicAWSCredentials(accessKey,secretKey);
        return (AmazonS3Client) AmazonS3ClientBuilder.standard()
                .withRegion(region)
                .withCredentials(new AWSStaticCredentialsProvider(awsCreds))
                .build();
    }
...
```

- @Bean을 사용하여 Aws Client 연결 정보를 Bean으로 생성해 사용했습니다.
    - Service에서 의존성 주입을 통해 사용할 수 있습니다.
1. 생성자에서 AWS Access key와 Secret key 전달할 수 있는 AWSCredentials 구현체인 BasicAWSCredentials를 생성합니다.
2. return으로 builder로 생성한 client 연결정보를 반환합니다.
    1. bucket region
    2. Access key 

---

### Service

**Upload-Image**

```java
...
    @Value("${cloud.aws.s3.bucket}")
    private String bucket;

    private final AmazonS3Client amazonS3Client ;

    @Autowired
    public AwsS3Service (AmazonS3Client amazonS3Client){
        this.amazonS3Client = amazonS3Client;
    }
...
```

- 마찬가지로 @Value를 사용하여 yml 파일의 bucket 이름을 String으로 가져옵니다.
- Configuration파일에 등록해둔 Client 연결 정보를 Bean으로 등록해뒀기 때문에 생성자를 이용한 의존성 주입으로 가져와 사용할 수 있습니다.

```java
...
    public String uploadImage(MultipartFile multipartFiles) {
				
        String fileName = createFileName(multipartFiles.getOriginalFilename());
				
				...
    }
...
```

- Controller에서 (아직 작성하지 않음) 사진 파일을 매개변수로 받아 UUID 파일명을 생성했습니다.

```java
...
	private String createFileName(String fileName) {
        try {
            return UUID.randomUUID().toString().concat(getFileExtension(fileName));
        } catch (NullPointerException e) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "잘못된 형식의 파일 확장자(" + fileName + ")입니다.");
        }
    }

    private String getFileExtension(String fileName) {
        String extension = fileName.substring(fileName.lastIndexOf("."));
        if (extension.equals(".png") || extension.equals(".jpg") || extension.equals(".jpeg")) {
            return extension;
        }
        return null;
    }
...
```

- 여기서 fileName( ex) file.png)으로 확장자를 추출해 사진 파일일 경우에만 값을 return했습니다.
    - 현재 png, jpg, jpeg 만 허용했습니다.
- 사진 파일이 아닐 경우 null이 반환되기 때문에  createFileName에서 null을 반환하게 되고NullPointerException이 발생하게 됩니다.


```java
...

      ObjectMetadata objectMetadata = new ObjectMetadata();

      objectMetadata.setContentLength(multipartFiles.getSize());
      objectMetadata.setContentType(multipartFiles.getContentType());

      String url = null;

...
```

- 정상적으로 fileName할당되면  객체를 생성해 파일에 대한 메타데이터를 설정합니다.
- Spring Server에서 S3로 파일을 업로드하기 위해 업로드 하려는 파일 사이즈와 타입을 알려주기 위해 ObjectMetadata를 사용했습니다.
- **url**은 Client에게 반환해주는  값으로 이미지에 접근 가능한 경로를 반환하게됩니다.

```java
...
    try (InputStream inputStream = multipartFiles.getInputStream()) {

        PutObjectRequest uploadFile = new PutObjectRequest(bucket, fileName, inputStream, objectMetadata)
                .withCannedAcl(CannedAccessControlList.PublicRead);
        amazonS3Client.putObject(uploadFile);

        url = String.valueOf(amazonS3Client.getUrl(bucket,uploadFile.getKey()));

    } catch (IOException e) {
        throw new ResponseStatusException(HttpStatus.INTERNAL_SERVER_ERROR,
                "이미지 업로드에 실패했습니다.");
    }
    return url;
...
```

- **InputStream**을 사용해 파일 데이터를 읽은 후 객체를 생성해 S3에게 전송합니다.
    - **withCannedAcl**는 파일을 공개 읽기 권한으로 설정한 것입니다.
- 위에서 선언한 **url**을 bucket과 업로드한 파일의 key값을 이용해 반환해 String으로 변환 후 저장후 반환합니다.
    - 사용자는 이 값을 통해 web에서 사진파일에 접근할 수 있습니다.

> Amazon S3 ⇒ bucket ⇒ 객체정보
> 
> 
><img width="968" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/136034038/801bdf95-2ab3-4e5b-8f45-282bcaa23dd3">
> 


> 객체 URL로 접근하면 Image를 확인할 수 있습니다.
> 
> 
> <img width="960" alt="Untitled 1" src="https://github.com/The-Dark-Nights/back-end/assets/136034038/02977855-1a89-4eb6-a23f-21a3d7ebaec1">
> 

---

**Delete-Image**

```java
...
    public void deleteImage(String fileName) {

        amazonS3Client.deleteObject(new DeleteObjectRequest(bucket, fileName));

    }
...
```

- bucket정보와 fileName으로 S3에 저장된 객체(이미지)를 삭제할 수 있습니다.
    - 여기서 fileName은 Upload에서 createFileName method로 생성한 UUID Name입니다.

# Spring Test Code

---

```java
...
    @Autowired
    private AwsS3Service awsS3Service;
...
```

- 이미지 업로드 확인을 위한 Service class 의존성 주입

```java
...
    final String fileName = "testImage"; //파일명
    final String contentType = "png"; //파일타입

	  MockMultipartFile imgFile = new MockMultipartFile(
            "images",
            fileName + "." + contentType,
            contentType,
            "images".getBytes(StandardCharsets.UTF_8)
    );
...
```

- uploadImage 메소드를 테스트하기 위해 MultipartFile이 필요하기 때문에 생성했습니다.
    - “testImage.png”

```java
...
    String imgUrl = awsS3Service.uploadImage(imgFile);
    Assertions.assertNotNull(imgUrl);

    String[] imgLocation = imgUrl.split("/");

    awsS3Service.deleteImage(imgLocation[3]);
...
```

- uploadImage 실행 후 반환되는 Url이 존재하는지 확인함으로써 제대로 저장되는지 확인했습니다.
    - 추가적으로 Spring Server에서 S3로 이미지를 저장하는 과정이 Transactional이 적용되지 않기 때문에 직접 만들어 놓은 deleteImage method로 직접 삭제해주었습니다.


# 참고자료
- https://jane514.tistory.com/10
- https://europani.github.io/aws/2022/03/03/004-spring-s3.html
