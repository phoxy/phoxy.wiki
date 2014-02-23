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

<% phoxy.DeferRender('http://DesignURL', {'data': 'already_avaible'}) %>
<% phoxy.DeferRender('http://DesignURL', 'http://DataWillBeLoaded') %>
<% phoxy.DeferRender('http://DesignURL', GenerateData) %>
<% phoxy.DeferRender('http://DesignURL', AsyncLoad) %>
<% phoxy.DeferRender('http://DesignURL', AsyncGenerate) %>

<% phoxy.DeferRender('http://RPCURL', undefined) %>
<% phoxy.DeferRender({'rpc': 'returned_object'}, undefined) %>
```