# Spotify Listening & Skips Project

An analysis of my Spotify streaming history (2019 and 2022 to 14 December 2026), cleaned in Python and visualised in Tableau.

🔗 [Live dashboard](https://public.tableau.com/app/profile/collins.maina/viz/SpotifyListeningSkipsProject/SkipsLoyalty)

![Skips & Loyalty](images/skips_and_loyalty.png)
![Listening Over Time](images/listening_over_time.png)

## 1. How did my listening change over time?
| Year | 2019 | 2022 | 2023 | 2024 | 2025 | 2026* |
|---|---|---|---|---|---|---|
| Hours of music | 88 | 700 | 627 | 622 | 314 | 347 |

Among full years in the data, listening was highest in 2022 and about halved from 2024 to 2025. *2026 runs to 14 December.

## 2. Does time of day differ by country?
Yes. In the China period my listening peaked around 8pm, while in the Kenya period it peaked around 9am (local times).

## 3. Which top artists do I skip least?
Among my top 15 artists by plays: Fridayy (40.3%), Rod Wave (43.3%) and Lil Durk (43.5%). Rick Ross was highest at 72.0%.

## 4. Do I skip more on shuffle?
Slightly: 61.2% on shuffle vs 59.1% on manual play across all 100,612 music plays. Among my top 15 artists there is almost no difference (53.4% vs 53.8%). The result depends on how a skip is defined. It varies by artist too: Lil Baby is skipped more on manual (60.5%) than on shuffle (44.6%).

## Method
- **Skip definition:** `skipped` is true, `reason_end == "fwdbtn"`, or `ms_played < 30000` (under 30 seconds)
- **Duplicates:** dropped 84 rows matching on `(ts, spotify_track_uri, ms_played)`
- **Time zones:** converted from UTC using a `2024-10-01` cutoff (`Asia/Shanghai` before, `Africa/Nairobi` from then on), so travel or VPN use could affect some plays
- **Privacy:** dropped `ip_addr`, `ip_addr_decrypted` and `username` before exporting

## Files
- `clean_spotify.ipynb`: Python cleaning notebook
- `cleaned_spotify_history.csv`: cleaned music plays
- `images/`: dashboard screenshots
