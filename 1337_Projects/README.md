
<h1 align="center"><b>Understanding <u>C++</u> Concept</b></h1>

# What you'll learn on CPP00

## Namespaces
The problem that namespaces solve if two libraries have a function or variable with the same name its gonna be a conflict.   
```CPP
#include <iostream>

int main()
{
	int x = 0;
	int x = 1;
	
	std::cout << x;
	return (0);
}
```
That why namespaces comes into c++, think of it like the last name, two persons can be named as `mohamed` in same cluster, but the first one is `zanana mohamed` and the other one `bakir mohamed`.  
### Declaration of namespace :
```CPP
namespace Name
{
	/*  variables, functions
		classes, structs
		(namespace can contain almost any kind of declaration)
	*/
}
```

Another example to visualize the namespaces more you can think of it like a folder, same file name can exist in two different folders without any error.  

```CPP
#include <iostream>

namespace first
{
	int x = 1;
}

namespace second
{
	int x = 2;
}

int main()
{
	std::cout << first::x; // this print 1	
	return (0);
}
```

### Using namespace 
In `C++` if we write this line : `using namespace X` it means if any variable is unknown, before displaying an error also check the namespace X,  and the benefit of  this using namespace is we don't need to declare this namespace scope using `X::var` anymore, we call it directly `var`;  
```CPP
#include <iostream>

namespace mzanana
{
	int school = 1337;
}

int main ()
{
	// instead of using this line 
	std::cout << mzanana::school;
	
	// we can declare using namespace and the code gonna be like this
	using namespace mzanana;
	std::cout << school; // the output here is 1337
	
	return (0);
}
```

## OOP
(Object-Orientation Programming)! On C language the program was based on functions and separate data, here on C++ language we organize the program based on **objects** that own their data and provide functions that operate on that data.  

### Object
Its like a package or a collection that contain data (variables) and behavior (functions that use or modify that data);  
To create an object we need first to create a class which act as a `blue-print`

### Classes
Class is a new type created as a **blueprint** that contain variables and methods (function inside the class).  
Think of the class as the **design** of the car, and the object is the actual car built from that design.  
The blueprint of the class :  
```CPP
class Animal
{
	public:
		int         age;
		std::string name;
		
		void speak()
		{
			std::cout << "sdjalf" << sdt::endl;
		}
};
```

To create a class you need to be careful of those things :   
+ `class Animal`: The class name with a capital;  
+ `{}` : Class body;  
+ `;`: required at the end of the class;  
+ `variables` : A scope of the class variables;  
+ `functions`: The actions the object of this class can do;  
+ `private`: The default access specifier, only accessible inside the class;  
+ `public`: Accessible from outside the class;  
+ `protected`: Private, but accessible by the child classes;  

### Encapsulation 
Called the heart of the **OOP**, it protect the logic and prevent misuse, the encapsulation principle is to hide the internal data and expose only what is necessary;  
C++ implements encapsulation using access specifiers :  
+ **private :** To hide and being sure we can't modify to the declared members outside the class;  
+ **public :** when providing public getters and setters we are controlling the access which is part of the encapsulation.  

**Why we use them ?**  
Imagine we have a class of BankAccount and the balance attribute is public, inside the main function code everyone could modify the balance to whatever he want, or it can be invalid because of no control.  
```cpp
class BankAccount
{
	public:
		int balance;
};

BankAccount bank1; 
bank1.balance = -9999;
```

So the solution is the next : 
```cpp
class BankAccount
{
	private:
		int balance;
		
	public:
		void deposit(int amount)
		{
			if (amount > 0)
				balance += amount;
		}
		void getBalance() const
		{
			return (balance);
		}
};
```

Here the user cannot change the balance directly, but using the line `account.deposit(500);` he can;  


### Constructor
The constructor is a **spacial method** inside the class that :   
+ Has the same name as the class;  
+ Has no return type;  
+ Called automatically when creating an object;  
+ Initializes the object into a valid state, and the state of an object means the value of all its data members at a given moment;  

#### Default Constructor : 
```CPP
animal()
{
	age = 0;
}
```
if you create a constructor, c++ does not auto-create the default one;  

####  this->
`this` is a hidden pointer inside every non-static member function. it points to the current object.  
It is not necessary to use it in some cases, but in other cases you should use it :  
+ **Optional to use `this->` :** When there is no name conflict, the compiler already knows the member from the constructor variable;  
+ **Necessary :** There are many advanced cases like fluent interface, templates or dependent names , but at our current learning phase `this->` is necessary when the parameter has the same name as the member.  

#### Parameterized constructors :  
```CPP
Animal(int a, std::string name)
{
	age  = a;
	this->name = name;  //this->name is the attribute name, and the name after equal sign is the constructor parameter
}
```

Usage :  `Animal dog(3, "Frex");`  

