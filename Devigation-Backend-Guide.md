# Intro

Devigation 프로젝트의 목표는 일회성 개발 프로젝트가 아닌 지속적이고 확정성 있는 프로젝트를 만드는 것입니다. 

초기에 모든 요구 사항을 정리한 후, 정리한 요구사항에 맞는 기능을 API로 구현한 후 배포하여 프로젝트가 마감되는 것이 아닌 최소기능으로 빠르게 배포한 후 사용자들의 피드백을 받아가며 기능을 업데이트해 나가는 과정을 경험하기 위한 프로젝트입니다. 

따라서 Devigation을 개발하는 Dark Nights의 백엔드 팀은 팀에서 정한 코드 및 설계 규칙를 기반한 좋은 코드를 짜기 위한 도큐먼트를 정리할 필요성을 느꼈습니다. 

## 좋은 코드

**`가독성이 좋아 이해하기 쉽고, 예측이 가능하고 변경하기 쉬우며, 재사용하기 쉽고, 효율적인 코드`**

<img width="500" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/c38381b1-1ae6-45f4-b571-0eaf381014c4">


- **쉽고 효율적인 코드**
    - 내가 작성한 코드의 의도를 누가 보더라도 빠르고 명확하게 해석할 수 있다는 것
    - 우리가 나중에 기능을 확장하거나 변경할 때의 편의성
- **협업과 변화를 위한 준비**
    - 더 나은 서비스를 위하여 끊임없이 고민하고 개선하는 것이 개발조직의 존재 이유
    - 프로그램을 개선하기 위해서는 기존에 작성된 코드가 어떤 역할을 하는지 쉽게 이해할 수 있어야 합니다.
    - 그것을 이해하는 사람은 지금 이 코드를 작성하는 내가 아닌, 나의 동료들이거나 지금의 나와 완전히 다른 기억을 가지고 있는 미래의 나

### So.. HOW??

<img width="500" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/bfaac7d5-996e-4905-8c29-dc4c6444d049">

<img width="500" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/a7e85a8a-b177-4dac-b57d-46a3ce0e2bed">

### 관심사 분리

시스템 내부에서 질서를 달성하기 위해 소프트웨어 요소의 상관관계와 설계를 적용하는 것

→ 서로 다르고 관련이 없는 책임들을 분리

<img width="500" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/51511d32-a671-4c96-8f9c-d5250740c2fd">

**수직적 관심사 - 비즈니스와 응용 프로그램에 특화된 기능**

수직적 관심사는 비즈니스와 응용 프로그램에 특화된 기능으로서, 저희 프로젝트의 주요 기능에 해당하는 관심사입니다. 

이러한 관심사를 도출해내고 관심사를 분리시키기 위해 저희는 이벤트 스토밍을 진행하였습니다. 

그리고 이벤트 스토밍을 통해 도메인 컨텍스트를 분리하고 컨텍스트별 패키지를 관리하는 규칙을 정하였습니다.

**수평적 관심사 - 로깅, 보안, 예외 처리 등 공통적인 저수준 기능**

수평적 관심사는 인증, 로깅, 보안, 예외 처리 등 모든 수직적 관심사에서 필요로 하는 공통적인 저수준 기능들입니다. 

저희 프로젝트에서는 인증, 인가 처리를 우선적으로 개발하고 Rest API를 기반으로 API를 구현하기 위해 예외 처리, 응답 객체 처리 등을 관리하는 규칙을 정하였습니다.

## 도메인

**예시**

> 책을 구매할 때 온라인 서점을 자주 이용한다고 가정하자. 어떤 책이 나왔는지 검색하고, 목차와 서평을 보기도 한다고 하자.
> 
> 
> 개발자 입장에서 바라보면 온라인 서점은 구현해야 할 소프트웨어의 대상이다. 상품조회, 구매, 결제 등의 기능을 제공해야한다.
> 

이때 온라인 서점은 **소프트웨어로 해결하고자 하는 문제영역**, 즉 `도메인`에 해당합니다.

**도메인은 회사(소프트웨어)가 해결하고자 하는 문제를 정의한 것** 입니다.

- 도메인(개념)을 설계한다는 것은 문제 해결의 기반의 토대
- 도메인(개념)을 잘 정의해야, 회사의 모든 구성원의 생각을 통일

⇒ 팀 내 커뮤니케이션 미스가 발생하지 않습니다.

하지만 **현실세계의 객체와 프로그래밍의 세계에서 객체는 다르다.**

- 현실세계에서 실체가 없는 개념도 프로그래밍의 세계에서는 객체가 될 수 있습니다.
- 회사의 모든 구성원을 설득할 수 있는 도메인(개념) 의 정의와 설계가 필요

**도메인(개념) 과 객체(클래스)를 1:1 로 맵핑 할 수 있게 객체지향으로 설계 지향**

대부분의 기획의 요구사항은 문장으로 정의되어 있습니다.

이를 테면, 기존의 `영화 할인 조건`에 `C 할인 조건`이 추가된다면, `할인 조건` 에 해당하는 객체를 코드에서 쉽게 찾을 수 있습니다.

즉, 요구사항 변경에 빠르게 대응할 수 있게 됩니다.

