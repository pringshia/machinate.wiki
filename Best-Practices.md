Helper methods?

```
UsersList: scheme.Async()
// scheme.Async() expands to ["Loaded", "Loading", "Error", "Unknown"]

<States for="UsersList"
   Loaded={({data}) => <div className="success">{data}</div>}
   Loading={({TransitionAsync}) => <Async onSuccess="Loaded" onError="Error" promise={Promise} />}
   Error={({data}) => <div className="error">{data}</div>}
   Unknown={({Transition} => <Transition to="Loading" />}
/>
```
