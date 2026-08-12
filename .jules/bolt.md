# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.
## 2024-08-12 - HashMap vs Nested Loop in Java
**Learning:** Replaced an O(N*M) nested loop (where N is audio mappings and M is CSV rows) with an O(N+M) HashMap lookup in `prepareTasks`. While standard, remembering that CSV datasets can easily scale to thousands of rows makes this O(1) map lookup critical for UI responsiveness on the main thread.
**Action:** Whenever cross-referencing two datasets (like mappings and CSV data), immediately reach for a HashMap index rather than nested loops.
