# blockoids-site

The public web pages for **Blockoids** (iPhone). The game itself is in a separate, private repository.

Apple wants a web address for the privacy policy and for support before a game can be submitted. GitHub
hosts pages for free only from a public repository, so these pages live on their own.

| Page | Used in App Store Connect as |
| --- | --- |
| `site/index.html` | Marketing URL |
| `site/privacy/` | Privacy policy URL |
| `site/support/` | Support URL |

Every push to `main` that changes `site/` publishes it.

The privacy policy says only what can be checked in the game's code. If the game ever changes in a way
that makes a line false, change the policy before that version is released.
