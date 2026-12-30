# SiScore

A CGPA and SGPA calculator for Silicon University B.Tech students, made by Anwesh Dash.

**Live site:** `https://anweshdash1.github.io/siscore/`

## Features

- SGPA for one semester, or CGPA across semesters
- CGPA from subject marks or from each semester's SGPA
- Subjects and credits filled in for CSE, ECE, EEE, EIE and EE-VLSI
- Honours/Minor and Practice School options
- Standard calculator for your own subjects and credits
- Percentage, copy result, reset, and light/dark mode

## Grading used

| Marks | Grade | Points |
|---|---|---|
| 90 to 100 | O | 10 |
| 80 to below 90 | E | 9 |
| 70 to below 80 | A | 8 |
| 60 to below 70 | B | 7 |
| 50 to below 60 | C | 6 |
| 40 to below 50 | D | 5 |
| Below 40 | U | 0 |

Percentage = (CGPA or SGPA − 0.5) × 10

## Privacy

Entered marks are saved in your own browser and are not sent to any server.

## Run it locally

Open `index.html` in a browser. There is nothing to install.

## Update the site

Edit `index.html`, then run:

```bash
git add index.html
git commit -m "describe your change"
git push
```

GitHub Pages usually updates within a few minutes.

## Planned

- Optional Google sign-in with Supabase
- Saving scores to your account

## Note

Check results against your official grade card.
