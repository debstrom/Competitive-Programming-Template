# Competitive Programming Template

My personal C++ template for Competitive Programming, Problem Solving, Codeforces, and ICPC contests.

## Language
- C++17

## Features

- Fast Input/Output
- `long long` and `long double` aliases
- STL shortcuts
- Debugging macro
- Precision formatting macro
- Separate `solve()` function
- Multiple test case support

## Template Overview

| Alias / Macro | Description |
|---|---|
| `ll` | `long long` |
| `ld` | `long double` |
| `all(x)` | Forward iterators |
| `rall(x)` | Reverse iterators |
| `fixed(n)` | Set decimal precision |
| `debug(x)` | Print variable name and value |

## Code Structure

- `solve()` — Write the solution for each test case.
- `main()` — Handles input, test cases, and fast I/O.

## Usage

1. Clone this repository.
2. Open `template.cpp`.
3. Write your solution inside the `solve()` function.
4. Compile and run.

### Compile

```bash
g++ -std=c++17 -O2 -Wall -Wextra template.cpp -o solution
```

### Run

```bash
./solution
```

## Author

**Debjeet Baral (Debstrom)**

GitHub: [@debstrom](https://github.com/debstrom)

Codeforces: [DebStrom](https://codeforces.com/profile/DebStrom)

---

*Keep practicing. Keep improving. Keep solving.*