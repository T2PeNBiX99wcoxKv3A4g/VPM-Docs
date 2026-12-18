# Avatar Batch Uploader

**Avatar Batch Uploader** stores VRChat avatar upload metadata on each avatar root, indexes avatars across scenes
and prefabs, and uploads them in batches for Windows, Android and iOS through the VRChat SDK.

Open **Tools &gt; YKYToolkit &gt; Avatar Batch Uploader**.

## Requirements

- The VRChat Avatars SDK (`com.vrchat.avatars`) must be installed. It is a soft dependency: the package does not
  depend on it. Without it the runtime types `AvatarUploadSettings` and `AvatarUploadRegistry` still exist, but the
  custom Inspector, thumbnail capture and batch uploader window/service are compiled out. The Editor assembly defines
  `YKYTOOLKIT_VRC_AVATARS` from a `com.vrchat.avatars` version define and wraps the uploader Editor code in
  `#if YKYTOOLKIT_VRC_AVATARS`.
- Sign in to VRChat through the VRChat SDK control panel with an account that has permission to publish avatars.
- Install Unity build support for each upload target you want to use (Windows, Android, iOS).
- Exit Play Mode before starting an upload.

## Avatar Upload Settings component

Add the component to the avatar root that has a `VRCAvatarDescriptor` through
**Add Component &gt; YKY Toolkit &gt; Avatar Upload Settings**. A warning is shown in the Inspector when the
GameObject has no `VRCAvatarDescriptor`; some upload features require the descriptor on the same GameObject.

The component is stored on the avatar and implements `IUtilsEditorOnly` (VRChat SDK `IEditorOnly`), so the VRChat SDK
strips it during a build and it is not uploaded with the avatar. Because the metadata lives on the avatar itself,
deleting the Blueprint ID from the `PipelineManager` does not lose these settings.

### Basic metadata

| Field | Description |
|-------|-------------|
| Avatar Name | Uploaded avatar name. When empty, the GameObject name is used and the Inspector shows a hint. Adding the component fills it with the GameObject name. |
| Visibility | **Private** (default) or **Public**; sent as the VRChat release status `private` or `public`. |
| Primary Style / Secondary Style | VRChat avatar styles fetched from the VRChat API. **Refresh Styles** reloads the list; **Not Specified** leaves the style empty. A Secondary Style can only be selected after a Primary Style, and clearing the Primary Style clears the Secondary Style. Saved IDs that are not in the fetched list appear as **(Unknown) ID**. |
| Description | Avatar description sent to VRChat. |

### Content warnings and tags

- **Content Warnings** — five checkboxes with a `x/5 Selected` counter: Sexually Suggestive (`content_sex`),
  Adult Language and Themes (`content_adult`), Graphic Violence (`content_violence`), Excessive Gore
  (`content_gore`) and Extreme Horror (`content_horror`). Selected warnings are uploaded to VRChat as tags together
  with the metadata.
- **VRChat Tags** — VRChat author tags. Enter a tag and press **Add** (or Enter) to add it; **Remove** deletes one.
  Tags are displayed without the prefix and uploaded as `author_tag_<name>`. Input is trimmed, lowercased and spaces
  become underscores. Duplicates are ignored ignoring case.

### Project tags

Project tags are local categories stored in the project registry. They only filter the batch uploader and are never
uploaded to VRChat.

- **Tags on this avatar** lists the tags assigned to this component; **Remove** removes one from this avatar.
- **Project tags** lists the project-wide tags that are not assigned yet; **Add** assigns one to this avatar.
- **Add Project Tag** adds a new tag to the project registry and assigns it to this avatar.

### Thumbnail

The **Thumbnail** section shows the current preview and asset path (or **No thumbnail**) and offers:

- **Select Image...** — choose a PNG, JPG or JPEG file. The image is converted to PNG and copied to
  `Assets/YKYToolkit/AvatarUploader/Thumbnails/<avatar>_<id>.png`; the previous thumbnail in that folder is deleted.
- **Capture In Scene** — renders the assigned **Capture Camera** to a 1200×900 PNG and saves it in the same folder.
  It works in a scene and on prefab assets (the prefab is loaded into a temporary preview scene; the camera must be a
  child of the prefab root).
