> “Writing in ECMAScript language without understanding closure is like writing Java without understanding classes” — Douglas Crockford, father of JSON

```javascript
hello = null;
```

- 클로저를 통해 내부 변수를 참조하는 동안에는 내부 변수가 차지하는 메모리를 GC가 회수하지 않는다. 따라서 클로저 사용이 끝나면 참조를 제거하는 것이 좋다.

https://poiemaweb.com/js-closure
https://medium.com/madhash/understanding-closures-in-javascript-in-3-minutes-557ebb8a215b