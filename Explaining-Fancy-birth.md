# Disclaimer
Mature project using complex 5-7 level deep cascades. If we count decoration chains, then it could be up to 15. And this is regular situation with phoxy. But how you could debug that hell?
If you just split big design page into small chunks, then everything is easy. You got fatal error, last line in your console log showing where and why. But what if you have strong business logic, and you making forks. If user logged in? If he allowed to see that? If he should see edit button? And so on.
And you got that annoying but, which appear only when certain 'IF' accrued. And of course in right moon phase only. How you could read humble log, and guessing whats happened, without getting view of each internal phoxy state? Or how you could read rich log, with thousands of `DeferRender`, `DeferRenderDataPrepare` driving-me-crazy functons names? How fast you will loose your mind?

That the challenge ive faced one day. I understood that reading logs of simple, but energetic 5-min user session is unreal. That's why i made mnemonic function names. Sorry if they confusing you.

# Understand mnemonic rule
Each design render illustrated as child birth that were destined to born. Once god imagined it(by calling `Fancy`), it become inevitably. Once his life purpose is choosed there starts birth sequence. It begin with 'oracle' stage, continues(or skips) with 'religion' stage, and ends up with 'expression' stage. After that birth is done, and other life-events its no more fit in this mnemonic rule. So, again, when design is rendered into string and 'about to be injected into dom', it already means that child is birth. Its easy to remember: we will find his place in this world after he born.
(Btw, moment when place were found/dom elements injected often referenced as "i am ready" snippet stage)

# Fancy stage
