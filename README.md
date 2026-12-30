# blood-matrix

The digital rain from *The Matrix* for your terminal, written in
[Blood](https://github.com/anomalyco/blood). A faithful re-creation of
[TMatrix](https://github.com/M4444/TMatrix) 1.4 by Miloš Stojanović, and takes the same options.

## Build and run

You need Linux and Blood, which itself needs Clang 16 or newer. This was written with Blood 0.0.25.
Blood is pre-alpha, so other versions may refuse the code.

```sh
blood build -o ./bmatrix
./bmatrix
```

Press `p` to pause and `q` or Ctrl-C to quit.

Use a terminal with 256 colors, true color and a font that has half-width katakana.

![screenshot](bmatrix01.png)

## Examples

```sh
./bmatrix --mode=dense -C cyan
./bmatrix -s 30 -t "BLOOD MATRIX"
./bmatrix -f 1,3 -l 10,40 --no-fade
./bmatrix -c default
```

## Options

| Option | What it sets | Default |
| :- | :- | :- |
| `--mode=MODE` | `default`, or `dense` for more rain without fading | `default` |
| `-s`, `--steps-per-sec=VALUE` | Steps per second, 1 to 60 | `10` |
| `-f`, `--fall-speed=RANGE` | Rows a column falls per step, 0 to 10; decimals allowed | `0.5,1.5` |
| `-G`, `--start-gap=RANGE` | Rows before the first streak in a column | `10,30` |
| `-g`, `--gap=RANGE` | Rows between streaks | `0,40` |
| `-l RANGE` | Length of streaks, at least 1 | `1,30` |
| `-r RANGE` | Steps before a character changes; 0 for never | `10,20` |
| `--fade`, `--no-fade` | Whether streaks darken toward the tail | `--fade` |
| `-C`, `--color=COLOR` | Color of the characters | `green` |
| `-c`, `--background=COLOR` | Color of the background | `black` |
| `-t`, `--title=TEXT` | A title that appears in the rain, if it fits | none |
| `--help`, `--version` | Print information and exit | |

`RANGE` is `MIN,MAX`, and each column, streak or character picks a random value from it.

`COLOR` is `default`, `white`, `gray`, `black`, `red`, `green`, `yellow`, `blue`, `magenta` or
`cyan`. For the background, `default` is your terminal's own.

Options apply in order, so `--mode=dense -l 2,5` changes the streak length of dense mode.

## Differences from TMatrix

- The default background is pure black (RGB 0,0,0), not the terminal theme's "black", which is
  often gray.
- Long options also accept a space, as in `--color red`.
- Range values stop at 9999.
- Quitting exits with 0 and a bad option with 2. Some messages are worded differently.

It was written from TMatrix's documentation and by watching it run, not from its source code.

## Code

| File | Contents |
| :- | :- |
| `rain.blood` | The simulation: columns, streaks, characters and the title |
| `screen.blood` | Drawing, sending only the cells that changed |
| `options.blood` | Command-line options and help |
| `main.blood` | Keys, timing, signals and terminal setup |
| `matrix_tests.blood` | Tests |

After a change:

```sh
blood check
blood test
blood lint
```

## Support

Like this project? [Buy me a coffee](https://buymeacoffee.com/zerotheory)!
