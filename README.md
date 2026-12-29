# games

The public web pages for my iPhone games. The games themselves are in separate, private repositories.

Apple wants a web address for the privacy policy and for support before a game can be submitted. GitHub
hosts pages for free only from a public repository, so these pages live on their own.

Each game has a folder of its own in `site/`, with the same three pages:

| Page | Used in App Store Connect as |
| --- | --- |
| `site/<game>/index.html` | Marketing URL |
| `site/<game>/privacy/` | Privacy policy URL |
| `site/<game>/support/` | Support URL |

To add a game: copy a folder, change its pages, and add the game to the list in `site/index.html`. Never rename
a game's folder once the game is out, because the game itself links to its privacy page.

Every push to `main` that changes `site/` publishes it.

A privacy policy says only what can be checked in that game's code. If a game ever changes in a way
that makes a line false, change the policy before that version is released.
