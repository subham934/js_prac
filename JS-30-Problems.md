# JavaScript Practice Problems
## 30 Easy + Medium Level Problems with Solutions

---

## EASY LEVEL (1-15)

---

### Problem 1 — Reverse a String
Write a function that reverses a string.

**Input:** `"hello"`
**Output:** `"olleh"`

```javascript
function reverseString(str) {
  return str.split("").reverse().join("");
}

console.log(reverseString("hello")); // "olleh"
```

---

### Problem 2 — Find the Largest Number in an Array
Write a function that returns the largest number in an array.

**Input:** `[3, 7, 2, 9, 1]`
**Output:** `9`

```javascript
function findLargest(arr) {
  return Math.max(...arr);
}

console.log(findLargest([3, 7, 2, 9, 1])); // 9
```

---

### Problem 3 — Check if a Number is Even or Odd
Write a function that returns "Even" or "Odd".

**Input:** `7`
**Output:** `"Odd"`

```javascript
function evenOrOdd(num) {
  return num % 2 === 0 ? "Even" : "Odd";
}

console.log(evenOrOdd(7));  // "Odd"
console.log(evenOrOdd(10)); // "Even"
```

---

### Problem 4 — Count Vowels in a String
Write a function that counts the number of vowels in a string.

**Input:** `"javascript"`
**Output:** `3`

```javascript
function countVowels(str) {
  const vowels = ["a", "e", "i", "o", "u"];
  let count = 0;
  for (let char of str.toLowerCase()) {
    if (vowels.includes(char)) count++;
  }
  return count;
}

console.log(countVowels("javascript")); // 3
```

---

### Problem 5 — FizzBuzz
Print numbers from 1 to 100.
- If divisible by 3 => print "Fizz"
- If divisible by 5 => print "Buzz"
- If divisible by both => print "FizzBuzz"
- Else print the number

```javascript
function fizzBuzz() {
  for (let i = 1; i <= 100; i++) {
    if (i % 3 === 0 && i % 5 === 0) console.log("FizzBuzz");
    else if (i % 3 === 0) console.log("Fizz");
    else if (i % 5 === 0) console.log("Buzz");
    else console.log(i);
  }
}

fizzBuzz();
```

---

### Problem 6 — Sum of All Numbers in an Array
Write a function that returns the sum of all numbers in an array.

**Input:** `[1, 2, 3, 4, 5]`
**Output:** `15`

```javascript
function sumArray(arr) {
  return arr.reduce((acc, curr) => acc + curr, 0);
}

console.log(sumArray([1, 2, 3, 4, 5])); // 15
```

---

### Problem 7 — Check Palindrome
Write a function that checks if a string is a palindrome.

**Input:** `"racecar"`
**Output:** `true`

```javascript
function isPalindrome(str) {
  const reversed = str.split("").reverse().join("");
  return str === reversed;
}

console.log(isPalindrome("racecar")); // true
console.log(isPalindrome("hello"));   // false
```

---

### Problem 8 — Remove Duplicates from Array
Write a function that removes duplicate values from an array.

**Input:** `[1, 2, 2, 3, 4, 4, 5]`
**Output:** `[1, 2, 3, 4, 5]`

```javascript
function removeDuplicates(arr) {
  return [...new Set(arr)];
}

console.log(removeDuplicates([1, 2, 2, 3, 4, 4, 5])); // [1, 2, 3, 4, 5]
```

---

### Problem 9 — Capitalize First Letter of Each Word
Write a function that capitalizes the first letter of each word.

**Input:** `"hello world"`
**Output:** `"Hello World"`

```javascript
function capitalizeWords(str) {
  return str
    .split(" ")
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(" ");
}

console.log(capitalizeWords("hello world")); // "Hello World"
```

---

### Problem 10 — Find Factorial
Write a function that returns the factorial of a number.

**Input:** `5`
**Output:** `120`

```javascript
function factorial(n) {
  if (n === 0 || n === 1) return 1;
  return n * factorial(n - 1);
}

console.log(factorial(5)); // 120
```

---

