# Avatar Batch Uploader

**Avatar Batch Uploader** stores VRChat avatar upload metadata on each avatar root placed in a scene, indexes the
avatar GameObjects placed in scenes, and uploads them in batches for Windows, Android and iOS through the VRChat
SDK. Only GameObjects placed in scenes are indexed and uploaded. It never scans or uploads prefab assets in
`Assets/` as avatars and never uploads a prefab asset directly; a prefab alone is not an avatar entry. Instantiate
the prefab in a scene and configure or override the component on that scene instance.

Open **Tools &gt; YKYToolkit &gt; Avatar Batch Uploader**.

![Avatar Batch Uploader window](/yky-toolkit/avatar-batch-uploader.png)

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
**Add Component &gt; YKY Toolkit &gt; Avatar Upload Settings**, or add it to the selected scene GameObjects with
**GameObject &gt; YKYToolkit &gt; Add Avatar Upload Settings**. A warning is shown in the Inspector when the
GameObject has no `VRCAvatarDescriptor`; some upload features require the descriptor on the same GameObject. The
GameObject menu lists selected GameObjects without a `VRCAvatarDescriptor` in a VPM.Utils custom dialog and does not
add the component to them.

The component is stored on the avatar and implements `IUtilsEditorOnly` (VRChat SDK `IEditorOnly`), so the VRChat SDK
strips it during a build and it is not uploaded with the avatar. Because the metadata lives on the avatar itself,
deleting the Blueprint ID from the `PipelineManager` does not lose these settings.

A scene can contain multiple avatar GameObjects with their own `AvatarUploadSettings`; their names and settings may
differ. Prefab instances placed in scenes are supported, including components inherited from the prefab and
per-instance overrides such as avatar name, tags and thumbnail. The values and overrides on the scene instance are
what get indexed and uploaded, not the base prefab asset.

### Basic metadata

| Field | Description |
|-------|-------------|
| Avatar Name | Uploaded avatar name. When empty, the GameObject name is used and the Inspector shows a hint. Adding the component fills it with the GameObject name. |
| Visibility | **Private** (default) or **Public**; sent as the VRChat release status `private` or `public`. |
| Upload Platforms | **Windows** (enabled by default), **Android** and **iOS** (off by default). Before a batch upload starts, unsupported avatar × platform combinations are excluded from the queue: an avatar that supports none of the selected platforms is excluded, and a selected platform that no avatar supports is removed. This lets split avatars that share a Blueprint ID only upload to the platforms they support. |
| Primary Style / Secondary Style | VRChat avatar styles fetched from the VRChat API. **Refresh Styles** reloads the list; **Not Specified** leaves the style empty. A Secondary Style can only be selected after a Primary Style, and clearing the Primary Style clears the Secondary Style. Saved IDs that are not in the fetched list appear as **(Unknown) ID**. |
| Description | Avatar description sent to VRChat. |

### Content warnings and tags

- **Content Warnings** — a collapsed-by-default foldout whose header shows the selection count, for example
  `Content Warnings 0/5 Selected`. Expand it to edit the five checkboxes: Sexually Suggestive (`content_sex`),
  Adult Language and Themes (`content_adult`), Graphic Violence (`content_violence`), Excessive Gore
  (`content_gore`) and Extreme Horror (`content_horror`). The collapsed default reduces accidental clicks. Selected
  warnings are uploaded to VRChat as tags together with the metadata.
- **VRChat Tags** — VRChat author tags. Enter a tag and press **Add** (or Enter) to add it; **Remove** deletes one.
  Tags are displayed without the prefix and uploaded as `author_tag_<name>`. Input is trimmed, lowercased and spaces
  become underscores. Duplicates are ignored ignoring case.

### Project tags

Project tags are local categories stored in the project registry. They only filter the batch uploader and are never
uploaded to VRChat. They stay project-local inside the registry asset.

