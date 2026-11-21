## Fuse two ranked result lists

Supply two ranked vectors of nonnegative integer IDs up to 2^53−1 and an offset from 0 to 1,000,000. The first occurrence in each list contributes 1/(offset + one-based position). Missing IDs contribute zero. Equal scores use ascending ID. Start the cursor at −1. Each next-result call can take quadratic time in the combined shortlist length; use this version with small candidate sets.

1. Open an empty file named `shrike-demo.blyx`.
2. Type `blyx-shrike-demo` and select **Shrike — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
17
83
```

[Work through the example in the browser](https://www.blyx-lang.space/play?example=package-shrike)