### Problem 11 — Check if Array Contains a Value
Write a function that checks if an array contains a specific value.

**Input:** `[1, 2, 3, 4, 5], 3`
**Output:** `true`

```javascript
function containsValue(arr, val) {
  return arr.includes(val);
}

console.log(containsValue([1, 2, 3, 4, 5], 3)); // true
console.log(containsValue([1, 2, 3, 4, 5], 9)); // false
```

---

### Problem 12 — Flatten a Nested Array (1 level)
Write a function that flattens a nested array one level deep.

**Input:** `[1, [2, 3], [4, 5]]`
**Output:** `[1, 2, 3, 4, 5]`

```javascript
function flattenArray(arr) {
  return arr.flat();
}

console.log(flattenArray([1, [2, 3], [4, 5]])); // [1, 2, 3, 4, 5]
```

---

### Problem 13 — Find Minimum Number in Array
Write a function that returns the minimum number in an array.

**Input:** `[5, 3, 8, 1, 9]`
**Output:** `1`

```javascript
function findMinimum(arr) {
  return Math.min(...arr);
}

console.log(findMinimum([5, 3, 8, 1, 9])); // 1
```

---

### Problem 14 — Count Occurrences of a Character
Write a function that counts how many times a character appears in a string.

**Input:** `"javascript", "a"`
**Output:** `2`

```javascript
function countOccurrences(str, char) {
  let count = 0;
  for (let c of str) {
    if (c === char) count++;
  }
  return count;
}

console.log(countOccurrences("javascript", "a")); // 2
```

---

### Problem 15 — Convert Celsius to Fahrenheit
Write a function that converts Celsius to Fahrenheit.

**Formula:** `(C × 9/5) + 32`

**Input:** `100`
**Output:** `212`

```javascript
function celsiusToFahrenheit(celsius) {
  return (celsius * 9/5) + 32;
}

console.log(celsiusToFahrenheit(100)); // 212
console.log(celsiusToFahrenheit(0));   // 32
```

---

## MEDIUM LEVEL (16-30)

---

### Problem 16 — Two Sum
Given an array of numbers and a target, return indices of two numbers that add up to the target.

**Input:** `[2, 7, 11, 15], target = 9`
**Output:** `[0, 1]`

```javascript
function twoSum(arr, target) {
  const map = {};
  for (let i = 0; i < arr.length; i++) {
    const complement = target - arr[i];
    if (map[complement] !== undefined) {
      return [map[complement], i];
    }
    map[arr[i]] = i;
  }
  return [];
}

console.log(twoSum([2, 7, 11, 15], 9)); // [0, 1]
```

---

### Problem 17 — Group Anagrams
Given an array of strings, group the anagrams together.

**Input:** `["eat", "tea", "tan", "ate", "nat", "bat"]`
**Output:** `[["eat","tea","ate"], ["tan","nat"], ["bat"]]`

```javascript
function groupAnagrams(words) {
  const map = {};
  for (let word of words) {
    const key = word.split("").sort().join("");
    if (!map[key]) map[key] = [];
    map[key].push(word);
  }
  return Object.values(map);
}

console.log(groupAnagrams(["eat", "tea", "tan", "ate", "nat", "bat"]));
```

---

### Problem 18 — Find Missing Number
Given an array of numbers from 1 to n with one missing, find the missing number.

**Input:** `[1, 2, 4, 5, 6]`
**Output:** `3`

```javascript
function findMissing(arr) {
  const n = arr.length + 1;
  const expectedSum = (n * (n + 1)) / 2;
  const actualSum = arr.reduce((acc, curr) => acc + curr, 0);
  return expectedSum - actualSum;
}

console.log(findMissing([1, 2, 4, 5, 6])); // 3
```

---

### Problem 19 — Longest Word in a Sentence
Write a function that returns the longest word in a sentence.

**Input:** `"The quick brown fox"`
**Output:** `"quick"`

```javascript
function longestWord(sentence) {
  const words = sentence.split(" ");
  return words.reduce((longest, word) =>
    word.length > longest.length ? word : longest, "");
}

console.log(longestWord("The quick brown fox")); // "quick"
```

