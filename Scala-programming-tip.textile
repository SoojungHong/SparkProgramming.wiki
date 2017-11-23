1. How to Interpret _ ? 
var somevariableName : variableType = _
https://stackoverflow.com/questions/8336640/in-scala-what-exactly-does-val-a-a-underscore-mean
this initialises the variable to a default value. From the Scala Language Specification:

0 if T is Int or one of its subrange types,
0L if T is Long,
0.0f if T is Float,
0.0d if T is Double,
false if T is Boolean,
() if T is Unit,
null for all other types T. 