- **Tags on this avatar** lists the tags assigned to this component; **Remove** removes one from this avatar only.
- **Project tags** lists the project-wide tags that are not assigned yet; **Add** assigns one to this avatar.
- **Add Project Tag** adds a new tag to the project registry and assigns it to this avatar.

Project-tag changes on the component update the registry cache automatically. Removing a tag from one avatar does
not delete it from the registry; to delete a project tag everywhere, use **Delete** under
**Manage Project Tags (N)** in the batch uploader window.

### Thumbnail

The **Thumbnail** section shows the current preview and asset path (or **No thumbnail**) and offers:

- **Select Image...** — choose a PNG, JPG or JPEG file. The image is converted to PNG and saved to this avatar's own
  thumbnail file `Assets/YKYToolkit/AvatarUploader/Thumbnails/<avatar>_<id>.png`, where `<avatar>` is the sanitized
  avatar name and `<id>` is the avatar's uploader ID. Replacing a thumbnail only deletes the avatar's own previous
  file; shared or inherited assets are never deleted.
- **Capture In Scene** — renders the assigned **Capture Camera** to a 1200×900 PNG and saves it to the same
  per-avatar file. The capture camera can be a scene camera outside the avatar, in the target scene or another
  loaded scene. A disabled camera component or an inactive GameObject hierarchy is enabled temporarily for the
  capture and restored afterwards. The Camera transform is never moved, and its position, rotation and other
  settings are restored after the capture.
