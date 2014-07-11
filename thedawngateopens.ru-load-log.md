```
[Hook] Config Object {} phoxy.js:689
[Hook] ApiRequest Object {0: "main"} phoxy.js:689
[Hook] ApiRequest Object {0: "main", 1: undefined} phoxy.js:689
[Hook] AJAX Object {0: "main", 1: function, 2: Array[1]} phoxy.js:689
phoxy.AJAX ["main", function, Array[1]] phoxy.js:471
[Hook] Config Object {} phoxy.js:689
[Hook] ApiAnswer Object {0: Object, 1: undefined} phoxy.js:689
[Hook] Appeared Object {0: "#phoxy_ajax_active", 1: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] ScriptsLoaded Object {0: Object, 1: undefined} phoxy.js:689
[Hook] PrepareCanvas Object {0: "<render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] Config Object {} phoxy.js:689
[Hook] ForwardDownload Object {0: "ejs/body.ejs", 1: function} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] Defer Object {0: function, 1: 500} phoxy.js:689
[Hook] Render Object {0: "ejs/body", 1: "shGV3vgTeA", 2: undefined} phoxy.js:689
phoxy.Render ["ejs/body", "shGV3vgTeA", Object] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "<div data-mark='to-head'>↵"} phoxy.js:698
[Hook] Append Object {0: "<link href="//netdna.bootstrapcdn.com/bootstrap/3.…tstrap.min.css" rel="stylesheet"  dia="screen">↵"} phoxy.js:698
[Hook] Append Object {0: "<script src="//netdna.bootstrapcdn.com/bootstrap/3…ootstrap.min.js" language='javascript'>< cript>↵"} phoxy.js:698
[Hook] Append Object {0: "<script src="/js/jslint.js" language='javascript'></script>↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "<link href="/css/main.css" rel="stylesheet" media="screen">↵"} phoxy.js:698
[Hook] Append Object {0: "<link href="/res/favicon.ico" rel="shortcut icon" />↵"} phoxy.js:698
[Hook] Append Object {0: "<title>Рускоязычное сообщество Dawn Gate</title>↵"} phoxy.js:698
[Hook] Append Object {0: "</div>↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "<script>↵"} phoxy.js:698
[Hook] Append Object {0: "phoxy.Defer(function()↵"} phoxy.js:698
[Hook] Append Object {0: "{↵"} phoxy.js:698
[Hook] Append Object {0: "  var old_f = $.fn.ajaxForm;↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  if (typeof(old_f) == 'undefined')↵"} phoxy.js:698
[Hook] Append Object {0: "    return phoxy.Defer(arguments.callee, 50);↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  $.fn.ajaxForm = function(options)↵"} phoxy.js:698
[Hook] Append Object {0: "  {↵"} phoxy.js:698
[Hook] Append Object {0: "    options = options || {};↵"} phoxy.js:698
[Hook] Append Object {0: "    var origin_cb = options.success;↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "    options.success = function(response)↵"} phoxy.js:698
[Hook] Append Object {0: "    {↵"} phoxy.js:698
[Hook] Append Object {0: "      var obj = $.parseJSON(response);↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "      phoxy.ApiAnswer(obj);↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "      if (typeof(origin_cb) == 'function')↵"} phoxy.js:698
[Hook] Append Object {0: "        origin_cb.apply(this, arguments);↵"} phoxy.js:698
[Hook] Append Object {0: "    };↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "    return old_f.call(this, options);↵"} phoxy.js:698
[Hook] Append Object {0: "  };↵"} phoxy.js:698
[Hook] Append Object {0: "});↵"} phoxy.js:698
[Hook] Append Object {0: "</script>↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "<div class="page_content_wrapper">↵"} phoxy.js:698
[Hook] Append Object {0: "  "} phoxy.js:698
[Hook] DeferRender Object {0: "menu", 1: Object, 2: function, 3: undefined} phoxy.js:689
phoxy.DeferRender ["menu", Object, function, undefined] phoxy.js:128
[Hook] PrepareCanvas Object {0: "<defer_render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] RenderReplace Object {0: "#TZpCk3DEmC", 1: "menu", 2: Object, 3: function} phoxy.js:689
[Hook] __REFACTOR_RenderPrototype Object {0: "#TZpCk3DEmC", 1: "menu", 2: Object, 3: function, 4: function} phoxy.js:689
[Hook] Appeared Object {0: "#TZpCk3DEmC", 1: function, 2: undefined, 3: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Append Object {0: "<defer_render id="TZpCk3DEmC"></defer_render>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  <div id='content' class='container content'>↵"} phoxy.js:698
[Hook] Append Object {0: "  </div>↵"} phoxy.js:698
[Hook] Append Object {0: "</div>"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_06000205080100060601"} phoxy.js:698
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Disappeared Object {0: "#shGV3vgTeA", 1: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Defer Object {0: function, 1: 500} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Defer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Fancy Object {0: "menu", 1: Object, 2: function, 3: true} phoxy.js:689
phoxy.Fancy ["menu", Object, function, true] phoxy.js:202
[Hook] Config Object {} phoxy.js:689
[Hook] Render Object {0: "ejs/menu", 1: undefined, 2: Object, 3: true} phoxy.js:689
phoxy.Render ["ejs/menu", undefined, Object, true] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "<div class='container'>↵"} phoxy.js:698
[Hook] Append Object {0: "  <nav class="navbar navbar-default" role="menu">↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "    <div class="navbar-header">    ↵"} phoxy.js:698
[Hook] Append Object {0: "      <a class="navbar-brand " href="#" style='color: #666;font-size: 1.5em;'>↵"} phoxy.js:698
[Hook] Append Object {0: "        <span style='display: inline-block; height: 100%; vertical-align: middle;'></span>↵"} phoxy.js:698
[Hook] Append Object {0: "        <img id='phoxy_ajax_active' src='res/ajax.…inline; float: left; vertical-align:  ddle;'/> ↵"} phoxy.js:698
[Hook] Append Object {0: "        DawnGate↵"} phoxy.js:698
[Hook] Append Object {0: "      </a>↵"} phoxy.js:698
[Hook] Append Object {0: "    </div>↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "    <ul class="nav navbar-nav">↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='forum'>Фopym</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='#!chronicles'>Xpoники</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='#!champs'>Гepoи</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='#!items'>Пpeдmeты</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='#!constructor'>Кoнcтpyктop</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "      <li>↵"} phoxy.js:698
[Hook] Append Object {0: "        <a href='#!tournament'>Турнир</a>↵"} phoxy.js:698
[Hook] Append Object {0: "      </li>↵"} phoxy.js:698
[Hook] Append Object {0: "    </ul>↵"} phoxy.js:698
[Hook] Append Object {0: "  </nav>↵"} phoxy.js:698
[Hook] Append Object {0: "</div>"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_03000007000000090505"} phoxy.js:698
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Load Object {} phoxy.js:689
[Hook] ApiRequest Object {0: ""} phoxy.js:689
[Hook] ApiRequest Object {0: "", 1: undefined} phoxy.js:689
[Hook] AJAX Object {0: "", 1: function, 2: Array[1]} phoxy.js:689
phoxy.AJAX ["", function, Array[1]] phoxy.js:471
[Hook] Config Object {} phoxy.js:689
[Hook] ApiAnswer Object {0: Object, 1: undefined} phoxy.js:689
[Hook] ScriptsLoaded Object {0: Object, 1: undefined} phoxy.js:689
[Hook] PrepareCanvas Object {0: "<render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] Config Object {} phoxy.js:689
[Hook] ForwardDownload Object {0: "ejs/welcome.ejs", 1: function} phoxy.js:689
[Hook] Render Object {0: "ejs/welcome", 1: "ghcu0rSNf5", 2: undefined} phoxy.js:689
phoxy.Render ["ejs/welcome", "ghcu0rSNf5", Object] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "<p>Сейчас мы колдуем над переводом клиента, сайтом…усскоязычного комьюнити - огроменный  лкам.</p>↵"} phoxy.js:698
[Hook] DeferRender Object {0: "news/GetList", 1: undefined, 2: function, 3: undefined} phoxy.js:689
phoxy.DeferRender ["news/GetList", undefined, function, undefined] phoxy.js:128
[Hook] PrepareCanvas Object {0: "<defer_render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] RenderReplace Object {0: "#pPBW8RNsAg", 1: "news/GetList", 2: undefined, 3: function} phoxy.js:689
[Hook] __REFACTOR_RenderPrototype Object {0: "#pPBW8RNsAg", 1: "news/GetList", 2: undefined, 3: function, 4:  nction} phoxy.js:689
[Hook] Appeared Object {0: "#pPBW8RNsAg", 1: function, 2: undefined, 3: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Append Object {0: "<defer_render id="pPBW8RNsAg"></defer_render>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_08040504010605020703"} phoxy.js:698
[Hook] Disappeared Object {0: "#ghcu0rSNf5", 1: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Defer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Fancy Object {0: "news/GetList", 1: undefined, 2: function, 3: true} phoxy.js:689
phoxy.Fancy ["news/GetList", undefined, function, true] phoxy.js:202
[Hook] AJAX Object {0: "news/GetList", 1: function} phoxy.js:689
phoxy.AJAX ["news/GetList", function] phoxy.js:471
[Hook] Config Object {} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] DDefer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Defer Object {0: function, 1: undefined} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] ApiAnswer Object {0: Object, 1: function} phoxy.js:689
[Hook] ScriptsLoaded Object {0: Object, 1: function} phoxy.js:689
[Hook] Fancy Object {0: Object, 1: undefined, 2: function, 3: true} phoxy.js:689
phoxy.Fancy [Object, undefined, function, true] phoxy.js:202
[Hook] ApiAnswer Object {0: Object, 1: function} phoxy.js:689
[Hook] ScriptsLoaded Object {0: Object, 1: function} phoxy.js:689
[Hook] Fancy Object {0: "news/entry", 1: Object, 2: function, 3: true} phoxy.js:689
phoxy.Fancy ["news/entry", Object, function, true] phoxy.js:202
[Hook] Config Object {} phoxy.js:689
[Hook] Render Object {0: "ejs/news/entry", 1: undefined, 2: Object, 3: true} phoxy.js:689
phoxy.Render ["ejs/news/entry", undefined, Object, true] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  "} phoxy.js:698
[Hook] DeferRender Object {0: "news/preview", 1: Object, 2: function, 3: undefined} phoxy.js:689
phoxy.DeferRender ["news/preview", Object, function, undefined] phoxy.js:128
[Hook] PrepareCanvas Object {0: "<defer_render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] RenderReplace Object {0: "#2idd0ToDiJ", 1: "news/preview", 2: Object, 3: function} phoxy.js:689
[Hook] __REFACTOR_RenderPrototype Object {0: "#2idd0ToDiJ", 1: "news/preview", 2: Object, 3: function, 4: function} phoxy.js:689
[Hook] Appeared Object {0: "#2idd0ToDiJ", 1: function, 2: undefined, 3: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Append Object {0: "<defer_render id="2idd0ToDiJ"></defer_render>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  "} phoxy.js:698
[Hook] DeferRender Object {0: "news/preview", 1: Object, 2: function, 3: undefined} phoxy.js:689
phoxy.DeferRender ["news/preview", Object, function, undefined] phoxy.js:128
[Hook] PrepareCanvas Object {0: "<defer_render>"} phoxy.js:689
[Hook] GenerateUniqueID Object {} phoxy.js:689
[Hook] RenderReplace Object {0: "#uoGhQaSf6X", 1: "news/preview", 2: Object, 3: function} phoxy.js:689
[Hook] __REFACTOR_RenderPrototype Object {0: "#uoGhQaSf6X", 1: "news/preview", 2: Object, 3: function, 4: function} phoxy.js:689
[Hook] Appeared Object {0: "#uoGhQaSf6X", 1: function, 2: undefined, 3: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] Append Object {0: "<defer_render id="uoGhQaSf6X"></defer_render>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_06050600020503030401"} phoxy.js:698
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
[Hook] WaitFor Object {0: function, 1: function, 2: undefined} phoxy.js:689
[Hook] DDefer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function, 1: -1} phoxy.js:689
[Hook] Defer Object {0: function} phoxy.js:689
Uncaught TypeError: Illegal constructor phoxy.js:622
[Hook] Fancy Object {0: "news/preview", 1: Object, 2: function, 3: true} phoxy.js:689
phoxy.Fancy ["news/preview", Object, function, true] phoxy.js:202
[Hook] Config Object {} phoxy.js:689
[Hook] Render Object {0: "ejs/news/preview", 1: undefined, 2: Object, 3: true} phoxy.js:689
phoxy.Render ["ejs/news/preview", undefined, Object, true] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "<div class='news-block preview'>↵"} phoxy.js:698
[Hook] Append Object {0: "  <span>↵"} phoxy.js:698
[Hook] Append Object {0: "    <a href='#!news/"} phoxy.js:698
[Hook] Append Object {0: "5"} phoxy.js:698
[Hook] Append Object {0: "/"} phoxy.js:698
[Hook] Append Object {0: "%D0%9F%D0%B5%D1%80%D0%B5%D0%B2%D0%BE%D0%B4%20%D0%B8%D0%B3%D1%80%D1%8B"} phoxy.js:698
[Hook] Append Object {0: "'>↵"} phoxy.js:698
[Hook] Append Object {0: "      <h3>"} phoxy.js:698
[Hook] Append Object {0: "Перевод игры"} phoxy.js:698
[Hook] Append Object {0: "</h3>↵"} phoxy.js:698
[Hook] Append Object {0: "    </a>↵"} phoxy.js:698
[Hook] Append Object {0: "    <span data-mark='author'>"} phoxy.js:698
[Hook] Append Object {0: "Enelar"} phoxy.js:698
[Hook] Append Object {0: "</span>↵"} phoxy.js:698
[Hook] Append Object {0: "  </span>↵"} phoxy.js:698
[Hook] Append Object {0: "  <div data-mark='body'>↵"} phoxy.js:698
[Hook] Append Object {0: "    "} phoxy.js:698
[Hook] Append Object {0: "<img src='/res/news/5.png'></img>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  </div>↵"} phoxy.js:698
[Hook] Append Object {0: "</div>"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_02020100090203030802"} phoxy.js:698
[Hook] Fancy Object {0: "news/preview", 1: Object, 2: function, 3: true} phoxy.js:689
phoxy.Fancy ["news/preview", Object, function, true] phoxy.js:202
[Hook] Config Object {} phoxy.js:689
[Hook] Render Object {0: "ejs/news/preview", 1: undefined, 2: Object, 3: true} phoxy.js:689
phoxy.Render ["ejs/news/preview", undefined, Object, true] phoxy.js:181
[Hook] DrawTo Object {0: Array[0]} phoxy.js:698
[Hook] Append Object {0: "<div class='news-block preview'>↵"} phoxy.js:698
[Hook] Append Object {0: "  <span>↵"} phoxy.js:698
[Hook] Append Object {0: "    <a href='#!news/"} phoxy.js:698
[Hook] Append Object {0: "2"} phoxy.js:698
[Hook] Append Object {0: "/"} phoxy.js:698
[Hook] Append Object {0: "Patch%2303.07.14%20(%D0%9D%D0%BE%D0%B2%D1%8B%D0%B9%20%D0%B3%D0%B5%D1%80%D0%BE%D0%B9%20-%20Basko)"} phoxy.js:698
[Hook] Append Object {0: "'>↵"} phoxy.js:698
[Hook] Append Object {0: "      <h3>"} phoxy.js:698
[Hook] Append Object {0: "Patch#03.07.14 (Новый герой - Basko)"} phoxy.js:698
[Hook] Append Object {0: "</h3>↵"} phoxy.js:698
[Hook] Append Object {0: "    </a>↵"} phoxy.js:698
[Hook] Append Object {0: "    <span data-mark='author'>"} phoxy.js:698
[Hook] Append Object {0: "EvilDeadSanta"} phoxy.js:698
[Hook] Append Object {0: "</span>↵"} phoxy.js:698
[Hook] Append Object {0: "  </span>↵"} phoxy.js:698
[Hook] Append Object {0: "  <div data-mark='body'>↵"} phoxy.js:698
[Hook] Append Object {0: "    "} phoxy.js:698
[Hook] Append Object {0: "<img src='/res/news/2.jpg'></img><br /> ажные изм…le-just-important">сильный нерф</b>.<br /></div>"} phoxy.js:698
[Hook] Append Object {0: "↵"} phoxy.js:698
[Hook] Append Object {0: "  </div>↵"} phoxy.js:698
[Hook] Append Object {0: "</div>"} phoxy.js:698
[Hook] Render Object {} phoxy.js:698
[Hook] RenderCompleted Object {0: "EJS_ANCOR_09010909090105020209"} 
```