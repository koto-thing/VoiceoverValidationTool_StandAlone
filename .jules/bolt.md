# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2026-08-15 - Hidden O(N^2) Bottlenecks in Data Extraction
**Learning:** Found a performance bottleneck where a UI helper function (`findScriptTextById`) was performing an O(N) array scan inside a loop iterating over M elements, leading to O(N*M) complexity when preparing processing tasks.
**Action:** When extracting mapping data from large arrays or lists (like CSV rows), always pre-compute a HashMap (O(1) lookup) to avoid nested iteration loops.
