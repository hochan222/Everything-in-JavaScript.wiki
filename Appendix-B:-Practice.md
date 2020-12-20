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

<details>
<summary> <b> :page_facing_up: 답지 </b>  </summary>
<div markdown="1">

</div>
</details>
<br>
