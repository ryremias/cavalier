# Cavalier

A phone-first workout, food and progress tracker with a Claude coach, built as a Claude artifact.

## What it does

- **Today:** daily recap (weekly review on Mondays), calorie and protein rings, sleep, weight trend, creatine and sauna check-ins, and quick questions to the coach.
- **Train:** a Push → Pull → Legs → Rest cycle with per-set targets, effort ratings, PRs, a rest timer, exercise swaps, single-arm and single-leg lifts, warm-up sets, a searchable exercise picker, deload weeks and an injury log. A brief before each workout and a debrief after.
- **Cardio:** built-in and custom types (basketball, etc.) with a 1–5 intensity scale for calorie estimates.
- **Food:** Ask Claude estimates a meal from a description or a photo of the meal, its nutrition label, ingredient list or wrapper. Saved meals, quick add, and times on every entry.
- **Progress:** weight, waist, calories, lift charts, a personal-records table, a workout tracker (week, month, year to date, year), progress photos with pose guides, and insights on which habits line up with stronger lifts.
- **Past days and editing:** go back to any day to fill in or correct entries.

## Files

- `index.html`: the whole app (HTML, CSS and JavaScript in one file).
- `thumb.png`: the link preview image.

## Privacy

This repository holds code only. No one's workouts, meals, weights or photos are in it.

When the app runs as a Claude artifact, each person's data is saved in their own private storage, which other viewers can't read. Meal photos sent to Claude for an estimate are not uploaded or saved. Progress photos are stored with the artifact; share it view-only so others can't list them.

Don't commit backup files (`.json`) or screenshots here; `.gitignore` blocks the common ones.
