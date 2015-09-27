>>Modifiers:
               Modifiers are the keywords that you add to those definations to change their meanings. Java language has two types of modifiers:
                        
                              1. Access Modifiers
                              2. Non Acces Modifiers
                                                                  To use a modifier, you include its keyword in the defination of a class, method or variable.

Example:
               1. Public Class Student {

                                                     }
               2.Private Static void addInstance() {
     
                                                                     }

1: Access Modifiers:
                              Access modifiers specifies who can access them. There are four access modifiers used in Java.
 
              >. Public (Visible to the World)
              >. Private (Visible to the Class only)
              >. Protected (Visible to the package and subclasses)
              >. None (Visible to the packages, the default)

                                                                                   Access modifiers are a specific part of programming language syntax used to facilitate the encapsulation of components.

Example:

             1. Public Class Student
                  {

                  }

             2. Private Class Library
                 {

                 }

2: Non Access Modifiers:
                                      Java provides a number of non_access modifiers to achieve many other functionalities. There are different types of non_access modifiers:

                            >. Static (for creating class, methods and variables)
                            >. Final (for finalizing the implementation of classes, methods and variables)
                            >. Abstruct (for creating abstruct classes and methods)
                            >. Synchronized and Volatile (which are used for threads)

--> Static Modifier:
                          1. Static Variable: 
                                                    The static key word is used to create variables that will exist independently of any instances created for the class. Only one copy of the static variable exists regardless of the number of instances of the class.                                                                                                                                          Static variables are also known as class variables. Local variables cannot be declared static

--> Static Methods:
                            The static key word is used to create methods that will exist independently of any instances created for the class.
Static methods do not use any instance variables of any object of the class they are defined in. Static methods take all the data from parameters and compute something from those parameters, with no reference to variables.
                                                                          Class variables and methods can be accessed using the class name followed by a dot and the name of the variable or method.

Example:

The static modifier is used to create class methods and variables, as in the following example:
              


                               public class InstanceCounter {

                               private static int numInstances = 0;

                               protected static int getCount() {
                                      return numInstances;
                               }

                               private static void addInstance() {
                               numInstances++;
                               }

                               InstanceCounter() {
                                    InstanceCounter.addInstance(); 
                              }

                             public static void main(String[] arguments) {
                                 System.out.println("Starting with " +
                                 InstanceCounter.getCount() + " instances");
                                     for (int i = 0; i < 500; ++i){

                                        new InstanceCounter();
              	           }
                              System.out.println("Created " +
                              InstanceCounter.getCount() + " instances");
                          }
                        }


-->The final Modifier:
                              1.final Variables:
                                                       A final variable can be explicitly initialized only once. A reference variable declared final can never be reassigned to refer to an different object.
However the data within the object can be changed. So the state of the object can be changed but not the reference.
                                               With variables, the final modifier often is used with static to make the constant a class variable.

Example:
                            public class Test{
                                         final int value = 10;
                                                  // The following are examples of declaring constants:
                           public static final int BOXWIDTH = 6;
                                        static final String TITLE = "Manager";
  
                           public void changeValue(){
                                         value = 12; //will give an error
                               }
                            }



--> final Methods:
                           A final method cannot be overridden by any subclasses. As mentioned previously the final modifier prevents a method from being modified in a subclass.
The main intention of making a method final would be that the content of the method should not be changed by any outsider.

Example:

You declare methods using the final modifier in the class declaration, as in the following example:
                      public class Test{
                public final void changeName(){
                       // body of method
                     }
                  }

--> final Classes:
                          The main purpose of using a class being declared as final is to prevent the class from being subclassed. If a class is marked as final then no class can inherit any feature from the final class.

Example:
                         public final class Test {
                         // body of class
                         }

3.The Abstract Modifier:

--> Abstract Class:
                            An abstract class can never be instantiated. If a class is declared as abstract then the sole purpose is for the class to be extended.
                                                                                               A class cannot be both abstract and final. (since a final class cannot be extended). If a class contains abstract methods then the class should be declared abstract. Otherwise a compile error will be thrown.
