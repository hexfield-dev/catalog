# Hexfield packages

Hexfield finds packages here. A package is a game for Hexfield that lives in a git repository of its own. This catalog keeps only the link to it and what a card in the game shows: the title, a line or two about the package, a small cover, the number of players, and whether it has network play, a computer opponent and tutorials.

You do not need the catalog to share a package. Send the link to a friend, and they open it in the game: "Packages", then "By link".

## Add your package

1. Clone your package in the game by its link and check that it opens.
2. Fork this repository, clone your fork and let `hexfield-package` write the entry from your package:

   ```sh
   hexfield-package entry https://github.com/alex/swarm --catalog <your clone of this repository>
   ```

   It prints the files it has written: `packages/alex-swarm.hld`, and `packages/alex-swarm.png` if the package has a cover.

3. Commit these files and open a pull request.

When the title, the description, the cover or the battles of your package change, run the command again and open a pull request with what it has changed. If nothing in the entry has changed, there is nothing to do: the catalog keeps no commit.

### The package

- The repository is public, and `manifest.hld` is at its root.
- The game opens it: the manifest has `:menu` and `:show`, and there is a battle in the menu.
- You have the right to share everything in it.

### The entry

```scheme
(package "https://github.com/alex/swarm" "https://gitlab.com/alex/swarm"
  :players (2 4)
  :has (network computer tutorials)
  :texts ((en "Swarm" "Bees against wasps.")
          (ru "Рой" "Пчёлы против ос.")))
```

You do not have to write it by hand, but this is how to read it:

- The first address is your repository. The second one is its copy at another host, if you keep one: the game uses it when the first one does not answer. Give both to the command, and it checks that they have the same commit. A package has one entry, and no other entry has its addresses.
- `:players` is how many play a battle: `(2)`, or from the fewest to the most, `(2 4)`.
- `:has` is what the package has, of network play, a computer opponent and tutorials.
- `:texts` are the title and the description in each language of the package.
- The cover is a PNG with the name of the entry, from 320 × 180 to 640 × 360 and up to 1 MiB.

## What an entry means

An entry is a link, not a recommendation. What is behind the link belongs to its author, who may change it at any time.

We may decline or remove any entry without giving a reason.

If something is wrong with a package here, [open an issue](https://github.com/hexfield-dev/catalog/issues) with its link.