- **Clear** — unassigns the thumbnail and deletes the previous PNG if it is inside the Thumbnails folder.
- **Capture Camera** — the camera used by **Capture In Scene**.
- **Create Camera Under Avatar** — creates or reuses a child named `Avatar Upload Thumbnail Camera` with a Camera
  component, assigns it and positions it from the `VRCAvatarDescriptor` portrait camera offsets when available
  (otherwise local position `(0, 1.3, 1.2)` and rotation `(0, 180, 0)`). On a persistent prefab asset, open the
  prefab in Prefab Mode first.

The capture options below the section are saved on the component:

- **Fill Background** — fills the capture with **Background Color** instead of the camera's own clear settings.
  **Background Color** is shown when enabled and is always opaque.
- **Use Post Processing** — enables post-processing on the camera during capture. It needs a `PostProcessLayer` from
  the Post Processing package; if Post Processing is not available, a warning is logged and the capture continues
  without it. The camera's `PostProcessLayer` state is restored afterwards.

When uploading, the thumbnail is center-cropped to a 4:3 800×600 PNG for VRChat. A thumbnail is required when a new
VRChat avatar record has to be created. For an existing record, the image is updated only when a thumbnail is set.

## Registry and project tags

Settings are registered automatically when the component is enabled or edited. The project registry is created on
demand at `Assets/YKYToolkit/AvatarUploader/AvatarUploadRegistry.asset` inside the project's `Assets` folder, so
project tags and the avatar index stay with the project. It stores the project-wide tag list and one entry per avatar:

- Prefab assets are referenced by prefab path.
- Scene objects are referenced by scene path and GlobalObjectId, with the hierarchy path as a fallback.
- The entry also caches the avatar name, project tags and thumbnail path, so the window can list and filter avatars
  without opening scenes.

The window's **Refresh** scans all prefabs and all saved scenes (`.unity`) under `Assets/`, updates entries and removes stale ones. Scenes that are not currently open are opened additively one at a time, scanned, and closed again without changes unless the component needed its missing uploader ID or normalized project tags saved.
A project tag still assigned on a component is registered again on the next refresh, even after it was removed from
the registry with **Remove Tag**. To remove a tag from one avatar, use **Remove** in its Inspector.

If another asset already exists at the registry path, the registry cannot be saved; the toolkit logs an error and uses
a temporary in-memory registry until that asset is moved or removed.

## Batch Uploader window

### Header

The header shows **Refresh**, the VRChat sign-in state, the active build target and whether the VRChat SDK control
panel is open, plus warnings when you are not signed in, no build support is installed or the active build target is
unsupported. You can still start an upload while signed out; if sign-in is required, the upload preparation reports a
sign-in error.

### Filter and list

- The **Tag** dropdown switches between **All Avatars (N)** and each project tag with its avatar count.
- The search box matches avatar name, asset path, hierarchy path, registry ID and project tags, ignoring case.
- The tag text field with **Add Tag** and **Remove Tag** adds and removes project tags in the registry.
- Each list row shows the thumbnail (or a placeholder), avatar name, **Prefab** or **Scene** badge, asset path (scene
  objects also show their hierarchy path) and `#` project tags.
- Selecting a row fills the detail card with the thumbnail, name, source and location, project tags, **Ping** and
  **Remove from List**. Double-clicking a row also runs **Ping**.
- **Ping** selects and reveals the asset in the Project window. **Remove from List** only removes the registry entry;
  the asset is not deleted and **Refresh** finds it again while the component exists.

### Upload targets and options

**Upload Targets** selects Windows, Android and iOS. A platform whose Unity build support module is not installed is
disabled. Initially Windows (when supported) and the active build platform (when supported) are selected; if neither
is supported, the first supported platform is selected.

| Option | Default | Description |
|--------|---------|-------------|
| Continue on error | On | Keep uploading the remaining avatars when one avatar fails. |
| Rollback build platform | On | Restore the original active build target after the batch finishes. It tries up to two times and logs a warning if it cannot restore it. |
| Retry count | 2 (0–10) | Retries for failed upload API operations (thumbnail, bundle, metadata). |
| Delay (s) | 1 (0–60) | Delay in seconds between uploads and retries. |

The **Upload N Avatars · platforms** button uploads every avatar matching the current filter, not only the selected
row, to the selected platforms. **Cancel** is available while the batch is running.

The progress section shows the progress bar, current message, current avatar and platform, and completed/total
counts (avatars × platforms). The **Results** list below shows one row per avatar and platform with a **Success**,
**Failed**, **Skipped** or **Cancelled** badge; its detail shows the Blueprint ID and/or message. It also has a summary
count and **Copy Log**, which copies a timestamped log to the clipboard. Related controls are disabled while an
upload is running.

