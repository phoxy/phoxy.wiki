`phoxy.DeferRender(design, data, callback)` is mechanism that async load design component.
It could be used for static or conditional subdesign load.

Function returns string with unique div element code:

`<defer_render id='33dfs4re1ewdf495f4'></defer_render>`

That replaces with design as soon as those conditions true:
* data available(may be passed directly, generated, requested with api call, async loaded etc.)
* design available(url may be passed directly or determined from callback)
After design was served to page, callback is invoking.

`phoxy.DeferRender({}, undefined)` can handle api result. (Extract from `design` and `data` object fields)

```
<html>
<head>
</head>
<body>
  <div><%= phoxy.DeferRender('menu_elements') %></div>
  <div><%= phoxy.DeferRender('user_profile', {id: user_id}) %></div>
<%= phoxy.DeferRender('footer', {}) %>
</body>
<html>
```

Will be rendered as
```
<html>
<head>
</head>
<body>
  <div><defer_render id='4rkj4f49fdkfjsafff'></defer_render></div>
  <div><defer_render id='33dfs4re1ewdf495f4'></defer_render></div>
<defer_render id='fdl3f9duf33fdijlsa'></defer_render>
</body>
<html>
```
As soon as all required information downloaded, div replaced with target design.
```
<html>
<head>
</head>
<body>
  <div><a href='#'>Home</a><a href='#'>About</a></div>
  <div>User id: 1</div>
Footer!
This is the footer!
<div>I said FOOOOOTER</div>
</body>
<html>
```
===

If required for render data not ready, you could render exactly when you get information:
```
function GetData(callback)
{
  function AfterDownloadComplete(data)
  {
    callback(data);
  }
  // downloading data code
}
%>
<%= phoxy.DeferRender('design', GetData) %>
```
====

For dynamic design choose your could use design callback like
```
function SelectDesign(data)
{
  if (data.UID == 0)
    return 'login/form';
  return 'login/welcome';
}
%>
<%= phoxy.DeferRender(SelectDesign, 'users/UID') %>
```

This code will make `api/users/UID` call, then recieve *data*, and provide it to `SelectDesign` callback. After that design with template with *data* will be downloaded and rendered.

====
Complete example with all call variations

```
<%

function GenerateData(callback)
{
  var ret = [];
  for (var i = 0; i < 100; i++)
    ret.push(i);
  return callback({numbers: ret});
}

function AsyncLoad(callback)
{
  phoxy.AJAX('rpc/somemethod', callback);
}

function AsyncGenerate(callback)
{
  phoxy.AJAX('rpc/othermethod', function(data)
  {
    var ret = [];
    for (var i = 0; i < 100; i++)
      ret.push(i);
    data.numbers = ret;
    return callback(data);
  });
}

%>

<%= phoxy.DeferRender('http://DesignURL', {'data': 'already_avaible'}) %>
<%= phoxy.DeferRender('http://DesignURL', 'http://DataWillBeLoaded') %>
<%= phoxy.DeferRender('http://DesignURL', GenerateData) %>
<%= phoxy.DeferRender('http://DesignURL', AsyncLoad) %>
<%= phoxy.DeferRender('http://DesignURL', AsyncGenerate) %>

<%= phoxy.DeferRender(DynamicDesignChoose, 'any_data_source') %>

<%= phoxy.DeferRender('http://RPCURL', undefined) %>
<%= phoxy.DeferRender({'rpc': 'returned_object'}, undefined) %>
```