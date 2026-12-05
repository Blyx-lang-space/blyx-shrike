<img src="assets/logo.png" width="112" height="112" alt="A black-masked shrike turns its small hooked bill.">

# Blyx Shrike

Combine lexical and semantic search results by rank, then walk the merged list in a deterministic order.

A keyword ranker and an embedding ranker return scores on different scales. Reciprocal rank fusion combines each document’s position in the lists. It gives a developer an inspectable baseline before tuning a score calibration or training a reranker. [Cormack, Clarke and Buettcher, Reciprocal Rank Fusion](https://cormack.uwaterloo.ca/cormacksigir09-rrf.pdf)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-shrike](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-shrike.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-shrike)

## Editor extension

Install **RahulChaube.blyx-shrike** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-shrike-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/shrike#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-shrike-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-shrike-starter-0.1.0.zip)

## Install and run

Install the Blyx 0.2.1 compiler and a Rust toolchain with a host linker. Clone the versioned release, then run its small example and regression suite.

```sh
cargo install --locked --version 0.2.1 blyxc
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-shrike.git
cd blyx-shrike
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

Expected output from the small example

```text
17
83
```

## Merge two help-center searches

A literal-word search and a paraphrase search return different article IDs. The example prints the first three fused results. Article 21 wins because both rankers put it near the top.

```sh
blyxc native-run project.blyx
```

Project output

```text
1: 21
2: 18
3: 104
```

[Run the portable example in the browser](https://www.blyx-lang.space/play?example=package-shrike) · [Follow the handbook exercise](https://doc.blyx-lang.space/guide/shrike) · [Download the release](https://github.com/Rahulchaube1/blyx-shrike/releases/tag/v0.1.0)

## Use the framework in your own project

From the folder containing your entry file, clone the release into `vendor/shrike`.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-shrike.git vendor/shrike
```

```blyx
use vendor::shrike::shrike;

fn main() {
    let lexical = [41, 17, 83];
    let semantic = [17, 83, 99];
    let first = sh_next(lexical, semantic, 60.0, -1.0);
    let second = sh_next(lexical, semantic, 60.0, first);
    println!(first);
    println!(second);
}
```

Run `blyxc native-run main.blyx`.

Supply two ranked vectors of nonnegative integer IDs up to 2^53−1 and an offset from 0 to 1,000,000. The first occurrence in each list contributes 1/(offset + one-based position). Missing IDs contribute zero. Equal scores use ascending ID. Start the cursor at −1. Each next-result call can take quadratic time in the combined shortlist length; use this version with small candidate sets.

| API | Behavior |
| --- | --- |
| `sh_valid_inputs(left, right, offset)` | Validate every ID and the smoothing offset. |
| `sh_score(left, right, id, offset)` | Get the fused score of one document. Zero means absent and −1 means invalid input. |
| `sh_next(left, right, offset, previous)` | Get the next ID after a cursor, or −1 for exhaustion or invalid input. Each ID is returned once. |

## Contribute

When opening an issue, include the smallest reproducing Blyx input, the compiler version and the output you expected. [Source and issues](https://github.com/Rahulchaube1/blyx-shrike/issues) · [Blyx community](https://www.blyx-lang.space/community)

Dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE).

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/shrike/verify_install.blyx
```

On success it prints `shrike: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 11 checks from your own Blyx test program, import `vendor::shrike::verification` and call `shrike_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `shrike_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::shrike::batch` and call `shrike_batch_record(row)` to apply `sh_next` to one tab-separated record. The columns, in order, are `left`, `right`, `offset`, `previous`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/shrike/batch_cli.blyx -- vendor/shrike/batch_sample.tsv` from the extracted Nest package. The first line must match `shrike_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `left, right, offset, previous`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `shrike_bind_columns(header)` once and pass the result to `shrike_bound_record(binding, row)` from `vendor::shrike::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/shrike/batch_cli.blyx -- vendor/shrike/window_sample.tsv` to try a reordered export.

[Native demo, downloads and TSV file input](CLI.md)

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
