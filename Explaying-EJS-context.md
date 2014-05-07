Here the little info about [staging](https://github.com/Enelar/EJS/pull/3) EJS features.

Right now you could access all parameters with `this.%_PARAM_NAME%` inside your .ejs file
You could access first this DOM element(attached HTML tag) with `this.first()` function.
You could get code(or relaunch !!_danger_!!) EJS with `this._EJS_EXECUTE_FUNC`

=== Drawing with EJS
All text in EJS is HTML code(_except see down_) that will drawing in virtual screen "EJS mind". After this complete, string-result will returned as `phoxy.Fancy` "phoxy mind" result, and attached to page with `phoxy.DeferRender` callback.

All text between `<%`,`<%=` and `%>` is interpreted as javascript code. This code executed, and if some results appearing, attached to EJS mind. (!!! Before it even returned to phoxy. It means no elements created when this code executing).

For example:
```
Hello <b>this.username</b>
```
Returns
```
Hello <b>this.username</b>
```

And
```
Hello <b><%= this.username %></b>
```
Returns
```
Hello <b>Gandi</b>
```

But if you try execute (to get user name[its only example])
```
Hello <b><%= this.username %></b>
<%
alert(this.first().html());
%>
```
You get console warning. Because when `alert(this.first().html());` executing, phoxy only fancying this EJS. Its not exsists on page. Ist even not completed.

**Note: Only after all EJS code executed it will attached to the page.** Like transaction with commit.

To get access to `<b>` element, you need wait for render complete first:
```
Hello <b><%= this.username %></b>
<%
phoxy.Defer(function()
{
  alert(this.first().html());
});
%>
```
There you go alert "Gandi".

I hope it helps.