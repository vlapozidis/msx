# msx

A small helper repo for [POZ-ТВ](https://github.com/vlapozidis/poz-tv-ru), a menu of free TV channels for Smart TVs. There are no channels here, only the files that send the TV to the right menu.

## Why it exists

When you enter `vlapozidis.github.io` in the Media Station X app, it always looks for `vlapozidis.github.io/msx/start.json`. For the file to be found there, this repo has to be named exactly `msx`.

| File | What it does |
|---|---|
| `start.json` | Read during setup; gives the name and address of the menu |
| `menu.json` | Sends TVs that were set up with the old address to the same menu |

## Please note

If this repo is renamed, deleted or made private, TVs may no longer find the channels.

Setup instructions and everything else are in [poz-tv-ru](https://github.com/vlapozidis/poz-tv-ru).
