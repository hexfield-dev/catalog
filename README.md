# Hexfield packages

Hexfield finds packages here. A package is a game for Hexfield that lives in a git repository of its own. This catalog keeps only the link to it, its title and a line or two about it.

You do not need the catalog to share a package. Send the link to a friend, and they open it in the game: "Packages", then "By link".

## Add your package

1. Clone your package in the game by its link and check that it opens.
2. Fork this repository and add one file, `packages/<your name>-<package>.hld`:

   ```scheme
   (package "https://github.com/alex/swarm"
     :texts ((en "Swarm" "Bees against wasps.")
             (ru "Рой" "Пчёлы против ос.")))
   ```

3. Open a pull request.

To change an entry, open a pull request with the change.

### The package

- The repository is public, and `manifest.hld` is at its root.
- You have the right to share everything in it.

### The file

- The name has only Latin letters, digits, `-`, `_` and `.`, and ends with `.hld`. The file is up to 16 KiB.
- The address is the one `git clone` takes. It starts with `https://` and has no `/` at the end. A package has one file, and no other file has its address.
- If you keep a copy of the repository at another host, write its address after the first one. The game uses it when the first one does not answer:

  ```scheme
  (package "https://github.com/alex/swarm" "https://gitlab.com/alex/swarm"
    :texts ((en "Swarm" "Bees against wasps.")))
  ```

- After the code of a language come the title, up to 64 characters, and the description, up to 400, each on one line. The game does not draw emoji and some rare signs, so an entry with them is not taken. One language is enough. A player whose language is not there sees English, or the first one if there is no English.

## What an entry means

An entry is a link, not a recommendation. What is behind the link belongs to its author, who may change it at any time.

We may decline or remove any entry without giving a reason.

If something is wrong with a package here, [open an issue](https://github.com/hexfield-dev/catalog/issues) with its link.
