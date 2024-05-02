Welcome to the AsyncIt wiki!

### Usage

####  Extending user-defined types

In this scenario, a user type containing sync/async methods is extended by additional source file(s) implementing missing API methods.
The type can be extended either with an additional partial class definition or by the extension methods class.

##### Partial Class

###### Generating additional asynchronous methods for the given class: 

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async]
public partial class BankService
{
    public partial class OrderService
    {
        public Order GetOrder(int id) {...}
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

###### Generating additional synchronous methods for the given class: 

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(Interface = Interface.Sync)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id){...}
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

###### Generating additional synchronous and asynchronous methods for the given class: 

<table style="width:100%">
<tr><td> User Code</td> <td> Additional generated code </td></tr>
<tr><td> 

```C#
[Async(Interface = Interface.Full)]
partial class AccountService
{
    public async Task<Account> GetAccountAsync(int id) {...}
    public User GetUser(string name) {...}
```

</td>
<td>

```C#
partial class AccountService
{
    public Account GetAccount(int id)
        => GetAccountAsync(id).Result;

    public Task<User> GetUserAsync(string name)
        => Task.Run(() => GetUser(name));
```

</td>
</tr>
</table>



