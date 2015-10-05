# Overview
Phoxy standing about simplification and rationalization. While server side framework forcing developer to simplify data, browser side forcing to reuse that data. When you respect both those ideas, you unleash potential of caching subsystem. Every your project become cache-success, even before you thought about. When you work on cache optimisation a little, your project become offline-executable.

ENJS Cascade subsystem is about reusing same data in different places. This goal achieved by split design into small snippets, that would attached at any random point of page. Each single snipped require initialized data object OR url where that data could be downloaded. So when your design snipped is in close relation ship, you feed him with object. When its hard to provide whole information, you just say where it stored on the server. And with caching subsystem it works just like absolute path reference, without any headaches with global variables or closure mess.

# Split into snippets
Each snipped has it own context. (Read more about ENJS context). Each time you want find element (like button in the form), its a sign, that you probably should divide code into snippets. When you often access `__this.first()`, and rarely dig into childs, it means you doing well.

When you split one logical element (form) into two (inputs and button), your code breaks the link. You cant collect through inputs without ruining an encapsulation. For that cases feel free to use custom DOM events, or feed callback method in button snippet. As you wish. I prefer triggering events.

```html
<form>
  <input>
  <button>
<form>
```
Become
```html
<form>
  <input>
  <% __this.CascadeRender('button') %>
</form>
```

# Waiting for dependencies
Often, when you rely on your dependencies, its essential to sleep until them done. When you do your local snipped work, like adding events or triggers on elements that were designed here, its ok to wait until "i am ready"(with `__this.Defer`), and then lookup in `__this.first()` childs.

But thinks become harder, when you using cascades. You will discover, that immediately after "i am ready", cascade isn't resolved. Which in DOM tree means "empty `<defer_render>` element". Of course while it empty you cant use your jQuery mad skills, because such elements didn't exists yet. Corresponding design likely even didn't downloaded from server yet.

You probably could re-shedule your method, looking for elements that you looking for is appeared (and phoxy has that internal method in `phoxy._.time.Appeared` or `phoxy._.time.Disappeared`). But hey, doesn't it looks like bycicle? Because it is. When you could avoid that nasty technique, please do. And in that case you could. Just use `__this.DeferCascade` instead of just `Defer`. Then your callback would invoked not just when you think that you're ready("i am ready" moment), but when all your dependencies tree were successfully resolved, and now its your turn to workout.

# Decorating. Reusing design
Imagine you have data, that could be displayed in different ways. Table, graphic, summary. We know that it possible to reuse one network request in multiply designing places. But how about reusing one design document in all possible situation?

Its easy, because you always could change element after it appended in DOM. And because you know exact execution order of callbacks (first local Defer, then child Defer, then local DeferCascade, all in order they were queued in file), you always know runtime state. And you always expect them in right places. And if you dont, feel free to store them in closure variables.

What about going deeper. You want multilevel overload. Like change grand-grand child. Just because something at top level changed. Or you have code re-usage perfectionism. (Be serious, i use this feature in every third project. When you have near 40 ejs files, you probably would hungry too).

You get date? Showed as string? What about transform into link? Hook `click` event and add popup calendar? Post updated date into server on change? Recalculate depended page blocks?

Pure phoxy can't satisfy this dream. Well. You could recursive use snippets, adding functional like dress. But that bad decision. What if you could change order(for some reason)? Or exclude something depending on user permission? "Onion" solutions sound failure, right?

But don't be sad. Because [phoxy-snippets](https://github.com/phoxy/snippets) could. With `chain.ejs` snippet you could list all the overloads, in order you wish(and since its just object field, you always could change them. Its not hardcode anymore! Yayyy!). Chain would execute them in reverse order, just to make runtime onion we talked above. And then, when target design were rendered each "slice" callback will be executed in straight order. So, if you want your piece of magic, just do not forget register callback with `__this.chain(cb)`.

# Hook single dependence context
Sometimes you want get your dependency context. For example you want get reference to button in your form, you remember? Or something more complicated. Cross-level context mean powerfully, but always mean complexity. Probably you would never looking into this, instead you looking up for design functions. When you overloading each peace of data, that would be rendered in child table, or anything. Cross-level context commonly used as overloading.

Each cascade rendering method has optional callback parameter. (For design is third, and for request is second). This callback will be executed immideately after that particular cascade is resolved, and in top context of that cascade. Which means, by accessing `this` in callback, you access foreign context. 

```javascript
<form>
  <input>
<%
__this.CascadeDesign('button', {}, function()
{
  console.log("Form: ", __this.first());
  console.log("Button: ", this.first());
});
%>
</form>
```
(Hey, you knew that chain callback has cross-context? `__this` is your slice context and `this` is target design context. You're welcome.)

# Request server
Often you would require cascade that has at least partially data unknown. Lets start slow.
You know that you should render news feed, but you do not know ether data or design for it. You just know - it should be at home page. That easy. `__this.DeferRequest('news/feed')`. Will produce ajax request(`api/news/feed`), recieve both data and design, respect each other keyword(ex: `cache`, `script`), except `result` and `replace`. Those keywords tells phoxy where to render by default, and obviously should be ignored. Because we just said: render here. We know better - we require cascade in that exact place.

Hope you get it. Download data and commands, execute commands, and as result download design and script files, when everything ready, render design with data in exact place we asked about.

Now, imagine we know what should be rendered, but missing data. For example we do not satisfied with design provided with data by server. For instance we making admin console. We get user profile, but now we want overload it. Thats ok, just write `__this.DeferRender('admin/profile', 'user/profile')`. This will make ajax request `api/user/profile`, and render it with `ejs/admin/profile.ejs` snippet.