Helper methods?

```
UsersList: scheme.Async()
// scheme.Async() expands to ["Loaded", "Loading", "Error", "Unknown"]

<States for="UsersList"
   Loaded={({data}) => <div className="success">{data}</div>}
   Loading={({Async}) => (
      <Async promise={Promise}>
         <Async.Success to="Loaded" map={res => res.json()}>
         <Async.Error to="Error" map={err => err}>
      </Async>
   }
   Error={({message}) => <div className="error">{message}</div>}
   Unknown={({Transition} => <Transition to="Loading" />}
/>
```

```
<State when="UsersList.Loaded">
   {({data) => <div>Your username is {data.username}</div>}
</State>
```
