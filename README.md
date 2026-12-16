# nsx39i

[日本語](README.ja.md)

A command-line tool for the NSX-39 (Pocket Miku) on OS X.

## Read binary data from standard input

```text
$ echo -en "\x90\x3c\x64" | nsx39i
$ echo -en "\x90\x3c\0" | nsx39i
```

## Read binary data from a file

```text
$ nsx39i -s some_file_path
```

## Pass hexadecimal bytes as an argument

```text
$ nsx39i -S "90 3c 64"
$ nsx39i -S "903c00"
```

## Enter hexadecimal bytes interactively

```text
$ nsx39i -S
> 903c64
> 90 3c 00
> q
bye.
```
