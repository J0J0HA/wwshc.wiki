# How to: Cache
## Why and where caching is used
Caching is implemented to reduce load time when you reuse functions like `.groups_list()`.
It is in every function that returns a static value directly from wws, like `Agent.user_getBy*()`, `Agent.classes_list()` and so on.
If you want to edit information or request something that changes fastly, no caching is being used.
## How to work-around caching
There are two options of 'ignoring' cache:
`from wwhsc import Agent, SKIP, RESET`
`wws = Agent("https://wwschool.de/", "username", "password")`
`wws.users_list(**SKIP)  # Using **SKIP, the cache is ignored, bot the new result is not saved in the cache.`
`wws.users_list(**RESET) # Using **RESET, the cache is ignored and the new result is saved in the cache.`
## How to use caching yourself
If you want to use it in your own project, just copy the 'wwshc/utils/caching.py' into your own project and add at least a comment `# From github.com/J0J0HA` at the top of `caching.py`.
Then in you code:
`from caching import Cache, SKIP, RESET`
`cache = Cache()`
``
`@cache.cached()`
`def cached_func():`
`    time.sleep(10) # Simulate calculation`
`    return "hi "`
``
``
`if __name__ == "__main__":`
`    print(cached_func()) # takes 10sec time`
`    print(cached_func()) # prints directly`
`    print(cached_func(**RESET)) # takes 10sec time`
`    print(cached_func()) # prints directly`
`    print(cached_func("**SKIP)) # takes 10sec time`
`    print(cached_func()) # prints directly`
Just test it by yourself and you'll understand. If not, you can ask [here](https://github.com/J0J0HA/wwshc/discussions/new?category=q-a&title=Caching:%20)!