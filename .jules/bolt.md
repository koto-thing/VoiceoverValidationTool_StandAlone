# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2024-08-11 - Replace O(N^2) Nested Loop with O(1) HashMap Lookup
**Learning:** In `MainViewController.java`, task preparation (`prepareTasks`) was matching CSV entries to audio files using an $O(N)$ linear search `findScriptTextById` inside another loop over `AudioMapping`. For large validation jobs with thousands of audio files, this $O(N^2)$ algorithm would block the UI thread indefinitely.
**Action:** When performing cross-references between two lists (like CSV IDs and Audio Files), construct a `HashMap` upfront for $O(1)$ lookups to bring complexity down to $O(N)$. Also remembered to use `putIfAbsent` to preserve original behavior which returned the first match on duplicate IDs.
