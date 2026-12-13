---
id: ANSI_escape
title: "ANSI escape sequences"
aliases: []
tags:
  - terminal
  - linux
  - CLI
---

ANSI escape sequences are a standard for in-band signaling.

> [!info] Can I type `\033[31mHello, World!\033[0m\n` in the terminal to get red letters?
> No. The terminal will escape the `\` and `esc` automatically.

However, the standard ANSI/ECMA-48 cannot deal with keystroke events very well. So people have come up with more standards to fix this problem, including, inter alia, `xterm` and a more modern one `CSI-u`.

> [!info] Why is it called `CSI-u`?
> CSI means Control Sequence Introducer, `ESC [`, `0x1B 0x5B`. `u` represents the final byte. So a code in `csi-u` is like `ESC [ 97 ; 6 u` which means `ctrl+shift+a`.

`tmux` also supports all of them. You can enable the feature by appending `set -g extended-keys on` and select the format by using `set -g extended-keys-format [csi-u | xterm]` in the tmux config.

However, they still don't support more advanced keystroke events like combo. So here comes the [kitty keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/)
