Helper methods?

```
UsersList: scheme.Async() // scheme.Async() expands to ["Loaded", "Loading", "Error", "Unknown"]

<States for="UsersList"
   Loaded={...}
   Loading={...}
   Error={...}
   Unknown={({TransitionAsync}) => <TransitionAsync with={Promise} />}
/>
```
