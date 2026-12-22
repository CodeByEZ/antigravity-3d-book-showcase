# The Chronicles of Antigravity — 3D Book Showcase

An interactive 3D e-book showcase and client-side reader web app built with semantic HTML5, Tailwind CSS (CDN), custom 3D CSS transforms, vanilla JavaScript, Lucide Icons, PDF.js, and IndexedDB.

## Key Features
- **Interactive 3D Hero Cover:** Mouse-tilt perspective animation, spine/page-edge styling, book metadata, and download counter.
- **Full Content Sections:** Sticky header with mobile drawer, About the Book, Reader Reviews, Newsletter signup, Contact inquiry form, and Footer.
- **3D Flipbook & Mobile Reader:** Two-page spread flipbook on desktop (with zoom controls) and vertical card scrolling on mobile, supporting both PDF.js rendering and seeded sample chapters.
- **Client-Side Persistence:** Uses **IndexedDB** (`BookDatabase` / `books`) to store uploaded books, cover images, PDF blobs, and download counts, plus `localStorage` for newsletter subscribers and inquiries.
- **Admin Control Panel (Demo):** Modal login (`admin` / `admin123`) and Book Control Center to publish new books or update metadata and PDFs locally.

## Run Locally
1. Keep `index.html` (and `cover.jpg` if using the default local cover path) in your project folder.
2. Open `index.html` directly in a modern browser, or serve it via a local static server so PDF.js worker and asset paths load cleanly.

## Scope & Honest Status Notes
- **Status:** Client-side showcase and reader prototype (no backend server or database).
- **Security & Privacy Note:** The admin login (`admin` / `admin123`) is strictly a front-end demo check—do not use it for real access control, and avoid committing secrets or private data.
- **Known Limitations:** Default seeding references `cover.jpg`, which should be present or replaced via the admin uploader; `localStorage` and IndexedDB data stay in the local browser profile.
