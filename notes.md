Prediction: I changed notes.js to add a helper function and renamed a variable in store.js

## Claude's Summary

What changed:
1. `notes.js`: added `formatTimestamp()`, which returns the current date and time as text. It sits after `main();` at the end of the file and nothing calls it.
2. `lib/store.js`: renamed `data` to `savedNotes` in `remove()`.
3. `lib/config.js`: added `const APP_NAME = "My Notes";` after the exported object.

Things that look unintended:
1. My first `store.js` edit broke the app. It added `const savedNotes = loadNotes();`, but there's no `loadNotes` function (the existing one is `load`), so every command crashed. `savedNotes` was also never used. That line has since been removed.
2. The rename in `remove()` was only half done. Only the declaration was renamed, and the next lines still used `data`, so deleting a note crashed with `ReferenceError: data is not defined`. The rest of `remove()` now uses `savedNotes` too.
3. `APP_NAME` in `config.js` doesn't do anything. It's declared after `module.exports`, so other files can't use it.
4. `formatTimestamp` is never used.

## Reflection

Claude caught the stray `APP_NAME` change in `config.js`. It also caught two bugs I'd introduced in `store.js`: a call to a function that doesn't exist, and a rename I only half finished, which broke deleting notes.

The extra line I added at the end of `lib/store.js`, `const savedNotes = loadNotes();`, also looked like a stray edit: its value was never used anywhere. Claude flagged it as unintended, as well as spotting that `loadNotes()` doesn't exist. It was first changed to `load()` to stop the crash, then removed, so it's no longer in the code.
