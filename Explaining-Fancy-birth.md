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

##