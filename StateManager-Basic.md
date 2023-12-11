# StateManager - Basic

`StateManager` is base and origin, for all actions, and optimizations.
Contains all `state` objects and get access for keeping data between pages.

Example simple StateManager:

```ts
class Posts extends StateManager {
    public posts = state<IPost>()
        .api('/api/posts')
        .many()

    constructor() {
        super('Posts')
        this.manage()
    }
}
```

This class keep `posts` who's fetch data[] (many) from API