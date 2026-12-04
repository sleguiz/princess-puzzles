# Princess Puzzles

A no-reading game for young kids: Castle Run, Maze, Join the dots, Letter sounds, Animal sounds and Seek & find.
All the voices are pre-recorded (in `audio.js`), so it works on tablets where the built-in speech voice is blocked.

## Put it online with GitHub Pages (one time, about 10 minutes)

1. Create a free account at github.com.
2. Create a new **public** repository named `princess-puzzles` (no template, no README).
3. Either connect GitHub to Claude so Claude can push the files for you, or upload every file in this folder with **Add file → Upload files**.
4. In the repository go to **Settings → Pages**. Under "Build and deployment" pick **Deploy from a branch**, branch **main**, folder **/ (root)**, then **Save**.
5. After a minute or two the game is at `https://YOUR-USERNAME.github.io/princess-puzzles/`.

## Put it on the Fire tablet

1. Open the Amazon Kids **Parent Dashboard** (parents.amazon.com or the app) and choose your child's profile.
2. In the web browser settings, turn the web browser on and add the game's address as an allowed website.
3. On the tablet, in your child's profile, open the web browser, open the game and add it to the home screen or favourites.

After the first visit the game also works offline.

## Updates

Every time Claude changes the game it pushes the new files here. The tablet gets the new version the next time the game is opened while online. Nothing needs reinstalling.

Progress (stars, dresses, levels) is saved on each device separately.

## Files

- `index.html`: the whole game
- `audio.js`: recorded voice lines and sounds
- `music.js`: Castle Run background music
- `sw.js`, `manifest.webmanifest`, `icon-*.png`: offline support and the home-screen icon
