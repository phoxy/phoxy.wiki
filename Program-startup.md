At the first, client recieves content of the index.html
Witch simplified code explained here:<br>
`<script phoxy="api/main" data-main="phoxy" src="libs/require.js"></script>`<br>

It means that browser requesting [require.js](http://requirejs.org/) library, witch looking for data-main attributes. And it load phoxy.js, from the same directory as the index.html contains.

At the next time, phoxy loads all required libs:
(waiting for:)
* [reqiure_text](https://github.com/requirejs/text)
* [jquery](http://jquery.com/)
* [ejs_production](http://embeddedjs.com/)
(async load:)
* [jquery_ui](http://jqueryui.com/)
* [jquery_form](http://malsup.com/jquery/form/)
