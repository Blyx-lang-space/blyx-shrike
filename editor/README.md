# Blyx Shrike

Combine lexical and semantic search results by rank, then walk the merged list in a deterministic order.

This extension includes the Blyx Shrike 0.1.0 source, a runnable example and completions for its public functions. It uses the Blyx Language extension for syntax highlighting and execution.

## Run in the editor

1. Open an empty file named `shrike-demo.blyx`.
2. Type `blyx-shrike-demo` and select **Shrike — runnable example**. You can also use **Snippets: Fill File with Snippet**.
3. Choose **Blyx: Run File** from the command palette. Change an argument near the end of `fn main()` to try another input.

Expected output

```text
17
83
```

## Use Shrike in a project

Extract the starter into a new folder. It contains `main.blyx`, the licensed framework source in `vendor/shrike`, and a VS Code task. With the Blyx 0.2.1 compiler and host toolchain installed, run `blyxc native-run main.blyx` from that folder. Type `blyx-shrike-` in a Blyx file to see the framework completions. [Download the starter ZIP](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-shrike-starter-0.1.0.zip)

[API and input requirements](https://www.blyx-lang.space/packages/shrike) · [Framework source](https://github.com/Rahulchaube1/blyx-shrike/tree/facb71a12c9ad3b44e239f8527bcb314e8aa4f25) · [Report an issue](https://github.com/Rahulchaube1/blyx-shrike/issues)

[GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) · [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube)
