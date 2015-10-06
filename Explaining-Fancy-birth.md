# Disclaimer
Mature project using complex 5-7 level deep cascades. If we count decoration chains, then it could be up to 15. And this is regular situation with phoxy. But how you could debug that hell?
If you just split big design page into small chunks, then everything is easy. You got fatal error, last line in your console log showing where and why. But what if you have strong business logic, and you making forks. If user logged in? If he allowed to see that? If he should see edit button? And so on.
And you got that annoying but, which appear only when certain 'IF' accrued. And of course in right moon phase only. How you could read humble log, and guessing whats happened, without getting view of each internal phoxy state? Or how you could read rich log, with thousands of `DeferRender`, `DeferRenderDataPrepare` driving-me-crazy functons names? How fast you will loose your mind?

That the challenge ive faced one day. I understood that reading logs of simple, but energetic 5-min user session is unreal. That's why i made mnemonic function names. Sorry if they confusing you.

# Understand mnemonic rule
Each design render illustrated as child birth that were destined to born. Once god imagined it(by calling `Fancy`), it become inevitably. Once his life purpose is choosed there starts birth sequence. It begin with 'destiny' stage, continues(or skips) with 'oracle/religion' stage, and ends up with 'expression' stage. After that birth is done, and other life-events its no more fit in this mnemonic rule. So, again, when design is rendered into string and 'about to be injected into dom', it already means that child is birth. Its easy to remember: we will find his place in this world after he born.
(Btw, moment when place were found/dom elements injected often referenced as "i am ready" snippet stage)

# Fancy stage (phoxy.Fancy)
Fancy is universal method that used to solve all kind of tasks in phoxy, that somehow connected with EJS. If you see any design, you could be sure - Fancy used for this. Fancy its entry point for design.
It create "birth incubator"(`phoxy._.birth` object), resolve what we should do next(`Decision`).
There design parameter(which could url, when we using `CascadeRequest`) called "will". Because it has ultimate power on future. No matter what said server, or data object, or anything else, "will" always stronger.
And data renamed into "spirit"(in case of Request we have no spirit, it would be extracted from server answer). Because similar entities(such as humans) differs by spirit, even if they looks like the same(messages, news, profiles). 

# Destiny stage (phoxy._.birth.Decision)
When god imagined child, its a `Fate(design, object)` that it would be born. When his spirit wasn't formed(should be requested from server) we still has `Hope(design, url)` that it could be born healthy. But when he has no spirit at all, its matter of `Fortune(url)`.