- **Capture isolation** — during **Capture In Scene** and auto capture, objects outside the current avatar are
  temporarily hidden and restored after the render, so other avatars, props, lights and scene visuals do not end up
  in the thumbnail. Objects that VRChat/NDMF strips or hides are respected inside the avatar as well: objects tagged
  `EditorOnly` are hidden, and Modular Avatar reactive visibility rules (such as Object Toggle components, evaluated
  by Modular Avatar's reactive analyzer) hide the objects NDMF would hide in its preview even when the GameObject is
  active. NDMF's scene-view preview hooks are disabled during the capture so the one-shot render is not affected by
  asynchronous preview proxies.
- **Clear** — unassigns the thumbnail and deletes only the avatar's own unique PNG; shared assets are left
  untouched.
- **Capture Camera** — the camera used by **Capture In Scene** and by **Auto capture thumbnail on upload**. It may
  live in the scene outside the avatar, in the avatar's scene or another loaded scene. A camera inside the avatar is
  included in the uploaded avatar; the Inspector shows a warning when the assigned camera is inside the avatar.
- **Capture Whitelist** — a list of scene GameObjects that stay visible during capture in addition to the current
  avatar. Pick any scene GameObject with the object field and press **Add**, or remove it with **Remove**. Existing
  entries are read-only object fields; clicking one selects and pings that GameObject in the Scene. Use it for
  background objects or props that should remain in the thumbnail; whitelisted objects keep their full hierarchy
  visible. Prefab assets are rejected; select scene objects only. Whitelist entries are stored as scene hierarchy
  paths, so prefab variants can keep them across scenes; unresolved paths show as **(Missing)**. When the component is
  added, or when you press **Auto Detect**, scene lights and Reflection Probes in the same scene outside the avatar are
  added to the whitelist automatically so scene lighting is not hidden during capture.
- **Create Scene Capture Camera** — creates or reuses a scene-root object named `Avatar Upload Thumbnail Camera`
  with a Camera component in the avatar's scene, outside the avatar (never as a child of the avatar), assigns it and
  positions it from the `VRCAvatarDescriptor` portrait camera offsets when available (otherwise position
  `(0, 1.3, 1.2)` and rotation `(0, 180, 0)` relative to the avatar root). On a prefab instance placed in a scene,
  the camera assignment is stored as a scene hierarchy path, so prefab variants can keep it and the assignment is
  stored as an override on that scene instance. Selecting a prefab asset shows a warning instead of creating a
  camera.

Every avatar gets its own unique thumbnail asset `<sanitized avatar name>_<uploaderId>.png` under
`Assets/YKYToolkit/AvatarUploader/Thumbnails/`. Assigning a shared or inherited thumbnail, or uploading one, copies
it to the avatar's unique path before upload; clearing or replacing a thumbnail only deletes that avatar's own file
and never touches shared assets.

**Select Image...**, **Capture In Scene** and **Clear** update the registry cache automatically.

The capture options below the section are saved on the component and used by both **Capture In Scene** and
**Auto capture thumbnail on upload**:

- **Fill Background** — fills the capture with **Background Color** instead of the camera's own clear settings.
  **Background Color** is shown when enabled and is always opaque.
- **Use Post Processing** — enables post-processing on the camera during capture. It needs a `PostProcessLayer` from
  the Post Processing package; if Post Processing is not available, a warning is logged and the capture continues
  without it. The camera's `PostProcessLayer` state is restored afterwards.

The thumbnail is center-cropped to a 4:3 800×600 PNG for VRChat when uploading. A thumbnail is required when a new
VRChat avatar record has to be created. For an existing record, the image is updated only when a thumbnail is set.

## Registry and project tags

Adding `AvatarUploadSettings` to a scene GameObject (including a prefab instance or an inherited component) or
editing it in the Inspector registers or updates its entry immediately, without pressing **Refresh**. The project
registry is created on demand at `Assets/YKYToolkit/AvatarUploader/AvatarUploadRegistry.asset` inside the project's
`Assets` folder, so project tags and the avatar index stay with the project. It stores the project-wide tag list and
one scene-only entry per scene avatar GameObject:

- Each entry stores the scene asset path, object hierarchy path, GlobalObjectId, unique uploader ID and last
  registered timestamp. The registry asset has no format version field; entries keep the scene path in the existing
  `assetPath` field.
- The entry also caches the avatar name, project tags and thumbnail asset path, written immediately on registration
  and updated automatically by thumbnail actions (Select Image / Capture In Scene / Clear) and by metadata or
  project-tag edits. Saving a scene also syncs the registry for its components. The window can therefore list, filter
  and preview avatars from the cached metadata without opening their scenes.
- There are no prefab-asset entries or source-kind fields. Each prefab instance placed in a scene is registered as its
  own scene entry, and each scene instance gets a unique uploader ID override in the scene as needed. Legacy entries
  pointing to prefab assets are removed automatically when the registry is loaded.

The `AvatarUploadRegistry` asset also has a UI Toolkit Inspector. It shows the project tags with their avatar counts
and **Delete** buttons, lets you add a project tag, and lists every registered scene avatar from the cached data with
its thumbnail, name, scene path, hierarchy path and project tags. **Rescan Project** runs the same exhaustive scan as
**Refresh** in the batch uploader window, and **Ping** selects and reveals the avatar GameObject (or its scene asset
when the scene is closed). Deleting a tag from this Inspector removes it from the registry and from every avatar in
all saved scenes, just like the batch uploader window.

**Manage Project Tags (N)** in the batch uploader window lists every project tag with its avatar count and a
**Delete** button. **Delete** removes the tag from the project registry and cached entries and scans every saved
scene: dirty open scenes are saved before the change, each other saved `.unity` scene under `Assets/` is opened
additively one at a time, the tag is removed from every `AvatarUploadSettings` component found in those scenes,
modified scenes are saved, and each closed scene is closed again while releasing unused assets and running GC. The
project tag list stays project-local in the registry asset.

The window's **Refresh** performs an exhaustive scan: it scans currently open scenes, and opens every other saved
`.unity` scene under `Assets/` additively one at a time, registers/updates its avatar GameObjects and cached metadata,
then closes the scene again (releasing unused assets and running GC after closing). Closed scenes are saved when
registration had to assign a new uploader ID override or normalize project tags, and dirty open scenes are saved
before their changes are refreshed. It removes stale entries whose scene asset no longer exists or whose component was
removed. In normal use you do not need Refresh to list or preview closed-scene avatars: adding or editing a component
automatically writes its entry and cached name, thumbnail path and project tags into the registry asset, so the window
can work from the cache without opening scenes. Project tags still assigned on a component are registered again when
the component is updated or its scene is saved or refreshed. To remove a tag from a single avatar, use **Remove** in
its Inspector; to delete a tag from the registry and from every avatar in all saved scenes, use **Delete** under
**Manage Project Tags (N)** in the window.

If another asset already exists at the registry path, the registry cannot be saved; the toolkit logs an error and uses
a temporary in-memory registry until that asset is moved or removed.

## Batch Uploader window

### Header

The header shows **Refresh**, the VRChat sign-in state, the active build target and whether the VRChat SDK control
panel is open, plus warnings when you are not signed in, no build support is installed or the active build target is
unsupported. The window polls login, control panel and build target state periodically while idle, so signing in
through the control panel updates the header without reopening the window. Saved VRChat SDK credentials also count as
signed in until the current user is fetched. You can still start an upload while signed out; if sign-in is required,
the upload preparation reports a sign-in error. The header also has **Add Settings to Selected**, which adds
`AvatarUploadSettings` to the selected Scene GameObjects (including prefab instances) and selects the new component in
the Inspector. Selected GameObjects without a `VRCAvatarDescriptor` are listed in a VPM.Utils custom dialog and
skipped.

### Filter and list

- **Include** and **Exclude** each show every project tag with its avatar count. Click tags to toggle a multi-select
  filter: included tags show avatars that have at least one selected tag, excluded tags hide avatars that have any
  selected tag, and an avatar that matches both is excluded. Clicking a tag in one row removes it from the other.
  Excluded tags are saved in the project registry; included tags are kept only while the window is open.
- The search box matches avatar name, scene asset path, hierarchy path, registry ID and project tags, ignoring case.
- The tag text field with **Add Tag** adds project tags to the registry.
- **Export Tags** saves all project tags to a JSON file (`version` and `tags`). **Import Tags** reads such a file
  and merges its tags into the project registry; existing tags are kept and duplicates are ignored. Importing adds
  tags to the registry only and never assigns them to avatars; assign them in each avatar's Inspector or with
  **Add**.
- The **Manage Project Tags (N)** foldout lists every project tag with its avatar count and a **Delete** button.
  **Delete** removes the tag from the registry and cached entries and from every avatar in all saved scenes by
  scanning open scenes and opening closed scenes additively one at a time, saving modified scenes, then closing the
  scenes again with memory cleanup and GC. Deleting is disabled while an upload is running.
- Each list row shows the thumbnail (or a placeholder), avatar name, a badge with the scene name (**Unsaved Scene**
  when the scene has no asset path yet), scene asset path, hierarchy path and `#` project tags.
- Selecting a row fills the detail card with the thumbnail, name, scene name and location, project tags and **Ping**.
  Double-clicking a row also runs **Ping**.
- **Ping** reveals the scene asset in the Project window. The list is derived from scene GameObjects with
  `AvatarUploadSettings`; entries appear and disappear automatically as components are added or removed and the scene
  is saved, with no manual remove-from-list action.

### Upload targets and options

**Upload Targets** are selectable buttons for Windows, Android and iOS. A selected platform uses the accent colour
with a check mark (for example `✓ Windows`), and a summary line below shows **Selected: ...** (or
**Selected: (none)** when nothing is selected). Clicking a button toggles it. A platform whose Unity build support
module is not installed is disabled and shows a hint; clicks are ignored. Initially Windows (when supported) and the
active build platform (when supported) are selected; if neither is supported, the first supported platform is
selected.

| Option | Default | Description |
|--------|---------|-------------|
| Continue on error | On | Keep uploading the remaining avatars when one avatar fails. With **Defer failed avatars to retry pass** on, the first failure skips the remaining first-pass jobs and the batch finishes as failed, but the deferred retry rounds still run for the jobs that already failed. |
| Rollback build platform | On | Restore the original active build target after the batch finishes, is aborted or cancelled, or fails. It tries up to two times and logs a warning if it cannot restore it. |
| Retry count | 2 (0–10) | With **Defer failed avatars to retry pass** on, the number of deferred retry rounds for failed avatars. With it off, the number of retries for failed upload API operations (thumbnail, bundle, metadata). |
| Delay (s) | 1 (0–60) | Delay in seconds between uploads and retries. |
| Defer failed avatars to retry pass | On | The first pass attempts every avatar × platform job once; a failed job is recorded immediately and skipped for now. After all jobs finish, a retry phase retries only failed jobs in rounds up to **Retry count**. In each retry round a failed job is attempted once and waits for the next round if it fails again; results are updated in place, not duplicated. When off, the previous immediate API retry behavior is used. |
| Auto capture thumbnail on upload | On | When the avatar has a **Capture Camera** assigned, the thumbnail is captured once for that avatar before its upload preparation starts (not repeated for each platform or retry), using the same capture isolation, whitelist and capture options, saved to the avatar's unique path, marks the scene for saving and is cropped to 800×600 for upload. The Capture Camera transform is never changed. If capture fails, a warning is logged and upload continues with the existing thumbnail. If no camera is assigned, the existing thumbnail is used. When off, the existing thumbnail is used; the unique copy is still ensured. |

The **Upload N Avatars · platforms** button uploads every avatar matching the current filter, not only the selected
row, to the selected platforms. While the batch is running, the button is disabled and shows **Uploading...**; the
abort buttons in the progress area control the running upload.

The progress section shows the progress bar, current message, current avatar and platform, and completed/total
counts (supported avatar × platform jobs). During an active upload, two UI Toolkit buttons appear in the progress area:

- **Abort After Current** — finishes the current avatar including its build and upload, then stops the batch and
  marks the remaining jobs as skipped.
- **Abort Immediately** — cooperative immediate abort: stops at the next safe checkpoint after blocking SDK/API work
  settles, never interrupting shader or build work mid-way, then cleans up and rolls back (restoring the original
  build target when **Rollback build platform** is on). Remaining jobs are marked skipped/cancelled.

These buttons do not replace Unity's blocking progress bar; work that is already running still finishes before the
abort takes effect. **Abort After Current** is disabled once either abort has been requested, and **Abort
Immediately** is disabled once an immediate abort has been requested.

A separate floating abort window opens automatically after an upload starts and closes automatically when the batch
finishes, is aborted or cancelled, or fails. It shows the same **Abort After Current** and **Abort Immediately**
buttons and the current upload status and stays on top of the Unity Editor. On Windows and Linux it runs as a native
always-on-top window (Win32 / X11) on its own thread; on macOS it uses a native system dialog hosted by `osascript` in
a separate process. In each case the controls keep working even while Unity is blocked by the SDK asset bundle build.
Abort requests made there are applied at the next safe checkpoint and survive the domain reload caused by a platform
switch. The Avatar Batch Uploader window itself is unchanged.

The **Results** list below shows one row per supported avatar and platform job with a **Success**, **Failed**, **Skipped** or
**Cancelled** badge; its detail shows the Blueprint ID and/or message. It also has a summary count and **Copy Log**,
which copies a timestamped log to the clipboard. Deferred retries update the existing row in place instead of adding
another row. Related controls are disabled while an upload is running.

### Resume and crash recovery

- Pending upload state is persisted to `Library/YKYToolkit/AvatarUploader/pending-upload.json` as well as
  SessionState. The file is deleted when an upload completes, is aborted or cancelled, or fails normally, and when a
  new upload starts.
- A normal domain reload such as a platform switch resumes automatically from SessionState without prompting.
  Pending state older than 12 hours is discarded.
- After a Unity crash or restart, if a valid unfinished upload exists in the pending file and SessionState has no
  active state, a VPM.Utils custom dialog (`EditorUtils` / `CustomDialogWindow` from `io.github.ykysnk.utils`) shows
  the processed/total job count and asks **Resume** or **Discard**. **Resume** continues the persisted queue including
  its current phase and retry rounds. **Discard** deletes the pending state. Invalid or stale (older than 12 hours)
  pending files are discarded with a warning in the Console.

## Upload flow

When the upload starts, every avatar's platform support is checked first and avatars or platforms without any supported
jobs are excluded from the queue. Then dirty loaded scenes (including the current scene) are saved and the scene that
was active at that moment is remembered. After all avatars finish, or when the batch is aborted, cancelled or fails, the
editor returns to that recorded scene as the active scene.

1. **VRChat SDK preparation**: fails in Play Mode. It loads the VRChat remote config and cached credentials, fetches
   the current user and checks the `canPublishAvatars` permission. It opens the VRChat SDK control panel when needed
   and waits up to 30 seconds for the SDK avatar builder to be available and idle (not building or uploading).
2. **Platform order and switching**: if the active platform is selected it is processed first and the remaining
   platforms follow the selection order. Windows maps to StandaloneWindows64, plus Android and iOS. When the active
   build target differs, it is switched asynchronously. The batch state is saved in SessionState and in
   `Library/YKYToolkit/AvatarUploader/pending-upload.json` and resumes automatically after a domain reload caused by
   the switch; pending state older than 12 hours is discarded. After a crash or restart the pending file is offered
   for resume with a dialog as described above. If a platform has no build support at runtime, its avatars are
   recorded as skipped.
3. **Scene object handling**:
   - Each avatar's **Upload Platforms** switches are resolved once before the upload starts. Avatars that support none of the selected platforms and selected platforms that no avatar supports are excluded from the queue entirely; they are not built, uploaded, or recorded as **Skipped**. This check happens before scenes are saved, the SDK is prepared, or the build target is switched. If no jobs remain, the upload fails immediately with a message.
   - Only GameObjects placed in scenes are uploaded; the scene object is used in place, with no prefab clone and no
     temporary upload scene. Dirty open scenes are saved before opening or modifying scenes.
   - If the target object's scene is not loaded, the service saves dirty loaded scenes first, opens only that target
     scene additively for the upload, and closes it afterwards. Inactive hierarchy objects are temporarily activated
     and restored, and the temporary active states are restored before the target scene is saved and before a scene
     opened by the service is closed. `AvatarUploadSettings` is left on the object because it implements
     `IEditorOnly` and is stripped by the SDK build. A missing `PipelineManager` is added when needed.
   - Unused assets and garbage collection are released on scene and platform switches to limit batch memory growth.
4. **Thumbnail preparation**: when **Auto capture thumbnail on upload** is on and the avatar has a **Capture
   Camera** assigned, a fresh 1200×900 thumbnail is captured once for that avatar before its upload preparation
   starts using the capture isolation, whitelist and capture options, saved to the avatar's unique path and the scene
   is marked for saving before upload; the Camera transform is never changed and later platforms or retries reuse the
   captured thumbnail. A capture failure logs a warning and upload continues with the existing thumbnail. When the
   option is off, the existing thumbnail is used. If the
   avatar's thumbnail is shared, inherited or not yet at its own unique path, it is copied to
   `<sanitized avatar name>_<uploaderId>.png` under `Assets/YKYToolkit/AvatarUploader/Thumbnails/` before upload. The
   thumbnail is center-cropped to a 4:3 800×600 PNG. A thumbnail is required when a new VRChat avatar record has to
   be created; for an existing record, the image is updated only when a thumbnail is set.
5. **VRChat record creation and update**:
   - Empty Blueprint ID: creates a new VRChat avatar record from the component values (avatar name, description,
     content warnings and author tags, visibility). A thumbnail is required. The returned Blueprint ID is written
     back to that scene object's `PipelineManager` (as a prefab-instance override when the object is a prefab
     instance), and the registry entry is refreshed. The scene is saved after the temporary active states are
     restored and before a scene opened by the service is closed. Deleting the Blueprint ID later does not lose the
     component settings; the next upload creates a new record from them.
   - Existing Blueprint ID: fetches the current record. If it belongs to another VRChat user the upload fails with a
     message suggesting clearing the Blueprint ID in `PipelineManager` to upload it as a new avatar. If the record is
     not found (HTTP 404), a new record is created from the component values (a thumbnail is required) and the new ID
     is saved. If the record exists, existing tags that start with neither `content_` nor `author_tag_` are kept, and
     the metadata is updated from the component.
   - Before building, the VRChat copyright upload consent (`content.copyright.owned`) is checked and recorded when
     needed.
