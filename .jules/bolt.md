# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.

## 2026-08-19 - ObservableList Item Addition Bottleneck in JavaFX
**Learning:** Adding items one-by-one to a JavaFX `ObservableList` (`csvIds.add(item)`) in a loop triggers a layout and rendering pass for each addition. When loading hundreds or thousands of items from a CSV file, audio folder, or validation result, this creates a severe UI freeze and massive performance bottleneck.
**Action:** Always buffer items into a standard `List` (like `ArrayList`) during the loop, and then update the `ObservableList` in a single operation using `setAll(tempList)` or `addAll(tempList)`. This results in a single, much faster rendering pass.
