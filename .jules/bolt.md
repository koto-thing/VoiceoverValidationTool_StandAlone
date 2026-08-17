# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2024-10-24 - ObservableList Update Overhead in JavaFX
**Learning:** Found that `results.add(new ValidationResult(...))` was being called in a loop for each item parsed from Python. Modifying a JavaFX `ObservableList` element-by-element triggers N layout and render passes, causing severe main UI thread blocking when populating tables with large batch results.
**Action:** Always buffer elements in a standard `List` and use `ObservableList.addAll(collection)` to update the UI in a single rendering pass.
