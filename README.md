# NoteShare

NoteShare is a student platform for sharing PDF course notes. Users sign up, register for courses, upload notes, browse and download PDFs, bookmark notes, look up words, get notifications when a subscribed course has a new note, and post in course discussions.

## About this fork

This is my copy of a four-person McGill COMP 307 project. I worked on the login page, dictionary, Browse search and filters, and bookmarks. The sections below describe the team’s final version. This fork captures an earlier implementation. In particular, it uses Express sessions and filters the notes it has loaded locally. The final session middleware and some later routes described below are not present here.

## Run locally

1. Backend: `cd Backend && npm install && node server.js` (port 8000)
2. Frontend: `cd Frontend && npm install && npm run dev` (port 5173)
3. Open http://localhost:5173

Signup is `/`. Login is `/login`. Logged-in pages send the session cookie.

## Main navigation

The header has Home, Browse, Upload, Discussions, Log out, and a hamburger menu. The active main item is highlighted.

| Menu item | Route | What it does |
| --- | --- | --- |
| Home | `/home` | Intro plus **My Notes** (notes you uploaded). |
| Browse | `/browse` | All notes, with a search bar and filters. |
| Upload | `/upload` | Upload a PDF with course, title, and description. |
| Discussions | `/discussions` | Questions and replies per course. |
| Log out | No separate page | Ends the session and reloads. |

## Hamburger menu

| Option | Route | What it does |
| --- | --- | --- |
| My Courses | `/my-courses` | Registered courses and available courses. Add / Remove. |
| Bookmarks | `/bookmarks` | Notes you saved. |
| Notifications | `/notifications` | New-note alerts for courses you are in. The menu shows a count. |

## Authentication

- Signup `/`, login `/login`.
- Session is a `sid` cookie plus an in-memory map in `Backend/Middleware/Session.js` (not express-session).
- Private pages call `/api/auth/me`. A failed check sends you to signup.
- Content routes use `LoginCheck`. PDF files under `/Uploads` also need a login.

## Upload and download

Upload form: Course (your subscriptions), Title, Description, PDF. Multer saves the file; SQLite stores the metadata. The PDF header is checked, size is capped at 25 MB, and you can only upload to a course you are subscribed to.

Home lists your uploads. Read Note (`/readNote/:noteId`) embeds the PDF, lets you download it (filename from the title), and lets the uploader delete it.

## Browse, search, and filters

Browse loads notes through `/api/Content/filterSearch/:filter`:

- Most recent
- Most bookmarks
- My courses

The search box filters that list by title, course code, or description.

## Dictionary

Read Note has a dictionary panel. It looks up a word through `/api/Content/checkDictionary/:word`, which calls dictionaryapi.dev.

## Notifications

When someone uploads a note, other subscribers to that course get a notification. The Notifications page lists them as note cards. Clicking a card opens the note and dismisses that notification.

## Discussions

Pick a course, see its questions, open one, and reply. Create Post is `/create-post/:courseCode`. Question details are `/question/:questionId`.

## Bookmarks

On Read Note you can bookmark or unbookmark. Bookmarks is a list of saved notes.

## Backend endpoints

`/api/auth`: POST `/signup`, `/login`, `/logout`; GET `/me`.

`/api/Content` (login required): courses, upload, notes, retrieve file, filter search, dictionary, bookmarks, notifications, discussions, delete note.

## Technology

- Frontend: React 19, React Router, Vite, CSS Modules.
- Backend: Express, Multer, bcrypt, SQLite. Sessions: cookie + Map in `Session.js`.
- Database: `Backend/Database/Users.db` (`User`, `Course`, `Subscription`, `Note`, `Notification`, `Questions`, `Responses`, `Bookmarks`).
- PDFs live in `Backend/Uploads` and are served only when logged in.

## Team contributions

| Contributor | Work |
| --- | --- |
| Samuel Kinyua | Dictionary, Browse search and filters, bookmarks, login page |
| Teammate | Discussions, questions, posts and replies |
| Teammate | Notifications, My Courses and signup |
| Teammate | Uploads, downloads and custom sessions |

This overview omits student numbers and personal contact details. The original team retains credit for the project.