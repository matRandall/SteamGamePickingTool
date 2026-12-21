# Steam Game Optimiser

A Python-based tool for analysing a personal Steam library and helping gamers with limited free time decide what to play next. The project combines personal playtime, metacritic scores, steam player review scores, and estimated game completion times into a single dataset.

## Features

- Retrieve owned games and recorded playtime using the Steam Web API.
- Retrieve Metacritic critic scores and Steam user review percentages.
- Retrieve estimated completion times using HowLongToBeat.
- Compare main story, main story plus extras, and completionist durations.
- Analyse and filter games using a Pandas DataFrame.
- Export selected information to a downloadable CSV file, with personal playtime formatted in hours and minutes.

## Getting started

The current prototype is designed to run in [Google Colab](https://colab.research.google.com/), without requiring a local Python installation.

1. Open the project's `.ipynb` notebook in Google Colab.
2. Install the required dependencies if they are not already installed:

   ```python
   !pip install requests pandas howlongtobeatpy tqdm
   ```

3. Obtain a [Steam Web API key](https://steamcommunity.com/dev/apikey).
4. Find your 17-digit SteamID64 on your [Steam account details page](https://store.steampowered.com/account/).
5. In Steam, navigate to **Profile > Edit Profile > Privacy Settings**. Set your game details to Public and ensure total playtime is not hidden.
6. Open the Secrets panel (key icon) in Colab and add the following secrets, enabling notebook access for each:

   | Secret | Value |
   | --- | --- |
   | `STEAM_API_KEY` | Your Steam Web API key |
   | `STEAM_ID` | Your SteamID64 |

7. Run the notebook cells in order to retrieve your library, enrich the data and export the results.

Never commit your API key or notebook outputs containing credentials to GitHub.

## Output

The notebook exports a CSV file named `steam_library.csv` with the following fields:

| Column | Description |
| --- | --- |
| `name` | Game title |
| `Playtime` | Personal Steam playtime in hours and minutes |
| `metacritic` | Aggregated critic score out of 100 |
| `steam_score` | Percentage of positive Steam user reviews |
| `Main Story` | Estimated main story completion time in hours |
| `Main + extras` | Estimated completion time including optional content, in hours |
| `Completionist` | Estimated completionist time in hours |

Example (illustrative values):

| name | Playtime | metacritic | steam_score | Main Story | Main + extras | Completionist |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Portal 2 | 4h 25m | 95 | 98 | 8 | 13 | 22 |
| Skyrim | 42h 15m | 94 | 95 | 34 | 110 | 230 |
| Half-Life 2 | 0h 00m | 96 | 97 | 13 | 16 | 20 |

The exported dataset can be opened in Excel or Google Sheets to identify highly rated unplayed games, shorter campaigns and potential backlog priorities.

## Data sources

- [Steam Web API](https://developer.valvesoftware.com/wiki/Steam_Web_API) — owned games and personal playtime.
- [Steam Store](https://store.steampowered.com/) — user review statistics and available Metacritic scores.
- [Metacritic](https://www.metacritic.com/) — aggregated critic ratings, obtained via Steam where available.
- [HowLongToBeat](https://howlongtobeat.com/) — community-reported completion estimates, accessed using the unofficial [howlongtobeatpy](https://pypi.org/project/howlongtobeatpy/) package.

## Limitations

- Steam privacy settings may restrict access to library and playtime data.
- Not every game has a Metacritic score or a matching HowLongToBeat entry.
- Game title matching can produce incorrect results, particularly for remasters and special editions.
- Completion times are estimates, not guarantees of individual player progress.
- Steam playtime does not necessarily indicate how much of a game's story has been completed.
- External services may rate-limit or reject automated requests. HowLongToBeat may return HTTP 403 errors during batch processing in Colab. Stop on access restrictions and retry later; persistent caching is recommended to avoid repeating successful requests.
- The unofficial HowLongToBeat interface and Steam Store endpoints may change. Check provider terms before redistributing collected data or deploying a public service.

## Future development

Potential enhancements include:

- Personalised recommendations based on available gaming time and preferences.
- Short-session suitability, including save flexibility and ease of returning to a game.
- Achievement-based story progress and remaining completion time estimates.
- A gaming time budget and backlog prioritisation system.
- Persistent game metadata caching and improved title matching.
- A standalone interactive interface using Streamlit.

## Project status

Early-stage Google Colab prototype. The aim is to help players make better use of their existing gaming libraries, rather than encourage longer play sessions or additional purchases.

**Play better, not more.**
