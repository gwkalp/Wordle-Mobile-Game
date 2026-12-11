# Word Crush: Turkish Word Puzzle

A mobile word game in Flutter. You drag across neighboring letters on a grid to form Turkish words; valid words disappear, new letters fall in, and you score points. Words are checked against a Turkish dictionary of about 49,000 words.

## Gameplay

- **Grid:** 6×6, 8×8 or 10×10
- **Moves:** 15, 20 or 25 per game
- **Words:** select at least 3 touching letters. A word that isn't in the dictionary still costs a move.
- **Market:** spend gold (10,000 to start) on jokers
- **Jokers:**
  - *Lollipop:* removes one letter
  - *Wheel:* clears the whole row and column of the tapped letter
  - *Swap:* swaps two neighboring letters
- **Scoreboard:** each game's date, score, duration, word count and longest word

The username, gold, jokers and scoreboard are stored on the device with `shared_preferences`.

## Screens

Splash → login (username) → main menu → game settings → game, plus market and scoreboard.

## Run

```sh
flutter pub get
flutter run
```

The dictionary is in `assets/sozluk.txt`.

## Stack

Flutter · Dart · shared_preferences
