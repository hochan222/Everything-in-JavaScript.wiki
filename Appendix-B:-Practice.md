## Closure (PART 1)

다음 프로그램은 비효율적이다. 클로저와 메모이제이션을 이용하여 효율적인 프로그램으로 만드시오.

```js
isPrime(11); // true
isPrime(12); // false
factorize(11); // [ 11 ]
factorize(12); // [ 3, 2, 2 ] --> 3*2*2=12
```

```js
function isPrime(v) { 
    if (v <= 3) {
        return v > 1; 
    }
    if (v % 2 == 0 || v % 3 == 0) { 
        return false;
    }

    var vSqrt = Math.sqrt(v);
    for (let i = 5; i <= vSqrt; i += 6) {
        if (v % i == 0 || v % (i + 2) == 0) { 
            return false;
        } 
    }
    return true; 
}
```

```js
function factorize(v) { 
    if (!isPrime(v)) {
        let i = Math.floor(Math.sqrt(v)); 
        while (v % i != 0) {
            i--; 
        }
        return [ 
            ...factorize(i),
            ...factorize(v / i) 
        ];
    }
    return [v]; 
}
```

<details>
<summary> <b> :page_facing_up: 답지 </b>  </summary>
<div markdown="1">

```js
function isPrime(v) { 
    if (v <= 3) {
        return v > 1; 
    }
    if (v % 2 === 0 || v % 3 === 0) { 
        return false;
    }

    var vSqrt = Math.sqrt(v);
    for (let i = 5; i <= vSqrt; i += 6) {
        if (v % i === 0 || v % (i + 2) === 0) { 
            return false;
        } 
    }
    return true; 
}

var factorize = (function (v) {
    var cache = {};
    
    var fac = function (v) { 
        console.log(cache)
        if (cache[v.toString()])
            return [v];
        if (!isPrime(v)) {
            let i = Math.floor(Math.sqrt(v)); 
            while (v % i !== 0) {
                i--; 
            }
            return [ 
                ...fac(i),
                ...fac(v / i) 
            ];
        }
        cache[v.toString()] = true;
        return [v]; 
    }
    
    return (fac);
})();

console.log(isPrime(11));
console.log(isPrime(12));
console.log(factorize(11));
console.log(factorize(12));
console.log(factorize(4327));
console.log(factorize(4327));
console.log(factorize(4327));
console.log(factorize(4327));
```

**Output**  
```
true
false
{}
[ 11 ]
{ '11': true }
{ '11': true }
{ '3': true, '11': true }
{ '3': true, '11': true }
{ '2': true, '3': true, '11': true }
[ 3, 2, 2 ]
{ '2': true, '3': true, '11': true }
[ 4327 ]
{ '2': true, '3': true, '11': true, '4327': true }
[ 4327 ]
{ '2': true, '3': true, '11': true, '4327': true }
[ 4327 ]
{ '2': true, '3': true, '11': true, '4327': true }
[ 4327 ]
```
</div>
</details>
<br>

## Closure (PART 2)

다음 프로그램을 작성해주세요! 클로저를 이용해서.

```js
function toggle(/* .. */) { 
    // ..
}

var hello = toggle("hello");
var onOff = toggle("on","off");
var speed = toggle("slow","medium","fast");

hello(); // "hello"
hello(); // "hello"

onOff(); // "on"
onOff(); // "off"
onOff(); // "on"

speed(); // "slow"
speed(); // "medium"
speed(); // "fast"
speed(); // "slow"
```

<details>
<summary> <b> :page_facing_up: 답지 </b>  </summary>
<div markdown="1">

```js
function toggle(...argv) { 
    let index = 0;
    let mod = argv.length;
    return function toggleLogic() {
        console.log(argv[index++%mod]);
    };
}

var hello = toggle("hello");
var onOff = toggle("on","off");
var speed = toggle("slow","medium","fast");

hello(); 
hello(); 

onOff(); 
onOff(); 
onOff(); 

speed(); 
speed(); 
speed(); 
speed(); 
```

</div>
</details>
<br>

## Closure (PART 3)

기본 계산기를 만들어보자. 소수입력은 지원되지 않는다. +, -, /, %, *, = 을 지원한다.  
음수는 나올 수 있다. 10진수 계산 가능해야한다. 계산기 동작을 따라해야한다.  

```js
function calculator() { // ..
}

var calc = calculator();
```

```js
calc("4");  // 4 
calc("+");  // + 
calc("7");  // 7
calc("3");  // 3 
calc("-");  // - 
calc("2");  // 2 
calc("=");  // 75 
calc("*");  // * 
calc("4");  // 4 
calc("=");  // 300 
calc("5");  // 5 
calc("-");  // - 
calc("5");  // 5 
calc("=");  // 0
```

처음부터 다짜면 힘드니까 도움이되는 함수를 주겠다.  

