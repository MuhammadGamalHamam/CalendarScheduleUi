# CalendarScheduleUi

> Calendar UI with a daily schedule panel - pick a day and see the day's meetings - built with Flutter and table_calendar.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![Calendar](https://img.shields.io/badge/Calendar-table__calendar%202-000000)
![Platform](https://img.shields.io/badge/Platform-Mobile-0175C2)

## What is it?

A Flutter calendar UI: a month calendar on top and a dark schedule panel below showing the day's meetings - Daily Meeting, Client Meeting and Design Review. The whole app is a single file.

## Features

- Month calendar with week starting Saturday, chevron navigation and hidden format button
- Selected day highlighted in teal, today in purple
- Dark schedule panel with three meetings and their times and icons
- Custom fonts (Poppins and Inter) throughout
- Floating "+" button for adding (not wired up yet)

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| Calendar | `table_calendar` 2.3.1 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/CalendarScheduleUi.git
cd CalendarScheduleUi
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart    # The whole app: calendar + schedule panel (227 lines)
font/          # Poppins and Inter font files
img/           # Plus-512.png, 3.png (declared, not used in code)
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
