# Flutter Keys: Swapping Colored Tiles

A small Flutter app with two colored squares and a button that swaps them.
I made it for the lesson about **Keys** in the Flutter course on Stepik.

I followed the lesson, and I used AI to understand how Flutter matches widgets and to fix errors.

## What the app does

- Shows two squares with random colors
- The button in the bottom right corner swaps their places

## How it works

- `ColorWidget` creates a random color with `GenerateColor.getColor()`
- The two widgets are stored in a list (`tiles`)
- `swapTiles()` moves the first widget to the second place inside `setState`
- Flutter rebuilds the row and the squares change places

## What I learned

- How Flutter compares widgets in a list by their type and position
- Why Keys exist (`Key`, `ValueKey`, `UniqueKey`) and when they are needed
- That a `StatelessWidget` with a plain color field swaps correctly without keys,
  but a `StatefulWidget` keeps its state in the old position, so it needs a key
- Generating random colors with `Random` and `Color.fromARGB`
- `setState`, `FloatingActionButton` and lists of widgets
