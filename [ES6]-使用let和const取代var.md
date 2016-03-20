過去寫JavaScript，宣告變數總是只能使用`var`，然而`var`的scope總是令初學者困惑，像是下面這個例子：
```javascript
var a = 1;
function testScope() {
  // (1) a = ?
  if(true) {
    var a = 3;
  }
  // (2) a = ?
}
testScope();
// (3) a = ?
```
猜猜(1)、(2)、(3)各log出來的`a`會是什麼結果？(1)竟成了`undefined`，(2)則是3，(3)又變成了1，這確實和大多數程式語言有些不太一樣的地方，其最主要的原因是`function`對JavaScript的變數來說是一種 **Block**（區塊），而`if`卻不是；當在`function`中任何位置使用`var`時，JavaScript皆會將之提至`function`裡最上方的位置宣告，但assign值仍然在原本的位置做。

它實際上是這樣運作如下：
```javascript
var a = 1;
function testScope() {
  var a;
  if(true) {
    a = 3;
  }
}
testScope();
```
最上方的a是`global`（全域）變數，`testScope()`裡的`var a`因為還沒有assign值，所以是`undefined`，`if`裡才assign值給`a`，有一點特別注意：`function`外的`a`和`function`裡的`a`會被視為不同的變數，但`function`裡仍可以存取`function`外的變數，以前ES5時代常用的 **Closure**（閉包）技巧，就是利用這個特性去實作的。

但，這種容易造成混淆的特性，也造就了debug的高成本，若沒有掌控好`var`的scope，就有可能導致莫名奇妙的issue...

## 使用let

ES6的`let`用法就和ES5的`var`一樣，唯一不同的是**scope**，`let`的生命週期只在各個大括號`{}`的區塊裡，包含`if`條件式、`for`迴圈、`function`函式、`class`類別...等等所有有大括號包覆的語法，當你使用`let`宣告變數後，這個變數只存在於該區塊裡，並在遇到該區塊的尾端`}`時被記憶體回收，也就是所謂的**區域變數**。

來些範例：

> if條件式
```javascript
let a = 1;
if(a) {
  let a = 2;
  let b = 3;
}
console.log(a); // a = 1
console.log(b); // b is not defined
```
