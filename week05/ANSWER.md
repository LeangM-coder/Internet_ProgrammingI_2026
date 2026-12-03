# Week 5 answers

**1. Refreshing on /events/2**

In development the Vite dev server answered it. When a path isn't a real file, it sends back index.html, and then Vue Router reads the URL and shows the right page. A production server has to do the same thing: send index.html for any path that isn't a real file, instead of returning a 404. With nginx, for example, that is a `try_files` rule. Without it, the app works when you click links but breaks on refresh or when someone opens a link directly.

**2. Can a student still create an event?**

Yes. The guard only runs in the browser, so a student can skip it by sending a POST to the API directly (with curl, Postman, or fetch in the dev tools console). They could also just change their role in the session store from the console. The server has to check who is making the request and refuse POST /events unless they are an organiser. The guard only makes the UI nicer, it isn't real security.

**3. Why watch with immediate: true and not onMounted?**

When you go from /events/2 to /events/3, Vue Router reuses the same component instead of making a new one, so onMounted doesn't run again. The page would keep showing event 2 even though the URL says 3. The watch fires every time the id changes, and `immediate: true` makes it also run once on the first load.

**4. Why storeToRefs instead of const { events } = store?**

If you destructure the store directly, you only get a copy of the value at that moment. It's no longer connected to the store, so the template never updates when the events change. `storeToRefs` gives back refs that stay linked to the store's state and getters, so everything keeps updating. Actions like `fetchAll` are fine to destructure directly because they are just functions.