# SiScore – SGPA & CGPA Calculator

A mobile-friendly SGPA and CGPA calculator with subjects and credits for Silicon University B.Tech already filled in, plus a standard calculator for everyone else.

**Live:** https://anwesh-siscore.vercel.app/

![SiScore](og-image.png)

> SiScore is an independent student project. It is not affiliated with or endorsed by Silicon University.

## Features

**Calculate**

- SGPA from subject marks, and CGPA from marks or existing SGPAs
- CSE, ECE, EEE, EIE and EE-VLSI branches
- Honours / Minor tracks (GPA shown separately, not counted in CGPA)
- Practice School in semester 7 or 8
- Course waiver: one eligible theory course per semester
- Standard calculator with your own subjects and credits
- Estimated percentage

**Track**

- Semester-wise SGPA progress
- Backlog list
- Target CGPA, with the average you need to reach it

**Use anywhere**

- Save results as PDF or copy them
- Curriculum and syllabus PDFs for each branch
- Light and dark themes
- Installable on your home screen
- Saves in your browser, with optional Google sign-in to sync across devices

## Grading

| Marks    | Grade | Grade point |
|----------|:-----:|:-----------:|
| 90–100   | O     | 10          |
| 80–89    | E     | 9           |
| 70–79    | A     | 8           |
| 60–69    | B     | 7           |
| 50–59    | C     | 6           |
| 40–49    | D     | 5           |
| Below 40 | U     | 0           |

A waived course (grade V) earns credit but no grade points.

```text
Percentage = (CGPA − 0.5) × 10
```

The percentage is an estimate. Check it against official university rules.

## Tech stack

| Technology | Used for |
|------------|----------|
| HTML5, CSS3 | Page structure, responsive layout, light and dark themes, print styles |
| Vanilla JavaScript | Calculations and UI, with no framework or build step |
| localStorage | Saving entries in the browser |
| Supabase (supabase-js 2.120.0) | Authentication, cloud saves and resource files |
| Google OAuth | Sign-in |
| Web app manifest | Installing to the home screen |
| Google Fonts | Sora and Dancing Script |
| Vercel | Hosting |
| Python, Git | Auto-publishing with `publish.py` |

## Run locally

```bash
git clone https://github.com/anweshdash1/SiScore.git
cd SiScore
python -m http.server 8000
```

Open http://localhost:8000.

If you fork the project, replace the Supabase URL and publishable key in `index.html` with your own. Cloud sync needs a `saves` table with `user_id` and `data` (JSON) columns, Row Level Security so users can access only their own row, and Google sign-in enabled.

## Project structure

```text
├── index.html              # The whole app
├── privacy.html
├── terms.html
├── disclaimer.html
├── contact.html
├── manifest.webmanifest    # Install settings
├── icon-180.png
├── icon-192.png
├── icon-512.png
├── og-image.png            # Link preview image
├── publish.py              # Auto commit and push on save
└── README.md
```

## Publishing changes

```bash
python publish.py
```

This watches the files listed in the script, then commits and pushes them when saved. Everything listed becomes public.

## Feedback

Found a wrong subject or credit? Email [anweshdash.tech@gmail.com](mailto:anweshdash.tech@gmail.com) with your branch, semester and a screenshot.

## Author

**Anwesh Dash**
