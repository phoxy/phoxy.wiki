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

