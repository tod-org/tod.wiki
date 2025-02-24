# Contributing

Contributions are welcome, just please open up an issue before putting too much work into a PR. If you would like clarification on any tickets, be sure to ask! I also enjoy supporting people newer to Rust and am happy to review PRs and give pointers.

## Setting up for development

You will need to install tarpaulin with `cargo install cargo-tarpaulin` before running `./test.sh` locally.



### Rusty-hook

If you are new to Rust Development, installing the [Rusty-hook](https://github.com/swellaby/rusty-hook) automatically create a Git Hook to format and parse the code prior to commit, helping avoid failing CI tests.

To install, simply run `cargo install rusty-hook` and `rusty-hook init` within the directory.