6. **Build and upload**: builds the avatar bundle with the VRChat SDK avatar builder in Publish mode. It uploads the
   thumbnail when present (800×600), uploads the bundle, then updates the avatar info (name, description, tags,
   visibility, primary/secondary styles). When **Defer failed avatars to retry pass** is on (default), each avatar ×
   platform job is attempted once in the first pass, failed jobs are deferred, and after all first-pass jobs finish a
   retry phase retries only failed jobs in rounds up to **Retry count**, updating each result row in place (a success
   notes the retry round). When it is off, retryable API errors are retried immediately up to **Retry count** with
   **Delay (s)** between uploads and retries. "This file was already uploaded" is skipped as already uploaded. When
   **Continue on error** is off: with deferred retries on, the first failure marks the remaining first-pass jobs
   skipped and the deferred retry rounds still run for jobs that already failed; with deferred retries off, the first
   failed avatar stops the batch and marks the rest skipped. **Abort After Current** and **Abort Immediately** stop
   the batch as described above and mark the remaining jobs skipped/cancelled, clean up temporary state, and restore
   the build target when **Rollback build platform** is on.
7. **Platform restore**: when **Rollback build platform** is on, the original build target is restored after the batch
   completes, is aborted or cancelled, or fails. It tries up to two times and logs a warning if it cannot restore it.

