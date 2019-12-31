1. Using the Object() constructor  
**var o = new Object();**
2. Using Object.create() method  
**var a = Object.create(null);**
3. Using the bracket's syntactig equals to Object.create(null), which is null protottype    
**var b = {};**
4. Using a function constructor  
var Obj = function(name) {   
  this.name = name  
}   
var c = new Obj("hello");

let car = Object.create(Object.prototype,
  {
    name:{
      value: 'Fiesta',
      configurable: true,
      writable: true,
      enumerable: false
    },
    maker:{
      value: 'Ford',
      configurable: true,
      writable: true,
      enumerable: true
    }
  });