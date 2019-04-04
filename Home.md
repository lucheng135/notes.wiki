1. Vue的prop的定义应尽量详细，细致的prop定义有俩个好处：
* 它们写明了组件API，所以很容易看懂组件的用法；
* 在开发环境下，如果向一个组件提供不正确的prop，Vue将会警告，以帮助你捕获潜在的错误来源。
更好的例子：
`props: {
  status: {
    type: String,
    required: true,
    validator: function (value) {
      return [
        'syncing',
        'synced',
        'version-conflict',
        'error'
      ].indexOf(value) !== -1
    }
  }
}`
2. ES6的class：
* ES6类的内部所有定义的方法，都是不可枚举的，而ES5可以；
* 由于类的方法都定义在prototype对象上，所以类的新方法可以添加在prototype对象上，Object.assign方法可以很方便地一次向类添加多个方法；
`class Point {
  constructor(x, y) {
    // ...
  }
  toString() {
    // ...
  }
}
Object.keys(Point.prototype)
// []
Object.getOwnPropertyNames(Point.prototype)
// ["constructor","toString"]`

`var Point = function (x, y) {
  // ...
};
Point.prototype.toString = function() {
  // ...
};
Object.keys(Point.prototype)
// ["toString"]
Object.getOwnPropertyNames(Point.prototype)
// ["constructor","toString"]`

`class Point {
  constructor(){
    // ...
  }
}
Object.assign(Point.prototype, {
  toString(){},
  toValue(){}
});`