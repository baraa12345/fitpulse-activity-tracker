# FitPulse: Smart Activity & Calorie Tracking System

A software engineering project for CS3151 Software Engineering at Effat University (Spring 2026, supervised by Dr. Passent Elkafrawy). FitPulse is a design for a wearable health companion: a smartwatch paired with a mobile app that tracks activity, works out the user's calorie balance, and suggests meals and workouts.

This repository has the **clickable UI prototype** and the **full project report**.

![All prototype screens](screenshots/all_screens.png)

## The problem
Most fitness apps show numbers (steps, heart rate, calories) but don't tell users what to do next. FitPulse brings smartwatch tracking, food logging, calorie balance, meal and workout suggestions, reminders and progress charts together in one app.

## What's in the prototype
- **Home:** calorie balance ring (burned vs consumed), steps, heart rate and daily goals.
- **Food log:** meals by time of day, with protein, carbs and fat totals.
- **Workout plan:** today's session with exercises you can tick off.
- **Meal suggestions:** daily meals that fit the calorie target, with macros.
- **Progress:** weight goal tracking and weekly steps chart.
- **Notifications:** reminder settings and recent alerts.

## What's in the report
Market study and feasibility, business model canvas, literature review, competitor analysis, user personas and stories, functional and non-functional requirements with a traceability matrix, and five detailed use cases:
1. Profile and goal setup
2. Sync smartwatch activity
3. Track calories in and out
4. Generate diet and workout recommendations
5. Notifications, reminders and progress feedback

## How to run
Open `index.html` in a browser and tap the icons in the bottom bar to switch screens. It's a single HTML file with no build step.

## Project structure
```
index.html                     clickable UI prototype (HTML, CSS, JavaScript)
docs/FitPulse_Final_Report.pdf full software engineering report (35 pages)
screenshots/                   one image per screen, plus all_screens.png
```

The prototype is a front-end design mock-up with sample data. It does not connect to a real smartwatch or back end.

## Team
Omar Abdulkarim, Albaraa Mashaab and Faisal Yahya (the report doesn't split the work by person).

Portfolio case study: https://baraa12345.github.io/#fitpulse
