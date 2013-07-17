# Initialisation
At the first, client recieves content of the index.html
Witch simplified code explained here:<br>
`<script phoxy="api/main" data-main="phoxy" src="libs/require.js"></script>`<br>

It means that browser requesting [require.js](http://requirejs.org/) library, witch looking for 'data-main'> attributes. And it load phoxy.js, from the same directory as the index.html contains.

At the next time, phoxy loads all required libs:<br>
* [reqiure_text](https://github.com/requirejs/text) (wait for load)
* [jquery](http://jquery.com/) (wait for load)
* [ejs_production](http://embeddedjs.com/) (wait for load)
* [jquery_ui](http://jqueryui.com/) (async load)
* [jquery_form](http://malsup.com/jquery/form/) (async load)

When all done, it search for all 'phoxy' tag attribute, and makes phoxy query on it. Basicaly it querys api/main url.

