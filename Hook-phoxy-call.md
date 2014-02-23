If you want change some phoxy functionality, you could wrap around its system methods.
```
function HookAJAX()
{
  var original_method = phoxy.AJAX;
  phoxy.AJAX = function()
  {
    // your hook code here
    var ret = original_method(arguments);
    // your hook code here
    return ret;
  }
}
```

Here the example:
```
function HookAppear()
{
  var original_method = phoxy.Appeared;
  phoxy.Appeared = function(id, callback)
  {
    function AppearHookCode()
    {
      alert(id + ' appeared!');
      callback();
    }
    return original_method(id, AppearHookCode);
  }
}
```
