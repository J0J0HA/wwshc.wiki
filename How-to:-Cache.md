# How to: Cache
## Why and where caching is used
Caching is implemented to reduce load time when you reuse functions like `.groups_list()`.
It is in every function that returns a static value directly from wws, like `Agent.user_getBy*()`, `Agent.classes_list()` and so on.
If you want to edit information or request something that changes fastly, no caching is being used.
## How to work-around caching
There are two options of 'ignoring' cache:  
![Code Example - SKIP and RESET](https://user-images.githubusercontent.com/80523427/157325540-640fcd6d-46f9-4ee7-b624-c9d01c8a464d.png)
## How to use caching yourself
If you want to use it in your own project, just copy the 'wwshc/utils/caching.py' into your own project and add at least a comment `# From github.com/J0J0HA` at the top of `caching.py`.
Then in your code:  
![Code Example - Caching implementation](https://user-images.githubusercontent.com/80523427/157325262-9694e4ef-635e-42e0-804e-f9cb84bca2d0.png)
   
Just test it by yourself and you'll understand. If not, you can ask [here](https://github.com/J0J0HA/wwshc/discussions/new?category=q-a&title=Caching:%20)!