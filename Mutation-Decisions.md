The model layer is taking an interesting approach to mutations.

Whenever a _write_ is made, all currently loaded models are updated with the results of that write. In other words, models behave as if they're mutable and a write to a model doesn't require a subsequent read to get at the new data.

Queries might? also update to reflect the results of the write. E.g., 

```typescript
const foos = await Foo.queryAll().whereName(P::equals('bar')).gen();
foos.forEach(f => console.log(f.name));
// outputs `bar`
commit(FooMutator.updateForObject(foo[0]).setName('not_bar').changeset, [persistLog]);
foos.forEach(f => console.log(f.name));
// outputs ``
```

Meh... maybe.

---

so why take such a vast departure from how this has been done everywhere else? And seemingly why embrace the "evil" of mutation?
Some background here:
https://tantaman.com/2021-12-16-Missing-Mutation-Primitives/

and here:
https://tantaman.com/2021-12-17-Object-Identity/

and more in that it allows the current application that has loaded data to be truly reactive to changes, allows us to "persist" as quick as we want as actual disk writes take place out-of-band, doesn't require creating a new observation and caching layer atop the DB -- we're doing that via plain old objects in memory anyhow.

What's bad about this approach?

Well mutable structures of course, so a lot is riding on "missing mutation primitives" solving the problems generally introduced by mutation.

If we ever need to receive distributed updates in which case we need to observe the DB anyhow? (not 100% true as there are other routes for this). This should be an uncommon use-case although it is becoming increasingly more common in the space of collaborative editing and CRDTs.