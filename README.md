# Tamarin Prover Authentication Tutorial

Tutorial on modeling authentication protocols in Tamarin Prover with progressive exercises.

## Exercises

| Exercise | Topic | Lab |
| ------------- | ------------- | ------------- |
| [Exercise 0 - Tamarin Basics](ex0/) | symmetric encryption, basic lemmas, adversary model | :white_check_mark: |
| [Exercise 1 - Basic Authentication](ex1/) | challenge-response authentication, shared secrets | :white_check_mark: |
| [Exercise 2 - Mutual Authentication](ex2/) | two-party mutual authentication | :white_check_mark: |
| [Exercise 3 - Needham-Schroeder](ex3/) | trusted server protocol, vulnerability discovery | :white_check_mark: |

## Setup

### Installation

For Windows, use [WSL](https://learn.microsoft.com/windows/wsl/install).

**Manually:**
1. Install graphviz: `sudo apt install graphviz`
2. Install [Maude](https://github.com/SRI-CSL/Maude/releases/tag/Maude3.3.1) (download, unzip, put on path, rename `maude.linux` to `maude`)
3. Install [Tamarin](https://github.com/tamarin-prover/tamarin-prover/releases/tag/1.8.0) (download `tamarin-prover-1.8.0-linux64-ubuntu.tar.gz`, unzip, put on path)

**Using Brew:**
```shell
brew install tamarin-prover/tap/tamarin-prover
```

If brew exits with "Too many open files," rerunning the command usually fixes it.

### Launching Tamarin

Launch Tamarin for an exercise:
```shell
tamarin-prover interactive ex0/
```

Replace `ex0/` with `ex1/`, `ex2/`, or `ex3/` for other exercises.

Navigate to http://127.0.0.1:3001 to see the GUI. Restart Tamarin whenever you change a `*.spthy` file.

## Resources

- `cheatsheet.md` - Quick reference for Tamarin syntax
- `solutions/` - Complete solutions for all exercises
- [Tamarin Manual](https://tamarin-prover.github.io/manual/master/book/001_introduction.html) - Official documentation
- [VS Code Extension](https://marketplace.visualstudio.com/items?itemName=gilcu3.tamarin) - Syntax highlighting (search for `gilcu3.tamarin`)

This work is licensed under a
[Creative Commons Attribution 4.0 International License][cc-by].

[![CC BY 4.0][cc-by-image]][cc-by]

[cc-by]: http://creativecommons.org/licenses/by/4.0/
[cc-by-image]: https://i.creativecommons.org/l/by/4.0/88x31.png