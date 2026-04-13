# Maskfile

This is a [mask](https://github.com/jacobdeichert/mask) task runner file.

## hello

> This is an example command you can run with `mask hello`

```bash
echo "Hello World!"
```

## run

> Run the hello.el Emacs Lisp script

```bash
emacs --script hello.el
```

## test

> Run nix-unit tests

```bash
nix-unit ./test.nix
```
