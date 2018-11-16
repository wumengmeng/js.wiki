# 设计模式之构造函数模式

思想：构造函数通常是实现实例的，js没有类的概念，但是有特殊的构造函数。 通过new关键词来调用定义的构造函数。
在构造函数内部，this关键字引用的是新创建的对象。

`
function Car(model, year, miles) {
    this.model = model;
    this.year = year;
    this.miles = miles;
}

/*
注意：这里我们使用了Object.prototype.方法名，而不是Object.prototype
主要是用来避免重写定义原型prototype对象
*/
Car.prototype.output= function () {
    return this.model + "走了" + this.miles + "公里";
};

var tom = new Car("大叔", 2009, 20000);
var dudu = new Car("Dudu", 2010, 5000);

console.log(tom.output());
console.log(dudu.output());
`