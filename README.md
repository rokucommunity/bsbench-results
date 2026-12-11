# bsbench-results

Raw benchmark results for [bsbench](https://github.com/rokucommunity/bsbench). The nightly job in bsbench adds files here; nothing else should. Browse the results at https://rokucommunity.github.io/bsbench/results.

Files are only ever added, never edited or deleted. The code that reads them lives in bsbench (`scripts/src/results/schema.ts`), and it stays able to read every old file.

## Layout

```
runs/
    2026/
        12/
            2026-12-03_roku-4850x_03af2548.json    one run of the suite on one device
catalog/
    700ea2a30d796d07.json                         benchmark names and source code, named by content hash
rollups/
    2025/                                         rolled-up data for a finished year (see below)
aliases.json                                      optional: renames that annotations can't express
legacy/                                           results from PR descriptions, before results were stored
```

### runs/

One file per device per run, named `<date>_<device>_<run id>.json`. `<device>` is the CI runner label for that device, e.g. `roku-4850x` or `roku-4900x-os15`. A run file holds:

- the device's model number and name, and its Roku OS version, build and build number
- the bsbench commit that ran, and whether the run finished (`complete`) or stopped early (`partial`)
- the hash of the catalog it was built from, and a hash of each test's code
- every result: suite, test, variant, thread, and the raw samples as `[iterations, elapsed microseconds]`

Serial numbers, device ids and MAC addresses are not stored.

### catalog/

The names, keys and source code of every benchmark, written by the bsbench compiler plugin. A run points to a catalog by hash, so the code is stored once instead of in every nightly file.

### rollups/

The website doesn't read raw runs. It reads small rolled-up files that bsbench builds from them. Once a year is over its rolled-up data can't change, so it's cached here (`rollups/<year>/`) and nightly builds only need to download the current year's raw runs. These are derived files: the nightly job rebuilds all of them on the 1st of each month.

### aliases.json

Benchmarks are identified by keys derived from their names. A rename in bsbench should be declared with `aliases` on the `@suite`/`@test` annotation. For anything that can't, add it here:

```json
{
    "suites": { "old-suite-key": "new-suite-key" },
    "tests": { "new-suite-key/old-test-key": "new-test-key" }
}
```

## Format details

See [Results format](https://rokucommunity.github.io/bsbench/docs/results-format) in the bsbench docs.