## 객체 지향 기반의 도메인 레이어 설계 및 개발

# Domain 가이드

## Aggregate

### 도메인 영역의 주요 구성요소

| 요소 | 설명 |
| --- | --- |
| 엔티티 ENTITY | 고유의 식별자를 갖는 객체로 자신의 라이프 사이클을 갖는다. 주문, 회원, 상품과 같이도메인의 고유한 개념을 포함한다. 도메인 모델의 데이터를 포함하며해당 데이터와 관련된 기능을 함께 제공한다. |
| 밸류 VALUE | 고유의 식별자를 갖지 않는 객체로 주로 개념적으로 하나의 값을 표현할 때 사용된다. 배송지 주소를 표현하기 위한 주소나 구매 금액와 같은 타입이 밸류 타입이다. 엔티티의 속성으로 사용할 뿐만 아니라 다른 밸류 타입의 속성으로도 사용할 수 있다. |
| 애그리거트AGGREGATE | 애그리거트는 연관된 엔티티와 밸류 객체를 개념적으로 하나로 묶은 것이다. 예를 들어주문과 관련된 Order엔티티, OrderLine 밸류, Orderer 밸류 객체를 '주문'애그리거트로 묶을 수 있다. |
| 레포지토리REPOSITORY | 도메인 모델의 영속성을 처리한다. 예를 들어 DBMS 테이블에서 엔티티 객체를 로딩하거나 저장하는 기능을 제공한다 |
| 도메인 서비스DOMAIN SERVICE | 특정 엔티티에 속하지 않은 도메인 로직을 제공한다. '할인 금애 계산'은 상품, 쿠폰, 회원 등급구매 금액 등 다양한 조건을 이용해서 구현하게 되는데, 이렇게 도메인 로직이여러 엔티티와 밸류를 필요로 하면 도메인 서비스에서 로직을 구현한다. |

도메인이 커질수록 개발할 도메인 모델도 커지면서 많은 엔티티와 밸류가 출현합니다. 엔티티와 밸류 개수가 많아질수록 모델은 점점 더 복잡해 집니다.

도메인 모델에서 전체 구조를 이해하는데 도임이 되는 것이 바로 `애그리거트` 입니다.

`애그리거트`는 관련 객체를 하나로 묶은 군집입니다. 애그리거트의 대표적인 예가 주문입니다. 

주문 이라는 도메인 개념은 '주문','배송지 정보','주문자' 등의 하위 모델로 구성된다. 이 하위 개념을 표현한 모델을 하나로 묶어서 '주문' 이라는 상위 개념으로 표현할 수 있습니다.

애그리거트는 군집에 속한 객체를 관리하는 루트 엔티티를 갖습니다. 

**루트 엔티티는 애그리거트에 속해 있는 엔티티와 밸류 객체를 이용해서 애그리거트가 구현해야 할 기능을 제공**합니다.

### Entity

1. 고유의 식별자를 갖는 객체로 자신의 라이프 사이클을 갖습니다.
2. 도메인 모델의 데이터를 포함하며 해당 데이터와 관련된 기능을 함께 제공합니다. (예를 들어 주문을 표현하는 엔티티는 주문과 관련된 데이터뿐만 아니라 배송지 주소 변경을 위한 기능을 함께 제공합니다.) → `Setter` 메소드를 사용합니다.
3. 도메인 모델의 엔티티는 **단순히 데이터를 담고 있는 데이터 구조라기 보다는 데이터와 함께 기능을 제공하는 객체**입니다. **도메인 관점에서 기능을 구현하고 기능 구현을 캡슐화해서 데이터가 임의로 변경되는 것을 막습니다**.

⛔️  **Entity 객체를 생성할 때 Builder 패턴을 지양하는 이유**

