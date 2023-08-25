# React-Flow

## React Flow

---

React Flow는 React에서 node-based editor와 interactive diagrams component를 쉽게 costomizing 할 수 있도록 도와주는 라이브러리 입니다.

[React Flow](https://reactflow.dev/)

************devigation************에서는 React Flow의 Drag and Drops  기능을 사용하여 사용자에게 로드맵 작성 및 공유 경험을 제공합니다. 

React Flow에서는 기본적으로 node와 edge를 통해 사용자에게 로드맵을 시각화 합니다.

React Flow에서 기본적으로 제공하는 컴포넌트를 사용하면 쉽게 Flow를 그려낼 수 있습니다.

```jsx
 return (
    <div style={{ width: '100vw', height: '100vh' }}>
      <ReactFlow
        nodes={nodes}
        edges={edges}
        onNodesChange={onNodesChange}
        onEdgesChange={onEdgesChange}
        onConnect={onConnect}
      >
        <Controls />
        <MiniMap />
        <Background variant="dots" gap={12} size={1} />
      </ReactFlow>
    </div>
  );
```

## Components

- ReactFlow
    
    ReactFlow는 기본적으로 아래와 같은 flowmap을 제공합니다.
    
    
<img width="720" alt="Untitled" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/c2412730-d50b-41b5-b92d-f3f6dea31a1f">

    
    ReactFlow는 아래 코드에서 확인할 수  있듯 많은 instance를 제공합니다. 이와 관련된 정보는 하단 링크에서 확인할 수 있습니다. 참고로 배경에 기본적으로 있는 점들은 ReactFlow가 아닌 Background라는 Component에서 제공하는 style입니다.
    
    ```jsx
     <ReactFlow
            nodes={nodes}
            edges={edges}
            onNodesChange={onNodesChange}
            onEdgesChange={onEdgesChange}
            onConnect={onConnect}
      >
    ```
    
    [ReactFlow Instance API - React Flow](https://reactflow.dev/docs/api/react-flow-instance/)
    
- Background
    
    `Background` 는 ********************dots, lines, cross******************** 세 가지의 background variant와 함께 사용할 수 있습니다.  `ReactFlow`  의 child component형태로 사용할 수 있습니다.
    
    > `variant`
    > 
    > 
    > Description: 배경 패턴 타입
    > 
    > Type:
    > 
    > `'lines' | 'dots' | 'cross'`
    > 
    > Default:
    > 
    > `'dots'`
    > 
- Minimap
    
    `MiniMap` 은 React Flow에 interactive minimap을 추가합니다. `MiniMap` 또한 `ReactFlow`  의 child component 형태로 사용할 수 있습니다.
    
    
<img width="355" alt="Untitled 1" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/0b0c791b-80b5-4613-92be-ef07046425f9">

    
    다음과 같이 오른쪽 하단에 minimap이 나타나게 됩니다.
    
- Controls
    
    `Controls` React Flow를 더욱 쉽게 control할 수 있는 강력한 기능을 제공합니다. 대표적으로 zoom in, zoom out기능, fit-view, lock-view기능 등이 있습니다.
    
    마찬가지로  `ReactFlow`  의 child component형태로 사용합니다.
    
- Panel
    
    `Panel` 은 Flow viewport의 특정 위치에 다른 component를 위치시켜야 할 때 사용할 수 있습니다. 
    `Panel` 은 `Controls` 와 `Minimap` component 사이에서 사용할 수 있습니다.
 
    
<img width="362" alt="Untitled 2" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/013f6802-41d6-4b2a-abe1-b9b25b125c1d">

    
    

## Nodes

node는 굉장히 다양한 Option을 제공합니다. ********devigation********에서 사용하는 option은 아래와 같습니다.

<aside>


### `id`[](https://reactflow.dev/docs/api/nodes/node-options/#id)

Description : Node의 Id입니다. ********************devigation******************** 에서는 특정 node들을 미리 데이터베이스에서 제공합니다. Node의 Id에 따라 node들은 서로 다른 정보를 가집니다.

Type: `string`

### `position`[](https://reactflow.dev/docs/api/nodes/node-options/#position)

Description:  position은 React Flow의 <Flow />  내에서  node의 node의 위치에 대한 정보를 가집니다. 위치는 2차원 직교좌표계 기준으로 나타납니다.

Type: `[XYPosition] ({ x: number, y: number })`

</aside>

일반적으로는 React Flow에서 훨씬 많은 node option을 사용하여 Flow를 구성해야 하지만, ********************devigation********************은 node의 상세정보를 저장하는 database를 사용하기 때문에 위의 두 가지 option을 위주로 Flow를 구성합니다. 

[Node Options API - React Flow](https://reactflow.dev/docs/api/nodes/node-options/)

노드에 대한 더 많은 options를 확인하려면 위 링크를 사용하시면 됩니다.

## Edges

edge 또한 많은 Option을 제공합니다. ********devigation********에서 사용하는 option은 아래와 같습니다.

<aside>

### `id`[](https://reactflow.dev/docs/api/edges/edge-options/#id-2)

**Description:** edge의 고유한 Id입니다. 이 Id가 중복되면 같은 Id를 가진  edge에 대한 처리가 동시에 발생하기 때문에 반드시 **unique Id**를 가지도록 해야합니다.

**Type:`string`**

### `source`[](https://reactflow.dev/docs/api/edges/edge-options/#source)

**Description:** source는 edge가 어느 node에서 시작되는 지에 대한 정보를 가지게 됩니다.

**Type:`string`**

### `target`[](https://reactflow.dev/docs/api/edges/edge-options/#target)

**Description:** target은 edge가 어느 node에서 끝나는 지에 대한 정보를 가지게 됩니다.

**Type:`string`**

> React Flow에서 제공하는 Type은 String이지만 실제로 ************devigation************에서 사용할 때 **long type** 으로 변환하여 사용하는 경우가 많습니다.
> 
</aside>

[Edge Options API - React Flow](https://reactflow.dev/docs/api/edges/edge-options/)

edge에 대한 더 많은 정보는 위의 링크를 통해 확인할 수 있습니다.

## Hooks

ReactFlow는 또한 다양한 Hook을 제공합니다. ********************************devigation********************************에서  사용한 Hook에 대한 정보는 아래와 같습니다.

- useReactFlow
useReactFlow는 node, edge, viewport와 같은 React Flow Instance return합니다.
    
    [useReactFlow API - React Flow](https://reactflow.dev/docs/api/hooks/use-react-flow/)
    
- useNodesState, useEdgesState
useNodesState와 useEdgesState는 React에서 제공하는 hook중 하나인 useState와 굉장히 유사합니다. 하지만 `ReactFlow` component에서  제공하는 instance인 `onNodesChange` 와 `onEdgesChange` 와 함께 사용하여 훨씬 편하고 빠르게 Flow를 controll할 수 있습니다.
    
    [useNodesState API - React Flow](https://reactflow.dev/docs/api/hooks/use-nodes-state/)
    
    [useEdgesState API - React Flow](https://reactflow.dev/docs/api/hooks/use-edges-state/)
    

## Trouble Shooting

- Warning: Seems like you have not used zustand provider as an ancestor

`useReactFlow`, `useNodes`, `useEdges`, `useViewport`, `useUpdateNodeInternals` or `useNodesInitialized` 등의 hook을 사용하기 위해서는 React Flow Component들이 반드시 `[<ReactFlowProvider />](https://reactflow.dev/docs/api/react-flow-provider/)` compnent에 감싸져 있어야합니다. 

```javascript
import ReactFlow from 'reactflow';
import 'reactflow/dist/style.css';

function FlowWithoutProvider(props) {
  // cannot access the state here
  const reactFlowInstance = useReactFlow();

  return <ReactFlow {...props} />;
}

export default FlowWithoutProvider;
```

위의 코드는 error를 발생시킵니다.

```javascript
import ReactFlow, { ReactFlowProvider } from 'reactflow';
import 'reactflow/dist/style.css';

function Flow(props) {
  // still cannot access the state here
  // only child components of this component can access the state
  const reactFlowInstance = useReactFlow();

  return (
    <ReactFlowProvider>
      <ReactFlow {...props} />
    </ReactFlowProvider>
  );
}

export default FlowWithProvider;
```

위의 코드 또한 error를 발생시킵니다. 

```javascript
import ReactFlow, { ReactFlowProvider } from 'reactflow';
import 'reactflow/dist/style.css';

function Flow(props) {
  // you can access the internal state here
  const reactFlowInstance = useReactFlow();

  return <ReactFlow {...props} />;
}

// wrapping with ReactFlowProvider is done outside of the component
function FlowWithProvider(props) {
  return (
    <ReactFlowProvider>
      <Flow {...props} />
    </ReactFlowProvider>
  );
}

export default FlowWithProvider;
```

위 코드와 같이 코드를 작성해야 Flow의 내부 state를 변경할 수 있습니다.

## JSON Data

```xml
{"nodes":[{"width":150,"height":37,"id":"1","data":{"label":"Node 1"},"position":{"x":100,"y":100},"draggable":false,"positionAbsolute":{"x":100,"y":100}},{"width":150,"height":37,"id":"2","data":{"label":"Node 2"},"position":{"x":-3,"y":200},"selected":false,"positionAbsolute":{"x":-3,"y":200},"dragging":false},{"width":150,"height":37,"id":"3","data":{"label":"Node 3"},"position":{"x":200,"y":200},"positionAbsolute":{"x":200,"y":200}},{"width":150,"height":39,"id":"0","type":"default","position":{"x":202.86621845701245,"y":300.4255600219769},"data":{"label":{"type":"div","key":null,"ref":null,"props":{"children":["default"," node",{"type":"img","key":null,"ref":null,"props":{"src":"https://icon-library.com/images/html5-icon/html5-icon-13.jpg","style":{"width":15,"height":15}},"_owner":null,"_store":{}}]},"_owner":null,"_store":{}}},"selected":false,"positionAbsolute":{"x":202.86621845701245,"y":300.4255600219769},"dragging":false}],"edges":[{"id":"e1-2","source":"1","target":"2"},{"id":"e1-2","source":"1","target":"3"}],"viewport":{"x":687.0202996463104,"y":193.1557222565326,"zoom":1.0717734625362934}}
```

front에서 위와 같이 String type으로 JSON형식의 데이터를 보내게 됩니다.

<img width="254" alt="Untitled 3" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/ac71af5b-9508-44c1-96d6-4de2d80c37d7">


데이터는 위와 같은 형태로 저장되어 있습니다. 하지만 해당 데이터의 json depth가 상당히 깊기 때문에 parsing을 하는 데에 어려움이 있습니다.

따라서 서버에서는 json simple 라이브러리를 사용하여 유용한 데이터만 parsing하여 사용합니다.

```java
public Pair<List<CreateNodeDTO>,List<CreateEdgeDTO>> jsonToDto(HashMap<String,String> param) throws ParseException {
        List<CreateNodeDTO> createNodeDTOS = new ArrayList<>();
        List<CreateEdgeDTO> createEdgeDTOS = new ArrayList<>();

        JSONParser parser = new JSONParser();
        JSONObject object = (JSONObject) parser.parse(param.get("roadmap"));

        JSONArray nodeInfos = (JSONArray) object.get("nodes");
        long roadmapId =Long.parseLong (param.get("roadmapId"));

        for (Object nodeInfo : nodeInfos) {
            JSONObject node = (JSONObject) nodeInfo;
            long categoryId = Long.parseLong((String) node.get("id"));
            String position = getPosition((JSONObject) node.get("position"));
            createNodeDTOS.add(new CreateNodeDTO(roadmapId, categoryId, position));
        }

        JSONArray edgeInfos = (JSONArray) object.get("edges");
        for (Object edgeInfo : edgeInfos) {
            JSONObject edge = (JSONObject) edgeInfo;
            String edgeId = (String) edge.get("id");
            Long sourceId = Long.parseLong((String) edge.get("source"));
            Long targetId = Long.parseLong((String) edge.get("target"));
            createEdgeDTOS.add(new CreateEdgeDTO(roadmapId, edgeId, sourceId, targetId));
        }

        return Pair.of(createNodeDTOS, createEdgeDTOS);
    }
```

위의 데이터 정제 과정을 거친 후 db에는 아래와 같이 저장됩니다.

 
<img width="297" alt="Untitled 4" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/e19379cd-c63d-45cb-8709-61a4b21366fb">

<img width="442" alt="Untitled 5" src="https://github.com/The-Dark-Nights/back-end/assets/74136791/73207ac8-b12b-47b6-9211-f21864afe30f">



db에는 node와 edge가 서로 분리되어 저장이 됩니다. node와 edge를 함께 관리하는 경우 가독성도 떨어지고, client와의 연결 과정에서 데이터를 다시 정제하는 과정에 필요해지기 때문에,  애초에 서로 분리하여 db에 저장하는 방식을 선택했습니다.