Prediction: I changed notes.js to add a helper function and renamed a variable in store.js

## Claude's Summary

What changed:
1. `notes.js`: added `formatTimestamp()`, which returns the current date and time as text. It sits after `main();` at the end of the file and nothing calls it.
2. `lib/store.js`: renamed `data` to `savedNotes` in `remove()`.
3. `lib/config.js`: added `const APP_NAME = "My Notes";` after the exported object.

Things that look unintended:
An additional line was added to lib/store.js:
const savedNotes = load();

The value stored in savedNotes was never used anywhere in the file, making it look like a stray or unintended edit. Claude successfully identified this change as potentially unintended.

My original edit also used loadNotes() instead of load(), which caused an error. This issue was later corrected
2. The rename in `remove()` was only half done. Only the declaration was renamed, and the next lines still used `data`, so deleting a note crashed with `ReferenceError: data is not defined`. The rest of `remove()` now uses `savedNotes` too.
3. `APP_NAME` in `config.js` doesn't do anything. It's declared after `module.exports`, so other files can't use it.
4. `formatTimestamp` is never used.

## Reflection

Claude caught the stray `APP_NAME` change in `config.js`. It also caught two bugs I'd introduced in `store.js`: a call to a function that doesn't exist, and a rename I only half finished, which broke deleting notes.
