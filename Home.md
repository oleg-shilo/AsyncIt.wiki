Welcome to the AsyncIt wiki!

### Usage

####  Extending user-defined types

In this scenario, a user type containing sync/async methods is extended by additional source file(s) implementing additional/missing API methods.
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

**NOTE: this is still a pending feature scheduled for future release(s), thus the API may change.**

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



