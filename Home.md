Welcome to the AsyncIt wiki!

### Usage

<table>
<tr>
<td> User Code</td> <td> Additional generated code </td>
</tr>
<tr>
<td> 

```C#
public partial class BankService
{
    [Async]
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
<tr>
<td> 400 </td>
<td>

**Markdown** _here_. (↕︎ Blank lines above and below!)

</td>
</tr>
</table>

