Below is a fairly comprehensive list of ANSI references:

* A parser for DEC’s ANSI-compatible video terminals: http://vt100.net/emu/dec_ansi_parser
* The Xterm source (considered a de-facto standard when it comes to escape sequences): https://github.com/joejulian/xterm
* Xterm control sequences: https://invisible-island.net/xterm/ctlseqs/ctlseqs.html
* The TTY demystified - background information on TTYs: http://www.linusakesson.net/programming/tty/
* XTerm testing resources: https://systemundertest.org/xterm/
* ISO 2022 (describes some obscure character-encoding related escape sequences): https://en.wikipedia.org/wiki/ISO/IEC_2022
* 256-color escape sequences: http://misc.flogisoft.com/bash/tip_colors_and_formatting
* ECMA - Control Functions for Coded Character Sets: http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-048.pdf
* ECMA - Character Code Structure and Extension Techniques: http://www.ecma-international.org/publications/files/ECMA-ST/Ecma-035.pdf
* Terminal I/O: http://www.iakovlev.org/index.html?p=1169&m=1&l1=5

---

We're working on a table of desired escape sequences. For the moment this list is still very much a **work in progress**.

#### CSI (Control Sequence Introducer) - `ESC [`

| CSI | Description | Supported? | Vote | Justification |
| --- | --- | :-: | :-: | --- |
| `CSI Ps J` | Erase in Display | 🟩 | - | Basic functionality |

#### OSC (Operating System Command) - `ESC ]` 
| OSC | Description | Supported? | Vote | Justification |
| --- | ----------- | :--------: | :--: | ------------- |
| `Ps = 4 ; c ; spec` | Change Color Number `c` to the color specified by `spec`. | 🟥 | +1 | https://github.com/alacritty/alacritty/issues/3440#issuecomment-608902139 |