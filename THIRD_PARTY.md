# Third-party notices

## Shadowrun Defragged

The changes marked "Defragged" in the patcher are ports of patches from Shadowrun Defragged
(https://github.com/benfoxworthy/shadowrun-defragged, commit 5eb91e8), used under its MIT licence. Those marked
"amended" differ from the original; CHANGES.md says how.

```
MIT License

Copyright (c) 2026 Ben Foxworthy

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## The disassembly

This work is built on the annotated disassembly and call tree by rudosteiner
(https://rudosteiner.neocities.org/sr-tree.html). The author dedicates the full disassembly's own work to the public domain
under CC0 1.0 (https://creativecommons.org/publicdomain/zero/1.0/) and asks for no credit; it's given here gladly.
The disassembly itself isn't included in this repository.

## The game

Shadowrun (Sega Genesis, 1994) was developed by BlueSky Software and published by Sega. No ROM is included. The patcher carries
the original bytes at the places it changes (about 14 kilobytes in all, in pieces of at most 600 bytes), so that it can recognise its
changes and take them out again.
It also carries the original values of the 488 numbers it can edit (700 bytes), to show them and put them back.
The new Matrix maps are stored masked, without the original maps' bytes: they can only be opened with the player's own ROM.
Those bytes remain their rights holders'.
