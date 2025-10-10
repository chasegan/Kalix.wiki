# So what do I want?

- Functions to evaluate scalar values which can be used in the model in place of timeseries data
- Functions are calculated on a daily basis, and not more! The value used should be the value recorded.
- Functions allow users to create and evaluate local variables. This is a huge step up from Source for readability. The final expression (like in rust) is the return value of the function. This actually solves of long expression paths, because the modeller can effectively give a local name to the value.

```rust
flow1 = nodes.mynode1.dsflow;
flow2 = nodes.mynode2.dsflow;
flow1 + flow2
```

- Loops. I guess a while loop can do anything. That can get added later.