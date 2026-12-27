# Fullscreen Autoplay Video Site

A minimal static page for GitHub Pages that plays a looping, muted video full-viewport as soon as it opens, with a sound toggle and load-error fallback.

## Replace the Video and Poster

1. Export your video as `video/intro.mp4` (H.264 video, `yuv420p`, AAC audio, fast-start enabled).
   Example with `ffmpeg`:
   ```sh
   ffmpeg -i input.mp4 -c:v libx264 -pix_fmt yuv420p -c:a aac -movflags +faststart video/intro.mp4
   ```
2. Export a matching still frame as `video/poster.jpeg`:
   ```sh
   ffmpeg -i video/intro.mp4 -frames:v 1 -q:v 2 video/poster.jpeg
   ```
3. Overwrite `video/intro.mp4` and `video/poster.jpeg` with the new files using those exact filenames.

## Deploy to GitHub Pages

1. Commit and push this folder to a GitHub repository.
2. Open the repository on GitHub and go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/ (root)**, then click **Save**.

## Important Limits & Notes

- **100 MB file limit:** GitHub blocks files over 100 MB, so keep `video/intro.mp4` well under that size (H.264/AAC helps keep it small).
- **No Git LFS:** GitHub Pages does not serve Git LFS files. Commit the actual MP4 and JPG files directly.
- **Case-sensitive paths:** Linux servers treat filenames as case-sensitive, so `intro.mp4` and `Intro.MP4` are different files.
- **Relative paths:** All asset references avoid a leading slash (`video/intro.mp4`, `video/poster.jpeg`, `style.css`) so the site works cleanly on GitHub Pages project URLs (`https://<user>.github.io/<repo>/`).
