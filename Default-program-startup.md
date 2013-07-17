# Initialisation
At the first, client recieves content of the index.html
Witch simplified code explained here:<br>
`<script phoxy="api/main" data-main="phoxy" src="libs/require.js"></script>`<br>

It means that browser requesting [require.js](http://requirejs.org/) library, witch looking for _data-main_ attributes. And it load phoxy.js, from the same directory as the index.html contains.

At the next time, phoxy loads all required libs:<br>
* [reqiure_text](https://github.com/requirejs/text) (wait for load)
* [jquery](http://jquery.com/) (wait for load)
* [ejs_production](http://embeddedjs.com/) (wait for load)
* [jquery_ui](http://jqueryui.com/) (async load)
* [jquery_form](http://malsup.com/jquery/form/) (async load)

When all done, it search for all _phoxy_ tag attribute, and makes phoxy query on it. Basicaly it querys api/main url.

# Determining handler
With default rewrite rules all requests translated as: index.php?a=%QUERY%
At the index.php searching and load module container. All get parametres provided with alphabite order.<br>
_(ex: api/main?width=30&height=20 will be translated to correspond method as: method(20, 30) You could use: api/main?a=30&b=20)_

# Methods types
* private: could be used only in handler class
* protected: could be called externally(from browser, with [rpc](http://en.wikipedia.org/wiki/Remote_procedure_call)), should return array. (*)
* public: could be called from any php class, but cant be called with rpc.
(*) This type of methods could be called as public, too. If that happens, data from 'data' array cell extracted.

# Handler result
Handler returns associative array, encoded with [json](http://en.wikipedia.org/wiki/JSON)
Few fields are reserved:
* data - associative array of any kind user data. Store search result, content, etc. here.
* design - url or name of [EJS](http://embeddedjs.com/) file. This template will be rendered with ejs data recieved from 'data' field. For loading frames into ejs frames use phoxy.DeferRender()
* result - HTML tag id to render ejs in. If missed - design will append to body.
* reset - force full page reload(causing to stop current JS intance and make load it from begin)
* error - show error message(with [alert](http://www.w3schools.com/js/js_popup.asp)), and ignore all other fields(except reset).
* script - array of required scripts. (This array using with require function call, as first parameter)
* routeline - function name to execute(global namespace)

# Caching
* Please make sure, that your web server configured for caching all images, js and ejs files.
* And ofc, you could make explicit caching of handler result with [header](http://php.net/manual/ru/function.header.php) function.
* Anyway, if you cant change web server config, all ejs files are "cached" in browser with temporary(before next full reload) storage.
* Important! Make sure that [keep-alive](http://en.wikipedia.org/wiki/Keepalive) is enabled at your web server.