# Songbook

A picture-led music game for iPhone and iPad, with four games: Name that tune, Who's singing, Music trivia and Just listen. It plays Apple's free 30-second previews (iTunes Search API), shows large picture choices, speaks prompts and feedback, keeps a daily streak, and logs answers per song for a family trends view.

- Single file: `index.html`. No build step.
- Answers are stored in the browser's localStorage and photos in IndexedDB, both on the device only. Use Family corner to export.
- Pictures are drawn as inline SVG for this project.
