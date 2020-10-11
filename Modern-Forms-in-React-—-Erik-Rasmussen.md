[동영상 보기](https://www.youtube.com/watch?v=v1JAUiqskiw&list=PLMY9nrA_sDPrVDt46wA15QuAIoAcfBI-N&index=4)  

<img src="https://user-images.githubusercontent.com/22424891/95684538-5db2e980-0c2d-11eb-9517-9b1cf05a2386.png" height="200">

input에 대한 props가 있으면 리액트 개발자가 변경하기전까지 변경이 되지 않는다. DOM에게 권한이 없다.

React에서 가장 간단한 form을 사용하는 형태는 다음과 같다.

```javascript
const MyComponent = () => {
  const [value, setValue] = React.useState()
  return (
    <input
      name="city"
      value={value}
      onChange={event => setValue(event.target.value)}
    />
  )
}
```
이 코드에는 버그가 있다.  
놀랍게도 처음 랜더링 될 때 useState 초기값이 정의되지 않아, uncontrolled input이 된다. (와우.. 문화충격)  
Dev도구에서 React는 이 입력이 uncontrolled input에서 controlled input으로 변해 버그가 일어날 것이다.  
따라서 초기값을 다음과 같이 설정해주자.

```javascript
const [value, setValue] = React.useState('')
```
- - -

What is form state?

- FIELD VALUES
  - VALID/ INVALID 
    - 유효성 검사가 있는지 여부 (양식이 유효한지 유효하지 않은지)
  - DIRTY / PRISTINE
    - 전체 양식이 깔끔할 수도 있고 수정되지 않은 경우 서버로 다시 보내지 않을 수도 있다.
  