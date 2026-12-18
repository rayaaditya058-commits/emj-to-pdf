# PDF Reader & Viewer – Image to PDF Converter (GitHub-only build)

Everything below is done on the GitHub website. No Android Studio needed.

## 1. Upload the project ZIP
1. Open your repository on github.com.
2. Tap **Add file → Upload files**.
3. Upload **ImageToPDF-Android-Project.zip** into the repository **root** (do not unzip it).
4. Tap **Commit changes**.

## 2. Add the workflow
1. Tap **Add file → Create new file**.
2. In the name box type exactly: `.github/workflows/build.yml`
3. Paste the full contents of the supplied `build.yml`.
4. Tap **Commit changes**.

Your existing `main.yml` is not touched. Note: because `build.yml` also runs on push, both workflows may start when you commit.

## 3. Run the build
1. Open the **Actions** tab.
2. Choose **Build ImageToPDF APK** in the left list (or the "All workflows" menu on a phone).
3. Tap **Run workflow → Run workflow**.
4. Wait for the green tick (about 4–8 minutes the first time).

## 4. Download the APK
1. Open the finished run.
2. Scroll to **Artifacts** at the bottom.
3. Download **ImageToPDF-APK** (a ZIP containing `app-debug.apk`), unzip it, and install the APK. Allow "install unknown apps" if Android asks.

## If the build fails
Open the failed step in the run log and look for lines starting with `e:` (Kotlin) or `error:`. A `build-reports` artifact is also uploaded. Send me the error text and I will fix it.

## Notes
- The workflow installs Gradle 8.5 itself, so no Gradle wrapper files are required.
- Requires Android 7.0 (API 24) or newer. Saves PDFs to Downloads; Android 10+ needs no storage permission.
- Tip: long-press an image in the grid, then drag to reorder.
