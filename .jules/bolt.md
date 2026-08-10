# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2026-08-10 - Expensive Data Lookup in Iteration
**Learning:** Found that `findScriptTextById` was searching through the entire `csvData` for each `AudioMapping` in a loop, resulting in an O(n²) time complexity. Repeated list searches during batch operations can be a significant bottleneck.
**Action:** Always prefer converting a list into a `HashMap` for O(1) lookups before iterating over another collection to resolve data relationships, changing the overall complexity from O(n²) to O(n).
