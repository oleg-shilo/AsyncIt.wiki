`<this page is still under construction. neither the content, grammar nor formatting is final>`

# Opinionated section

This page (Opinion piece) is an expression of my personal view on the evolution of the C# Async programming paradigm. Thus the topic can be debated but is is important to to present it here as it explains th ereasoning behind AsyncIt. 

## Convention over configuration struggle

This is how [Wikipedia](https://en.wikipedia.org/wiki/Convention_over_configuration) defines one of the major SW design principles:
  Convention over configuration (also known as coding by convention) is a software design paradigm used by software frameworks that attempts to decrease the number of decisions that a developer using the framework is required to make without necessarily losing flexibility and don't repeat yourself (DRY) principles.

One may ask how is it related to C# Async? Well, let's make one step back to the history. This is how _Convention over configuration_ can be aplpied in the programming language syntax.

Let's look how operator `new` is used in C++ and C#.

In C++ `new` has very special role for instantiation process. It indicates which section of the process memory the new bgect should be placed in:

```C++
User user;     				// memory stack
User* user = new User(); 	// memory heap 
```

In C# instantiation ca also place the new object in the memory stack or heap. However operator `new` plays no role in this.  

```C#
User user = new User(); 	// memory heap / memory stack
```

In fact operator `new` plays absolutely no role in instntiation at all. Eventhough in the later C# keyword found the places in the scenarios unrelated to instantiation (e.g. member hiding). Thus a simple syntax expression for the instantiation would work as well, should C# team make a different decicion about C# syntax when it was designed:

```C#
User user = User(); 	
```

And this is where C# `new`-syntax violates _Convention over configuration_ principple. It requires the user to make more decicions (using syntax tokens) than it is actually required.

> Ironically, when .NET was just released, I logged on Microsoft Connect a feature request for removal of `new` operator. To my surprize, one of the C# group leaders responded to the request and... completely accepted my reasoning. He confirmed that the operator is not needed and it was a C++ legacy decicion. Dropping it would have no impact on the language functionality. But... it is too late to change.  

## Improveing C# async

Async 

Unfortunatelly C# `async` keyword is also a good illustration of missed _Convention over configuration_ opportunity. Here is why.

`async` keyword plays dual role: 
1. Indicating that the method signature should complay with asynchronous invokation model based on the `Task` type.
2. Allowing the use of `await` keyword in the method body.

We will focus on the first one.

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

The importan aspect of this implementation is that awaitable method must have return type `Task<T>`.
With the introduction of `async` keyword someone made an excellent decicion to allow dropping token `Task` in the method body and simply infer it from the delegate type. 
Brilliant, since a method marked with `async` is not allowed to have ant return type but the business logic return type wrapped in `Task` why do we need to force users wrapping it again and again. 
This is hopw the same functionality look when implemented with `async`.

![image](https://github.com/oleg-shilo/AsyncIt/assets/16729806/7736e8e2-00ed-41c3-82cc-afb93a03c568)

But look how the return type in the method signature is different to the result type returned from the method body. And more importantly, this difference serves no purpose (kinda like `new` operator). 
The overal syntax would gretaly benefit if only the next logicla decicion wos made and the signature return type got the same treatement as in the method body:


```C#
async int GetFibonacciItem(int index)
{
    int result = 0;
    // calculating Fibonacci sequence 
    // here and storing it in 'result'
    return result;
}
```