```js
function useCalc(calc,keys) { 
    return [...keys].reduce(
        function showDisplay(display,key){ 
            var ret = String( calc(key) ); 
            return (
                display + 
                (
                  (ret != "" && key == "=") ?
                      "=" :
                      ""
                  )+
                  ret 
            );
        },
        ""
    ); 
}

useCalc(calc,"4+3=");    // 4+3=7
useCalc(calc,"+9=");     // +9=16
useCalc(calc,"*8=");     // *5=128
useCalc(calc,"7*2*3=");  // 7*2*3=42
useCalc(calc,"1/0=");    // 1/0=ERR
useCalc(calc,"+3=");     // +3=ERR
useCalc(calc,"51=");     // 51
```

계산기 표준 출력 형식이 필요하다. 아래와 같은 함수를 사용하면된다. 동작은 크게 신경 쓰지말자. 음수 e처리 11자리 처리등에 관한것이다.

```js
function formatTotal(display) {
    if (Number.isFinite(display)) {
        // constrain display to max 11 chars
        let maxDigits = 11;
        // reserve space for "e+" notation? 
        if (Math.abs(display) > 99999999999) {
            maxDigits -= 6; 
        }
        // reserve space for "-"?
        if (display < 0) { 
             maxDigits--;
        }

        // whole number?
        if (Number.isInteger(display)) { 
            display = display
                .toPrecision(maxDigits) 
                .replace(/\.0+$/,"");
        }
        // decimal
        else {
            // reserve space for "." 
            maxDigits--;
            // reserve space for leading "0"? 
            if (
                Math.abs(display) >= 0 &&
                Math.abs(display) < 1 
            ){
                maxDigits--; 
            }
            display = display 
                .toPrecision(maxDigits) 
                .replace(/0+$/,"");
            } 
        }
        else {
            display = "ERR";
        }
    return display; 
}
```

<details>
<summary> <b> :page_facing_up: 답지 </b>  </summary>
<div markdown="1">

```js
function formatTotal(display) {
    if (Number.isFinite(display)) {
        // constrain display to max 11 chars
        let maxDigits = 11;
        // reserve space for "e+" notation? 
        if (Math.abs(display) > 99999999999) {
            maxDigits -= 6; 
        }
        // reserve space for "-"?
        if (display < 0) { 
             maxDigits--;
        }

        // whole number?
        if (Number.isInteger(display)) { 
            display = display
                .toPrecision(maxDigits) 
                .replace(/\.0+$/,"");
        }
        // decimal
        else {
            // reserve space for "." 
            maxDigits--;
            // reserve space for leading "0"? 
            if (
                Math.abs(display) >= 0 &&
                Math.abs(display) < 1 
            ){
                maxDigits--; 
            }
            display = display 
                .toPrecision(maxDigits) 
                .replace(/0+$/,"");
            } 
        }
        else {
            display = "ERR";
        }
    return display; 
}
function calculator() { 
    let total = 0;
    let nbr = "";
    let operator = '';
    let is_equal = 0;
    
    return function calc(key) {
        if (is_equal) {
            is_equal = 0;
            if (is_number(key)) {
                total = 0;
                operator = '';
            }
        }
        if (is_number(key)) {
            nbr += key;
            return (key);
        }
        if (is_operator(key)) {
            if (operator === '') {
                total = Number(nbr);
                nbr = "";
                return (operator = key);
            }
            total = calc_operator(total, operator, Number(nbr));
            nbr = "";
            return (operator = key);
        }
        if (key === '=') {
            if (operator === '') {
                total = Number(nbr);
            } else {
                total = calc_operator(total, operator, Number(nbr));
                is_equal = 1;
                nbr = "";
            }
            return (formatTotal(total));
        }
        return "";
    }
    
    function is_number(str) {
        if (str >= '0' && str <= '9')
            return (true);
        return (false);
    }
    
    function is_operator(str) {
        if (str === '+' || str === '-'
        || str === '/' || str === '%'
        || str === '*')
            return (true);
        return (false);
    }
    
    function calc_operator(total, operator, num) {
        let result = 0;
        
        if (operator === '+')
            result = total + num;
        if (operator === '/')
            result = total / num;
        if (operator === '%')
            result = total % num;
        if (operator === '-')
            result = total - num;
        if (operator === '*')
            result = total * num;
        return (result);
    }
}

var calc = calculator();

function useCalc(calc, keys) { 
    return [...keys].reduce(
        function showDisplay(display, key){ 
            var ret = String( calc(key) ); 
            return (
                display + 
                (
                  (ret != "" && key == "=") ?
                      "=" :
                      ""
                  )+
                  ret 
            );
        },
        ""
    ); 
}

console.log(useCalc(calc,"4+3="));    // 4+3=7
console.log(useCalc(calc,"+9="));     // +9=16
console.log(useCalc(calc,"*8="));     // *5=128
console.log(useCalc(calc,"7*2*3="));  // 7*2*3=42
console.log(useCalc(calc,"1/0="));    // 1/0=ERR
console.log(useCalc(calc,"+3="));     // +3=ERR
console.log(useCalc(calc,"51="));     // 51
```

</div>
</details>
<br>
