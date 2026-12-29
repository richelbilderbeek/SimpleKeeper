<!-- markdownlint-disable MD013 --><!-- Tables cannot be split up over lines, hence will break 80 characters per line -->

# Requirements

These are the requirements of SimpleKeeper,
as collected from its code, screenshots and GitHub issues.
The sections on the technique, releases, continuous integration and website
follow the requirements of
[Maziak](https://richelbilderbeek.github.io/maziak/requirements/).

The status of a requirement is 'Done' or 'To do'.
Its proof links to where the requirement is fulfilled,
such as the code, a test or a screenshot, or to its GitHub issue.
A requirement that is 'To do' without a link has no GitHub issue yet.

## 1. Requirements

The requirements of these requirements.

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R1.1 | All requirements are kept in [`docs/requirements.md`](requirements.md), in a table for each section | Done | [1](requirements.md) |
| R1.1.1 | A table of requirements has the columns 'ID' (such as `R1.1`), 'Requirement' (its text), 'Status' and 'Proof' | Done | [1](requirements.md) |
| R1.1.2 | The status of a requirement is 'Done' or 'To do' | Done | [1](requirements.md) |
| R1.1.3 | The 'Proof' column links to one or more pieces of proof that the requirement is done: a test in the code, a screenshot or a GitHub issue that has been closed with success | To do | - |
| R1.1.4 | The pieces of proof are numbered, e.g. '1, 2, 3' | Done | [1](requirements.md) |
| R1.1.5 | The proof for a requirement with the 'To do' status always links to a GitHub issue | To do | - |
| R1.2 | Each requirement has a number, `Ra.b`, where `a` is its section and `b` its place in the section (and `Ra.b.c` for a part of a requirement) | Done | [1](requirements.md) |
| R1.2.1 | Each requirement that is done is tested by one minimal test, of which the documentation says which requirement it tests, such as `/// Tests R1.2: ...` | To do | - |
| R1.3 | The section headings are numbered successively, starting at 1, such as '1. Requirements'. The requirements of a section start with the number of their section, such as `R1.`, and are numbered successively, as are their parts | Done | [1](requirements.md) |
| R1.4 | When a requirement mentions another section, such as [the landscape](#3-landscape), [the controls](#5-controls) or [the imps](#7-imps), it links to that section | Done | [1](requirements.md) |

## 2. Game

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R2.1 | SimpleKeeper is a simple Dungeon Keeper clone | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/README.md#L3) |
| R2.2 | The game is for two players, red and blue, that play at the same time at the same computer | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/player.h#L5), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L84), [3](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L90) |
| R2.3 | The red player starts at the left, the blue player at the right | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/player.h#L6), [2](../Screenshots/SimpleKeeper_0_10.png) |

## 3. Landscape

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R3.1 | The landscape is a grid of 30 x 20 squares | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/main.cpp#L12), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L19) |
| R3.2 | The landscape starts filled with walls, except for one room of 5 x 5 squares for each player | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L36), [2](../Screenshots/SimpleKeeper_0_10.png) |
| R3.3 | In the center of each room is the dungeon heart of that player. Both hearts look different | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L59), [2](../Screenshots/SimpleKeeper_0_10.png) |
| R3.4 | When a wall is mined, there is a floor below it | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/landscape.cpp#L22) |
| R3.5 | The landscape can be loaded from a map made with the [Tiled map editor](https://github.com/bjorn/tiled) | To do | [1](https://github.com/richelbilderbeek/SimpleKeeper/issues/1) |

## 4. Cursors

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R4.1 | Each player has a cursor: a red and a blue square outline | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/cursor.cpp#L10), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/cursor.cpp#L18), [3](../Screenshots/SimpleKeeper_0_10.png) |
| R4.2 | The cursor of a player starts at the dungeon heart of that player | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/cursor.cpp#L9), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/cursor.cpp#L17) |
| R4.3 | A cursor moves up, down, left and right, one square at a time, also over walls | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L110) |
| R4.4 | A cursor that leaves the landscape at one side, comes back at the opposite side | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L110) |

