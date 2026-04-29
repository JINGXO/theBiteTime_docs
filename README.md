# The Bite — Support

**The Bite** is a fishing forecast app for iOS that predicts fishing activity (0–100 score) based on barometric pressure, solunar windows, tides, water temperature, wind, and moon phase.

---

## Getting Started

1. **Open the app** — it requests your location to fetch a live forecast for where you are.
2. **Select your water type** — tap Freshwater or Saltwater at the top.
3. **Pick a species** — choose the fish you're targeting from the dropdown. The score adjusts to that species' ideal temperature range.
4. **Read the forecast** — the circular gauge shows today's fishing activity. The tip card explains the dominant factor.
5. **Check the solunar timeline** — major and minor feeding windows are shown on a 24-hour timeline.
6. **Save a spot** — tap the bookmark icon to save your current location. View saved spots in the Spots tab.
7. **Log a catch** — go to the Journal tab and tap "+" to record a catch with date, species, weight, and notes.
8. **Browse the species guide** — the Guide tab has habitat info, best baits, and seasonal tips for all 20 species.

---

## Features

- **Fishing score (0–100):** Combines pressure trend, temperature, solunar windows, tide stage (saltwater), wind, and rain probability
- **24-hour hourly forecast:** See how conditions change throughout the day
- **Solunar windows:** Major and minor feeding periods based on moon position, modulated by moon phase
- **Tide chart:** 48-hour tide height chart for US coastal locations (NOAA data)
- **20 species:** 10 freshwater, 10 saltwater — each with species-specific temperature scoring
- **Local species finder:** Shows which species have been observed near you using iNaturalist data
- **Saved spots:** Save multiple fishing locations and check forecasts for each
- **Fishing journal:** Log your catches with date, location, species, weight, and notes
- **Species guide:** Habitat, best baits, seasonal patterns, and fun facts for all 20 species

---

## Data Sources

| Data | Source |
|------|--------|
| Weather (temperature, pressure, wind, rain) | [Open-Meteo](https://open-meteo.com) — free, no account required |
| Tide predictions | [NOAA CO-OPS](https://tidesandcurrents.noaa.gov) — US coastal only |
| Solunar windows + moon phase | Calculated on-device (Jean Meeus astronomical algorithms) |
| Local species sightings | [iNaturalist](https://www.inaturalist.org) — research-grade observations within 80 km |

---

## FAQ

**Why is my tide chart missing?**  
Tide data is only available for US coastal locations via NOAA. If you're inland or outside the US, this section will show "Tide data unavailable for this location."

**How is the fishing score calculated?**  
Freshwater score: pressure trend (30 pts), temperature (20 pts), pressure absolute (15 pts), solunar windows (15 pts), wind (10 pts), rain (5 pts).  
Saltwater score: pressure trend (25 pts), tide stage (25 pts), temperature (15 pts), solunar windows (15 pts), pressure absolute (10 pts), wind (5 pts), rain (5 pts).

**What does "local species" mean?**  
The app checks iNaturalist for research-grade sightings of each species within 80 km of your location. Species with confirmed nearby observations are highlighted in green.

**Does the app require an account or subscription?**  
No. The Bite is free with no account, no subscription, and no ads.

**Is my location data stored or shared?**  
No. Your location is only used to query the weather, tide, and species APIs directly from your device. See our [Privacy Policy](PRIVACY_POLICY.md) for details.

---

## Contact & Support

For questions, bug reports, or feature requests, please contact:

**Email:** ou6066@gmail.com

---

## Privacy Policy

[View Privacy Policy](PRIVACY_POLICY.md)
