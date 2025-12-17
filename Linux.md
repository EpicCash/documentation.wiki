# Table of contents

- [Building the projects - Linux](#building-the-projects---linux)
- [Requirements](#requirements)
  * ~~[Installing randomx](#installing-randomx)~~
  * [Installing rust](#installing-rust)
- [Building the binaries](#building-the-binaries)
  * [What was built](#what-was-built)

# Building the projects - Linux

This section will explain how to build the Epic Cash projects and the requirements to do so.

# Requirements

Linux has the following requirements:
- rust (Stable)
- ~~randomx~~
- clang
- ncurses and libs (ncurses, ncursesw5)
- zlib libs (zlib1g-dev or zlib-devel)
- pkg-config
- linux-headers (reported needed on Alpine linux)
- llvm
- cmake (tested with versions 3.18.4 and 3.19.3)

You can easily install most of the requirements by using:

```
sudo apt install build-essential cmake git libgit2-dev clang libncurses5-dev libncursesw5-dev zlib1g-dev pkg-config llvm
```

## Installing randomx (no longer needed for v4+)

~~To install randomx, follow this steps:~~

1. Download the latest version of the librandomx package [here](https://epic.tech/downloads/).
2. In the terminal, navigate to the directory where you downloaded the .deb file and execute the following command changing the argument <your-librandomX.deb> to the name of your downloaded file:

```bash
sudo dpkg -i <your-librandomX.deb>
```

## Installing rust

Instructions on how to install rust can be found on the [rust-lang webpage](https://www.rust-lang.org/tools/install).

To change rust to the version 1.60.0, you can run:

```bash
rustup default 1.60.0
```

To validate rust installation and check the current version you can run:

```bash
rustc --version
```

The output should be something like this:

```
rustc 1.60.0 (xxxxx)
```

# Building the binaries

With all the requirements installed, clone the project you are trying to build ([epic](https://github.com/EpicCash/epic), [epic-wallet](https://github.com/EpicCash/epic-wallet) or [epic-miner](https://github.com/EpicCash/epic-miner) with:

```bash
git clone <link-to-project>
```

Go to the folder of the cloned repository and run:

```bash
git submodule update --init --recursive
cargo build --release
```

## What was built

A successful build should get the binary on:

```
target/release/<project-name>
```

# Build on aarch-64 (RasPi4 or clone)

Modify cargo.toml in the core folder:

```
#randomx = { git = "https://github.com/EpicCash/randomx-rust.git", version = "0.1.1" }
randomx = { git = "https://github.com/johanneshahn/randomx-rs.git" }
```

