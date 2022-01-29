# Compiling

## Code

* In both `32` and `64` directories, `ff2mathlib.c` is the library; others (you can write your own) have `main` in them.

## Using yamm

* Install [https://github.com/johnkerl/scripts/blob/main/fundam/yamm](yamm) which turns `.mki` files into `.mk` files.
* `cd 32` or `cd 64`
* `make mk` -- will run `yamm` to turn `.mki` files into `.mk` files
* `make`

## Without yamm

* `gcc -DUNIX ff2mathlib.c ff2mathtest.c -o ff2mathtest`
* `gcc -DUNIX ff2mathlib.c yourmain.c -o yourmain`

# TODO