#### Initialization List  
Is a specific syntax used in a constructor's definition to initialize a class's data members before the constructor body begin execution. 
syntax :  
```cpp
Animal (int a) : age(a){}
```

+ The initialization list : `: age(a) ` is for initializing members;  
+ The `{}` body is for the constructor logic;  

**Order of initialization :**  
Members are initialized in the order they are Declared in the Class, not the order in the initialization list.   
```cpp
class Test
{
	int x;
	int y;
	
	public:
		Test() : y(2), x(1) {}
};
```
`x` initialized first by `1`; 
`y` initialized second by `2`;  

Example where the order matters :  
```cpp
class Test
{
	int x;
	int y;
	
	public:
		Test() : y(x), x(10) {}
};
```
Here : 
+ `x` initialized first by garbage value;  
+ `y` initialized using the `x` garbage value;  
+ `x` gets `10`;  
**Correct form :**  
```cpp
class Test
{
	int x;
	int y;
	
	public:
		Test () : x(10), y(x) {}
};
```

### Overloaded Constructors  
They are multiple constructors in the same class with different parameter lists, and that for :  
+ Allowing objects to be created in different ways;  
+ Having the same class name but different parameters;  
+ Flexibility.  

**IMPORTANT !**  
Two constructors must be different in the number or the types of the parameters;  
We cannot have two constructors with exactly the same signature;  

```cpp

class Animal
{
	private:
		int age;
		std::string name;
		
	public:
		Animal() : name("unknown"), age(0) {}
		Animal(const std::string& name) : name(name) {}
		Animal(int age) : age (age) {}
		Animal(const std::string& name, int age) : name(name), age(age)
};

```
So we can create now animal object with only age given, name only, name and age or even nothing;  

### getters and setters
They are functions used to make a private attribute readable or writable from outside the class :  
#### Getter
A function that return the value of a private member; 
**Syntax :**  
```cpp
ReturnType getMemberName() const
{
	return (memberVariable);
}
```
+ `ReturnType` : the type of the variable we want to access;  
+ `const`: Used to ensure the getter does not modify the object (optional but recommonded).  

#### Setter
A function that change or updates the value of a private member.  
**Syntax :**  
```cpp
void setAge(int a)
{
	if (a >= 0)
		age = a;
	else
		age = 0;
}
```

## Reading and Writing files
In both cases while reading or writing to files we need to include the library `#include <fstream>` which stand for file stream;  
### Read From a File
`std::ifstream` used to read something from a file
```cpp
#include <iostream>
#include <fstream>

int main()
{
	ifstream read("text.txt");
	std::string data;
	
	std::getline(read, data);
	read >> data;
	std::cout << data << std::endl;
}
```

### Writing Into a File
`std::ofstream` used to write something into a file
```cpp
#include <iostream>
#include <fstream>

int main()
{
	ofstream write("text2.txt");
	std::string data = "Hello world";
	
	write << data;
}
```


# Cpp01: To_do later (easy stuff)
+ Memory basics (dynamically and statically);  
+ References and Pointers;  
+ File streams;  
+ Pointer to member functions;  



# Cpp02: Orthodox Canonical, Operator overloading, fixed and floating points

## Orthodox Canonical Class Form
Its a standard set of rules that ensure the classes behave well and correct while copying its object, assigning it or destroying it.  
The form define **four** members :  
+ Default constructor;  
+ Copy constructor;  
+ Copy assignment operator;  
+ Destructor. 

### Why we need to use it 
If a class manages resources (pointers, file handles, sockets, etc.) the default implementation provided by the compiler make some bad behaviors like :  
+ Do Shallow copying;
+ Leads to double deletes, memory leaks or dangling pointers.  

#### Shallow copying, deep copying and dangling pointers
**Shallow copying :** While copying an object without the copy constructor or the assignment operator, all variable values are copied, but dynamically allocated memory addresses are shared between objects, also both objects point to the same heap memory, so changes made through one object affect the other;  

#### Deep copying
**Deep copying :** The new object is created by copying all the variable values and allocating separate memory for dynamically allocated variables, both the original and copied objects store their data in different memory locations,  while changing one it doesn't affect the other one.  

#### Dangling pointers
**Dangling pointers :** Is a pointer that point to a memory location that has been deallocated or is not longer valid, accessing or dereferencing a dangling pointer results in undefined behavior.  


### Default Constructor
The default constructor is a function that runs when a new object is created and declared without parameters,  the important thing it did is making sure all the members are initialized. Initialization is not the same as assignment :    
+ Initialization happens **before** the constructor body runs;    
+ Assignment happens **inside** the constructor body.    
+ `const` members must be initialized and we can't assign them later;   
+ References also should be initialized and not be null or left it empty;    
+ Members are initialized in the order they are declared in the class.  


