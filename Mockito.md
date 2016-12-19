# Introduction
## What is Mockito?
Mockito is a mocking framework that tastes really good. It lets you write beautiful tests with a clean & simple API. It has been designed to be intuitive to use when the test needs mocks.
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

But have you noticed what we tried to do? We tried to fake a real object `B` with stubs and fakes. That is, in fact, mocking - creating objects that simulate the behavior of real objects. A mock is like a stub, but the test will also verify that the object under test (`class a`) calls the mock (`class B`) as expected. Part of the test is verifying that the mock (`class B`) was used correctly.

### But what if I already have a perfectly working `class B`?



# I went to the party I will finish it later 💃 