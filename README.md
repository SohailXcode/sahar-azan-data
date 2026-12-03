# Sahar Azan · announced Hijri month starts

`month-starts.json` tells the Sahar Azan app on which day a Hijri month began in a country, as announced by
that country's moon-sighting committee. The app downloads it (at most every 3 hours, nothing is sent) and uses
it for the Hijri date, Ramadan's first day, Eid and the Sehri alarms. Countries or months not listed use the
calculated calendar (Umm al-Qura) with the country's default adjustment (India, Pakistan, Bangladesh: -1 day).

Served at https://sohailxcode.github.io/sahar-azan-data/month-starts.json (GitHub Pages).

## Format

```json
{
  "v": 1,
  "IN": { "1448-09": "2027-02-09", "1448-10": "2027-03-11" },
  "PK": { "1448-09": "2027-02-09" }
}
```

- `"v": 1` must stay.
- Country: the two-letter ISO code (IN India, PK Pakistan, BD Bangladesh, GB United Kingdom ...).
- Key: Hijri year-month (`1448-09` is Ramadan 1448, `1448-10` Shawwal, `1448-12` Dhul Hijjah).
- Value: the Gregorian date of day 1 of that month in that country (YYYY-MM-DD).
- A date more than 2 days from the calculated calendar is ignored by the app (a typo guard).

## When to update

The evening the committee announces the sighting (29th of the month), at least for Sha'ban, Ramadan, Shawwal
and Dhul Hijjah. Edit the file on github.com (pencil icon), commit; Pages publishes within a few minutes.
Check the JSON is valid before committing (for example at jsonlint.com): a broken file is ignored by the app,
which then keeps its last good copy.

Sources: India, Markazi Ruet-e-Hilal Committee / Imarat-e-Shariah announcements; Pakistan, the Central
Ruet-e-Hilal Committee; Bangladesh, the National Moon Sighting Committee (Islamic Foundation).
