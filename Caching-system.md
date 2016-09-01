> phoxy ~1.4.6

One of the phoxy cory features - split data into pieces, and effectively cache it on client(ex: [localStorage](https://en.wikipedia.org/wiki/Web_storage)), 3rd proxy(ex: [CDN](https://en.wikipedia.org/wiki/Content_delivery_network)), and at server itself(ex: [reverse proxy](https://en.wikipedia.org/wiki/Reverse_proxy)).

Our assurance stands for: the lesser real load to server application, the faster whole project works. You may picture it as [super-seeding](https://en.wikipedia.org/wiki/Super-seeding) in bit-torrent protocol. Phoxy is not about p2p yet, but idea here - when one get similar information - it should be available for everyone.

For example you run social-network site. Each profile page have public and private data. What stranger can see depends on privacy settings between target and that user. Which could mislead us to state when we can't cache anything shared. Phoxy allows split that data in public(open to everyone) and private(overriding public), and significantly reduce page responsiveness. Why? Because we could render dummy public page from cache, while waiting for private data. Which in case of encounters can cause 0 server requests. (User not in my friend list, he is a stranger, no need to fetch private override).

# Levels

Phoxy caching system support any amount of caching scopes you want. By default it represents 3 scopes, which in language of phoxy named 'levels'.
* global - means shared, leading to 'Cache-control: public'
* session - means private, leading to 'Cache-control: private'
* local - means for this device only

Usually, in recommended bundle: application(ex: apache) - reverse proxy (ex: nginx) - 3rd proxy (ex: cdn) - client (ex: browser), you will get this:
* global - cache on nginx + cdn + browser
* session - cache on browser and maybe at nginx/cdn (if you're lucky)
* local - no action, application should handle it

**Advice**: using CDN with clouds will dramatically reduce cost of the cloud. Setup it to cache api requests too.

# What if multiple modules used cache
Directive could flash in anywhere. Any module you're using can have their own caching expectations. Phoxy always trying to set max satisfying cache timeout, but the more modules you using, probably the less caching timeout would be.

For example, if you requesting something from database, using *current* user identification, then obviously you can't cache that data as 'shared'. Because for each user this data should be different. And when you willing to return news feed in same time with 'last readed post' number, it will restrict public caching immediately after you tried to access user depend data.

Instead you should use 2 simultaneous request's (thanks HTTP/2.0 it's cheap). First one is news feed(got public cache), and second one last readed post(got private cache). Last one could be skipped if user not yet signed in.

# How does it work

Each scope collects directives at the run time. "10m", "1h", "1d5h10m" etc. Then resoling minimum possible cache in a set (ex: 10m), and use it at final command. It is safe to set cache expiration sooner than someone expected it to be, it will not break consistency, so you could completely ignore caching system commands. (But it will produce increased load on your server, ofc).

Then, at exit time, it apply latest directive. So there is not point to set directives at every method. Just set default timeout, make user-depend data reset that, and for long living data override default with increased values.

# "no" directive
no is a special keyword that causing phoxy completely ignore that scope. So even if some modules flagged several hours expiration, it will not apply at all. It useful for developing and in other, more advanced situations.

"no" could appear in several variation:
* string "no"
* array "no" => string "scope, scope"
* array "no" => array ["scope","scope"]
* array "scope" => "no"

It boils down to 2 situations
1. no => scopes
2. scopes => no

First one is recomendation: if no one directive will appear in this scope, then result will be "no". Second one is an order: even if someone dared to set directive, as result always will be "no".

Result no means cache won't be applied in that scope. First situation is recommended to remove ambiguous. CDN might have own assumptions about your data.

`string "no"` rewriting to array "no" => "global, session, local", so this is recomendation. If you want to disable caching use `[ 'cache' => ['global' => 'no', 'session' => 'no', 'local' => 'no']]`. Explicit declaration helps avoid human error in caching. (Which if occurs probably will last for a long time, until catched)

# How to set cache in your code

* `phoxy_conf`: `cache_global`, `cache_session`, `cache_local` to set default value
* `default_addons` to set per module or global defaults
* "cache" field in `protected returns` is always parsing. (To avoid that flag `phoxy::Load('module', true)`) 
* `phoxy::SetCacheTimeout(scope, timeout)` or `phoxy::SetCacheTimeoutTimestamp(scope, timestring)`
* `phoxy_return_worker::NewCache(array)` for more advanced use

# How to parse caching fields in result

Phoxy will append that to your regular answer:
```
// example
"cache" =>
[
  "global" => "1d",
  "no" => ["session", "local"]
]
```

# Notes

* Cache timeout 0 or 1 second can soak simultaneous browser requests into single network request.  
* `"cache" => string` in protected result apply that timeout to 'global' scope. (Except string == 'no', read above)