## Fate (design rendering)
If fate were with valid ejs string. then it immediately ends with `Conceive`. But if we still dont know what to render, it could invoke `Vision`(invalid make, fallback to callback invoke, child wouldn't born) when ejs is `undefined`. Or it could wait for DNA `Mutation`(ejs were functor), until its clear what's destened to be born.

## Hope (design rendering with missing data for it)
Hope has simplest function at that stage. It should download data, and reschedule destiny calculation.
If data could be generated locally, it would be done(data is functor) with `Pray`(mnemonic: you perform actions), but if data is missing and could be received from server(data is string), then it would receive with `Desire`(mnemonic: you doing nothing, universe helps you).

After data is received, `DataLoadedCallback` is invoked, and then `Decision` rescheduled. That's end of the hope.

## Fortune (server request for design and data)
Obliviously, if you hadn't will, you have no chance at all. Thats why it ends with `Vision`. Child wasn't born.
If you has 'packed' soul(prepared object), then its `Presage(object)` what exactly would happen.
And lastly, if you have only 'name'(url for ajax request), then its `Prophecy(string)` of future(which in turn become presage).

# Oracle/Religion stage (supplement of missing)
Understand it not as fact, but 'what we do'. Or what we send to mortal one.

## Vision (cancellation of birth)
Weakest in that stage. If something went wrong(but with no fatal errors!), and birth couldn't happened, then we say, that somebody had `Vision`. There we just execute `Fancy` callback. Useful for resolving design on conditions and more.

## Prophecy (request data+design from server)
His name were spoken, that's how `Prophecy` sounds. Prophecy continues with `Plea`, where we asking for more details. And when we get whole picture, we could call(literally) it `Presage`.

## Presage (born from packed soul)
We saw picture, which `Presage` what would happened. We know exactly how it looks like. Presage tells people what would happen in future.
Exactly what happens on this stage, phoxy satisfy every unnecessary for birth keywoard with `Boon`, and then reschedule `Decision`, with known design and data keywords, received from object.

# Expression stage (physical world doings)
## Pray (generate data with functor)
Thats easy. It supplied with functor and callback. We execute functor, and wait until it reports of finish.
Its like praying, we begin praying, and wait until it give a result.

## Mutation (choose design from function)
Before child could be born we should know how exactly it looks like. But it could change form. In case of mutation. When you supply `Fancy` with design functor, you always could change your mind, and switch design.

When mutation made it choice, `Desicion` is recheduled. (Design could be functor again. If you not afraid of endless loops).

## Conceive (actual action for birth)
At that stage everything is ready for ENJS invoke. And we just do it. Future such determined so it just happens. `Render` making actual low level work, and reports into `RenderedCallback`, which reports into `this.callback`, and then birth is done. It reports into phoxy. End of story.

# Utils
## Desire (request server, and invoke callback)
`Desire` sounds as `Plea` in ears of god. Thats why it becomes true. And after it fullfilled, desirous get noticed. And he will be happy.

## Plea (request server, process request, invoke callback)
It makes actual low level AJAX, and then process each word with `Boon`. In case we met server error or anything similar important. For example scripts.

## Boon (process keywords)
`Boon` making simple task. It removes keywords that could possibly breaks flow(such as `design`). And then process other remain. When everything done it reports to target person.(Mnemonic: give boon).

# Execution example

## Example 1
```js
// We executed phoxy.Fancy with "main/body" and {} which mean we want render without data
phoxy.birth main/body
render.js:145 Object {}
// We making decision
render.js:147 Decision ["main/body", Object, function]
// Since we have both design and date, its a Fate to be born.
render.js:147 Fate ["main/body", Object]
// So we just doing Conveive, and its done
render.js:147 Conceive ["main/body", Object]
// Keyword Design or Request means that EJS snipped executed Cascade.
// It this case there was __this.CascadeDesign('main/head', {})
render.js:147 Design main/head Object {}
```

## Example 2
```js
// We executed Fancy with one parameter "utils/upload", which mean we want request server
phoxy.birth utils/upload
render.js:145 undefined
// We making decision, since we have no spirit, its fortune(why fortune? what if server offline?)
render.js:147 Decision ["utils/upload", undefined, function]
// Because we know only name its Prophecy
render.js:147 Fortune ["utils/upload"]
// And each Prophecy ends up with Plea, because people struggle, they want that child
render.js:147 Prophecy ["utils/upload"]
// And each Plea ends with Boon
render.js:147 Plea ["utils/upload", function]
render.js:147 Boon [Object, function]
// After plea was fullfiled prophecy become presage. Which has its own boon
render.js:147 Presage [Object]
// And when everything good happened, its decision again
render.js:147 Boon [Object, function]
// Now we have both design and data (that were returned from server)
render.js:147 Decision ["upload/input", Object, function]
// And its fate to be born. Ofcourse
render.js:147 Fate ["upload/input", Object]
// We do conceive and its done.
render.js:147 Conceive ["upload/input", Object]
render.js:147 Design upload/result.feed Object {}
```

## Example 3
```js
// We executed Fancy with one parameter "status", which mean we want request server
phoxy.birth status
render.js:145 undefined
// Because we know only name, its fortune, that become prophecy, and then after presage we making decision
render.js:147 Decision ["status", undefined, function]
render.js:147 Fortune ["status"]
render.js:147 Prophecy ["status"]
render.js:147 Plea ["status", function]
render.js:147 Boon [Object, function]
render.js:147 Presage [Object]
render.js:147 Boon [Object, function]
// Meanwhile conceive happened interesting things
render.js:147 Decision ["status/init", Object, function]
render.js:147 Fate ["status/init", Object]
render.js:147 Conceive ["status/init", Object]
// Snippet requested draw of fourth progress bars with different data
render.js:147 Design status/progress Object {name: "Done tasks", state: Object}
render.js:147 Design status/progress Object {name: "Search object on map", state: Array[2]}
render.js:147 Design status/progress Object {name: "Search path through object", state: Object}
render.js:147 Design status/progress Object {name: "Collect information about path", state: Object}
// And after cascade ready, he want function Update to be executed
render.js:147 DeferCascade Update()
{
  if (!__this.first().is(':visible'))
    return;

  phoxy.AJAX(['status', (new Date).getTime()], function(r)
  {
    __this.first().find('.progress').each(function()
    {
      v…
```

Each progress bar log similar, and looks like:
```js
phoxy.birth status/progress
render.js:145 Object {name: "Done tasks", state: Object}
render.js:147 Decision ["status/progress", Object, function]
render.js:147 Fate ["status/progress", Object]
render.js:147 Conceive ["status/progress", Object]
```

And complete log(with collapsed birth groups):
```js
internal.js:43 DEBUG phoxy.Fancy ["status", undefined, function, true]
internal.js:43 DEBUG phoxy.Fancy ["utils/upload", undefined, function, true]
// There was actual Conceive
internal.js:43 DEBUG phoxy.DeferRender ["status/progress", Object, function, undefined]
internal.js:43 DEBUG phoxy.DeferRender ["status/progress", Object, function, undefined]
internal.js:43 DEBUG phoxy.DeferRender ["status/progress", Object, function, undefined]
internal.js:43 DEBUG phoxy.DeferRender ["status/progress", Object, function, undefined]
// Birth reported after it actually was executed. 
render.js:144 phoxy.birth status
// Queued cascade rendering began to render
internal.js:43 DEBUG phoxy.Fancy ["status/progress", Object, function, true]
internal.js:43 DEBUG phoxy.Fancy ["status/progress", Object, function, true]
internal.js:43 DEBUG phoxy.Fancy ["status/progress", Object, function, true]
internal.js:43 DEBUG phoxy.Fancy ["status/progress", Object, function, true]
render.js:144 phoxy.birth status/progress
render.js:144 phoxy.birth status/progress
render.js:144 phoxy.birth status/progress
render.js:144 phoxy.birth status/progress
// We get four birth, and now DeferCascade executed
```