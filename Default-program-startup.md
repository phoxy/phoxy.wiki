# Intro
Since first release of phoxy whole paradigm of startup has changed. After successfully meet with real world problems phoxy changed it angle. We introduced `Cascades`, `AsyncCallstack` and more. It slightly differs to [v1.0.0](https://github.com/phoxy/phoxy/blob/v1.0.0/phoxy.js). And with evolving it become obviously that we should prefer startup flexibility over simplicity. Just keep in mind, phoxy still never doing anything without explicit ask. (Comparing to Angular)
Nevertheless initialization often means several things be done by default. You always could disable them, but they would be done, if you didn't.

# Bootstrap
Early phoxy configuration called boostraping. If you prefer learning on example code, please visit [bootstrap](https://github.com/phoxy/bootstrap) project.

Steps to get phoxy ready:

1. Satisfy phoxy dependencies
2. Select phoxy working mode`s (*optional*)
3. Load phoxy submodules
4. Compile phoxy object **phoxy become ready**
5. Override methods (*optional*)
6. Execute initial user code (*optional*)
7. Execute handler matched to current url (*optional*)

# 1. Satisfying dependencies
Phoxy strugling on additional js modules load.
It stuck in endless asynchronous cycle, waiting for [require.js](http://requirejs.org/) become available.
Once `require` methods available, submodules become loaded, and compilation done.

# 2. Select modes
You should check *Phoxy working modes* for additional information.

Critically to know is `wait` flag. Which switch submodules load into manual mode.
You could continue boostraping with `phoxy._.EarlyStage.EntryPoint()` execution.
Obviously mode should be set before `phoxy.js` is loaded into runtime.

# 3. Load submodules
For fuhrer development and code readability phoxy split into submodules. Although script linked from webpage with `<script>` most likely will never cached locally. (Browser still recheck freshness, and expecting 304 answer). That's why size of first script matters.

In compiled version of phoxy only one submodule is present. Its `phoxy.submodules.js`, which contains everything. After `subsystems` and `sync_require` is ready, begins compilation.

# 4. Phoxy compile
Its simple state when runtime object constructs, binding and filling methods, overriding `enjs` and other subsystems. It using `phoxy.early` and `phoxy._.config` object to select `defaults` and `modes`.

# 5. Override methods (optional)
As you may noticed, phoxy allows to create bootstrap callbacks, on each significant milestone. After compilation you become able to do `monkey patching` which is widely spread over framework and it dependencies. Just keep in mind, each patch over exsisting module should respect 

# Whats next?
After compilation stage, phoxy enter runtime level 3, and fully ready to get things done. Bootstraping successfully finished.
After that, javascript execution finished, and phoxy literally doing nothing, waiting for first commands to execute. They could be invoked by user event, or timer, or anything you want.
But we offer defaults way to furer execution.

# Initialisation
At the first, client recieves content of the index.html
Witch simplified code explained here:
`<script phoxy="main" data-main="phoxy" src="phoxy_loader.js" type="text/javascript"></script>`
`<script phoxy="main" data-main="phoxy" src="libs/require.js"></script>` (deprecated)

It means that browser requesting [require.js](http://requirejs.org/) library, witch looking for _data-main_ attributes. And it load phoxy.js, from the same directory as the index.html contains. When phoxy load completed it makes rpc call to every _phoxy_ attr (api/main).

At the next time, phoxy loads all required libs:<br>
* [reqiure_text](https://github.com/requirejs/text) (wait for load)
* [jquery](http://jquery.com/) (wait for load)
* [ejs_production](http://embeddedjs.com/) (wait for load)
* [jquery_ui](http://jqueryui.com/) (async load)
* [jquery_form](http://malsup.com/jquery/form/) (async load)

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