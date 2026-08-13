# Bolt's Journal

## 2024-05-31 - Expensive Model Loading in Iteration
**Learning:** Found that `whisper.load_model(model_name)` was being called inside `recognize_audio_whisper` for every single task being processed in a loop. Loading ML models repeatedly per task rather than initializing once per process dramatically slows down batch processing.
**Action:** Always check if heavy resource loading (like ML models or database connections) can be pulled out of loops or cached globally when processing batches of tasks.
## 2026-08-13 - Parallel Batch Processing
**Learning:** In script architectures where the core bottleneck is I/O (Google API) or parallelizable CPU work (Sphinx/Whisper on separate processes/threads), running tasks sequentially in a `for` loop is a massive performance loss.
**Action:** Always consider `concurrent.futures.ThreadPoolExecutor` or `ProcessPoolExecutor` when performing batch operations over items where tasks are independent and can be executed concurrently.