## Notes and troubleshooting

- If the window or menu is missing, check that the VRChat Avatars SDK (`com.vrchat.avatars`) is installed. Without
  the SDK the runtime data types still exist, but the uploader UI and service are compiled out.
- Uploading is not possible in Play Mode. Exit Play Mode first.
- Prefab assets are not indexed or uploaded directly. Instantiate the prefab in a scene and configure or override
  `AvatarUploadSettings` on that scene instance; the scene instance values are uploaded, not the base prefab asset.
- A thumbnail is required to upload a new avatar. Check the error message and set one with **Select Image...** or
  **Capture In Scene**. If auto-capture on upload fails, a warning is logged and the existing thumbnail is used;
  check that the Capture Camera is assigned and its scene is loaded. A warning that the camera is inside the avatar
  means that camera will be included in the uploaded avatar.
- A Blueprint ID owned by another VRChat user fails. Clear the Blueprint ID in `PipelineManager` to create a new
  record.
- For sign-in or avatar publish permission errors, check the account in the VRChat SDK control panel. While another
  SDK build or upload is running, the uploader waits up to 30 seconds for the builder and then fails.
- A disabled platform button means its Unity build support module is not installed for this Unity version. Install it
  from Unity Hub.
- **Remove** in an avatar's Inspector only removes a project tag from that avatar. To delete a project tag from the
  registry and from every avatar in all saved scenes, use **Delete** under **Manage Project Tags (N)** in the window;
  the scan saves dirty scenes before editing and saves modified closed scenes. Deletion is refused while an upload is
  running, Unity is compiling or updating, or Play Mode is active.
- The batch switches Unity's active build target. With **Rollback build platform** off, the editor stays on the last
  used platform; when it is on but cannot restore the target, a warning is logged.
- If writing back the Blueprint ID fails, a warning is logged to the Console. The Blueprint ID is still shown in the
  results, so it can be kept with **Copy Log**.
- If Unity crashed during an upload, the next editor start offers **Resume** or **Discard** when a valid pending file
  exists; files older than 12 hours or invalid files are discarded with a warning. **Discard** deletes the pending
  state and the remaining jobs are not uploaded.
