Prediction: I changed notes.js to add a helper function and renamed a variable in store.js

## Claude's Summary

What changed:
1. `notes.js`: added `formatTimestamp()`, which returns the current date and time as text. It sits after `main();` at the end of the file and nothing calls it.
2. `lib/store.js`: added `const savedNotes = loadNotes();` after `module.exports`.
3. `lib/config.js`: added `const APP_NAME = "My Notes";` after the exported object.

Things that look unintended:
1. The `store.js` change broke the app. There's no `loadNotes` function (the existing one is `load`), so every command crashed with `ReferenceError: loadNotes is not defined`. `savedNotes` is also never used.
2. There's no variable rename. The `store.js` change adds a new line; nothing was renamed.
3. `APP_NAME` in `config.js` doesn't do anything. It's declared after `module.exports`, so other files can't use it.
4. `formatTimestamp` is never used.

The crash is fixed in this branch: `loadNotes()` is now `load()`.

## Reflection

Claude caught the stray `APP_NAME` change in `config.js`. It also caught that my `store.js` edit called a function that doesn't exist and crashed the app, and that I never actually renamed a variable, so my prediction was wrong about that.
Claude's Summary
Added a helper function in notes.js.
Renamed the variable notes to savedNotes in lib/store.js.
Found an additional change in config.js that appears unrelated to the main update.
Reflection
Claude correctly identified the helper function and the variable rename. It also flagged the extra change in config.js as a possible unintended edit, which was the stray change I had added for the exercise.
