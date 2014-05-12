phoxy.DeferRender is mechanism that async load design component. It could be used for static or conditional subdesign load.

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

Function returns string with unique div element code:
`<div id='#33dfs4re1ewdf495f4' data-debug_comment='Staged for defer loading. Will be anigilated soon'></div>`

Will be rendered as
```
<html>
<head>
</head>
<body>
  <div><div id='#4rkj4f49fdkfjsafff' data-debug_comment='Staged for defer loading. Will be anigilated soon'></div>
  <div><div id='#33dfs4re1ewdf495f4' data-debug_comment='Staged for defer loading. Will be anigilated soon'></div>
<div id='#fdl3f9duf33fdijlsa' data-debug_comment='Staged for defer loading. Will be anigilated soon'>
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