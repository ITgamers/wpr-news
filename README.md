# Warframe Prime Rates - news feed

Announcements shown inside the Warframe Prime Rates app (Overwolf).
The app reads `news.json` from this repository. Everything here is public.

Each item:

| field        | meaning                                              |
|--------------|------------------------------------------------------|
| `id`         | unique, `YYYY-MM-DD-slug`                            |
| `title`      | plain text, up to 80 characters                      |
| `body`       | plain text, up to 500 characters                     |
| `created`    | ISO date and time                                    |
| `expires`    | ISO date and time; not shown after this              |
| `link`       | optional https link on an allowed domain             |
| `linkLabel`  | optional button text, up to 28 characters; otherwise the button names the site ("Join us on Discord") |
| `minVersion` | optional; only shown to this app version and newer   |
| `maxVersion` | optional; only shown to this app version and older   |

The app shows text as text, never as HTML, and only opens links on
overwolf.com, discord.gg, discord.com, warframe.market, warframe.com and
github.com/ITgamers.
