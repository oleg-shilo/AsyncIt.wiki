`<this page is still under construction. neither the content, grammar, nor formatting is final>`

# Opinionated section

This page (Opinion piece) expresses my personal view on the evolution of the C# Async programming paradigm. While the topic can be debated, it is important to present it here as it explains the reasoning behind AsyncIt. 

## Convention over configuration struggle

This is how [Wikipedia](https://en.wikipedia.org/wiki/Convention_over_configuration) defines one of the major SW design principles:
> Convention over configuration (also known as coding by convention) is a software design paradigm used by software frameworks that attempts to decrease the number of decisions that a developer using the framework is required to make without necessarily losing flexibility and not repeating yourself (DRY) principles.

One may ask how it is relevant to C# Async. Well, let's take one step back to the history. Let's talk about how _Convention over configuration_ can be applied in the programming language syntax.

Let's look at how the operator `new` is used in C++ and C#.

In C++ `new` has a very special role for the instantiation process. It indicates which section of the process memory the new object should be placed in:

```C++
User user;     			// memory stack
User* user = new User(); 	// memory heap 
```

In C#, instantiation can also place the new object in the memory stack or heap. However, the operator `new` plays no role in this.  

```C#
User user = new User(); 	// memory heap or memory stack
```

In fact, the operator `new` plays absolutely no role in instantiation. Even though in the later C# syntax, the keyword `new` found its place in other scenarios (e.g., member hiding), it still plays no role in instantiation. 

Thus, a simple syntax expression for the instantiation as below would work as well should the C# team make a different decision about C# syntax when it was designed:

```C#
User user = User(); 	
```

This is where C# `new` syntax violates the _Convention over configuration_ principle. Current syntax requires the user to make more decisions (using more syntax tokens) than is needed.

> Ironically, when .NET was just released, I logged to "Microsoft Connect" a feature request to remove the `new` operator. To my surprise, one of the C# group leaders responded to the request and... completely accepted my reasoning. He confirmed that the operator was not needed and it was rather a C++ legacy. Dropping it would have no impact on the language functionality. But... it is too late to change.  

So the existence of C# `new` operator is a case of missed _Convention over configuration_ opportunity.

## Improving C# async

Unfortunately, the C# `async` keyword is also a missed _Convention over configuration_ opportunity. Here is why.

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
         return result;
    });
}
```

The important aspect of this implementation is that awaitable method must return `Task<T>`.
With the introduction of the `async` keyword, someone in the C# team made an excellent decision to allow dropping the token `Task` in the method body and simply infer it from the delegate return type. 

Brilliant! It's only logical. A method marked with `async` cannot have any other return type but the business logic return type wrapped in the `Task<T>`. So, there is no need to force users to do the return value wrapping again and again with every implementation of every asynchronous method. 

This is how the same functionality looks when implemented with an alternative syntax using `async`.

![image](https://github.com/oleg-shilo/AsyncIt/assets/16729806/7736e8e2-00ed-41c3-82cc-afb93a03c568)

However, look at how the return type in the method signature is different from the result return type in the method body (`Task<int>` vs `int`). And more importantly, this difference serves no purpose (kinda like `new` operator). 

The overall syntax would greatly benefit if only the next logical step was taken and the signature return type received the same treatment as in the method body. And both of them are expressed in the same way:

```C#
async int GetFibonacciItem(int index)
{
    ... 
    return result;
}
```
The code above is not real but a possible syntax that the C# team did not implement. But let's assume for a moment that it is real. 

This syntax is elegant. The asynchronous implementation of the business logic is fully identical to the synchronous version except for only one token, `async`, which indicates the developer's intent: "I want this method to be invoked asynchronously."

In essence, it is exactly what the idea of Aspect Oriented Programming is:

>  It does so by adding behaviour to existing code (an advice) without modifying the code, instead separately specifying which code is modified via a "pointcut" specification.<br>This allows behaviors that are not central to the business logic (such as logging) to be added to a program without cluttering the code of core functions. 
 ([Wikipedia](https://en.wikipedia.org/wiki/Aspect-oriented_programming))

Thus, you define the direct implementation of your business logic, and then you "sprinkle it" with aspects (attributes, special keywords, etc.) to indicate an additional intention context.

This is an important point. If we embrace _Convention over configuration, we can go even further with this syntax improvement. Why do we need to "commit" to a specific intent in the method implementation when the only party that knows the intent is the method caller (not the method itself)? What if we move the `async` aspect to the caller code?

If we do so, then we can have a single synchronous implementation of pure business logic that can be invoked both synchronously and asynchronously. And the caller will indicate the concurrency aspect (sync vs async):   

```C#
int GetFibonacciItem(int index)
{
    ...
    return result;
}

. . .

// synchronous caller 
int result =  GetFibonacciItem(5);

// asynchronous caller 
int result = async GetFibonacciItem(5);

```  

Such syntax is possible simply because for all calls with `async`, the compiler can emit the required wrapping in the `Task.Run<T>` on-fly without user involvement. 

_Interestingly enough, it is exactly the syntax model the GO team implemented for GO. A routine `func checkUrl(url string)` can be invoked asynchronously and synchronously based on how you call it. With or without the asynchronous aspect `go`:_

```GO
checkUrl("https://www.easyjet.com/")    // sync

go checkUrl("https://www.easyjet.com/")   // async 
```
Well done, GO! That simple. Brilliant!

We just introduced a concurrency aspect, ' async, ' in our imaginary syntax. However, we may want to have two versions of this aspect. One for the intent to execute an action asynchronously without waiting for the result. Let's give it the name `async`. And another one, `await` for the intent to execute an action asynchronously and wait for the result.

```C#
// asynchronous call with waiting 
int result = await GetFibonacciItem(5);

// asynchronous call without waiting
async LogToDB(result);
``` 

Such syntax would allow us to have a clean API codebase that is not cluttered with a noisy mishmash of async and sync methods.

Well, it was our imaginary experiment with the syntax. The existing C# `async` syntax is very different. If this syntax is proposed today, the C# team's response will most likely be the same as it was in 2002 - "It's too late."

But... it's not completely late. While we cannot change the existing C# syntax, we can achieve the dev experience when the developer only defines a method as an algorithm of the business logic without defining any specific "concurrency version" of this method. 
The async or sync behaviour of this method depends only on how you call it (with or without `Async` suffix). This is what AsyncIt achieves. The solution is not as elegant as in GO but delivers a similar experience.

With AsyncIt, a developer can implement a method and ask the compiler to emit both "concurrency versions" of it. We only need to mark the parent class with the `async` aspect (attribute) for that:

```C#
[Async]
public partial class FibonacciCalculator
{
    public int GetFibonacciItem(int index)
    {
	int result = 0;
	// calculating Fibonacci sequence 
	// here and storing it in 'result'
	return result;
    }
}  
```

After that, the compiled assembly will have the `FibonacciCalculator` class with both synchronous and asynchronous versions of the `GetFibonacciItem` method:


```C#
public class FibonacciCalculator
{
    public int GetFibonacciItem(int index) {...}
    public Task<int> GetFibonacciItemAsync() {...} 
}  
```

This is, in essence, all that AsyncIt is about. 
You can get more info here: https://github.com/oleg-shilo/AsyncIt/wiki
