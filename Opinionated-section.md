`<this page is still under construction. neither the content, grammar nor formatting is final>`

# Opinionated section

This page (Opinion piece) is an expression of my personal view on the evolution of the C# Async programming paradigm. Thus the topic can be debated but it is important to present it here as it explains the reasoning behind AsyncIt. 

## Convention over configuration struggle

This is how [Wikipedia](https://en.wikipedia.org/wiki/Convention_over_configuration) defines one of the major SW design principles:
  Convention over configuration (also known as coding by convention) is a software design paradigm used by software frameworks that attempts to decrease the number of decisions that a developer using the framework is required to make without necessarily losing flexibility and not repeating yourself (DRY) principles.

One may ask how it is related to C# Async. Well, let's take one step back to the history. This is how _Convention over configuration_ can be applied in the programming language syntax.

Let's look at how the operator `new` is used in C++ and C#.

In C++ `new` has a very special role for the instantiation process. It indicates which section of the process memory the new object should be placed in:

```C++
User user;     			// memory stack
User* user = new User(); 	// memory heap 
```

In C# instantiation can also place the new object in the memory stack or heap. However operator `new` plays no role in this.  

```C#
User user = new User(); 	// memory heap / memory stack
```

In fact, operator `new` plays absolutely no role in instantiation at all. Even though in the later C# syntax, the keyword `new` found the places in other scenarios (e.g. member hiding) it still playes no role in instantiation. 

Thus a simple syntax expression for the instantiation as below would work as well, should the C# team make a different decision about C# syntax when it was designed:

```C#
User user = User(); 	
```

And this is where C# `new`-syntax violates the _Convention over configuration_ principle. Current syntax requires the user to make more decisions (using more syntax tokens) than it is actually required.

> Ironically, when .NET was just released, I logged to "Microsoft Connect" a feature request for the removal of the `new` operator. To my surprise, one of the C# group leaders responded to the request and... completely accepted my reasoning. He confirmed that the operator was not needed and it was rather a C++ legacy decision. Dropping it would have no impact on the language functionality. But... it is too late to change.  

## Improving C# async

Async 

Unfortunately C# `async` keyword is also a good illustration of missed _Convention over configuration_ opportunity. Here is why.

The `async` keyword plays a dual role: 
1. Indicating the method signature should comply with the asynchronous invocation model based on the `Task` type.
2. Allowing the use of `await` keyword in the method body.

We will focus on the first one for now.

This is a raw implementation of a simple awaitable method:

```C# 
Task<int> GetFibonacciItem(int index)
{
     return Task.Run(() =>
     {
         int result = 0;
         // calculating Fibonacci sequence 
         // here and storing it in 'result'
         return result;
    });
}
```

The important aspect of this implementation is that awaitable method must return `Task<T>`.
With the introduction of the `async` keyword, someone made an excellent decision to allow dropping the token `Task` in the method body and simply infer it from the delegate return type. 

Brilliant! It's only logical. A method marked with `async` is not allowed to have any other return type but the business logic return type wrapped in the `Task<T>`. So why do we need to force users to doe the return value wraping again and again with every implementation of every asynchronous method? 

This is how the same functionality looks when implemented with `async`.

![image](https://github.com/oleg-shilo/AsyncIt/assets/16729806/7736e8e2-00ed-41c3-82cc-afb93a03c568)

But look at how in result the return type in the method signature is different to the result type returned from the method body. And more importantly, this difference serves no purpose (kinda like `new` operator). 

The overall syntax would greatly benefit if only the next logical step was taken and the signature return type got the same treatment as in the method body:

```C#
async int GetFibonacciItem(int index)
{
    int result = 0;
    // calculating Fibonacci sequence 
    // here and storing it in 'result'
    return result;
}
```