### Copy Constructor  
It create a new object as a copy of an existing one without any conflict,  if we didn't implement our copy constructor the compiler gonna call its own one which just copy all the members from the existing object to the new object, for simple variables like integers that works fine, but for pointers that gonna cause the dangling pointers we talk about previously, because the new pointer gonna point to the original object pointer element pointed to.   

syntax :  
`ClassName(const ClassName& other)`  

+ Like all constructors it must match the class name and has no return type;  
+ Reference, help us to avoid an infinite loop, where this infinite loop happens ? let me show you. Lets sat we gonna create a copy of an existing object and the copy constructor argument is passed by value, to create this value the compiler gonna need to make a copy of the passed object, and how the compiler make a copy of an object, it just call the copy constructor, again and again and again until we face a stack overflow;   
+ Const means copying from a const objects is allowed, and also to make sure that we don't modify the original object.    

Example of the copy constructor : 
```cpp

#include <iostream>

class ClassName
{
	private:
		int x;
	public:
		int getX() const
		{
			return (this->x);
		}
		ClassName(int nbr):x(nbr){}
		ClassName (const ClassName& other)
		{
			this->x = other.getX();
		}
};

int main()
{
	ClassName A(17);
	ClassName B(A);
	std::cout << B.getX();
}
```


And now lets make an complex example of a pointer that exist inside the class  
```cpp
	#include <iostream>
	#include <cstring>
	
	class Student
	{
		private:
			char *name;
		public:
			Student() : name(NULL){}
			Student(const Student& other)
			{
				if (other.name)
				{
					int len = std::strlen(other.name);
					this->name = new char[len + 1];
					std::strcpy(this->name, other.name);
				}
				else
					this->name = NULL;
			}
			~Student()
			{
				delete[] name;
			}
	};
```

### Assignment Operator
The difference between the copy constructor and the assignment operator is that the copy constructor build the object from scratch, create it and initialize it, while the assignment operator happen between two existing object, we just want to assign one object values to other one, and of course the syntax is different from the copy constructor.  

**Syntax :**  
```Cpp
ClassName& operator=(const ClassName& right)
```
+ We return `ClassName&` so it return a reference of the current object `(*this)`;  
+ `operator=` This is a special c++ keyword that tells the compiler that we gonna redefine the `=` operator;  
+ `const ClassName& right` we call const so we can accept also the const objects, and the reference because we gonna take a long time and it gonna be inefficient, lets say you want to make `a = b`, if the assignment didn't have a reference then it gonna make a copy which gonna create a new copy `b => right` and also we are copying for the second time from `right => a`;   That's why reference is important, so to pass directly the right object; 

Example :
```cpp
#include <iostream> 

class SmartD
{
	private:
		int id;
		bool ison;
		
	public:
		SmartD();
		SmartD(int id) : id(id){}
		SmartD(const SmartD& other)
		{
			//copy constructor
		}
		SmartD& operator=(const SmartD& right)
		{
			if (this != right)
			{
				this->id = right.id;
				this->ison = right.ison;
			}
			return (*this);
		}
}
```

### Destructor

The Destructor is a special member function prefixed with `~` that is automatically called when an object goes out of the scope, it can't be overloaded or static and the class can have only one desctructor and its main goal is to release resources and destroy objects in reverse order of creation.  
syntax: 
```c++
~className(){  
// Body of destructor  
}
```
Example :  
```c++
#include <iostream>

class test
{
	public:
		test(){std::cout << "constructor call\n";}
		~test(){std::cout << "destructor called\n";}
}

int main()
{
	test* p = new test;
}
```
The output gonna be something like that :  
```
constructor called
destructor called
```

## Fixed Point and Floating Point
The main idea is how we represent the **real numbers (xx.yy)** in memory
### Fixed Point
The core idea of the fixed point is fixing the place of the radix point and setting a part for the Integer part and the rest for the fraction part.  
We don't have a built-in type named fixed point, everyone's gonna want his own configuration of the place of the radix point, so the best practice is to create a class of fixed point and define your needs.  
<p align=center>
	<img src= "fixed.png" width=400>
</p>

To represent huge number we need to give them a variable with huge number of bits, the core idea is to set the fraction bits number, for example setting the fraction number to 8 (scale=2^8), that means we set the last 8 bits exactly to the fraction part.  
```
REAL VALUE × SCALE = RAW INTEGER
```
This raw integer is repsented inside the class declaration, if we want to know our real value we divide the raw by the scale.  
<p align=center>
	<img src= "fractional.png" width=400>
</p>

To represent `5.5`:  
we set the fraction number to 8 bits, so the scale now is 2^8 equal to 256;  
The raw integer is represented as `5.5 * 256 = 1408`

