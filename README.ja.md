# nsx39i

[English](README.md)

OS X で MSX-39（ポケット・ミク）を操作するコマンドラインツール。

## 標準入力からバイナリを読む

```text
$ echo -en "\x90\x3c\x64" | nsx39i
$ echo -en "\x90\x3c\0" | nsx39i
```

## ファイルからバイナリを読む

```text
$ nsx39i -s some_file_path
```

## 引数で16進数を渡す

```text
$ nsx39i -S "90 3c 64"
$ nsx39i -S "903c00"
```

## 対話形式で16進数を入力する

```text
$ nsx39i -S
> 903c64
> 90 3c 00
> q
bye.
```
