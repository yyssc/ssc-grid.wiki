## form

UI type决定渲染成什么样子，Data type决定如何将数据渲染成字符串。

比如对于UI type同样是checkbox，输入的Data type可以是true/false或者0/1，前者的data type是boolean，后者是number（int）。

再比如对于同样的data type是true/false，可以渲染成不同的UI type，可以是checkbox，也可以是switch button

### form control UI类型

![form control ui type](https://docs.google.com/drawings/d/1_IoO0ajL-i5oJRGp3i3hiAqu4X4O5rB6iStASPu_1cs/pub?w=1507&h=1003)

## form control

### form control统一API

- `onChange`
- `value`

以`TextField`为例，必须实现如上至少两个API

可以参照：
- https://angular.io/docs/ts/latest/api/forms/index/FormControl-class.html

### form control validation 统一 API

可以参照：
- https://github.com/yyssc/ssc-grid/issues/17

## 参考

- https://github.com/nicolaslopezj/simple-react-form