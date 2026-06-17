# 🧩 JavaScript Functions 

> A function = a **reusable block of logic**. Write once, run anytime.
> Remember the house analogy: **function = house**, **{ } block = rooms**, **variables = people inside**.

---

## 1️⃣ Why Functions Exist
- Avoid repeating yourself (DRY — Don't Repeat Yourself)
- Take **input** → do work → give **output**
- Break big problems into small buildable steps

---

## 2️⃣ The 3 Ways to Write a Function

### 🅰️ Declaration
```js
function greet() {
  console.log("Hi");
}
```
✅ **Hoisted** — can be called before it's written.

### 🅱️ Expression
```js
const greet = function() {
  console.log("Hi");
};
```
❌ **NOT hoisted** — must be defined before use.

### 🅲️ Arrow Function (modern, you'll use most)
```js
const greet = () => {
  console.log("Hi");
};
```
✅ Short. ❌ Not hoisted. Best for React later.

---

## 3️⃣ Parameters vs Arguments
- **Parameter** = placeholder when you *define* it
- **Argument** = real value when you *call* it

```js
function add(a, b) {   // a, b = parameters
  return a + b;
}
add(2, 3);             // 2, 3 = arguments
```

---

## 4️⃣ return — The Output Door 🚪
- `return` **sends a value back** out of the function
- Code after `return` **never runs**
- No `return` → function gives `undefined`

```js
function double(n) {
  return n * 2;   // sends value out
}
const result = double(5);  // result = 10
```

🔑 **console.log shows it. return gives it.** Not the same thing.

---

## 5️⃣ Calling / Invoking
- Writing a function does **nothing** by itself
- You must **call** it with `()`

```js
greet;     // ❌ nothing happens
greet();   // ✅ runs it
```

---

## 6️⃣ Default Parameters
- Fallback value if no argument is passed

```js
function greet(name = "stranger") {
  console.log("Hi " + name);
}
greet();        // Hi stranger
greet("Abdi");  // Hi Abdi
```

---

## 7️⃣ Scope (Quick Recall) 🏠
- Variables made **inside** a function live **only inside** it
- The outside world can't see them
- Inside can see outside, but **not** the reverse

```js
function room() {
  let secret = "hidden";  // lives only in here
}
console.log(secret);       // ❌ ReferenceError
```

---


## 🚀 Found This Useful?
Then what are you waiting for — **follow me on my githup and let's learn together.**

**— githup emojs: click here  https://github.com/Ac-Coder-3**
