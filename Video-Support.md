# Video Support

Eyeris v1.1 introduced full-featured video support to the catalog.

## Supported Formats
The scanner identifies the following extensions:
- `.mp4`, `.mkv`, `.avi`, `.mov`, `.wmv`, `.webm`, `.m4v`

## Technical Details
- **Discovery**: Videos are detected during NAS scans and added to a separate index.
- **Thumbnails**: Eyeris uses `ffmpeg` to extract a high-quality frame from the beginning of each video to use as a thumbnail.
- **Metadata**: `ffprobe` is used to extract dimensions and creation dates.
- **Playback**: Integrated HTML5 video player supports streaming with seek/scrub capability.

## Video Tab
To keep your main gallery clean, videos are hidden from the primary view and located in the dedicated **Videos** tab.

## Tagging Videos
> [!NOTE]
> AI-powered tagging via A-EYE is currently only supported for images. However, you can **manually tag** videos within the Eyeris UI to include them in your semantic searches and collections.
