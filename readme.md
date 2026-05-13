# Code Inspections & Coding Standards

## White Box Testing - Code Inspections

### Static White-Box Testing

* Reviewing software design, architecture, or code for bugs **without executing it**.
* Rarely done in practice compared to dynamic black-box testing.

### Formal Code Reviews (Inspections)

A formal code review is the process under which static white-box testing is performed.

Can include:

* One-on-one meetings
* Detailed code inspections

#### Essential Elements

1. Identify problems
2. Follow rules
3. Prepare
4. Write a report

---

# Formal vs Informal Code Inspections

## Formal Code Inspections

* Presenter is **not** the author
* Inspectors review the code
* Moderator ensures rules are followed
* Report written afterward
* Re-inspection may occur

## Informal Code Inspections

### Peer Reviews

* Small informal group reviews code

### Walkthroughs

* Author presents code line-by-line
* Reviewers ask questions

---

# Common Java Coding Mistakes

## Mistake #1: Copying Strings Excessively

### Bad

```java
String s = new String("Text here");
```

### Better

```java
String s = "Text here";
```

Reason:

* `String` is immutable
* Extra copies waste memory and time

---

## Mistake #2: Failing To Clone Returned Objects

### Problem

Returning internal mutable objects breaks encapsulation.

### Bad

```java
public synchronized Dimension getValues() {
    return d;
}
```

### Better

```java
public synchronized Dimension getValues() {
    return new Dimension(d.x, d.y);
}
```

---

## Mistake #3: Cloning When It Isn't Necessary

Immutable objects do not need copying.

### Bad

```java
return new Integer(i.intValue());
```

### Better

```java
return i;
```

Immutable classes include:

* String
* Integer
* Boolean
* Double
* Float
* Long
* Short

---

## Mistake #4: Copying Arrays By Hand

### Bad

```java
for (int i = 0; i < copy.length; ++i)
    copy[i] = data[i];
```

### Better

```java
copy = (int[])data.clone();
```

---

## Mistake #5: Copying The Wrong Thing

Cloning multidimensional arrays incorrectly.

### Wrong

```java
this.data = (int[][])data.clone();
```

### Correct

```java
this.data = (int[][])data.clone();

for (int i = 0; i < data.length; ++i) {
    if (data[i] != null)
        this.data[i] = (int[])data[i].clone();
}
```

---

## Mistake #6: Testing `new` For `null`

### Unnecessary

```java
Integer i = new Integer(400);

if (i == null)
    throw new NullPointerException();
```

Reason:

* Java `new` never returns `null`
* It throws an exception instead

---

## Mistake #7: Using `==` Instead of `.equals`

### Primitive Types

Use:

```java
x == y
```

### Objects

Usually use:

```java
obj1.equals(obj2)
```

Reason:

* `==` compares references
* `.equals()` compares values

---

## Mistake #8: Confusing Atomic and Non-Atomic Operations

### Not Thread Safe

```java
++this.value;
```

Reason:

* Read
* Increment
* Write

Multiple steps → not atomic.

### Correct

```java
public synchronized void increment() {
    ++this.value;
}
```

---

## Mistake #9: Putting Cleanup Code In A Catch Block

### Bad

```java
catch (Exception e) {
    if (os != null)
        os.close();
}
```

Problems:

* Duplicate cleanup code
* Doesn't handle `Error`
* `close()` may throw another exception

### Better

```java
finally {
    if (os != null)
        os.close();
}
```

---

## Mistake #10: Adding Unnecessary Catch Blocks

### Bad

```java
catch (Exception e) {
    throw e;
}
```

### Better

```java
try {
    // code
}
finally {
    // cleanup
}
```

---

## Mistake #11: Failing to Implement `equals`, `hashCode`, or `clone`

Child classes may need to override these methods if parent classes do.

---

# General Code Review Checklist

## Data Reference Errors

* Uninitialized variables?
* Array bounds errors?
* Off-by-one mistakes?

## Computation Errors

* Overflow/underflow?
* Division by zero?
* Wrong data types?

## Comparison Errors

* Wrong operators?
* Floating-point equality problems?

## Control Flow Errors

* Infinite loops?
* Missing `default` in `switch`?

## Input/Output Errors

* Exceptions handled?
* Files closed?
* Error messages correct?

---

# Java Code Inspection Checklist

## Key Checks

* Correct functionality?
* Correct variable types?
* Proper initialization?
* Proper array bounds?
* Correct object comparisons?
* Correct exception handling?
* Proper file handling?

---

# Java Code Conventions

Java programs are expected to follow standard Java Code Conventions.

Benefits:

* Easier maintenance
* Better readability
* Faster understanding by developers

Oracle conventions:
[Java Code Conventions](https://www.oracle.com/java/technologies/javase/codeconventions-contents.html?utm_source=chatgpt.com)
