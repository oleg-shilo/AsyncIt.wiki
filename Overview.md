# Overview

AsyncIt is a NuGet package library that allows the automatic generation of synchronous and asynchronous APIs.

It aims to extend user-defined CLR types by automating otherwise manual definitions of reparative and straightforward routines. Thus the development and the consumption of the released API are simplified due to the balanced (close to ideal) ratio of the synchronous and asynchronous API endpoints:

&nbsp;&nbsp;&nbsp;_**Every functionality point has both Async and Sync API endpoints available.**_

This content is expressed in an article format as the most beneficial for understanding the problem domain and the deep reasons for the presented solution. But if you are a TLDR-person you may prefer to jump straight to the [Usage](#usage) section.

## Background

Concurrency is a common problem that is handled by numerous languages and frameworks. The concept of parallelism is closely related to concurrency but is different and not covered by this overview or functionality of AsyncIt.

While historically multi-threading arguably is the most common way of implementing concurrency modern languages and frameworks offer some alternatives even though often they might be implemented on top of multi-threading.

In .NET echo-system multi-threading is available out of the box and has not changed much since the beginning of the framework. It is present in both forms as a concurrency runtime and a syntactic paradigm.  

> Note: the focus of AsyncIt is the improvements of the _**syntactic paradigm**_ but not on the runtime behaviour.

Even in the first release of .NET some alternative API and syntactic opportunities were available (e.g. `IAsyncResult`). Later "Event-based Asynchronous Pattern (EAP)" was introduced in .NET 2.0. 

But the most significant advance has happened in .NET 4.0-4.5 and in C# 5.0 with the introduction of the `Task` class and `async` and `await` keywords, which built upon the TPL.

Since then C# asynchronous model has become a primary focus of many developers and researchers as a programming paradigm.

The evolution of asynchronous programming in C# reflects a broader trend in software development towards applications that are more responsive and scalable. Each iteration in the language's development has aimed to make asynchronous programming more accessible and manageable for developers.

> _It can be debated but the rise of interest in `async` has originated in the JavaScript world. Where the concurrency problem was solved in a very different way compared to the other languages. Being bound by the constraints of its runtime environment (web browser with a single-threaded UI model) JS's answer was a callback mechanism ("continuation"). While dealing with the problem reasonably well, it led to the difficulties of managing more complex solutions. The next step was `Promise`. And eventually, JS has implemented `async/await`._

It is important to recognize that .NET concurrency model is a complex solution composed of these fundamental architectural components (it is just an alternative view of the architecture presented in [.NET documentation](https://learn.microsoft.com/en-us/dotnet/standard/parallel-programming/)):

![image](https://github.com/oleg-shilo/AsyncIt/assets/16729806/bd1af08b-2bd3-4770-b2e2-b9a126a62bb2)

The all "magic" is in the `Task` and `TaskScheduler`. Depending on which API you are using your routine may even be executed by the Parallel runtime and hosted on multiple CPU cores.

While the support for `async/await` is merely a syntactic sugar. But all together they bring a significant improvement to the multiple aspects of the application behaviour at runtime:

- Non-blocking IO operations
- Improved Application Responsiveness
- Better resource utilization
- Simplification of Concurrent Programming

That last point above is the most significant practical benefit every developer can easily experience.

Asynchronous programming allows developers to express asynchronous business logic in a way that resembles synchronous, or linear, code flow. This in turn makes it easier to write clean and maintainable code. I found it extremely accurate:

Word of caution. You need to apply async/await to solve the right type of problem. I'd like to quote this excellent answer from this [discussion](https://stackoverflow.com/questions/39522131/why-are-web-apps-going-crazy-with-await-async-nowadays).

> "Await does not make a synchronous operation into an asynchronous concurrent operation. Await enables programmers who are working with a model that is already asynchronous to write their logic to resemble synchronous workflows. Await neither creates nor destroys asynchrony; it manages existing asynchrony."

## Problem Statement

While the benefits of Async model are obvious it's hard to ignore some practical difficulties when dealing with specific async-targeting APIs.

Consider this use case. You need to develop a simple console application that reads the status of a device and saves it into a file.

An overly simplistic Interop-based implementation would be similar to the code below.

`status.exe` code:

```C#
using System;
using System.IO;

class Application
{
    [DllImport("device.dll")]
    static extern int GetStatus(IntPtr hWnd, StringBuilder lpString, int nMaxCount);

    static void Main()
    {
        var buffer = new StringBuilder(255);
        int result = GetStatus(IntPtr.Zero, buffer, buffer.Length);

        string status = (result == 0 
                            ? buffer.ToString() 
                            : $"Error: {result}");
        
        File.WhereAllText(
            @".\device.status", 
            status);
    }
}
```

It works great, the code is readable, and life is great.

Now, you decided that you want to isolate the business logic in the class library (`devicelib.dll`) so it can be used in the very same CLI application or even in GUI. To take the advantage of asynchronous model you implement both sync and async endpoints:

`devicelib.exe` code:

```C#
using System;
using System.IO;
using System.Threading.Tasks;

public class DeviceLib
{
    [DllImport("device.dll")]
    static extern int GetStatus(IntPtr hWnd, StringBuilder lpString, int nMaxCount);

    public static string GetStatus()
    {
        var buffer = new StringBuilder(255);
        int result = GetStatus(IntPtr.Zero, buffer, buffer.Length);

        return (result == 0 ? buffer.ToString() : $"Error: {result}");
    }

    public static Task<string> GetStatusAsync()
        => Task.Run(() => GetStatus());
}
```

Now consuming this API will be like a walk in the park:

UI application:

```C#
async Task OnInit()
{
    textBox.Text = await DeviceLib.GetStatusAsync();
}
```

Non-UI application:

```C#
static void Main()
{
    File.WhereAllText(
        @".\device.status", 
        DeviceLib.GetStatus());
}
```

Perfect. This is how you design your good-feel API. You have done good job.

In reality, however, you often get API that is either pure-synchronous or pure-asynchronous. Only occasionally an API will provide both models and even if it does it's often imbalanced on one or another side. And this is the problem.

Authors often assume certain consumption API scenarios, which may not be the way the users intend to use this library.

If only asynchronous API is provided then in the synchronous models like CLI applications user will need to mark all invoking method declarations as `async` (including the whole invoke chain up to the static main), place an extra call `await` when invoking the API endpoint. And all this for no benefits whatsoever. In fact, there will be some drawbacks:

- Code readability impact (e.g. Fluent Interface cannot be used, extra error handling might be needed)
- The execution of the status reading routine will be performed in the thread, which is different to the caller thread. There is a chance that the TaskScheduler may recognize the action (task) as a short one and schedule it in the caller thread. This technique is called "work stealing". But "work stealing" is non-deterministic and one cannot and should not rely on it.

If only synchronous API is provided then in the asynchronous models like UI applications user will need to do extra codding:

- Use Task or a thread to invoke the API.
- Then marshal the result back in the UI thread. Usually with the UI dispatcher (e.g. WPF Dispatcher).

All this can be avoided if only every class library exposes its functionality via dual set public API endpoints: synchronous and asynchronous.

And this is exactly what AsyncIt is helping with.

## Solution

AsyncIt is a source generator that is integrated into the .NET build process as a special tool type called "Analyzer". It is invoked by the compiler during the building the assembly and allow injection of of missing API end points based on the present API. Thus if the assembly being built has `GetStatus` but not `GetStatusAsync` then AsyncIt will generate the missing method with a straightforward implementation. Or it can generate the synchronous API if it is not present in the original codebase:

- Asynchronous API is not present.
  _Original code_

  ```C#
  public partial class DeviceLib
  {
      public static string GetStatus() {. . .}
  }
  ```

  _Code to be compiled_

  ```C#
  public partial class DeviceLib
  {
      public static string GetStatus() {. . .}
  }

  public partial class DeviceLib // AsyncIt generated
  {
      public static Task<string> GetStatusAsync() 
          => TaskRun(() => GetStatus());
  }
  ```

- Synchronous API is not present.
  _Original code_

  ```C#
  public partial class DeviceLib
  {
      public static async Task<string> GetStatusAsync() {. . .}
  }
  ```

  _Code to be compiled_

  ```C#
  public partial class DeviceLib
  {
      public static async Task<string> GetStatusAsync() {. . .}
  }

  public partial class DeviceLib // AsyncIt generated
  {
      public static string GetStatus() 
          => GetStatusAsync().Result;
  }
  ```

### Architecture

AsyncIt does not do anything fancy. Similar to the `await` keyword it cannot magically convert a synchronous routine into an asynchronous one and vice versa. It simply emits the code that the developer would type manually if he/she decides to use the API the concurrency way that the API author did not participate. 

This is where AsyncIt is placed in the overall .NET concurrency model architecture: 

![image](https://github.com/oleg-shilo/AsyncIt/assets/16729806/22cedf0b-5dd5-4a62-878c-bb1337bc7b51)

### Usage

####  Extending user-defined types

In this scenario, a user type containing sync/async methods is extended by additional source file(s) implementing addditional/missing API methods.
The type can be extended either with an additional partial class definition or by the extension methods class.

A typical usage can be illustrated by the code below.

_Async scenario:_
 
```C#
[Async]
public partial class BankService
{
    public partial class OrderService
    {
        public Order GetOrder(int id){...}
    }
}
...
async Task OnButtonClick(object sender, EventArgs args)
{
    Order order = await service.GetOrderAsync(this.OrderId);
    orderLabel.Text = order.Name;
}
```

_Sync scenario:_

```c#
[Async(Interface = Interface.Sync)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id){...}
}
...

static void Main()
{
   var account = new AccountService().GetAccount(333);
   
   File.WriteAllText($"account_{account.Id}.txt", account.Balance.ToString());
}
```

### Usage

####  Extending user-defined types

In this scenario, a user type containing sync/async methods is extended by additional source file(s) implementing addditional/missing API methods.
The type can be extended either with an additional partial class definition or by the extension methods class.

A typical usage can be illustrated by the code below.

_Async scenario:_
 
```C#
[Async]
public partial class BankService
{
    public partial class OrderService
    {
        public Order GetOrder(int id)
        {...}
    }
}
...
async Task OnButtonClick(object sender, EventArgs args)
{
    Order order = await service.GetOrderAsync(this.OrderId);
    orderLabel.Text = order.Name;
}
```

_Sync scenario:_

```c#
[Async(Interface = Interface.Sync)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id)
    {...}
}
...

static void Main()
{
   var account = new AccountService().GetAccount(333);
   
   File.WriteAllText($"account_{account.Id}.txt", account.Balance.ToString());
}
```

#### "Partial Class" use cases

_Generating additional asynchronous methods for the given class:_

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async]
public partial class BankService
{
    public partial class OrderService
    {
        public Order GetOrder(int id) 
        {...}
```

</td>
<td>

```C#
public partial class BankService
{
    public partial class OrderService
    {
        public Task<Order> GetOrderAsync(int id)
            => Task.Run(() => GetOrder(id));
```

</td>
</tr>
</table>

_Generating additional synchronous methods for the given class:_

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(Interface = Interface.Sync)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id)
    {...}
```

</td>
<td>

```C#
partial class AccountService
{
    public Account GetAccount(int id)
        => GetAccountAsync(id).Result;
```

</td>
</tr>
</table>

_Generating additional synchronous and asynchronous methods for the given class:_ 

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(Interface = Interface.Full)]
partial class BankService
{
    public async Task<Account> GetAccountAsync(int id)
    {...}
    public User GetUser(string name) 
    {...}
```

</td>
<td>

```C#
partial class BankService
{
    public Account GetAccount(int id)
        => GetAccountAsync(id).Result;

    public Task<User> GetUserAsync(string name)
        => Task.Run(() => GetUser(name));
```

</td>
</tr>
</table>

#### "Extension Methods" use cases

_Generating additional asynchronous methods for the given class:_

<table >
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(Algorithm = Algorithm.ExtensionMethods)]
public partial class BankService
{
    public class OrderService
    {
        public Order GetOrder(int id) 
        {...}
```

</td>
<td>

```C#
public static class BankServiceExtensions
{
    public static class OrderService
    {
        public static Task<Order> 
            GetOrderAsync(this OrderService service, int id)
                => Task.Run(() => service.GetOrder(id));
```

</td>
</tr>
</table>

_Generating additional synchronous methods for the given class:_ 

<table >
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(
    Algorithm = Algorithm.ExtensionMethods, 
    Interface = Interface.Sync)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id)
    {...}
```

</td>
<td>

```C#
public static class AccountServiceExtensions
{
    public static Account 
        GetAccount(this AccountService service, int id)
            => service.GetAccountAsync(id).Result;
```

</td>
</tr>
</table>

_Generating additional synchronous and asynchronous methods for the given class:_

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(
    Algorithm = Algorithm.ExtensionMethods, 
    Interface = Interface.Full)]
partial class BankService
{
    public async Task<Account> GetAccountAsync(int id)
    {...}
    public User GetUser(string name) 
    {...}
```

</td>
<td>

```C#
public static class BankServiceExtensions
{
    public static Account 
        GetAccount(this AccountService service, int id)
            => service.GetAccountAsync(id).Result;

    public Task<User> 
        GetUserAsync(this AccountService service, string name)
            => Task.Run(() => service.GetUser(name));
```

</td>
</tr>
</table>

####  Extending external types

_**NOTE: this is still a pending feature scheduled for future release(s), thus the API may change.**_

In this scenario, a user type containing sync/async methods is extended by additional source file(s) implementing additional/missing API methods.
The type can be extended either with an additional partial class definition or by the extension methods class.

A typical usage can be illustrated by the code below.

_Async scenario:_
 
```C#
[AsyncExternal(Name = "System.IO", Type="System.IO.Directory")];
...
async Task OnButtonClick(object sender, EventArgs args)
{
    string[] folders = await Directory.GetDirectoriesAsync(workingDir);
    foreach(var path in folders)
      foldersListBox.Add(path);
}
```

_Sync scenario:_

```c#
[AsyncExternal(Name = "System.Net", Type="System.Net.Http.HttpClient", Interface = Interface.Sync)];

...

static void Main() 
    => File.WriteAllText(
           "temperature.txt", 
           new HttpClient().GetString("https://www.weather.com/temperature"));
```





## Limitations

&lt; under construction &gt;