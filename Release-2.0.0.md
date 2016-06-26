# Release 2.0.0

## Target Goals

- [ ] Art: Players, background, icons (skills and monsters).
    * Potential source for icons: http://v-play.net/game-resources/16-sites-featuring-free-game-graphics
- [ ] Balance: Working balance.
- [ ] Content: Eight courses, with two weeks of content.
- [x] Interface: Indicators of skill cooldown.
    * Implemented, but very primitive.
- [x] Music: One track for background music, and one track for battle music.
    - [ ] Music should start based on the game state, not the paint method.
- [ ] Persistence: Backward compatibility of saves.
    * Requires versioning system to be live first.
- [ ] Scenes: Tutorial and one week of content.
    - [x] Create JSON schema for cutscenes.
    - [x] Test the cutscene loading in the test method.
    - [ ] Integrate with the other code by making cutscenes a game state.
