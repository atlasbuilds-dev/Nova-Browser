# Nova Browser

### A calmer browser experience, with Atlas built in.

Nova Browser is a browser-style web application built using HTML, CSS and JavaScript. It combines web navigation, tab management, bookmarks, customisation and an integrated AI assistant in a single HTML file.

## Features

### 🌐 Browser Interface
- Multiple tabs with drag-and-drop reordering
- Pinned tabs and tab groups
- Address bar and search
- Browser navigation controls
- Reader mode
- Website embedding with external-site fallback

### ✦ Atlas AI
- Integrated AI chat assistant
- Qwen3 model support
- WebLLM inference
- WebGPU acceleration
- Streaming AI responses
- Local browser-based inference

### ⭐ Bookmarks and History
- Organised bookmark folders
- Browsing history
- Searchable saved pages
- Import and export bookmarks

### 🎨 Personalisation
- Multiple accent themes
- Custom new-tab wallpapers
- Compact interface mode
- Configurable search provider
- Adjustable privacy settings

### ⚙ Additional Tools
- Download-request manager
- Recently closed tabs
- Browser diagnostics
- Keyboard shortcuts
- Backup and restore

## Technology

- HTML5
- CSS3
- JavaScript
- MLC WebLLM
- WebGPU
- Browser localStorage

## Getting Started

1. Download `index.html`.
2. Open Nova through a modern browser using HTTPS or a local web server.
3. Explore the browser interface.
4. Open Atlas AI and choose a Qwen3 model.
5. Download and initialise the model.
6. Start chatting.

The Atlas AI feature requires WebGPU compatibility and an internet connection for initial runtime and model downloads.

## Important Limitations

Nova is a standalone HTML application, not a replacement browser engine.

- Some websites prevent iframe embedding.
- Full-site navigation opens the original website separately.
- Download progress is controlled by the host browser.
- Nova's saved data is stored in browser localStorage.
- Atlas models require compatible hardware and browser support.

## Project Status

Experimental.

Nova Browser is an independent development project by Atlas.dev.

## Credits

Created by Atlas.dev.

## Licence

MIT Licence. See `LICENSE` for details.
