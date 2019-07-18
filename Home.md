CHAPTER 1

Introduction

Message chat application are one of the popular application for the computer and smartphones. Now a days it is implements in the digital watch like apple watch and other company introduced the digital watch. Using the application we can send text via text message, voice calling, video calling or voice recording via Internet, Message chat application is a simple application developed by using JAVA Programming language. It’s Aims to sharing information between the users. This project in JAVA can successfully operated using Socket programming  and tested practically. The information want to share can be sent to the selected client. This project is implemented TCP and UDP socket programming. A server program creates a specific type of socket that is used to listen for client requests, and then when client request (server socket) to the server, the program creates a new socket through which date exchange will take place between server and client using input and output stream.
Course Objective
Message chat application give platform where one user talk to another via text message, voice calling, video calling or voice recording though establishes a connection between two or more system connected over intranet or ad-hoc. Chat application tools finds wide ranging application over a network for communication. Chat application can be used for large scale communication and conferencing in a Campus or an Organization of huge size, thus increasing the standard of co-operation. In additional it converts the complex concept of socket to a user friendly environment. 


1.2 Problem statement

The main issue of message chat application is the privacy of user data and the information that is exchange between the user, can’t see  third party or the unknown user. So the motivation for this thesis is the need to identifying security services of the message chat application, End to End encryption approach which provides a secure Instant message application system which protect user data, information and privacy. There is many place where mobile network and internet connection is not available, so offline features to be added to message chat application. The design of the application provides integrity which assures that the received message has not been modified on the way. The application design provide non-repudiation to assure the received message is from the real sender. 


1.3 Outcomes of the project work carried out

Main outcome of the project is that message exchanges between client and server via peer to peer connection. This approach which provides a secure Instant message application system which protect user data, information and privacy. The user data or information which is exchanges between the user is secured. Client talk to other server via text message, voice calling, video calling or voice recording though establishes a connection between two or more system connected. The application design provide non-repudiation to assure the received message is from the real sender. . The design of the application provides integrity which assures that the received message has not been modified on the way.

CHAPTER 2

Java Features and OOPs Concepts

2.1 Features

Simple

Java is easy programming language to learn and its syntax is simple, easy and clean to understand. the confusing and ambiguous concepts of C++ are left out in java and some of the part have been implemented in a cleaner way.
Example: Operator overloading and pointer are not there in java but these were the important of  part of  C++.

Object oriented

Everything in java is Object which has some data and behaviour but java also it use primitive data type. Java can be easily extended as it is based on Object model. There is wrapper features in java which can do object type auto unboxing for doing addition, subtraction and other Arthemetic problem, then after that it will auto boxing into the the type to be assign. 

Robust

The main area which java improved are memory Management and mishandled Exceptions by introducing automatic garbage collector and Exception Handling. Java makes an effort to eliminate error prone codes by emphasizing mainly on compile time error checking and runtime checking.

Platform independent

Other programming languages such as C, C++ etc which are compiled into platform specific machines. Java is guaranteed, write-once code and run any where. 
On compilation java program is compiled into Bytecode. This Bytecode is like platform independent and can run on any machine where JDK is installed and this bytecode formate also provide security. Any machine java Runtime Environment can run Java program. 

Secure

Java is always the first choice , when it comes to security. With the help of of java secure features it enable us to develop virus free, temper free system. Java program always runs in java runtime environment with almost null interaction with any  Operating system, hence it is more secure. 

Multithreading

Java multithreading features makes it possible to run programs simultaneously that can do many tasks. Multithreading helps to utilizes same memory and other resources to execute multiple threads at the same time.

Architectural Neutral

Compiler generates Byte code during compilation of program, which have nothings to do with a particular computer or system architecture, hence java program is easy to interpret on any machine.

Portable

Java Byte code can be carried to any platform. No implementation dependent features. Everything related to storage is predefined.
Example: size of primitive data types.

High performance

Java is an Interpreted language. Java enables high performance with the use of just-in-time compiler. But it will never be fast as a compiled language like C or C++.
.Dynamic The Java Virtual Machine(JVM) maintains a lot of runtime information about the program and the objects in the program. Libraries of Java are dynamically linked diring runtime. Even if you make dynamic changes to piedes of code, the program is not affected.

OOPS CONCEPT

Class:

Class is a blueprint or prototype from which objects are created. It is like a template for an object. It describes an object and methods. 
Example: A class just describes how a cat looks like. (say, a cat has four legs, it meu, it eats etc), but an Object refers to a real Cat. 

Object:

An Object is an real world entity which come across in our life. Object and methods is component of the class.
Example: Animal is an Object, also Bank is an object, Human is an object and etc. an object is a software bundle of related state and behaviour.

Encapsulation:

Encapsulation is the process of binging the data members and the functions. A class is an example for encapsulation. Through encapsulation a class can hide internal details of object like how and object can does something. Encapsulation helps to change the internal implementation of the object without affecting the overall functionality of the system. Encapsulation also provides abstraction(information Hiding).

Inheritance:

Inheritance is the process by which child class acquires the state and behavior of its parent class is its parent class is referred to as Inheritance. 
For example: TATA is a parent class whose properties are inherited by the classes named iTen, iTwenty, Verna, Getz and many more version TATA company released.
Inheritance can also be reffered to concept of Generalization, which is the process of extracting common characteristics like state and behaviour from two or more classes, and combining them into a generalized super class.

Polymorphism:

Polymorphism refers to the process in which a member function of a class behaves differently for different inputs. Polymorphism refers to the ability to take more than one form.
Examples: A function name move() in the game of chess behaves differently for different pawns (for instance, it allows only one movement left of right and two movement forward or backward for horse and straight movement for elephant.

Packet:

Package is a namespace that organizes  a set of related classes and interfaces. Packages as being similar to different folders on your computer. Like you arrange all audio songs under a specific directory, and all video songs under another directory. Because software written in the java language can be composed of hundreds or thousands of individual classes, it makes sense to keep things organized by placing related interface and classes into packages. 

Interface:

Interface is a description of the actions that an object can do. For example, when you flip a light switch, light goes on, you don’t care how it works, just that is does. In Object Oriented Programming, an interface is a description of all functions that an object must have. For example, anything that acts like a light, should have aturOn() method and turnoff() method. So these two function will be included within an interface. The purpose of interfaces is to allow the computer to enforce these properties and to know that an object of TYPE H must have functions called X,Y,Z etc.