### Floating Point
The numbers with veeery large or very small numbers can be represented using floating point numbers.  
The representation of the floating point is very similar to the representation of the decimal numbers on the scientific notations.   
+ 0.02035 we write 2.035 * 10^(-2)  
+ 1337.42015 -> 1.33742015 * 10^(3)  
<p align=center>
	<img src= "floating.png" width=600>
</p>

### Fixed vs Floating
The fixed point are invented and used first.  
Why Finance, Banking systems prefer fixed more than floating point ?  
because floating points suffer from binary rounding errors (0.1 + 0.2 = 0.30004), so the best way to store the exact value of the variable is by storing them into the fixed point which got more precision in addition and so on.  

# Polymorphism
## Introduction
### Definition
The word polymorphism came from poly, which means having many forms, in c++ concept it can be applied to functions and operators, achieved through overloading and overriding.  
### Overloading and Overriding
+ **Overloading :** Defining multiple functions with the same name but different signatures, it happens at compile-time;  
+ **Overriding    :** Redefining base class virtual function in a derived class using the **exact** same signature, it happens at runtime.  

### Types
<p align=center>
	<img src= "Poly.webp" width=650>
</p>

## Compile-Time Polymorphism
Also known as ad-hoc polymorphism. Offer the ability of a single function or operator to behave differently depending on the specific data types passed into it.  
The compiler decide which function or operator should be used based on the parameters during compilation. It is achieved using :  
### Function Overloading
Allows multiple functions to have the same function name, but different int he number or the type of parameters 
```c++
#include <iostream>

class Addition
{
	void add(int a, int b)
	{
		std::cout << "Integers addition of " << a << " and " << b << " is " << a + b << std::endl;
	}
	
	
	void add(float a, float b)
	{
		std::cout << "Floats addition of " << a << " and " << b << " is " << a + b << std::endl;
	}
};

int main()
{
	Addition temp;
	
	temp.add(13, 37);
	
	temp.add(13.37, 42.02);
	
	return (0);
}
```

### Operator Overloading
For classes objects we don't know how to use operators on them such +, -, = ...  
Operator overloading gives a custom meaning to the existing operators
```c++
#include <iostream>

class Complex
{
	public:
		int real, imag;
		Complex(int x, int y) : real(x), imag(y){}
		
		Complex operator+(const Complex& obj)
		{
			this->real += obj.real;
			this->imag += obj.imag;
			return (this);
		}
}

int main()
{
	Complex c1(13, 37), c2(42, 02); c3 = c1 + c2;
	
	std::cout << c3.real << " + i" << c3.imag;
	return (0);
}
```


## Runtime Polymorphism
Runtime polymorphism is 100% reliant on **inheritence**. The decision about which function to execute is made while the program is running not at compiling time, the decision is determined based on the actual object type not the reference or pointer type.  
`Base* obj = new Derived()`, on this situation using the polymorphism even using `obj->print()` should print the output implemented on the `Derived` class not the `Base` class.  
Achieved by method overriding using the **virtual** functions and function **overriding**.  

### Function overriding
Refers to the process of creating new definition to a base class method in the derived class, rules should be followed to create overrided methods, the new method implemented in the derived class should be in the same name and the exact parameters of the base class method want to override. 

### Virtual Function
Is a method that is declared on the base class using the word `virtual` at the beginning of the impementation and ovirridden in a derived class, the keyword enable the runtime polymorphism

```cpp
#include <iostream>

class Animal
{
	virtual void makeSound()
	{
		std::cout << "Animal make sound" << std::endl;
	}
}

class Dog : public Animal
{
	void makeSound()
	{
		std::cout << "Dog Barks" << std::endl;
	}
}

int main()
{
	Animal* a = new Dog();
	a->makeSound(); // should print Dog Barks even if the type of `a` is Animal
}

```

The `Dog` class provides its own implementation of the `makeSound()` method even when declaring the pointer as `Animal*` type.    

### Pure Virtual Function - Abstract Class
Declared by assigning `= 0` to the virtual function, it makes the class abstract and requires derived classes to provide an implementation.  
Any class with at least one pure virtual function is an **abstract** class, each derived class should implement they own function based on the pure virtual functions declared on the base class.  

Always use `virtual` keyword on the destructor while working on as abstract class :  
```c++
class Base
{
	public:
		virtual void display() = 0;
		virtual ~Base() = 0;
};

Base::~Base()
{
	std::cout << "Base destructor called!" << std::endl;
}
```

### Vtable - Vptr
Compile-generated mechanisms so the virtual functions achieve runtime polymorphism.  
**Vtable :** Virtual Table, and there is one vtable per class not per object, in reality vtable is an array of function pointers stored in the read only memory segment of the program, the vtable contain the memory addresses of the virtual functions.  

<p align=center>
	<img src= "vptr.GIF" width=400>
</p>

