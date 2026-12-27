# Machopo's nightly builds

[Machopo](https://github.com/machopo/machopo) is an experimental web browser. Each [release](https://github.com/machopo/nightly-builds/releases) here is what its `main` was on that day, built for macOS (Apple silicon), Windows 11 (x86-64) and Linux (x86-64). It is tried only for whether it runs: don't use it as your main browser.

**To download the newest, go to [machopo.org/download](https://machopo.org/download/)**, which also says what it needs and how to open it the first time.

- A day without a release is one when a platform didn't build or didn't run, or when nothing had changed. [Actions](https://github.com/machopo/nightly-builds/actions) says which.
- To find the day something broke, try the releases around it: they are all kept. `machopo --version` says which one you have. Start each with a folder of its own, `--user-data-dir=another-folder`: an older Machopo may not read what a newer one has saved.
- Something is wrong with Machopo: [tell its own repository](https://github.com/machopo/machopo/issues), not this one.

`latest.txt` has the newest release's day, and the commit of Machopo that it is.

Machopo is under the MIT license or Apache 2.0, as you choose. The licenses of all that is in a download are inside it, and the source it was built from is in the same release.