An abstract class may contain both abstract methods as well normal methods.


Example:
                          abstract class Caravan{
                                private double price;
                                private String model;
                                private String year;
                                public abstract void goFast(); //an abstract method
                                public abstract void changeColor();
                              }


--> Abstract Methods:
                                 An abstract method is a method declared with out any implementation. The methods body(implementation) is provided by the subclass. Abstract methods can never be final or strict.
                                                       Any class that extends an abstract class must implement all the abstract methods of the super class unless the subclass is also an abstract class.
If a class contains one or more abstract methods then the class must be declared abstract. An abstract class does not need to contain abstract methods. 
The abstract method ends with a semicolon. Example: public abstract sample();.

Example:
                           public abstract class SuperClass{
                              abstract void m(); //abstract method
                          }

                           class SubClass extends SuperClass{
                               // implements the abstract method
                       void main (){
	                               .........
                         }
                      }


--> The Synchronized Modifier:
                                               The synchronized key word used to indicate that a method can be accessed by only one thread at a time. The synchronized modifier can be applied with any of the four access level modifiers.

Example:
                         public synchronized void showDetails(){
                                     .......
                        } 

﻿>> Constructor:
                        Constructor in Java is block of code which is executed at the time of Object creation. But other than getting called, Constructor is entirely different than methods and has some specific properties like name of constructor must be same as name of Class. Constructor also can not have any return type, constructor’s are automatically chained by using this keyword and super. Since Constructor is used to create object, object initialization code is normally hosted in Constructor.

Example:
                        public class ConstructorDemo{
                            public ConstructorDemo(){
                                System.out.println("Inside no argument constructor");
                         }
       
                       public ConstructorDemo(String name){
                               System.out.println("Inside one argument constructor in Java                                                      with name: " + name);
                       }

                     public static void main(String args[]) throws IOException {
      
                          ConstructorDemo d = new ConstructorDemo(); //calling no                                                 argument constructor in java
                           ConstructorDemo e = new ConstructorDemo("Testing"); //calling                                                 one argument constructor in java
  
                           }
 }

    Output:
                 Inside no argument constructor
                 Inside one argument constructor in Java with name: Testing

                                                                                           In above example we have create two separate object by calling two different constructors of class ConstructorDemo. If you notice carefully name of constructor is same as name of class. Also signature of two constructor is different to each other.

1) First and most important rule of declaring constructor is that name of constructor in Java must be exactly same with the class on which you declare constructor, if it doesn't then compiler will flag as error. A class in Java can have as many constructor as it and that is called constructor overloading in Java but signature of two constructor must not be same. here is an example of having multiple constructors in Java and how they are called using new() operator.

2) Another important rule of declaring constructor is that constructor in Java doesn't have return type. As I said constructor is different than methods in Java and doesn't return anything, Java Constructor are by default of type void. Though you can have return statement inside constructor without returning any value but can return control back to caller. See difference between method and constructor in Java for more differences.

3) Every Class in Java has constructor, if no explicit constructor is specified by Programmer, Java Compiler inserts a no argument constructor inside class. This is also called default Constructor in Java.

4) One more important property of constructor in Java is constructor chaining. Calling one constructor from another constructor in Java is called Constructor chaining. you can use keyword this for calling constructor of same class and keyword super for calling constructor of super class. Anyway call to constructor must be on the first line of any constructor or else you will get compilation error. Read more about constructor chaining and constructor overloading here.
5) You can use any access modifier with Java constructor. they can be public, protected or private. Default or no argument.
constructor has same access modifier as class. You can also prevent a class from extension by making there constructor private. With private constructor instance of that class can only be created inside declaring class. Singleton pattern in Java is popular example of Class with private constructor.

6) Constructor in Java can not be abstract, static, final or synchronized. These modifiers are not allowed for constructor.
