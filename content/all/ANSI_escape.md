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

#FUN
Improve the following answer [[tmp1]]
> [!info] Can I type "`ESC`[31mHello, World!`ESC`[0m\n" in the terminal to get red letters?
> No. 

However, the standard ANSI/ECMA-48 does not provide a comprehensive way to deal with keyboard events. So people have come up with other standards to solve this problem, including, inter alia, `xterm` and a more modern one `CSI-u`.

> [!info] Why is it called `CSI-u`?
> CSI means Control Sequence Introducer, `ESC [`, `0x1B 0x5B`. `u` represents the final byte. So a code in `csi-u` is like `ESC [ 97 ; 6 u` which means `ctrl+shift+a`.

`tmux` also supports all of them. You can enable the feature by appending `set -g extended-keys on` and select the format by using `set -g extended-keys-format [csi-u | xterm]` in the tmux config.

However, they still don't support more advanced keystroke events like combo. So here comes the [kitty keyboard protocol](https://sw.kovidgoyal.net/kitty/keyboard-protocol/)
