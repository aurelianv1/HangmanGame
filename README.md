# Hangman Game

A Hangman game for Windows built with **WPF** on .NET 10, following the MVVM pattern.

## Features

- **Users**: create a player with an avatar picture, pick an existing one, or delete it
  (together with their saved games and statistics)
- **Categories**: Cars, Movies, Countries, Rivers, or all of them mixed
- **Levels**: win 3 words in a row to win the game; each word has a 30-second timer and allows
  6 wrong guesses
- **Save and load**: save a game in progress and continue it later from *File → Open Game*
- **Statistics**: games played and won per user and category
- **About** window

## Project structure

```
HangmanGame/
├── Views/          XAML windows: login, game, open game, statistics, about
├── ViewModels/     LoginViewModel, GameViewModel, BaseViewModel
├── Models/         User, GameState, Statistics
├── Services/       UserService, GameService, StatisticsService (JSON storage)
├── Commands/       RelayCommand
└── Data/words.json word lists by category
```

Users, saves and statistics are stored as JSON files in the `Data` folder next to the executable.

## Running

Requires Windows and the .NET 10 SDK.

```bash
dotnet run --project HangmanGame
```

Or open `HangmanGame.slnx` in Visual Studio or Rider.
