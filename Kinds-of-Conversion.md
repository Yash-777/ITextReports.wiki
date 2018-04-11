#### [Widening and Narrowing Primitive Conversion](https://docs.oracle.com/javase/specs/jls/se8/html/jls-5.html#jls-5.1.4)
The following conversion combines both widening and narrowing primitive conversions:

byte to char

First, the byte is converted to an int via widening primitive conversion, and then the resulting int is converted to a char by narrowing primitive conversion.

###### Widening Primitive Conversion

```java
float f = 10.08f;
int = (int) f; // Decimal data loss.
/*
==>> byte « short « int « long « float « double  ==>>
             char «
*/
```
###### Narrowing Primitive Conversion
A narrowing primitive conversion may lose information about the overall magnitude of a numeric value and may also lose precision and range.
```java
float f = 10.08f;
int = (int) f; // Decimal data loss.
/*
<<== byte « short « int « long « float « double  <<==
             char «
*/
```

#### [Autoboxing and Unboxing](https://docs.oracle.com/javase/tutorial/java/data/autoboxing.html)
Autoboxing is the automatic conversion that the Java compiler makes between the primitive types and their corresponding object wrapper classes. For example, converting an int to an Integer, a double to a Double, and so on. If the conversion goes the other way, this is called unboxing.<br />
Here is the simplest example of autoboxing:
```
Character ch = 'a';
```

Converting an object of a wrapper type (Integer) to its corresponding primitive (int) value is called unboxing. The Java compiler applies unboxing when an object of a wrapper class is:

* Passed as a parameter to a method that expects a value of the corresponding primitive type.
* Assigned to a variable of the corresponding primitive type.

```
BOXING    : From type boolean to type Boolean
UN_BOXING : From type Boolean to type boolean
```

![](http://javaconceptoftheday.com/wp-content/uploads/2014/11/widening-Vs-boxing.png)
![](https://www.ntu.edu.sg/home/ehchua/programming/java/images/OOP_WrapperClass.png)
 * [How java auto boxing/unboxing works?](https://stackoverflow.com/a/22648696/5081877)