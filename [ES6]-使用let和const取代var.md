過去寫JavaScript，宣告變數總是只能使用`var`，然而`var`的scope總是令初學者confusing，像是下面這個例子：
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
猜猜(1)、(2)、(3)各log出來的`a`會是什麼結果？(1)竟成了`undefined`，(2)則是3，(3)又變成了1，這確實和大多數程式語言有些不太一樣的地方，其最主要的原因是：

1. `function`在JavaScript裡是一種block（區塊），而`if`卻不是。
1. 當在`function`中任何地方使用`var`時，JavaScript皆會將之往上提至`function`裡最上方的位置，但assign仍然在原本的位置做。

它其實實際上是這樣運作，如下：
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
最上方的a是`global`（全域）變數，`testScope()`裡的`var a;`因為還沒有assign值