## Upload flow

1. **VRChat SDK preparation**: fails in Play Mode. It loads the VRChat remote config and cached credentials, fetches
   the current user and checks the `canPublishAvatars` permission. It opens the VRChat SDK control panel when needed
   and waits up to 30 seconds for the SDK avatar builder to be available and idle (not building or uploading).
2. **Platform order and switching**: if the active platform is selected it is processed first and the remaining
   platforms follow the selection order. Windows maps to StandaloneWindows64, plus Android and iOS. When the active
   build target differs, it is switched asynchronously. The batch state is saved in SessionState and resumes
   automatically after a domain reload caused by the switch; pending state older than 12 hours is discarded. If a
   platform has no build support at runtime, its avatars are recorded as skipped.
3. **Scene and prefab handling**:
   - Prefab assets: a clone is instantiated in a temporary additive scene saved as
     `Assets/YKYToolkit/AvatarUploader/Temp/upload-<guid>.unity`. `AvatarUploadSettings` is removed from the clone
     before building because the VRChat SDK rejects custom MonoBehaviours. The temporary scene and asset are cleaned
     up after each avatar, and orphaned temporary scenes are cleaned up on start and resume.
   - Scene objects: the source scene object is used in place. If its scene is not loaded, it is opened additively and
     closed afterwards. Inactive hierarchy objects are temporarily activated and restored. `AvatarUploadSettings` is
     left on the object because it implements `IEditorOnly` and is stripped by the SDK build. A missing
     `PipelineManager` is added when needed.
4. **VRChat record creation and update**:
   - Empty Blueprint ID: creates a new VRChat avatar record from the component values (avatar name, description,
     content warnings and author tags, visibility). A thumbnail is required. The returned Blueprint ID is written
     back to the source `PipelineManager` and the registry (the prefab is saved; the scene is marked dirty and saved
     when it has a path). Deleting the Blueprint ID later does not lose the component settings; the next upload
     creates a new record from them.
   - Existing Blueprint ID: fetches the current record. If it belongs to another VRChat user the upload fails with a
     message suggesting clearing the Blueprint ID in `PipelineManager` to upload it as a new avatar. If the record is
     not found (HTTP 404), a new record is created from the component values (a thumbnail is required) and the new ID
     is saved. If the record exists, existing tags that start with neither `content_` nor `author_tag_` are kept, and
     the metadata is updated from the component.
   - Before building, the VRChat copyright upload consent (`content.copyright.owned`) is checked and recorded when
     needed.
5. **Build and upload**: builds the avatar bundle with the VRChat SDK avatar builder in Publish mode. It uploads the
   thumbnail when present (800×600), uploads the bundle, then updates the avatar info (name, description, tags,
   visibility, primary/secondary styles). Retryable API errors are retried up to **Retry count** with **Delay (s)**
   between uploads and retries; "This file was already uploaded" is skipped as already uploaded. When **Continue on
   error** is off, the first failed avatar stops the batch and marks the rest skipped. **Cancel** stops the batch and
   marks the rest skipped/cancelled.
6. **Platform restore**: when **Rollback build platform** is on, the original build target is restored after the batch
   completes or is cancelled. It tries up to two times and logs a warning if it cannot restore it.

## Notes and troubleshooting

- If the window or menu is missing, check that the VRChat Avatars SDK (`com.vrchat.avatars`) is installed. Without
  the SDK the runtime data types still exist, but the uploader UI and service are compiled out.
- Uploading is not possible in Play Mode. Exit Play Mode first.
- A thumbnail is required to upload a new avatar. Check the error message and set one with **Select Image...** or
  **Capture In Scene**.
- A Blueprint ID owned by another VRChat user fails. Clear the Blueprint ID in `PipelineManager` to create a new
  record.
- For sign-in or avatar publish permission errors, check the account in the VRChat SDK control panel. While another
  SDK build or upload is running, the uploader waits up to 30 seconds for the builder and then fails.
- A disabled platform toggle means its Unity build support module is not installed for this Unity version. Install it
  from Unity Hub.
- If a tag removed with **Remove Tag** comes back after **Refresh**, it is still assigned on the component. Remove it
  in the avatar's Inspector as well.
- The batch switches Unity's active build target. With **Rollback build platform** off, the editor stays on the last
  used platform; when it is on but cannot restore the target, a warning is logged.
- If writing back the Blueprint ID fails, a warning is logged to the Console. The Blueprint ID is still shown in the
  results, so it can be kept with **Copy Log**.
