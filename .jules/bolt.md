# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2025-06-25 - difflib.SequenceMatcher early return optimization
**Learning:** `difflib.SequenceMatcher` performs computationally expensive operations (O(N^2)) to calculate ratio. Adding an early return `if text1 == text2: return 1.0` saves a tremendous amount of CPU time for perfectly identical texts, which is very common in speech recognition success cases.
**Action:** Before performing expensive string comparison / diffing operations, check if the simplest O(1) condition (like string equality) can satisfy the requirement first.
