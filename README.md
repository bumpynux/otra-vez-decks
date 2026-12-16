# Otra Vez decks

A few decks for Otra Vez, a flashcard app for iPhone. A deck is a plain Markdown file, so you can read one here before you import it.

## Import a deck

1. Copy a link from this repo. The link to the `decks` folder brings in every deck, and a link to one file brings in just that one.
2. In Otra Vez, tap the plus button, then "Import a deck".
3. Paste the link and tap "Import from GitHub".

The link for the whole folder is https://github.com/bumpynux/otra-vez-decks/tree/main/decks

## What's here

- [`Spanish.md`](decks/Spanish.md) is basic Spanish. Greetings, getting around, food, numbers, and a little grammar.
- [`HTTP.md`](decks/HTTP.md) covers methods, status codes, and headers, plus a few cards that ask you to write a whole request.
- [`World Capitals.md`](decks/World%20Capitals.md) has the capital of all 193 members of the United Nations, sorted by continent.
- [`Chemical Elements.md`](decks/Chemical%20Elements.md) is all 118 elements and their symbols, in both directions.
- [`Spanish Verbs.md`](decks/Spanish%20Verbs.md) is the irregular verbs that come up the most, in the present and the past.
- [`Linux Commands.md`](decks/Linux%20Commands.md) is the commands for files, searching, permissions, and seeing what's running.
- [`Git.md`](decks/Git.md) is everyday Git. Branches, working with a server, and how to undo things.
- [`Morse Code.md`](decks/Morse%20Code.md) is every letter and number, in both directions.

These are mostly examples to start from. I'll add more as I make them, and I'd love to see yours too. PRs are welcome, for a new deck or a fix to one that's here.

## Make your own

A deck is a text file that ends in `.md`, with a blank line between cards. Here are the four kinds of card.

```markdown
Hello::Hola

Water:::Agua

The default port for HTTPS is ==443==.

What does a 404 mean?
?
The server could not find what you asked for.
```

The first is a front and a back. The second makes two cards, one in each direction. The third hides the marked word. The last one is for a front or back that needs more than one line.

If you'd rather not write the file by hand, the [deck builder](https://otravez.ryancowl.es/deck-builder/) makes one for you and shows how each card looks.

It's the same card format the Obsidian Spaced Repetition plugin uses, so a deck written for that plugin should work as is.

## License

The decks are in the public domain under [CC0](LICENSE), so use them however you like. A deck you add in a PR goes under the same license.

## Help

If something isn't working, or you have an idea, [open an issue](https://github.com/bumpynux/otra-vez-decks/issues) and I'll take a look.

## Privacy

The app doesn't collect anything about you. The details are in the [privacy policy](https://otravez.ryancowl.es/privacy/).
