5 primitive Javascript data types: Number(always floating point numbers), String, Boolean, Undefined(declare a variable, but didn't assign a value to it), Null
Javascript has dynamic typing: data types are automatically assigned to variables.
We cannot start a variable name with a number. If we want, we have to use the underscore(_) or a dollar sign ($) at the start, such as _3numbers or $3numbers. $ and _ are the only two valid signs which will be used in the variable names.
Type coercion: JavaScript automatically converts types from one another as it's needed. For example, var name = 'lcl', var age = 23, concole.log(name + ' ' + age) would be "lcl 23". The age will automatically be converted from number to string.
Variable mutation: JavaScript can automatically figure out the data type and change it to the new type. For example, var name = 'lcl' (the type of name is string) name = 23 ( the type of name will be automatically changed to number) This is the JavaScript dynamic typing.
'===' means both type and the value we are comparing have to be the same. For example, 123 === 123 //true, 123 == '123' //false
'==' means loose equality. It also performs type coercion. For example, 123 == '123' //true
Falsy value comparsion
false == 0 //true   o == "" //true  "" == false//true  null == undefined //true