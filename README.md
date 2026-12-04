# RadioBox Plus

A customizable, responsive music player built with HTML, CSS and vanilla JavaScript.

## Features
- Four demo streaming stations plus local audio uploads.
- Playback controls, seek bar, volume, shuffle, repeat-one and repeat-all.
- Local IndexedDB music library, mood playlists and Up Next queue.
- Search within your uploaded library.
- Favourites for locally uploaded tracks.
- Custom Quick Tune shortcuts for stations and playlists.
- Player Studio: accent color, four appearance moods, interface density and motion preference.
- Responsive desktop and mobile layouts, keyboard focus states and playback error feedback.
- Browser-local preferences and playlists.

## Run
Open `index.html` in a modern browser. For best results, serve the folder using a local development server (for example VS Code Live Server). Demo streams require internet access; uploaded local files can play offline.

## Storage and privacy
Uploaded audio is stored in this browser's IndexedDB. Playlists, favourites, shortcuts and appearance preferences use localStorage. Data is local to this browser profile and does not sync between devices. Clearing site data may erase it. Browser storage limits vary.

## Audio and licensing
The four sample streams are demonstration audio from SoundHelix. Replace their URLs in `script.js` with audio you own or are licensed to stream. The app does not provide a commercial music catalogue or bypass streaming-service restrictions.

## Files
- `index.html` — app structure
- `style.css` — styling and responsive layouts
- `script.js` — playback, storage and interactions

## Deploy
Upload all three files to a static host such as GitHub Pages, Netlify or Cloudflare Pages. No build step is required.


## Personal frequencies and playlists
- Upload your own audio files with **Add your tracks**.
- In **Choose your frequency**, use **＋ Frequency** beside any uploaded track to make a personal station. You can name it, play it, rename it, or remove it.
- To add songs to a playlist, choose the playlist in the **Choose a playlist** control above Your Tracks, choose a song, then click **Add selected song**. This works even while viewing a playlist, and the song list excludes tracks already in it.


## Playlist update
- Selecting a playlist no longer hides tracks from your main music library. Every uploaded song remains visible and playable.
- Select a playlist to see which songs belong to it; use **Add to playlist** on any library track to add it, or **×** to remove it from that playlist.
- Use **Edit** on a playlist to customize its name, mood/description, and accent color (purple, orange, blue, pink, or green).
- The playlist selector above the track list also lets you choose any song from your complete library and add it to any playlist.
