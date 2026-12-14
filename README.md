# caskey-site

Source for **[www.trevorcaskey.com](https://www.trevorcaskey.com)**, the personal site of Trevor Caskey, Ph.D.: modeling and simulation, systems engineering, teaching, ultra running, and hard rock.

> Models complex systems. Plays them loud. Runs them long.

## Overview

The site is a single self-contained page, `index.html`. All of its CSS and JavaScript are written inline. There is no build step, framework, or package manager, and the only external resource is Google Fonts (Space Grotesk and Space Mono).

The page is themed like a race. Each section is a stage of an ultramarathon:

| # | Section | Anchor | Contents |
|---|---------|--------|----------|
| — | Hero ("First Light") | `#top` | Intro, taglines, and a **Dawn Patrol** panel with sunrise times and surf conditions for Rehoboth Beach, DE and Kitty Hawk, NC |
| 01 | Pre-race briefing | `#about` | Bio, career stats, and a live **agent-based mosh pit** simulation |
| 02 | Course profile | `#course` | Career timeline drawn as an elevation chart (2007 → now) |
| 03 | Race bibs | `#creds` | Degrees: B.S. Applied Mathematics (William & Mary, 2007), M.S. Operations Research (George Mason, 2011), Ph.D. Systems Engineering (George Washington, 2018) |
| 04 | Cross-training | `#xtrain` | Ultra running, a two-sided playlist (hard rock / summer reggae-rock), and East Coast sunrise spots |
| 05 | Field research | `#research` | Published models rebuilt as playable browser simulations |
| — | Kit | `#kit` | Tools and kit |
| — | Finish | `#finish` | Contact |

## Interactive models

- **Circle-pit / mosh-pit simulation.** This is a self-propelled flocking model based on Silverberg, Bierbaum, Sethna & Cohen (PRL 2013, [moshpits.js](https://mattbierbaum.github.io/moshpits.js/)). It has controls for flocking strength and noise, a "Reggae sway" mode, and you can click the crowd to recruit more moshers.
- **Deter and Protect: Hot Spot Patrol.** This is a simplified version of Caskey, Wasek & Franz (2018), *Complex & Intelligent Systems* 4:155–169, [doi:10.1007/s40747-017-0062-8](https://doi.org/10.1007/s40747-017-0062-8). Offenders, targets, and guardians learn by weighted fictitious play and choose blocks by softmax. When a block is patrolled, crime there drops and spreads to neighboring blocks. The model is illustrative, not calibrated.
- **Will the crowd show?** This is an agent-based Theory of Planned Behavior model based on Thompson, Caskey, Dingwall & Henscheid (2017), *Journal on Policy and Complex Systems* 3(2):196–218. It simulates an ad campaign promoting a rock show.

## Running locally

Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Branches

- `master`: the live site
- `dev`: work in progress

## Placeholders / TODO

Some content in the page is commented out and still marked as placeholder:

- Race results: finish times are `[time]`, and an upcoming race is listed as "?? mi races coming soon"
- The playlist sides are marked "songs coming soon"
- Some sunrise-spot cards are hidden

## Contact

hello@trevorcaskey.com · [LinkedIn](https://www.linkedin.com/in/trevor-caskey-ph-d-8945b37b/)