우선 디자인 패턴의 Builder 패턴의 특징을 알아야 합니다. 자세한 내용은 [해당 블로그](https://mimah.tistory.com/entry/Java-Builder-pattern-%ED%8A%B9%EC%A7%95%EA%B3%BC-%EC%9E%A5%EB%8B%A8%EC%A0%90-with-setter) 를 참고해주세요.

빌더 패턴을 사용하면 점층적 생성자의 장점(**불변성**)과 자바빈즈의 장점(**가독성**)을 가질 수 있습니다.

즉, Builder 패턴을 사용하는 가장 큰 이유는 객체를 불변하게 만들고 코드의 가독성을 높이기 위해 사용합니다.

하지만 위와 같은 특징은 Entity의 2번 특징과 상충하게 됩니다. Entity는 단순히 데이터를 담고 있는 데이터 구조가 아닌 도메인 관점에서 기능을 구현하고 기능 구현은 캡슐화하는 역할까지 있습니다. 하지만 Entity가 불변 객체로 생성된다면 데이터의 수정이 불가능해집니다. 

특히 Entity를 JPA의 `@Entity` 로 설정할 경우 더욱이 큰 문제가 야기 됩니다. JPA는 데이터의 수정을 JPA 내부 영속성 컨텍스트에서 관리합니다.

<img width="500" alt="Untitled 10" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/d51ef7e2-dd6e-40e4-8a68-26e767de6d14">


> **변경감지**
> 
> 
> JPA에서는 엔티티를 업데이트할때 update(), persist() 와 같은 메소드로 영속성 컨택스트에 알려주지 않아도 된다. 이것이 가능한 이유는 **변경감지(Dirty Checking)** 덕분이다.
> 
> 엔티티 매니저가 엔티티를 1차캐시에 저장할때 스냅샷도 같이 저장한다. 트랜잭션이 커밋하는 시점에서 엔티티와 스냅샷을 비교해 변경사항이 있으면 Update SQL 을 알아서 생성해서 쓰기지연 저장소에 SQL을 저장한다.
> 

하지만 엔티티를 불변 객체로 처리할 경우, 이러한 업데이트가 불가능해집니다.

Lombok `@Builder` 어노테이션의 동작 내용을 보면 불변 객체로 만들지 않는 것을 알 수 있습니다. 그럼 빌더 패턴을 사용하는 큰 이유인 **불변성**과 **가독성** 중에 가독성의 효과만 보는 것입니다. (Lombok `@Builder` 어노테이션의 자세한 동작 원리는 [해당 블로그](https://velog.io/@park2348190/Lombok-Builder%EC%9D%98-%EB%8F%99%EC%9E%91-%EC%9B%90%EB%A6%AC)를 참고해주세요.)

⛔️  **`@Join` 어노테이션 , 테이블 JOIN 지양**

해당 내용은 아래 Aggregate Refer.을 참고해주세요.

✅ **JPA의 `@Entity` 를 사용할 때 기본 생성자 처리 - `protected` **

JPA에서는 프록시를 생성을 위해서 기본 생성자를 반드시 하나를 생성해야합니다. 이때 접근 권한이 `protected` 이면 됩니다. 굳이 외부에서 생성을 열어둘 필요가 없습니다.

✅ **Embedded(Value Object) 적극 활용하기**

`Embedded` 어노테이션을 이용하여 도메인 객체의 책임을 나눌 수 있습니다. **객체가 자기 자신의 책임을 다하지 않으면 그 책임은 자연스럽게 다른 객체에게 넘어가게 됩니다.**

```java
public class Name {
    @NotEmpty @Column(name = "first_name", length = 50)
    private String first;

    @Column(name = "middle_name", length = 50)
    private String middle;

    @NotEmpty @Column(name = "last_name", length = 50)
    private String last;
}

public class Address {
    @NotEmpty @Column(name = "county")
    private String county;

    @NotEmpty @Column(name = "state")
    private String state;

    @NotEmpty @Column(name = "city")
    private String city;

    @NotEmpty @Column(name = "zip_code")
    private String zipCode;
}

public class Member {
    @Embedded private Name name;
    @Embedded private Address address;
}
```

`Name`, `Address` 객체에서 본인의 책임을 충분히 해주고 있다면 `Member` 객체도 그 부분에 대해서는 책임이 줄어들게 됩니다.

만약 주문이라는 객체가 있다면 `Name`, `Address` 객체를 그대로 사용하면 됩니다. `Embedded`의 장점을 정리하면 아래와 같습니다.

1. 데이터 응집력 증가
2. 중복 코드 방지
3. 책임의 분산
4. 테스트 코드 작성의 용이함

### Value Object

1. 고유의 식별자를 갖지 않는 객체로 주로 개념적으로 하나의 값을 표현할 때 사용됩니다.
2. 배송지 주소를 표현하기 위한 주소나 구매 금액와 같은 타입이 밸류 타입입니다.
3. 엔티티의 속성으로 사용할 뿐만 아니라 다른 밸류 타입의 속성으로도 사용할 수 있습니다.
4. 또한 중간 객체로써도 사용될 수 있습닌다. 중간 객체란 각 도메인 컨텍스트 마다 고유한 엔티티를 가지지만 때론 한 도메인 컨텍스트의 aggregate에서 다른 도메인 컨텍스트의 aggregate를 필요로 할때 다른 도메인 컨텍스트의 aggregate를 중간 객체로 처리하여 사용합니다. 이 때 중간 객체를 Value Object로 사용할 수 있습니다. 자세한 설명은 아래 Aggregate Refer. 를 참고해주세요.

## Aggregate Refer.

한 객체가 다른 객체를 참조하는 것처럼 애그리거트도 다른 애그리거트를 참조합니다.

애그리거트 관리 주체는 애그리거트 루트이므로 애그리거트에서 다른 애그리거트를 참조한다는 것은 다른 애그리거트의 루트를 참조한다는 것과 같습니다.

JPA는 @ManyToOne, @OneToOne과 같은 애노테이션을 이용해 연관된 객체를 로딩하는 기능을 제공하고 있으므로 필드를 이용해 다른 애그리거트를 쉽게 참조할 수 있습니다.

ORM기술 덕에 애그리거트 루트에 대한 참조를 쉽게 구현할 수 있고 필드또는 getter를 이용한 애그리거트 참조를 사용하면 다른 애그리거트의 데이터를 쉽게 조회할 수 있습니다. 

하지만 필드를 이용한 애그리거트 참조는 다음문제를 야기할 수 있습니다.

- 편한 탐색 오용
- 성능에 대한 고민
- 확장 어려움

[참고 자료](https://velog.io/@mooh2jj/JPA-EagerLoading%EA%B3%BC-LazyLoading-%EA%B7%B8%EB%A6%AC%EA%B3%A0-fetchJoin)

이런 세가지 문제를 완화할때 사용할 수 있는 것이 ID를 이용해서 다른 애그리거트를 참조하는 것입니다.

저희 Devigation은 참조할 aggregate를 vo 클래스로 만든 뒤 해당 vo를 `@Embedded` 하여 참조합니다.

이는 DB테이블에서 외래키로 참조하는 것과 비슷하게 ID를 이용한 참조는 다른 애그리거트를 참조할때 ID를 사용합니다.

**예시**

```java
@Entity
@Table(name = "TOKEN_TB")
@Getter
public class Token {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Embedded
    private MemberVO member;

    @Column(length = 1024, nullable = false, name = "access_token")
    private String accessToken;

    protected Token() {}
		
		...
}

@Getter
@Embeddable
public class MemberVO {
    @Column(nullable = false, name = "member_id")
    private long id;
		
		...
}
```

### 주요 Lombok, JPA 어노테이션 사용법

- **Lombok**
    - `@Data`는 사용하지 말자, 너무 많은 것들을 해준다.
    - `@Setter`는 사용하지 말자, 객체는 변경 포인트를 남발하지 말자.
    - `@ToString` 무한 참조가 생길 수 있다. 조심하자. (개인적으로 `@ToString(of = {""})` 권장)
- **JPA 어노테이션**
    - `@Table(name = "TABLE_TBL")` : 테이블 네임은 반드시 명시합니다. 명시하지 않으면 기본적으로 클래스 네임을 참조하기 때문에 클래스 네임 변경 시 영향을 받게 됩니다.
    - `@Column` : 컬럼 네임도 클래스 네임과 마찬가지로 반드시 지정합니다.
    - `nullable`, `unique`, `updatable` 등의 기능을 적극 활용합니다. 이메일일 경우 `nullable`, `unique` 같은 속성을 반드시 추가합니다.
    - `@CreationTimestamp`, `@UpdateTimestamp` 어노테이션을 이용하여 생성, 수정 시간을 쉽게 설정할 수 있습니다.
    - 만약 동일한 도메인 컨텍스트에서 같은 엔티티를 정의하는 다른 클래스가 있을 경우, 클래스 이름은 다르게 하고 `@Table(name = "TABLE_TBL")` 의 이름을 같게 설정해 줍니다.

# Layer 가이드

<img width="500" alt="Untitled 10" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/5da26300-1211-46cc-9a18-11933e073b91">

## 네 개의 영역

'표현', '응용' , '도메인' , '인프라스트럭처'는 아키텍처를 설계할 때 출현하는 전형적인 네가지 영역입니다.

![Untitled 11](https://github.com/The-Dark-Nights/back-end/assets/19159759/368f4618-ef70-46aa-8d82-5e56ea6b94c2)

### **적절한 책임의 크기 부여하기**

**행위 기반으로 네이밍 하기**

서비스의 책임의 크기를 잘 부여하는 방법 중에 가장 쉬운 방법이라고 생각합니다. 행위 기반으로 서비스를 만드는 것입니다.

`MemberService`라는 네이밍은 많이 사용하지만 정말 좋지 않은 패턴이라고 생각합니다. 

우선 해당 클래스의 책임이 분명하지 않아서 모든 로직들이 `MemberService`으로 모이게 될 것입니다. 

그 결과 외부 객체에서는 `MemberSerivce` 객체를 의존하게 됩니다. 

findById 메서드 하나를 사용하고 싶어도 `MemberSerivce`를 주입받아야 합니다. 

`MemberSerivce` 구현도 본인이 모든 구현을 하려고 하니 메서드의 라인 수도 방대해 집니다. 테스트 코드 작성하기도 더욱 어렵게 만들어집니다.

Member에 대한 조회 전용 서비스 객체인 `FindMemberService`으로 네이밍을 하면 자연스럽게 객체의 책임이 부여됩니다.

 **객체를 행위 기반으로 바라보고 행위 기반으로 네이밍을 주어 자연스럽게 책임을 부여하는 것이 좋습니다.**

그리고 이러한 행위 기반 네이밍과 적절한 책임의 크기 부여는 객체지향 5원칙 중 하나인 SRP(Single Responsibility Principle)을 준수할 수 있게 해줍니다.

자세한 네이밍 규칙은 [Wiki의 Code Naming Convention](https://github.com/The-Dark-Nights/back-end/wiki/Code-Naming-Convention) 을 참고해주세요.

### Controller Guide

![Untitled 12](https://github.com/The-Dark-Nights/back-end/assets/19159759/dfd44a87-7b8d-442f-b9a6-54976c3f746e)

네 영역 중 표현 영역은 사용자의 요청을 받아 응용 영역에 전달하고 응용 영역의 처리 결과를 다시 사용자에게 보여주는 역할을 합니다.

웹 애플리케이션을 개발할 대 많이 사용하는 스프링 MVC 프레임워크가 표현 영역을 위한 기술에 해당합니다.

표현 영역을 통해 사용자의 요청을 전달받는 응용 영역은 시스템이 사용자에게 제공해야 할 기능을 구현하는데 '주문 등록','주문 취소','상품 상세 조회'와 같은 기능 구현을 예로 들 수 있습니다.

- 사용자가 시스템을 사용할 수 있는 흐름을 제공하고 제어합니다
- 사용자의 요청에 알맞은 응용 서비스에 전달하고 결과를 사용자에게 제공합니다
- 사용자의 세션을 관리합니다
    - 웹은 쿠키나 서버 세션을 이용해서 사용자의 연결 상태를 관리합니다. (토큰 방식을 사용한다면 무상태성을 보장해야 하므로 사용자의 연결 상태 등을 저장하지 않습니다.)
- 클라이언트가 요청할 때 필요한 데이터의 경우 dto를 통해 처리합니다.

```
<.
├── dto
│   ├── BasketDTO.java
│   ├── CreateBasketDTO.java
│   └── DeleteBasketDTO.java
```

- 하나의 기능 당 하나의 컨트롤러 클래스를 생성합니다.

```
<.
├── controller
│   ├── CreateAdminController.java
│   ├── LoginAdminController.java
│   └── MainAdminController.java
```

### Service Guide

응용 영역은 기능을 구현하기 위해 도메인 영역의 도메인 모델을 사용합니다. 

![Untitled 13](https://github.com/The-Dark-Nights/back-end/assets/19159759/3d9f6c10-9f48-4106-9ddc-4f1172c3f090)

주문 취소 기능을 제공하는 응용 서비스를 예로 살펴보면 다음과 같이 주문 도메인 모델을 사용해 기능을 구현합니다.

- 응용 서비스는 사용자가 요청한 기능을 실행합니다. 응용 서비스는 사용자의 요청을 처리하기 위해 리포지토리에서 도메인 객체를 가져와 사용합니다.
- 응용 서비스의 주요 역할은 도메인 객체를 사용해서 사용자의 요청을 처리하는 것이므로 표현 영역 입장에서 보았을 때 응용 서비스는 도메인 영역과 표현영역을 연결해주는 창구 역할을 합니다.
- 응용 서비스는 주로 도메인 객체 간의 흐름을 제어하기 때문에 다음과 같이 단순한 형태를 갖습니다.
- 응용 서비스가 복잡하다면 응용 서비스에서 도메인 로직의 일부를 구현하고 있을 가능성이 높습니다.
- 응용 서비스가 도메인 로직을 일부 구현하면 코드 중복, 로직 분산 등 코드 품질에 안좋은 영향을 줄 수 있습니다.
- 응용 서비스는 트랜잭션 처리도 담당합니다. 응용 서비스는 도메인의 상태 변경을 트랜잭션으로 처리해야 합니다. (`@Transactional` 어노테이션을 사용합니다.)
- 하나의 기능 당 하나의 응용 서비스 클래스를 생성합니다.

```
<.
├── application
│   └── service
│       ├── CreateMemberService.java
│       └── UpdateMemberService.java
```

### Repository Guide

### Infra Guide

인프라스트럭처 영역은 구현 기술에 대한것을 다룹니다. 

인프라스트럭처 영역은 논리적인 개념을 표현하기보다는 실제 구현을 다룹니다.

- 이 영역은 RDBMS 연동을 처리하고, 메시징 큐에 메시지를 전송하거나 수신하는 기능을 구현하고, 몽고나 레디스의 데이터 연동을 처리합니다.
- 이 영역의 서비스 패키지는 아래 DIP를 통해 실제 구현해야 할 클래스를 관리합니다.

## 통일된 Response 객체

## DIP (Dependency Inversion Principle)

예를 들어, 가격 할인 계산을 하려면 아래 그림과 같이 고객 정보를 구해야 하고, 구한 고객 정보와 주문 정보를 이용해서 룰을 실행해야 합니다.

![Untitled 14](https://github.com/The-Dark-Nights/back-end/assets/19159759/ff04ffa2-620a-45a0-8ae4-6ebfbb508abc)

여기서 `CalculateDiscountService`는 고수준 모듈입니다. 고수준 모듈은 의미 있는 단일 기능을 제공하는 모듈로 '가격 할인 계산'이라는 기능을 구현합니다.

고수준 모듈의 기능을 구현하려면 여러 하위 기능이 필요합니다. 가격 할인 계산 기능을 구현하려면 고객 정보를 구해야 하고 룰을 실행해야 하는데 이 두기능이 하위 기능입니다. 

저수준 모듈은 하위 기능을 실제로 구현한 것입니다. 

`**고수준 모듈이 제대로 동작하려면 저수준 모듈을 사용해야 합니다.**` 

그런데 고수준 모듈이 저수준 모듈을 사용하면 두 가지 문제, 즉 구현 변경과 테스트가 어렵다는 문제가 발생합니다.

`DIP`는 이 문제를 해결하기 위해 저수준 모듈이 고수준 모듈에 의존하도록 바꿔줍니다.

`CalculateDiscountService` 입장에서 봤을때 룰 적용을 Drools로 구현했는지 자바로 직접 구현했는지 중요하지 않습니다.

고객 정보와 구매 정보에 룰을 적용해서 할인 금액을 구한다는 것만 중요할 뿐입니다.

CalculateDiscountService에는 Drools에 의존하는 코드가 없습니다. 단지 RuleDiscounter가 룰을 적용한다는 사실만 알 뿐입니다.

### ApplicationService - -> Domain Service ← Infra Service

```java
public interface RequestMember {
    FindMemberDTO getMemberById(long memberId);
}
```

```java
@InfraService
public class RequestMemberService implements RequestMember {

    private final FindMemberService findMemberService;

    @Autowired
    public RequestMemberService(FindMemberService findMemberService) {
        this.findMemberService = findMemberService;
    }

    @Override
    public FindMemberDTO getMemberById(long memberId) {
        return findMemberService.findById(memberId);
    }
}
```

# Directory 가이드

<img width="400" alt="Untitled 15" src="https://github.com/The-Dark-Nights/back-end/assets/19159759/adef479b-73b6-4f13-97a0-5741c685f83f">

### 전체적인 구조

```
<.
├── domain
│   ├── admin
│   │   └── command
│   │       └── application
│   ├── category
│   │   ├── command
│   │   │   ├── application
│   │   │   │   ├── dto
│   │   │   │   └── service
│   │   │   └── domain
│   │   │       ├── aggregate
│   │   │       │   ├── entity
│   │   │       │   └── vo
│   │   │       ├── repository
│   │   │       └── service
│   │   └── query
│   │       └── domain
│   │           └── aggregate
│   │               ├── entity
│   │               └── vo
│   ├── member
│   │   ├── command
│   │   │   ├── application
│   │   │   │   ├── dto
│   │   │   │   └── service
│   │   │   ├── domain
│   │   │   │   ├── aggregate
│   │   │   │   │   └── entity
│   │   │   │   │       ├── enumType
│   │   │   │   │       └── vo
│   │   │   │   ├── repository
│   │   │   │   └── service
│   │   │   └── infra
│   │   └── query
│   │       ├── application
│   │       │   ├── dto
│   │       │   └── service
│   │       └── domain
│   │           ├── aggregate
│   │           │   ├── entity
│   │           │   │   ├── enumType
│   │           │   │   └── vo
│   │           │   └── vo
│   │           ├── repository
│   │           └── service
│   ├── photo
│   │   └── command
│   │       ├── application
│   │       │   ├── dto
│   │       │   └── service
│   │       └── domain
│   │           ├── aggregate
│   │           │   └── entity
│   │           │       └── enumtype
│   │           └── repository
│   ├── post
│   │   └── command
│   │       ├── application
│   │       │   ├── dto
│   │       │   └── service
│   │       └── domain
│   │           ├── aggregate
│   │           │   ├── entity
│   │           │   └── vo
│   │           └── repository
│   └── roadmap
│       ├── command
│       │   ├── application
│       │   │   ├── controller
│       │   │   ├── dto
│       │   │   └── service
│       │   └── domain
│       │       ├── RoadmapRepository
│       │       ├── aggregate
│       │       │   ├── entity
│       │       │   └── vo
│       │       └── service
│       └── query
│           └── domain
│               ├── aggregate
│               │   ├── entity
│               │   └── vo
│               └── repository
├── global
│   ├── advice
│   ├── common
│   │   ├── annotation
│   │   └── response
│   │       ├── api
│   │       └── error
│   ├── configuration
│   ├── exception
│   │   └── assertion
│   ├── filter
│   ├── handler
│   └── security
│       ├── command
│       │   ├── application
│       │   │   ├── controller
│       │   │   ├── dto
│       │   │   └── service
│       │   ├── domain
│       │   │   ├── aggregate
│       │   │   │   ├── entity
│       │   │   │   ├── util
│       │   │   │   └── vo
│       │   │   ├── exception
│       │   │   ├── provider
│       │   │   ├── repository
│       │   │   └── service
│       │   └── infra
│       │       └── service
│       └── token
└── infra
    └── aws
        └── command
            └── application
                ├── controller
                └── service
```

### Domain

```
├── category
│   │   ├── command
│   │   │   ├── application
│   │   │   │   ├── dto
│   │   │   │   └── service
│   │   │   └── domain
│   │   │       ├── aggregate
│   │   │       │   ├── entity
│   │   │       │   └── vo
│   │   │       ├── repository
│   │   │       └── service
│   │   └── query
│   │       └── domain
│   │           └── aggregate
│   │               ├── entity
│   │               └── vo
```

`aggregate` 디렉터리는 Domain Entity 객체들이 공통적으로 사용할 객체들로 구성됩니다. 대표적으로 `Embeddable` 객체, `Enum` 객체, `vo` 객체 등이 있습니다.

- application / controller : 컨트롤러 클래스들이 존재합니다. Controller 같은 경우에는 ModelAndView를 리턴하는 느낌이 있어서 명시적으로 api라고 하는 게 더 직관적인 거 같습니다.
- application / dto : 주로 Request, Response 객체들로 구성됩니다.
- domain / aggregate : 도메인 엔티티에 대한 클래스로 구성됩니다. 특정 도메인에만 속하는 `Embeddable`, `Enum` , `vo`같은 클래스도 구성됩니다.
- domain / exception : 해당 도메인이 발생시키는 Exception으로 구성됩니다.

### Global

```
├── global
│   ├── advice
│   ├── common
│   │   ├── annotation
│   │   └── response
│   │       ├── api
│   │       └── error
│   ├── configuration
│   ├── exception
│   │   └── assertion
│   ├── filter
│   ├── handler
│   └── security
│       ├── command
│       │   ├── application
│       │   │   ├── controller
│       │   │   ├── dto
│       │   │   └── service
│       │   ├── domain
│       │   │   ├── aggregate
│       │   │   │   ├── entity
│       │   │   │   ├── util
│       │   │   │   └── vo
│       │   │   ├── exception
│       │   │   ├── provider
│       │   │   ├── repository
│       │   │   └── service
│       │   └── infra
│       │       └── service
│       └── token
```

global은 프로젝트 전방위적으로 사용되는 객체들(수평적 관심사)로 구성됩니다. 

common, util, config,security 등 프로젝트 전체에서 사용되는 클래스들이 global이라는 디렉터리에 모여 있습니다.

- common : 공통으로 사용되는 Value 객체들로 구성됩니다. 페이징 처리를 위한 Request, 공통된 응답을 주는 Response 객체들이 있습니다.
- config : 스프링 각종 설정들로 구성됩니다.
- exception : 예외 핸들링을 담당하는 클래스로 구성됩니다. Exception Guide에서 설명했던 코드들이 있습니다.
- util : 유틸성 클래스들이 위치합니다.
- security : Spring Security에 관한 내용들로 구성됩니다.

그 밖에도 global 하게 설정하는 것들을 global 디렉터리에 위치 시킵니다.

# Exception 가이드

## 통일된 Error Response 객체

Error Response 객체는 항상 동일한 Error Response를 가져야 합니다. 

그렇지 않으면 클라이언트에서 예외 처리를 항상 동일한 로직으로 처리하기 어렵습니다. 

Error Response 객체를 유연하게 처리하기 위해서 간혹 `Map<Key, Value>` 형식으로 처리하는데 이는 좋지 않습니다.

우선 Map 타입은 런타임시에 정확한 형태를 갖추기 때문에 객체를 처리하는 개발자들도 정확히 무슨 키에 무슨 데이터가 있는지 확인하기 어려워 유지보수에 어려움이 있습니다.

```java
@ExceptionHandler({ AuthenticationException.class })
    public ResponseEntity<ErrorResponse> handleAuthenticationException(Exception ex) {

        ErrorResponseBody errorResponseBody = new ErrorResponseBody()
                .setCode(HttpStatus.UNAUTHORIZED.getReasonPhrase())
                .setClasses(ex.getClass().getSimpleName());

        ApiResponse apiResponse = new ApiResponse()
                .setStatus(HttpStatus.UNAUTHORIZED.value())
                .setMessage(ex.getLocalizedMessage())
                .setTimestamp(LocalDateTime.now());

        ErrorResponse errorResponse = new ErrorResponse()
                .setApiResponse(apiResponse)
                .setResult(errorResponseBody);

        return ResponseEntity.status(HttpStatus.UNAUTHORIZED).body(errorResponse);
    }
```

위 예제 코드처럼 리턴 타입이 `ResponseEntity<ErrorResponse>` 으로 무슨 데이터가 어떻게 있는지 명확하게 추론하기 쉽도록 구성합니다.

### Error Response JSON

```json
{
    "status": <HTTP Status Code>,
    "message": "<Exception Message>",
    "timestamp": <Response LocalDateTime>,
    "result": {
        "code": "<HTTP Status Code Name>",
        "classes": "<Exception Class Name>",
				// "errors":[], 비어있을 경우 null 이 아닌 빈 배열을 응답합니다.
			  "errors": [
			    {
			      "field": "name.last",
			      "value": "",
			      "reason": "must not be empty"
			    },
			    {
			      "field": "name.first",
			      "value": "",
			      "reason": "must not be empty"
			    }
		  ],
    }
}
```

ErrorResponse 객체의 JSON 입니다.

- message : 에러에 대한 message를 작성합니다.
- status : http status code를 작성합니다.
- timestamp : 응답 시간을 작성합니다.
- result : 응답 객체의 본문을 작성합니다.
    - code : HTTP Status Code의 이름을 작성합니다.
    - classes : 발생한 에러의 클래스 이름을 작성합니다. (`getClass()` 가 아닌 `getClass().getSimpleName()` 을 통해 전체 클래스 이름이 아닌 해당 클래스 이름만을 출력합니다.)
    - errors : 요청 값에 대한 `field`, `value`, `reason` 작성합니다. 일반적으로 `@Valid` 어노테이션으로 `JSR 303: Bean Validation`에 대한 검증을 진행 합니다.
    - 만약 errors에 바인인된 결과가 없을 경우 null이 아니라 빈 배열 `[]`을 응답해줍니다. null 객체는 절대 리턴하지 않습니다. null이 의미하는 것이 애매합니다.

## `@ControllerAdvice`로 모든 예외를 핸들링

ControllerAdvice는 여러 컨트롤러에 대해 전역적으로 ExceptionHandler를 적용해줍니다. ControllerAdvice 어노테이션에는 @Component 어노테이션이 있어서 ControllerAdvice가 선언된 클래스는 스프링 빈으로 등록됩니다.

그러므로 우리는 다음과 같이 전역적으로 에러를 핸들링하는 클래스를 만들어 어노테이션을 붙여줌으로써 에러 처리를 위임할 수 있습니다.

**`@ControllerAdvice` 를 사용할 때 주의사항**

여러 `@ControllerAdvice` 가 있을 때 `@Order` 어노테이션으로 순서를 지정하지 않는다면 Spring은 `@ControllerAdvice` 를 임의의 순서로 에러를 처리할 수 있습니다.

- 한 프로젝트당 하나의 `@ControllerAdvice` 만 관리
- 만약 여러 `@ControllerAdvice` 가 필요하다면 basePackages나 annotations 등을 지정
- 직접 구현한 Exception 클래스들은 한 공간에서 관리

## Custom **Exception 항목**

`코드` 명으로 되어 있는 Exception은 현재 구현된 Exception 항목입니다. 나머지는 먼저 도큐먼트에 정리 후, 추후 구현할 예정입니다.

- `BadRequestException`
    - 잘못된 인자로 요청될 경우 발생합니다.
- `HttpRequestMethodNotSupportedException` :
    - 지원하지 않은 HTTP method 호출 할 경우 발생합니다.
- `AccessDeniedException`
    - Authentication 객체가 필요한 권한을 보유하지 않은 경우 발생합니다.
    - Security에서 던지는 예외
- *`AuthenticationException`*
    - JWT 토큰 인증 및 OAuth2 인증 과정에서 유효하지 않은 값이 있을 경우 발생합니다.
    - Security에서 던지는 예외
- `NoHandlerFoundException`
    - 존재하지 않는 API url을 요청했을 때 발생합니다.
- handleMethodArgumentNotValidException
    - avax.validation.Valid or @Validated 으로 binding error 발생 시 발생합니다.
    - HttpMessageConverter 에서 등록한 HttpMessageConverter binding 못할 경우 발생. 주로 @RequestBody, @RequestPart 어노테이션에서 발생함.
- handleBindException
    - @ModelAttribute 으로 binding error 발생시 BindException 발생합니다.
- MethodArgumentTypeMismatchException
    - enum type 일치하지 않아 binding 못할 경우 발생합니다.
    - 주로 @RequestParam enum으로 binding 못했을 경우 발생합니다.
- handleException
    - 그 밖에 발생하는 모든 예외 처리, Null Point Exception, 등등
    - 개발자가 직접 핸들링해서 다른 예외로 던지지 않으면 모두 이곳으로 모입니다.
- handleBusinessException
    - 비즈니스 요규사항에 따른 Exception
    - 추후 기능 추가 등에 따라 수정될 수 있습니다.

## **컨트롤러 예외 처리**

컨트롤러에서 모든 요청에 대한 값 검증을 진행하고 이상이 없을 시에 서비스 레이어를 호출해야 합니다. 잘못된 값이 있으면 서비스 레이어에서 정상적인 작업을 진행하기 어렵습니다. 

**컨트롤러의 책임을 다하고 있지 않으면 그 책임은 자연스럽게 다른 레이어로 전해지게 되며 이렇게 넘겨받은 책임을 처리하는데 큰 비용과 유지보수 하기 어려워질 수밖에 없습니다.**

컨트롤러의 중요한 책임 중의 하나는 요청에 대한 값 검증이 있습니다. 

스프링은 JSR 303 기반 어노테이션으로 값 검증을 쉽고 일관성 있게 처리할 수 있도록 도와줍니다. 

모든 예외는 `@ControllerAdvice` 선언된 객체에서 핸들링 됩니다. 컨트롤러로 본인이 직접 예외까지 처리하지 않고 예외가 발생하면 그냥 던져버리는 패턴으로 일관성 있게 개발할 수 있습니다.

**예시)**

```java
@RestController
@RequestMapping("/members")
public class MemberApi {

    private final MemberSignUpService memberSignUpService;

    @PostMapping
    public MemberResponse create(@RequestBody @Valid final SignUpRequest dto) {
        final Member member = memberSignUpService.doSignUp(dto);
        return new MemberResponse(member);
    }
}
```

```java
public class SignUpRequest {
    @Valid private Email email;
    @Valid private Name name;
}

public class Name {
    @NotEmpty private String first;
    private String middle;
    @NotEmpty private String last;
}

public class Email {
    @javax.validation.constraints.Email
    private String value;
}
```

회원 가입 Reuqest Body 중에서 유효하지 않은 값이 있을 때 `@Valid` 어노테이션으로 예외를 발생시킬 수 있습니다. 

이 예외는 `@ControllerAdvice`에서 적절하게 처리됩니다. 

`@NotEmpty`, `@Email` 외에도 다양한 어노테이션들이 제공됩니다.

# Test 가이드

## 통합 테스트 Guide

### API 테스트를 위한 토큰 처리 방법

## 단위 테스트 Guide