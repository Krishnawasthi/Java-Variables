# Java-Variables
# Variables in Java – Part 1

A **variable** is a named memory location used to store data. Every variable in Java has a **data type, name, and value**.

## 1. Variable Syntax

```java
dataType variableName = value;
```

Example:

```java
int age = 24;
String name = "Krishna";
```

## 2. Declaration

Declaration means specifying the data type and variable name.

```java
int age;
String name;
```

## 3. Initialization

Initialization means assigning a value to a variable.

```java
age = 24;
name = "Krishna";
```

Declaration and initialization can also be done together:

```java
int age = 24;
```

## 4. Primitive Variables

Java provides 8 primitive data types:

```text
byte
short
int
long
float
double
char
boolean
```

Example:

```java
int age = 24;
double salary = 50000.50;
char grade = 'A';
boolean active = true;
```

## 5. Reference Variables

A reference variable stores a reference to an object.

```java
String name = "Krishna";
Student student = new Student();
```

### Key Points

* A variable stores data.
* Every variable has a data type.
* Variables must follow Java naming rules.
* Java supports primitive and reference variables.
