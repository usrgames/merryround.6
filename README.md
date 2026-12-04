# merryround

The releases of merryround, small games and a daily round for the terminal from [usr.games](https://usr.games). Its page is [usr.games/merryround](https://usr.games/merryround), and each of its games plays in the browser on a page of its own. Five small games in one program. The round is three of them, a minute each, the same for everyone each day, with one score to share.

This repository holds what a player downloads, and none of the game's source.

## Install

With [tty1](https://usr.games/tty1), the usr.games launcher:

```
tty1 install merryround
```

Or by hand, from the [latest release](https://github.com/usrgames/merryround.6/releases/latest): take the archive for your system, `merryround_OS_ARCH.tar.gz` (`darwin` or `linux`, `arm64` or `amd64`), with `manifest.json` and `manifest.json.sig`. Check them as [KEYS.md](https://github.com/usrgames/usr.games/blob/main/KEYS.md#check-a-release-by-hand) says, then unpack the archive and run `./merryround`.

It needs a terminal of 80 columns by 24 rows or more.

## How to play

The manual page holds the games, their keys and the round: `tty1 man merryround`. It comes in the archive too, as `merryround.6`.

## Report a fault

[Open an issue](https://github.com/usrgames/merryround.6/issues/new) here. Say what you did, what happened, which terminal you use, and what `merryround -version` prints.

## License

You may download merryround, install it and play it, free of charge; [LICENSE](LICENSE) is the whole of what it allows. [NOTICES](NOTICES) holds the licences of Go and of the modules the game is built from.
