# Lightning Forth web demo

**Try it: <https://jzlok.github.io/Lightning-Forth/>**

This page is a demo of **Lightning Forth**, a Forth system written in Rust. It runs as
the shell of **Fulgurite**, my own operating system, which here runs in your browser.

## Lightning Forth

Lightning Forth is a Forth-2012 system, built as a library that other programs embed
and extend with words of their own. It provides:

- the **Core** and **Core Extensions** word sets: `VALUE`, `DEFER`, `CASE`, `MARKER`,
  `S\"` and the rest;
- the **Exception** word set (`CATCH` and `THROW`);
- the **Search-Order** word set, with its extensions;
- the **Programming-Tools** word set: `.S`, `?`, `DUMP`, `SEE` and `WORDS`.

It's written for small and bare-metal machines. It needs only Rust's `core` and `alloc`
libraries, with no operating system underneath. Every stack, the dictionary and data
space have limits, so bad input gives a Forth error rather than a crash. A host can run
code a slice at a time and interrupt it, so a long-running word can't hang the machine
it's on.

The same library is the Forth console in jzemu, my retro computer emulator.

## Fulgurite

Fulgurite is my operating system, written in Rust, and Lightning Forth is its shell. It
runs:

- on a **PC**, booting on the bare machine in place of Linux or Windows;
- on a **Raspberry Pi**;
- on **RISC-V** machines;
- on the **ESP32**, a port in progress;
- and in a **web page**, as here.

The kernel itself is plain Rust and knows nothing of Forth. The Forth shell is an option
chosen when Fulgurite is built.

## Running in the browser

The switch at the top of the page picks one of two ways to run Fulgurite:

- **Hosted (wasm):** the kernel compiled to WebAssembly, with JavaScript and the page as
  its machine.
- **RISC-V (TinyEMU):** the real RISC-V kernel, the same one that boots on hardware,
  running in TinyEMU (Fabrice Bellard's emulator, compiled to WebAssembly). It starts
  the first time you switch to it. Add `#riscv` to the address to open the page in this
  mode.

Each mode keeps running while the other is shown.

## Things to try

Type at the prompt and press Enter. Esc stops a line that is taking too long.

```forth
2 3 + .
: square ( n -- n*n ) dup * ;
7 square .
see square
words
255  hex  s" $" hex.symbol  .  decimal
: upto ( n -- ) 0 ?do i . loop ;  5 upto
: sign. ( n -- ) dup 0< if ." negative" else ." not negative" then drop ;  -3 sign.
: forever begin again ;  forever
```

The last one never ends: press Esc to stop it.

## What's in this repository

The files here are the built page (HTML, JavaScript, WebAssembly, and the emulator with
its firmware and kernel), published with GitHub Pages. Lightning Forth's and Fulgurite's
source code isn't in this repository.
