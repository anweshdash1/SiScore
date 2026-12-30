# SiScore – SGPA & CGPA Calculator

SiScore is a lightweight, mobile-friendly web application for
calculating SGPA and CGPA. It includes preconfigured subjects and
credits for Silicon University B.Tech students, along with a standard
calculator for general use.

**Developed by Anwesh Dash**

## Features

- Calculate SGPA using subject marks.
- Calculate CGPA across multiple semesters.
- Enter existing SGPAs directly.
- Preconfigured Silicon University B.Tech subjects and credits.
- Standard calculator for other students.
- Estimated percentage conversion.
- Track academic progress and backlogs.
- Visualize semester-wise SGPA.
- Set a target CGPA.
- Support for applicable honours, minor and subject waivers.
- Download results as PDF through the browser’s print feature.
- Copy calculated results to the clipboard.
- Light and dark themes.
- Automatic local storage.
- Optional Google sign-in and cloud synchronization.
- Installable web application interface.

## Technologies Used

- HTML5
- CSS3
- Vanilla JavaScript
- Supabase for authentication and cloud storage
- Google OAuth
- Vercel for deployment

## Project Structure

``` text
SiScore/
├── contact.html
├── disclaimer.html
├── icon-180.png
├── icon-192.png
├── icon-512.png
├── index.html
├── manifest.webmanifest
├── og-image.png
├── privacy.html
├── publish.py
├── README.md
└── terms.html
```

## Getting Started

### 1. Clone the repository

``` bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Run locally

You can serve the application using Python:

``` bash
python -m http.server 8000
```

Then open `http://localhost:8000`.

### 3. Calculate your result

1.  Choose the Silicon University or standard calculator.
2.  Select the calculation mode.
3.  Enter subject marks or existing SGPAs.
4.  View your calculated SGPA or CGPA.
5.  Optionally copy or export your result.

## Grade Point Table

| Marks    | Grade | Grade point |
|----------|-------|------------:|
| 90–100   | O     |          10 |
| 80–89    | E     |           9 |
| 70–79    | A     |           8 |
| 60–69    | B     |           7 |
| 50–59    | C     |           6 |
| 40–49    | D     |           5 |
| Below 40 | U     |           0 |

These are the grade boundaries implemented in SiScore.

## Percentage Conversion

SiScore uses the following formula:

``` text
Percentage = (CGPA − 0.5) × 10
```

The displayed percentage is rounded to two decimal places and cannot
fall below zero. This conversion should be treated as an estimate and
verified against official university rules.

## Data Storage

SiScore stores calculation data locally in the browser. Users can
optionally sign in with Google to synchronize their saved data across
devices.

The application uses Supabase for authentication and cloud storage.

## Deployment

The project is designed as a static web application and can be deployed
using Vercel or another static hosting platform.

## Disclaimer

SiScore is an unofficial academic calculator and is not issued by
Silicon University. Calculated results and percentage conversions should
be treated as estimates.

## Author

**Anwesh Dash**

Made with ♥ using SiScore.
