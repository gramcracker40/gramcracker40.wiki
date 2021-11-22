Garrett Mathers

2143 OOP

A05

# OOP Concepts and Definitions (Primer)
Hello! This is my wiki on the various points and definitions of OOP (Object Oriented Programming) in C++. I will give the formal, "technical" definitions first and then will offer a more simplistic definition afterwards that I hope will give a more basic, easier to understand approach. After each bolded definition will be an image to give a viewpoint of the concept. I will also link any article I use for the definitions below to provide more info. Enjoy!

### **Abstraction** 
- Formal Definition: Abstraction is the concept of object-oriented programming that “shows” only essential attributes and “hides” unnecessary information. The main purpose of abstraction is hiding the unnecessary details from the users.             
- My Definition: Abstraction is the concept of displaying what the user needs to know to be able to operate the class, and keeping the rest internal to the class. 
 
 
 
### **Encapsulation** 
- Formal: Encapsulation is one of the fundamentals of OOP (object-oriented programming). It refers to the bundling of data with the methods that operate on that data. Encapsulation is used to hide the values or state of a structured data object inside a class.
- My Definition: Encapsulation is a practice of keeping member variables private so that there is no direct access to them. This restricts users from exploiting your class in ways that were not originally intended and is a good practice. With encapsulation you change member variables using public methods specific to the class.
 