---

### Problem 20 — Chunk Array
Write a function that splits an array into chunks of a given size.

**Input:** `[1, 2, 3, 4, 5], size = 2`
**Output:** `[[1, 2], [3, 4], [5]]`

```javascript
function chunkArray(arr, size) {
  const result = [];
  for (let i = 0; i < arr.length; i += size) {
    result.push(arr.slice(i, i + size));
  }
  return result;
}

console.log(chunkArray([1, 2, 3, 4, 5], 2)); // [[1, 2], [3, 4], [5]]
```

---

### Problem 21 — Deep Flatten Array
Write a function that completely flattens a deeply nested array.

**Input:** `[1, [2, [3, [4, [5]]]]]`
**Output:** `[1, 2, 3, 4, 5]`

```javascript
function deepFlatten(arr) {
  return arr.flat(Infinity);
}

console.log(deepFlatten([1, [2, [3, [4, [5]]]]])); // [1, 2, 3, 4, 5]
```

---

### Problem 22 — Count Word Frequency
Write a function that counts the frequency of each word in a sentence.

**Input:** `"the cat sat on the mat the cat"`
**Output:** `{ the: 3, cat: 2, sat: 1, on: 1, mat: 1 }`

```javascript
function wordFrequency(sentence) {
  const words = sentence.split(" ");
  const freq = {};
  for (let word of words) {
    freq[word] = (freq[word] || 0) + 1;
  }
  return freq;
}

console.log(wordFrequency("the cat sat on the mat the cat"));
```

---

### Problem 23 — Fibonacci Sequence
Write a function that returns the first n numbers of the Fibonacci sequence.

**Input:** `7`
**Output:** `[0, 1, 1, 2, 3, 5, 8]`

```javascript
function fibonacci(n) {
  const result = [0, 1];
  for (let i = 2; i < n; i++) {
    result.push(result[i - 1] + result[i - 2]);
  }
  return result.slice(0, n);
}

console.log(fibonacci(7)); // [0, 1, 1, 2, 3, 5, 8]
```

---

### Problem 24 — Sort Objects by Property
Write a function that sorts an array of objects by a given property.

**Input:** `[{name: "Rahul", age: 25}, {name: "Priya", age: 22}, {name: "Ankur", age: 28}]`
**Output:** sorted by age ascending

```javascript
function sortByProperty(arr, prop) {
  return arr.sort((a, b) => a[prop] - b[prop]);
}

const people = [
  { name: "Rahul", age: 25 },
  { name: "Priya", age: 22 },
  { name: "Ankur", age: 28 }
];

console.log(sortByProperty(people, "age"));
// [{name: "Priya", age: 22}, {name: "Rahul", age: 25}, {name: "Ankur", age: 28}]
```

---

### Problem 25 — Find Intersection of Two Arrays
Write a function that returns common elements between two arrays.

**Input:** `[1, 2, 3, 4], [3, 4, 5, 6]`
**Output:** `[3, 4]`

```javascript
function intersection(arr1, arr2) {
  return arr1.filter(item => arr2.includes(item));
}

console.log(intersection([1, 2, 3, 4], [3, 4, 5, 6])); // [3, 4]
```

---

### Problem 26 — Debounce Function
Write a debounce function that delays execution.

```javascript
function debounce(fn, delay) {
  let timer;
  return function (...args) {
    clearTimeout(timer);
    timer = setTimeout(() => {
      fn.apply(this, args);
    }, delay);
  };
}

// Usage:
const debouncedLog = debounce((msg) => console.log(msg), 500);
debouncedLog("Hello"); // only fires after 500ms of inactivity
```

---

### Problem 27 — Deep Clone an Object
Write a function that deep clones an object.

**Input:** `{ name: "Rahul", address: { city: "Delhi" } }`
**Output:** A completely new copy with no reference

