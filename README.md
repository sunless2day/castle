# castle

a very minimal and simple C++ project manager, kind of like cargo but for C++.

it sets up a new C++23 project for you and wraps CMake so you don't have to type the same commands over and over.

---

## Requirements

- the [Rust toolchain](https://rust-lang.org/tools/install/), to install castle itself
- [CMake](https://cmake.org/) 3.20 or newer
- [Clang](https://clang.llvm.org/) 18 or newer (needed for C++23)

---

## Installation

straight from the repo:

```sh
cargo install --git https://github.com/sunless2day/Castle
```

or clone it and install from your local copy:

```sh
git clone https://github.com/sunless2day/Castle
cd Castle
cargo install --path .
```

either way you get a binary called `castle` (make sure cargo's binary folder, usually `~/.cargo/bin`, is in your `$PATH`).

---

## Usage

```sh
castle new <project_name>   # create a new project
castle build                # configure and build it with CMake
castle run                  # run the built program
```

`castle new hello` creates this:

```text
hello/
├── .clangd
├── CMakeLists.txt
└── src/
    └── main.cpp
```

`main.cpp` starts as a hello world using `std::println`, and `.clangd` sets `-std=c++23` so your editor doesn't complain about it.

`castle build` and `castle run` work from anywhere inside the project, since castle looks for the nearest `CMakeLists.txt` going up from the current folder. the build output goes to `build/`.

> `castle run` doesn't build anything, so run `castle build` first after changing your code.

> **Note:** I do not expect this project to work on Windows machines or versions of Clang older than clang 18.
