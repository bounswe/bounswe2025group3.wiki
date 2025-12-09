My contributions focused on implementing robust **Supabase image storage management** on the backend and ensuring correct **image display and upload** on the frontend for the `events` and `waste` features.

### Backend Enhancements (Automatic Image Cleanup)

I significantly enhanced the application's stability and resource management by implementing automatic cleanup of orphaned images in Supabase storage.

  * **Feature:** Implemented pre-delete signals for `Event` and `WasteLog` models to automatically delete the associated image files from Supabase storage when a model instance is deleted. This prevents storage bloat.
  * **Update Handling:** Modified `EventSerializer` and `WasteLogSerializer` to check for and **delete the old image** from Supabase when a record is updated with a new image file, ensuring resources are not wasted on old, unreferenced images.
  * **Utility:** Added a `extract_path_from_url` helper function in `common/supabase_storage.py` to safely extract the storage path required for deletion from the full public URL.
  * **Logging:** Introduced comprehensive Django logging configuration for `apps.events` and `common.supabase_storage` to facilitate debugging and monitoring of storage operations.
  * **Commit Link:** [2ef40ce](https://github.com/bounswe/bounswe2025group3/commit/2ef40ce)