![](https://i.stack.imgur.com/0SKxv.png)
 

### **Polymorphism**
- Formal: Polymorphism is the ability of any data to be processed in more than one form. The word itself indicates the meaning as poly means 
many and morphism means types. Polymorphism is one of the most important concept of object oriented programming language. The most 
common use of polymorphism in object-oriented programming occurs when a parent class reference is used to refer to a child class object.             
- My Definition: Polymorphism is essentially the basis of OOP. It allows a object to take on many forms. Through inheritance and composition 
within the classes this is made possible. With polymorphism, the construct of extremely intricate objects is made possible. A women taking on many roles in life, being a mother, wife, employee, daughter even is a good real world example of an object taking on many forms. 


![](https://static.javatpoint.com/cpp/images/cpp-polymorphism.png)

### **Inheritance** 
- Formal: Inheritance is the procedure in which one class inherits the attributes and methods of another class. The class whose properties and methods are inherited is known as the Parent class. And the class that inherits the properties from the parent class is the Child class.
- My Definition: Inheritance is when a base class inherits protected and public data members from a parent class. This allows for code minimization and optimization. It is used within a "is a" relationship. 
  
  
![](https://media.geeksforgeeks.org/wp-content/uploads/hierarchical-inheritance.png)
  

### **Class** 
- Formal: A class in C++ is the building block, that leads to Object-Oriented programming. It is a user-defined data type, which holds its own data members and member functions, which can be accessed and used by creating an instance of that class. A C++ class is like a blueprint for an object.
- My Definition: A class is a blue print for an object, you can define data members, methods and much more within a class. Classes are the building blocks of OOP. 
 
 ![](https://www.mycplus.com/mycplus/wp-content/uploads/2008/09/class.png)
 
### **Attributes/Properties** 
- Formal: Attributes are the characteristics of the class that help to distinguish it from other classes. This ranges from data members to methods within the class. Each class has their own attributes and properties that help distinguish them from other classes. 
- My Definition: Attributes and properties are any data member or method you may implement within your class. They make each class unique when creating different objects. 

![](https://www.oreilly.com/library/view/hands-on-object-oriented-programming/9781789617726/assets/25c48d63-51cf-4aac-b1dc-1a449d41f7b1.png)

### **Class Variable**
- Formal: Class variables also known as static variables are declared with the static keyword in a class, but outside a method, constructor or a block.
- My Definition: Class variables are also known as static variables. They are used to increment a specific value across all of the instances created for that class. It is a single value able to be incremented or decremented by each instance of the class.

![](https://i.stack.imgur.com/zUcCT.png)

### **Composition**
- Formal: A class can have one or more objects of other classes as members. A class is written in such a way that the object of another existing class becomes a member of the new class. this relationship between classes is known as C++ Composition.
- My Definition: Composition is when you create an instance of another class within your class. It stems from the "has a" relationship and is actually the preferred form of OOP to most programmers. A term commonly used is "composition over inheritance" because it is much easier to map out than a full inheritance tree. 

![](https://image.slidesharecdn.com/inheritancecontinues-1223274749680392-9/95/c-inheritance-composition-polymorphism-9-728.jpg?cb=1332142453)

### **Constructor**
- Formal: A constructor is a special type of member function of a class which initializes objects of a class. In C++, Constructor is automatically called when object(instance of class) create. It is special member function of the class because it does not have any return type.
- My Definition: A constructor is called when creating an instance of the class. It is the same as calling "int num", it lets the compiler know you have just reserved memory for a specific user defined type and runs the instructions on "constructing" the specific constructor called. By default the one with no parameters is called. 

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20191128195435/CPP-Constructors.png)

### **Friends**
- Formal: Friend functions of the class are granted permission to access private and protected members of the class in C++. They are defined globally outside the class scope.
- My Definition: When wanting to access the private data members of a class you can use the friend keyword to allow access to them. Just like in real life, when wanting to access private information about someone you usually need to be a friend! Or be able to hack...

![](https://www.certiology.com/wp-content/uploads/2016/03/Friend-Functions.gif)

### **Member Variable**
- Formal: Member variables are non-static variables and are declared in a class outside any method, constructor or block. As member variables are declared in a class, these variables are created when an object of the class is created and destroyed when the object is destroyed.
- My Definition: Instance variables are a property of a class and are given either default value or value through the constructors and methods of the class. They are the data that drives the class.  

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/Classes-and-Objects-in-C.png)

### **Instance Variable**
- Formal: The instance variable is a special type of variable of a user-defined data type called class. That means an instance variable is a variable of class type. The instance variables are also known as objects. The instance variables are used to access the class members from outside the class.
- My Definition: An instance variable is when you declare a variable of a user defined type. They are used to access the data members of the class such as methods or member variables that are public. Declaring an instance variable creates an object of that type. 

![](https://media.geeksforgeeks.org/wp-content/cdn-uploads/20191113121956/TypesofVariableInC.png)

### **Method**
- **Formal:** A method works the same as that of function. A method is defined inside a class. A method can be private, public, or protected.
- **My Definition:** A method is essentially a function within a class that can be accessed by instances of that class with the dot operator if they are public. Methods provide the functionality behind classes and allow objects to be modified. 

![](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcSDCt5FTrvqBXwuDGe4QUipqFEYYUCRnnQd1A&usqp=CAU)


### **Multiple Inheritance**
- Formal: Multiple Inheritance is a feature of C++ where a class can inherit from more than one classes.
- My Definition: Multiple inheritance is when a class inherits from multiple base classes. It is used when an object is more than just one specific thing. Such as a bat, a bat is a winged animal, animal, and nocturnal creature all in one. 

![](https://media.geeksforgeeks.org/wp-content/uploads/20191012012550/Untitled-Diagram-202.png)

### **Hierarchical Inheritance**
- Formal: Hierarchical inheritance is a kind of inheritance where more than one class is inherited from a single parent or base class.
- My Definition: Hierarchical Inheritance is used when more than one class inherit from a single base class. Real life example may be that a tiger and a snake inherit from the animal class. Although they are very different, both are animals. 

![](https://lh3.googleusercontent.com/proxy/yF_n-PBe3FxSnv4VM3s9zyslAPsI-mrK6Jq8SOLTB1hkY1RZskdj3mitaYBZIDMvBx8YR1_QHqHeJuPNYw5qpzXRoqbayjpSVIUroU1-C4vLc5sk_cO-)

### **Multilevel Inheritance**
- Formal: In the Multilevel inheritance, a derived class will inherit a base class and as well as the derived class also act as the base class to other class.
- My Definition: Multilevel inheritance is when there are multiple vertical layers of inheritance. A real life example could be if a type Lamborghini inherits from a type SportsCar, but SportsCar inherits from type Car. The more levels to an inheritance tree the more complex it gets. 

![](https://media.geeksforgeeks.org/wp-content/uploads/multi.jpg)


### **Object**
- Formal: A class provides the blueprints for objects, so basically an object is created from a class. We declare objects of a class with exactly the same sort of declaration that we declare variables of basic types.
- My Definition: An object is an instance of a class. Whenever you declare a variable of type (user defined class) you are creating an object.

![](https://simplesnippets.tech/wp-content/uploads/2018/03/classes-and-objects-in-c.jpg)


### **Overloading**
- Formal: C++ allows you to specify more than one definition for a function name or an operator in the same scope, which is called function overloading and operator overloading respectively. An overloaded declaration is a declaration that is declared with the same name as a previously declared declaration in the same scope, except that both declarations have different arguments and obviously different definition (implementation).
- My Definition: Overloading is when you give different parameter sets to the same named function or method. It also encompasses overloading operators to be able to handle user defined objects within classes. 


![](https://haygot.s3.amazonaws.com/questions/933713_919938_ans_bb02050cd3e340a18b46ca8ce889579e.png)


### **Public/Private/Protected**
- Formal: A public member is accessible from anywhere outside the class but within a program. You can set and get the value of public variables without any member. A private member variable or function cannot be accessed, or even viewed from outside the class. Only the class and friend functions can access private members. A protected member variable or function is very similar to a private member but it provided one additional benefit that they can be accessed in child classes which are called derived classes.
- My Definition: Public private and protected are different keywords used in classes to specify the level of access each data member has. Public is accessible to all instances while protected and private are not. Protected and public members can be accessed by inherited classes and private members can not. Private members can only be accessed outside of the class by using the friend keyword. 

![](https://cdn-images-1.medium.com/max/300/1*4VBcEORhHxtxO77eyVHmKQ.png)

### **Static**
- Formal: We can define class members static using static keyword. When we declare a member of a class as static it means no matter how many objects of the class are created, there is only one copy of the static member. A static member is shared by all objects of the class.
- My Definition: Static is used to maintain value across the duration of a program. It is used to make class variables and to share a value across all instances of a class.

![](https://i.ytimg.com/vi/3gYr83ni388/maxresdefault.jpg)

### **Virtual**
- Formal: A virtual function is a member function which is declared within a base class and is re-defined(Overridden) by a derived class. When you refer to a derived class object using a pointer or a reference to the base class, you can call a virtual function for that object and execute the derived class’s version of the function. Virtual functions ensure that the correct function is called for an object, regardless of the type of reference (or pointer) used for function call.
- My Definition: Virtual is used when pointers can switch their type to types that inherit from their initialized type. Placing the virtual keyword in front of a method ensures the right one will be chosen. Virtual is a use case when wanting to override the method in a sub class allowing pointers to be used. 

![](https://media.geeksforgeeks.org/wp-content/uploads/VirtualFunctionInC.png)














## Citations/ More Info
- links to where I found my formal definitions and where you can find more info on each topic

[Abstraction](https://www.guru99.com/java-data-abstraction.html)

[Encapsulation](https://press.rebus.community/programmingfundamentals/chapter/encapsulation/)

[Polymorphism](https://www.geeksforgeeks.org/perl-polymorphism-in-oops/#:~:text=Polymorphism%20is%20the%20ability%20of,of%20object%20oriented%20programming%20language.&text=Polymorphism%20is%20the%20key%20power%20of%20object%2Doriented%20programming.)

[Inheritance](https://www.analyticsvidhya.com/blog/2020/10/inheritance-object-oriented-programming/)

[Class](https://www.geeksforgeeks.org/c-classes-and-objects/?ref=gcse)

[Attributes/Properties](https://www.oreilly.com/library/view/hands-on-object-oriented-programming/9781789617726/ca7ee1ce-8d09-4e97-a220-feb6c10efd10.xhtml)

[Class Variable](https://www.tutorialspoint.com/What-are-class-variables-instance-variables-and-local-variables-in-Java)

[Composition](https://programmingdigest.com/c-composition-with-programming-example/)

[Constructors](https://www.geeksforgeeks.org/constructors-c/)

[Friend Keyword](https://www.mygreatlearning.com/blog/friend-functions-in-cpp/)

[Member Variable](http://www.cplusplus.com/forum/beginner/163356/)

[Instance Variable](http://btechsmartclass.com/c_plus_plus/theory_tutorials/cplusplus_variables.html)

[Method](https://www.geeksforgeeks.org/methods-vs-functions-in-c-with-examples/#:~:text=Methods%20vs.%20Functions%20in%20C%2B%2B%20with%20Examples.%20A,again.%20It%20helps%20programmers%20in%20writing%20modular%20codes.)

[Multiple Inheritance](https://www.geeksforgeeks.org/multiple-inheritance-in-c/)

[Hierarchical Inheritance](https://www.oreilly.com/library/view/hands-on-object-oriented-programming/9781789617726/7236d828-8a61-4b01-8bd5-0e83b4a3b363.xhtml)

[Multilevel Inheritance](https://www.geeksforgeeks.org/c-sharp-multilevel-inheritance/#:~:text=In%20the%20Multilevel%20inheritance%2C%20a,base%20class%20to%20other%20class.&text=In%20this%20situation%2C%20each%20derived,characteristics%20of%20its%20base%20classes.)

[Objects](https://www.tutorialspoint.com/cplusplus/cpp_classes_objects.htm)

[Overloading](https://www.tutorialspoint.com/cplusplus/cpp_overloading.htm#:~:text=C%2B%2B%20Overloading%20%28Operator%20and%20Function%29%20An%20overloaded%20declaration,When%20you%20call%20an%20overloaded%20function%20or%20operator%2C)

[Public/Private/Protected](https://www.tutorialspoint.com/Difference-between-private-public-and-protected-modifiers-in-Cplusplus)

[Static](https://www.tutorialspoint.com/cplusplus/cpp_static_members.htm)

[Virtual](https://www.geeksforgeeks.org/virtual-function-cpp/)