## 5. Controls

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R5.1 | The red player moves [the cursor](#4-cursors) with `W` (up), `A` (left), `S` (down) and `D` (right) | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L84) |
| R5.2 | The red player selects a square with `Q` and unselects it with `E` | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L88) |
| R5.3 | The blue player moves [the cursor](#4-cursors) with `O` (up), `K` (left), `L` (down) and `;` (right) | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L90) |
| R5.4 | The blue player selects a square with `I` and unselects it with `P` | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L94) |
| R5.5 | A key can be held down to repeat its action. Holding down a key to select and a key to move, selects all squares on the way | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L84), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L119) |

## 6. Selecting squares

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R6.1 | A player selects squares to let [the imps](#7-imps) of that player mine these | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/monster.cpp#L32) |
| R6.2 | A selected wall is shown in the color of the player that selected it | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/landscape.cpp#L166), [2](../Screenshots/SimpleKeeper_0_10.png) |
| R6.3 | Both players can select the same square | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/landscape.cpp#L281) |
| R6.4 | Unselecting a square removes the selection of both players | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/landscape.cpp#L279) |

## 7. Imps

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R7.1 | Each player starts with one imp, in the room of that player | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L32), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game.cpp#L33), [3](../Screenshots/SimpleKeeper_0_10.png) |
| R7.2 | The imps of the red and blue player look different | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/textures.cpp#L17), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/textures.cpp#L25), [3](../Screenshots/SimpleKeeper_0_10.png) |
| R7.3 | An imp looks in the direction it walks in and is animated | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/monster.cpp#L106), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/monster.cpp#L76) |
| R7.4 | An imp cannot walk through walls or dungeon hearts | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/landscape.cpp#L79) |
| R7.5 | An imp stands still when its player has not selected any squares | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/monster.cpp#L66) |
| R7.6 | An imp walks to the closest square its player has selected, if it can be reached | To do | - |
| R7.7 | An imp mines a wall that is selected by its player, when it has reached it | To do | - |
| R7.8 | An imp only mines walls that are [selected](#6-selecting-squares) by its own player | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/monster.cpp#L32) |

## 8. Screen and sound

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R8.1 | The game is shown in a window of 960 x 640 pixels, with the title 'SimpleKeeper' | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/main.cpp#L12), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.h#L28), [3](../Screenshots/SimpleKeeper_0_10.png) |
| R8.2 | The width and height of the window are at least 96 pixels, and are multiples of 32 | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window_test.cpp#L7), [2](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window_test.cpp#L9) |
| R8.3 | The window can be closed with the mouse, which ends the game | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L77) |
| R8.4 | The game has music, that is repeated | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/game_window.cpp#L52) |

## 9. Technical

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R9.1 | The code is at <https://github.com/richelbilderbeek/SimpleKeeper> | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper) |
| R9.2 | Written in a modern version of C++ | To do | - |
| R9.3 | The game uses a modern version of SFML | To do | - |
| R9.4 | The code compiles without warnings | To do | - |
| R9.5 | The game can be started from any folder | To do | - |
| R9.6 | The game is free software, with the GPL 3.0 license | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/LICENSE) |
| R9.7 | The sources of the sprites and music are credited | Done | [1](https://github.com/richelbilderbeek/SimpleKeeper/blob/7f300b7656a5aab6f2db4ced391e56f9590cb456/README.md#L7) |
| R9.8 | SimpleKeeper has a 100% code coverage | To do | - |

## 10. Platforms and release

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R10.1 | The game is cross-platform: it runs on Linux and Windows | To do | - |
| R10.2 | A new release is created when a version tag is pushed | To do | - |

## 11. Continuous integration

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R11.1 | A CI script checks that the game builds and that its tests pass | To do | - |
| R11.2 | A CI script checks that the code coverage is 100% | To do | - |
| R11.3 | A CI script checks the style of all Markdown files | To do | - |
| R11.4 | A CI script checks the spelling of all Markdown files | To do | - |
| R11.5 | A CI script checks for broken links | To do | - |

## 12. Website

| ID | Requirement | Status | Proof |
| ---- | ------------- | -------- | ------- |
| R12.1 | There is a Zensical website about the game, that is updated by a CI script | To do | - |
| R12.2 | The website has screenshots of the game, of the current and older versions | To do | - |

<!-- markdownlint-enable MD013 -->