```javascript
function deepClone(obj) {
  return JSON.parse(JSON.stringify(obj));
}

const original = { name: "Rahul", address: { city: "Delhi" } };
const cloned = deepClone(original);

cloned.address.city = "Mumbai";

console.log(original.address.city); // "Delhi" — original unchanged ✅
console.log(cloned.address.city);   // "Mumbai"
```

---

### Problem 28 — Memoize a Function
Write a function that caches results of expensive function calls.

```javascript
function memoize(fn) {
  const cache = {};
  return function (...args) {
    const key = JSON.stringify(args);
    if (cache[key] !== undefined) {
      console.log("From cache!");
      return cache[key];
    }
    const result = fn.apply(this, args);
    cache[key] = result;
    return result;
  };
}

// Usage:
const memoFactorial = memoize(function factorial(n) {
  return n <= 1 ? 1 : n * factorial(n - 1);
});

console.log(memoFactorial(5)); // 120 — calculated
console.log(memoFactorial(5)); // 120 — From cache!
```

---

### Problem 29 — Flatten Object
Write a function that flattens a nested object.

**Input:** `{ a: 1, b: { c: 2, d: { e: 3 } } }`
**Output:** `{ a: 1, "b.c": 2, "b.d.e": 3 }`

```javascript
function flattenObject(obj, prefix = "") {
  const result = {};
  for (let key in obj) {
    const newKey = prefix ? `${prefix}.${key}` : key;
    if (typeof obj[key] === "object" && obj[key] !== null) {
      Object.assign(result, flattenObject(obj[key], newKey));
    } else {
      result[newKey] = obj[key];
    }
  }
  return result;
}

console.log(flattenObject({ a: 1, b: { c: 2, d: { e: 3 } } }));
// { a: 1, "b.c": 2, "b.d.e": 3 }
```

---

### Problem 30 — Implement Promise.all
Write your own version of Promise.all.

```javascript
function myPromiseAll(promises) {
  return new Promise((resolve, reject) => {
    const results = [];
    let completed = 0;

    promises.forEach((promise, index) => {
      Promise.resolve(promise)
        .then(result => {
          results[index] = result;
          completed++;
          if (completed === promises.length) {
            resolve(results);
          }
        })
        .catch(err => reject(err));
    });
  });
}

// Usage:
myPromiseAll([
  Promise.resolve(1),
  Promise.resolve(2),
  Promise.resolve(3)
]).then(results => console.log(results)); // [1, 2, 3]
```

---

## QUICK REFERENCE

| # | Problem | Level | Concept |
|---|---------|-------|---------|
| 1 | Reverse String | Easy | String methods |
| 2 | Largest Number | Easy | Math, Spread |
| 3 | Even or Odd | Easy | Modulo |
| 4 | Count Vowels | Easy | Loop, includes |
| 5 | FizzBuzz | Easy | Conditions |
| 6 | Sum Array | Easy | reduce |
| 7 | Palindrome | Easy | String reverse |
| 8 | Remove Duplicates | Easy | Set |
| 9 | Capitalize Words | Easy | map, charAt |
| 10 | Factorial | Easy | Recursion |
| 11 | Contains Value | Easy | includes |
| 12 | Flatten Array | Easy | flat |
| 13 | Minimum Number | Easy | Math.min |
| 14 | Count Occurrences | Easy | Loop |
| 15 | Celsius to Fahrenheit | Easy | Formula |
| 16 | Two Sum | Medium | HashMap |
| 17 | Group Anagrams | Medium | Sorting + Map |
| 18 | Missing Number | Medium | Math formula |
| 19 | Longest Word | Medium | reduce |
| 20 | Chunk Array | Medium | slice |
| 21 | Deep Flatten | Medium | flat(Infinity) |
| 22 | Word Frequency | Medium | Object |
| 23 | Fibonacci | Medium | Loop |
| 24 | Sort by Property | Medium | sort |
| 25 | Intersection | Medium | filter |
| 26 | Debounce | Medium | Closure, setTimeout |
| 27 | Deep Clone | Medium | JSON |
| 28 | Memoize | Medium | Closure, Cache |
| 29 | Flatten Object | Medium | Recursion |
| 30 | Promise.all | Medium | Promises |
