# County centers for the developmentally disabled

Where are the licensed homes for people with developmental disabilities? A single-page app for local newsrooms, built on the monthly Nebraska DHHS Center for the Developmentally Disabled Facility Roster.

**Use it:** https://nebraska-journalism-ai.github.io/county-developmental-disability-centers/

## What it shows

- Centers, licensed beds and the change since the last roster for every county, including the counties with none
- Each county's centers with their city, beds and licensee
- Centers that opened or left the roster
- The providers that run the most centers

Everything you see can be downloaded as a CSV.

## How it works

Plain HTML, CSS and JavaScript with no build step. The app reads `data/latest.csv` and `data/previous.csv`, the two newest rosters. A workflow (`.github/workflows/refresh-data.yml`) runs on the 17th of each month, a day after [dhhs-centers-for-developmentally-disabled-roster](https://github.com/nebraska-journalism-ai/dhhs-centers-for-developmentally-disabled-roster) collects the new roster, copies the two newest snapshots here, checks them and commits them. You can also run it by hand from the Actions tab.

`app.js` starts with a `CONFIG` block that says how to read this roster (field names, kinds, what to count). The rest is the same engine the Workshop's other county apps use.

## Data

Source: Nebraska Department of Health and Human Services, [Center for the Developmentally Disabled Facility Roster](https://dhhs.ne.gov/licensure/Documents/CDD%20Facility%20Roster.pdf). Parsed monthly by [dhhs-centers-for-developmentally-disabled-roster](https://github.com/nebraska-journalism-ai/dhhs-centers-for-developmentally-disabled-roster). Check a surprising number against the state's roster before you publish it.

## License

Code is MIT licensed. Credit: Nebraska Journalism AI Workshop.
