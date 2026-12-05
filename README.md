<img src="assets/logo.png" width="112" height="112" alt="A cobalt barn swallow turns in flight with twin tail streamers trailing.">

# Swallow

Validate an exported payload's declared spans and checksum, then locate a byte. This Blyx workflow framework is part of the validation and configuration collection.

A valid byte offset can point into the wrong serialized record if lengths have drifted. Verify the table and payload before interpreting the offset. [IETF RFC 1950, Adler-32](https://www.rfc-editor.org/rfc/rfc1950)

<!-- blyx-repository-traffic -->
[![GitHub views, clones, stars and forks for blyx-swallow](https://raw.githubusercontent.com/Rahulchaube1/blyxxxx/refs/heads/codex/github-traffic/cards/blyx-swallow.svg)](https://github.com/Rahulchaube1/blyxxxx/blob/codex/github-traffic/README.md#blyx-swallow)

## Editor extension

Install **RahulChaube.blyx-swallow** to run the worked example and use the framework’s function completions in a Blyx file. Open an empty `.blyx` file, enter `blyx-swallow-demo`, then choose **Blyx: Run File**. [Editor downloads](https://www.blyx-lang.space/packages/swallow#editor) · [Download the extension](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-swallow-0.1.0.vsix) · [Starter with framework source](https://github.com/Rahulchaube1/blyxxxx/releases/download/framework-editors-v0.1.0/blyx-swallow-starter-0.1.0.zip)

## Install and run

Install [Blyx 0.2.1](https://www.blyx-lang.space/download) with a Rust toolchain and host linker for native builds.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-swallow.git
cd blyx-swallow
blyxc native-run example.blyx
blyxc native-run tests.blyx
```

[Run the editable browser example](https://www.blyx-lang.space/play?example=package-swallow) · [Package page](https://www.blyx-lang.space/packages/swallow) · [Handbook](https://doc.blyx-lang.space/guide/swallow)

## Import the module

Run this in the directory containing your application's entry file.

```sh
git clone --depth 1 --branch v0.1.0 https://github.com/Rahulchaube1/blyx-swallow.git vendor/swallow
```

```blyx
use vendor::swallow::swallow;

fn main() {
    let lengths = [1, 1];
    let payload = [65, 66];
    let offset = 1.0;
    let checksum = 12976260.0;
    let result = swallow_inspect(lengths, payload, offset, checksum);
    if len(result) == 0 { println!("invalid"); return; }
    let mut i = 0;
    while i < len(result) {
        println!(at(result, i));
        i += 1;
    }
}
```

Expected output

```text
1
12976260
1
0
```

## API

`swallow_inspect(lengths, payload, offset, checksum)`

Returns [checksum matches, actual Adler-32, record index, in-record offset]. The sum of payload lengths must equal the byte count. Use a verified cryptographic signature when authenticity is required. Invalid arguments and nonfinite results return an empty vector. Integers carried in numeric vectors use the exact range from −(2^53−1) to 2^53−1.

| Argument | Domain |
| --- | --- |
| lengths | Vector of values, each a nonnegative exact integer |
| payload | Vector of values, each a whole byte in [0,255] |
| offset | A nonnegative exact integer |
| checksum | A nonnegative exact integer |

## Run the command-line project

Run the example with your own numbers. Vector arguments accept up to 16 comma-separated entries; use `[]` for an empty vector. The imported API accepts longer vectors. Invalid arguments return a nonzero exit status.

```sh
blyxc native-run project.blyx -- "1,1" "65,66" 1 12976260
```

## Libraries

- [RecordSpan](https://github.com/Rahulchaube1/blyx-recordspan/tree/v0.1.0) — Locate the nonempty length-prefixed record containing a byte offset.
- [AdlerBytes](https://github.com/Rahulchaube1/blyx-adlerbytes/tree/v0.1.0) — Compute the RFC 1950 Adler-32 checksum over a sequence of bytes.

This release includes identical copies of both library modules so a tagged clone can build offline.

## Verification and contributions

The regression suite in [tests.blyx](tests.blyx) checks the example, boundary cases and invalid inputs. Include a short reproducer and your compiler version in [an issue](https://github.com/Rahulchaube1/blyx-swallow/issues). The source is dual-licensed under [MIT](LICENSE-MIT) or [Apache-2.0](LICENSE-APACHE). The [artwork notice](assets/NOTICE.txt) records credits for earlier editions.

## Connect with Rahul Chaube

[Portfolio](https://www.rahulchaube1.com/) · [GitHub](https://github.com/Rahulchaube1) · [LinkedIn](https://www.linkedin.com/in/rahulchaube1) · [Hugging Face](https://huggingface.co/oncody) · [X](https://x.com/RahulChaube_) · [EverestQ](https://www.everestqai.com/) · [Contact](https://www.rahulchaube1.com/contact)

[Blyx website](https://www.blyx-lang.space/) · [BlyxTorch](https://www.blyx-lang.space/packages/blyxtorch) · [Handbook](https://doc.blyx-lang.space/) · [Community](https://www.blyx-lang.space/community)

Support Rahul’s open-source work through [GitHub Sponsors](https://github.com/sponsors/Rahulchaube1) or [Buy Me a Coffee](https://buymeacoffee.com/rahulchaube).

<!-- blyx-installation-check -->
## Check the installation

After extracting the Nest archive, run this command from the directory containing `vendor/`. The check uses the Blyx 0.2.3 general native toolchain.

```sh
blyxc native-run vendor/swallow/verify_install.blyx
```

On success it prints `swallow: installation checks passed` and exits with status 0. A failure prints its check number and description on standard error and exits with status 1. The cases exercise the installed implementation with its reference inputs and edge cases.

To call the 8 checks from your own Blyx test program, import `vendor::swallow::verification` and call `swallow_verify_install()`. The function returns zero on success or the first failed check number. Pass the number to `swallow_check_name(code)` to retrieve the description.

The [Blyx framework editor source](https://github.com/Rahulchaube1/blyxxxx/tree/framework-editors-2026.12/editors/frameworks) also documents the editor editions.

<!-- /blyx-installation-check -->

<!-- blyx-batch-api -->
## Batch records

Import `vendor::swallow::batch` and call `swallow_batch_record(row)` to apply `swallow_inspect` to one tab-separated record. The columns, in order, are `lengths`, `payload`, `offset`, `checksum`. Numeric vector fields use comma-separated finite numbers or `[]`. The result starts with zero followed by the operation's numeric output. Boolean decisions use 1 and 0. A positive first value gives the one-based index of a malformed field. Status −1 identifies the wrong column count and −2 an empty vector result from the domain operation.

To process a UTF-8 file, run `blyxc native-run vendor/swallow/batch_cli.blyx -- vendor/swallow/batch_sample.tsv` from the extracted Nest package. The first line must match `swallow_batch_header()`. Every following physical line produces its line number, status and any output fields. The command continues past rejected rows, then exits with 0 for success, 1 for row errors, or 2 for an incorrect header or missing file. It reads one file into memory.

<!-- blyx-window-api -->
## Read named TSV columns

The batch command also accepts a wider table with the required columns in any order. For this operation include `lengths, payload, offset, checksum`. Extra fields such as a trace identifier are ignored. Missing or repeated required column names reject the header. A row with a different physical field count receives status −1, and subsequent rows still run. Field-specific errors use the original operation's parameter order.

For imports, call `swallow_bind_columns(header)` once and pass the result to `swallow_bound_record(binding, row)` from `vendor::swallow::window`. An empty binding signals an invalid header. Run `blyxc native-run vendor/swallow/batch_cli.blyx -- vendor/swallow/window_sample.tsv` to try a reordered export.

## Import UTF-8 spreadsheet exports

The TSV reader now accepts a UTF-8 byte order mark at the start of the header, including spreadsheet exports with reordered columns. Column names and row data retain their original contents.
