# Introduction
## What is Mockito?
Mockito is a mocking framework that feels really good. It lets you write beautiful tests with a clean & simple API. It has been designed to be intuitive to use when the test needs mocks.
### But what is mocking?
TL;DR version - creating objects that simulate the behavior of real objects.

Before we go - keep in mind, **mocking is NOT stubbing!**

Say you wrote a `class A` and you want to test it, but `class A` contains/uses some `class B` you didn't write/test yet or worse - haven't implemented it yet, e.g:

    public class A{
      private B b;
    }
or:

    public class A{
      public void someMethod(B b){
        //Stuff
        b.doStuff();
        //Stuff
      }
    }

You don't know if B works correctly. What if there are bugs in B? And if you haven't implemented it yet - how on earth can you count on `someMethod` to work right? You just want to test `class A` (and `class A` alone) - what you secretly seek in unit tests is isolation!

So naturally you would want to write a fake `class B` (if not yet implemented) or fill it with stubs (if buggy/not yet tested). But how would you know that `someMethod` actually used `b.doStuff()`? Keep a counter in `class B`, for each method (!), to count how much times you called it? What if `doStuff` was to accept some arguments - how would you know it was called with the right arguments? And so on and so forth - to test `class A` without relying on the implementation of `class B` you will need to write A LOT of boilerplate code (and probably do a lot of mistakes).

But have you noticed what we tried to do? We tried to fake a real object `B` with stubs and fakes. That is, in fact, mocking - creating objects that simulate the behavior of real objects. A mock is like a stub, but the test will also verify that the object under test (`class A`) calls the mock (`class B`) as expected. Part of the test is verifying that the mock (`class B`) was used correctly.

### But what if I already have a perfectly working `class B`?
Great!! So you will write a test relying on the current implementation of `class B`, while expecting it to work in a certain way. But what if tomorrow you will decide to change that implementation? Won't it break your tests?

Let's say you work in eBay and you write the class of `ShoppingCart`. In that class, one of the methods is `pay(BillingService b)`. Today the billing service in Visa credit cards, so you write your test, keeping in mind that you pay with visa credit cards. But what if tomorrow eBay will start using PayPal? How do you know your tests still work correctly?

I think you got my point.

***

### Wow! Mocking is so amazing! It's perfect!
Not always.

Mocking has a lot of pros:

* Easy to use

* We don’t have to bother ourselves with configuration if we don’t want to

* We are truly unit testing. Our tests aren’t dependent on other classes

* Mocks let us design against an interface, rather than an interface

But it's not perfect either:

* Mocks are still harder to use than real classes

* Mocks use reflection, so they are slower than Fakes or Stubs

* Naturally **white-box** testing

   * We are deeply coupled with the class’s implementation

   * Dependencies change => tests break => Brittle test


### So when should I use mocking?

You **should** mock when:

• You don’t want to be tied down to a single implementation

• Using real objects is impossible or too expensive

• Due to I/O, networking, side effects, concurrency, etc (But you should consider using Fakes in those cases).

• You don’t care about initializing collaborators

You **don’t** want to mock:

• Data structures

• For the sake of mocking; frameworks help, but mocking is still more complicated than using real objects

You **can’t mock** `final` classes, methods and primitives

• You can use property-base testing to create random primitives and strings

***

# For extra reading please refer to : https://github.com/mockito/mockito/wiki/FAQ

***

### So what is Mockito?
Mockito is a popular framework that makes mocking easy to use (easier at least).

It uses all sorts of dark reflection magic to generate mocks (for extra reading: [Mockito's official website](http://site.mockito.org/))

***

## Installation (using `maven`)
If you use `maven` all you need to do is insert one of the following dependencies into your `pom.xml`:

    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-all</artifactId>
        <version>1.9.5</version>
    </dependency>


Or:

    <dependency>
        <groupId>org.mockito</groupId>
        <artifactId>mockito-core</artifactId>
        <version>2.3.0</version>
    </dependency>
    

For latest versions, use Google.

### What is the difference between the two?

`mockito-all.jar` besides Mockito itself, contains also (as of 1.9.5) two dependencies: Hamcrest and Objenesis. The reason was to have everything what is needed inside an one JAR to just put it on a classpath.

On the other hand `mockito-core.jar` is just Mockito classes. When using it with `maven` (or Gradle) required dependencies (Hamcrest and Objenesis) are managed by those tools (downloaded automatically and put on a test classpath). It allows to override used versions, but what is more important those dependencies are not hidden inside `mockito-all.jar` what allows to detected possible version incompatibility with dependency analyze tools.

### What should we use?

Whatever you want.
***

# Usage examples

I will paste some of the basic usages, but I would recommends using Google or at least proof read [this](https://gojko.net/2009/10/23/mockito-in-six-easy-examples/)

## Creating basic `mock`

`Item someItem = Mockito.mock(Item.class);`

Yes, it's that simple, Now you can use `someItem` wherever an `Item` object is needed and you don't have to worry about it not working well.

## Defining actions on `mock`'d objects

`Mockito.when(someItem.getPrice()).thenReturn(70);`

This works for every method, `when(someObject.someMethods(someArgs)).thenReturn(someObject);`. Take note that `someObject` is literally any object (including another `mock`)

## How to test the `mock`s

General usage is `Mcockito.verify(mock).method(args)` which will verify that `method` of `mock` was called exactly once with the arguments `args`, if that doesn't hold, your test will fail.

If during the testing of the action (**Remember** we are mocking `class B` so we could properly check the behavior of `class A`) `method` was called x times you can use `verify(mockObject, VerificationModeFactory.times(x)).someMethod("was called exactly x times")`. There are various verification mods (**including in order verification**) - read about it more on the official doc.


***


# Credits:
[This site](https://solidsoft.wordpress.com/2012/09/11/beyond-the-mockito-refcard-part-3-mockito-core-vs-mockito-all-in-mavengradle-based-projects/)

Gal Lalouche's tutorial slides on [Software Design course](http://webcourse.cs.technion.ac.il/236700/Spring2016/ho_Tutorials.html)

[Mockito's website](http://site.mockito.org/)