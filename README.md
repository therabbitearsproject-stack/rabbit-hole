<img src="logos/4-r-h-badge.svg" alt="Rabbit Hole R-H badge" width="140">

# Rabbit Hole

One button. Somewhere new on the internet.

Press **Jump in** and a random website opens in a new tab. Come back, give it a thumbs up or down, and later picks lean toward what you like. It is a new take on the old StumbleUpon idea.

## What's in it

| File | What it holds |
|---|---|
| `index.html` | The whole site, including Nick's picks |
| `originals.json` | 3,708 pages from StumbleUpon, 2009 to 2012. Most open as Wayback Machine copies |
| `finds.json` | Browser games, web toys, web comics, small YouTube channels and other hand-picked sites |
| `oldweb.txt` | 46,497 old homepages on GeoCities, Angelfire, Tripod and similar. Each opens as a Wayback Machine copy. The leading digit is its DMOZ section |
| `blogs.txt` | 49,510 personal sites. A leading `!` marks one without https |
| `logos/` | 3 is the main logo, 1 is the diving rabbit on the page, 4 is the family badge. 2 is a spare |

There is no build step and no server. Ratings, interests and added sites stay in the visitor's browser.

## Run it

Serve the folder (`python3 -m http.server`) and open the address it prints. Opening `index.html` straight from disk will not load the lists.

## Good to know

- Links have not been checked one by one, so some will be dead. "Link is broken" hides one for that visitor.
- Pages with mature words in the title are off until the visitor turns them on. The check is by keyword, so it can miss some.

## Sources

- StumbleUpon originals: [JakeSteam/StumbleUpon-extract](https://github.com/JakeSteam/StumbleUpon-extract)
- Personal sites, comics and YouTube channels: [Kagi Small Web](https://github.com/kagisearch/smallweb)
- More personal sites: [Marginalia](https://github.com/MarginaliaSearch/PublicData) and [Hacker News personal blogs](https://github.com/outcoldman/hackernews-personal-blogs)
- Old web homepages: the DMOZ Open Directory Project (CC BY 3.0), via [gr33ndata/dmoz-urlclassifier](https://github.com/gr33ndata/dmoz-urlclassifier)
- Hand-picked sites: lists by thirstyeggplant, scriptex, mattiasgeniar, monapdx, radiovisual, blob42, terkelg, leereilly, instax-dutta, flisk-sh and AndrewRober, linked in the site's footer

Not affiliated with StumbleUpon. Made by Nick Rowe.
