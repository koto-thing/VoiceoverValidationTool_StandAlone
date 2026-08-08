# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2026-08-08 - O(N²) Loop Bottleneck in prepareTasks
**Learning:** The `prepareTasks` function iterated over audio mappings and used `findScriptTextById` for each item, which in turn performed a linear search over the entire CSV data, creating an O(N * M) bottleneck. For large CSV files, this can block the UI thread and degrade application responsiveness.
**Action:** When matching elements between two datasets, replace nested iteration (O(N²)) with HashMap lookups (O(N + M)) by pre-computing a lookup map for the target data. This is especially important for UI threads.
