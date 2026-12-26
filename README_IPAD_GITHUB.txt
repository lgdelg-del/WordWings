WORDWINGS — CLASSROOM LANGUAGE ADVENTURE (iPad + GitHub Pages)

FILES
- index.html: the complete application. CSS, JavaScript, icons and layout are included in this one file. No server or install is needed to open the file.

LOCAL iPAD TEST
1. Save index.html into the iPad Files app (for example, On My iPad > Downloads).
2. Tap the file to preview it. If the preview does not run the buttons/scripts, use Share > Open in Safari if that option is available, or test the same file from your GitHub Pages HTTPS site.
3. The local file supports the typed-message workflow, translation (internet required), voice playback where the iPad provides voices, practice words, custom phrases and local star saving.
4. Microphone speech recognition is browser-dependent. iPadOS/Safari may not expose the Web Speech speech-recognition API in a local-file view. If Speak does not work, type the message or use the iPad keyboard dictation microphone.

GITHUB PAGES TEST
1. Open your GitHub repository in Safari or on a computer.
2. Upload index.html to the repository root (or replace the existing site index.html after making a backup).
3. Commit the change. In Settings > Pages, confirm the correct branch/folder is published.
4. Open the HTTPS GitHub Pages URL on the iPad. Allow microphone permission if Safari offers it. Test both Teacher and Student modes.
5. Use the HTTPS site for the most realistic microphone test. Speech recognition support still depends on the browser/iPadOS version.

IMPORTANT
- Translation requires an internet connection. The app tries Google Translate's public web endpoint first, and uses built-in translations for common classroom phrases. Common classroom phrases have built-in translations. Public endpoints can change, rate-limit, or have availability/CORS restrictions; this is a prototype, not a guaranteed production translation service.
- The app does not upload student profiles or store a class roster. Stars and custom phrases are saved only in the current browser's local storage.
- Speech recognition may send audio to the browser's speech service. Do not use sensitive student information in this prototype.
- The Word Quest star is a practice reward, not an assessment of pronunciation accuracy.
