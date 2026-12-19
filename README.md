# st

My build of [st][upstream], the simple terminal from suckless.org: version
0.9.3, with one commit for each change. `README` is upstream's own.

## What's in it

In this order. The files are in [suckless's patches][patches]; a commit's
message has the full address, and says what was changed or placed by hand.

| Commit | What it's for | Source |
| ------ | ------------- | ------ |
| scrollback | History, and text that fits itself to the window | `scrollback-reflow-standalone/st-scrollback-reflow-standalone-extended-0.9.3.diff` |
| boxdraw | Lines and boxes without gaps | `boxdraw/st-boxdraw_v2-0.8.5.diff` |
| ligatures | `->` and `!=` as one sign | `ligatures/0.9.3/st-ligatures-boxdraw-20251007-0.9.3.diff` |
| glyphs | Wide icons aren't cut off | Mine, after `glyph_wide_support` |
| alpha | A see-through background | `alpha/st-alpha-20240814-a0274bc.diff` |
| opacity keys | | By hand, after `changealpha/st-changealpha-20251027-0.9.3.diff` |
| font2 | A second font, for emoji | `font2/st-font2-0.8.5.diff` |
| xresources | Colours from the X resources | `xresources/st-xresources-20260524-688f70a.diff` |
| underline | Curly and coloured underlines | Mine, instead of `undercurl` |
| externalpipe | Gives the text to another program | `externalpipe/st-externalpipe-0.8.5.diff` |
| settings | Font, colours and keys, in `config.def.h` | Mine |
| wheel | Scrolls three lines, and works in `less` and `man` too | Mine, on top of scrollback |
| more settings | Words, margin and font, in `config.def.h` | Mine |
| grey ramp | Colours 232 to 255 from the X resources, `st.color232` and on | Mine, on top of xresources |
| same size | A resize of a few pixels doesn't blank tmux and other full-screen programs | Mine, on top of scrollback |

Use the *extended* scrollback patch: the basic one clears the history when the
window is resized. After a resize, the line being typed may keep a break at the
old width, since the shell is expected to draw it again.

## Building

It needs Xlib, Xft, Xrender, fontconfig, FreeType and HarfBuzz, and the fonts
named in `config.def.h`.

```sh
make
make PREFIX=~/.local install
```

Change settings in `config.def.h`, never in `config.h`: `make` writes that one
again. Windows that are open keep the old program until they're closed.

`st.1` lists the keys. Three of them run `link-open` and `output-copy`, which
aren't part of this repository: each is a program that reads the terminal's
text on its standard input. Without them, those keys do nothing.

After changing the X resources, `pkill -USR1 -x st` loads the colours again in
every open window.

## When st has a new version

Once, add upstream:

```sh
git remote add upstream https://git.suckless.org/st
```

Then, with `NEW` as the new version and `0.9.3` as the one this is built on:

```sh
git fetch --tags upstream
git switch -c update main
git rebase --onto NEW 0.9.3
```

The rebase stops at a commit that no longer fits. Look at that patch's page
first. If it has a file for the new version, use it, as below. If not, fix the
marked places by hand. Then `git add -A` and `git rebase --continue`.

If a commit's change is now in st itself, `git rebase --skip` drops it.

## When one patch has a new version

With `BASE` as the version this is built on:

```sh
git switch -c update main
git rebase -i BASE
```

Change `pick` to `edit` on that patch's line. When the rebase stops there:

```sh
git reset --hard HEAD^
patch -p1 < NEW-FILE.diff
git status
```

Fix what `patch` reports as failed (it's in the `.rej` files), and delete the
`.rej` and `.orig` files. Then:

```sh
git add -A
git commit
git rebase --continue
```

Say in the message which file it is and what was changed by hand. The old
message says what was needed last time.

If it's the scrollback patch, the "same size" commit may no longer be needed.
Build without it and do the full-screen check below: if the text stays, leave
the commit out.

## Before using an update

- Change the version and the files in this README.
- Check that each commit still builds:
  `git rebase -x 'git clean -fdxq && make' BASE`
- Try it beside the installed one, without installing it:

  ```sh
  make
  tic -x -o ti st.info
  TERMINFO=$PWD/ti ./st
  ```

- In it, try: resizing with a long history, the keys, an emoji, a box such as
  `btop`'s, a spelling mistake in the editor, and the same inside tmux.
- In tmux, with one window on the workspace, go full screen and back: the text
  should stay. The window must change by only a few pixels, with the columns
  and rows the same (`stty size` before and after).

Then make it the main version, and build and install it:

```sh
git switch main
git reset --hard update
git push --force-with-lease
```

Elsewhere, `git fetch` and `git reset --hard origin/main`, since the commits
were written again.

[patches]: https://st.suckless.org/patches/
[upstream]: https://st.suckless.org/
