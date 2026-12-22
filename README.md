<p align="center">
  <img src="public/logo-light.svg" alt="Fochus Logo" width="100">
  <br><br>
  <strong style="font-size: 2em;">Fochus</strong><br>
  <span style="color: #666;">Manage Your Productivity and Focus Time</span>
</p>

<p align="center">
  <a href="https://github.com/sudoeren/fochus"><img src="https://img.shields.io/badge/GitHub-sudoeren%2Ffochus-24292f?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"></a>
  <a href="https://github.com/sudoeren/fochus/releases/latest"><img src="https://img.shields.io/badge/Download-Latest_Release-0ea5e9?style=for-the-badge&logo=download&logoColor=white" alt="Download"></a>
</p>

<p align="center">
  <a href="https://github.com/sudoeren/fochus/releases/latest"><img src="https://img.shields.io/github/v/release/sudoeren/fochus?display_name=release&style=flat-square&color=0ea5e9" alt="Release"></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT-10b981?style=flat-square" alt="License"></a>
</p>

> [!IMPORTANT]
> **This project is archived.** It is no longer maintained and the hosted website has been shut down. The code and existing releases remain available, and you can still run Fochus yourself with the steps below.

**Fochus** is a modern, all-in-one personal productivity suite designed to help you stay organized and focused. It combines task management, note-taking, and a Pomodoro timer into a single, sleek, and intuitive interface.

---

## Features

| Feature | Description |
| --- | --- |
| **Smart Notes** | Rich text editor with HTML formatting, pinning for quick access, trash system for safe deletion, and direct task linking. |
| **Task Management** | Custom lists with color coding, recurring tasks, drag-and-drop sorting, subtasks, and status tracking. |
| **Pomodoro Timer** | Built-in work, short break, and long break modes with automatic session tracking and productivity history. |
| **Spotlight Search** | Press `/` to instantly search notes, tasks, and navigate the app without leaving the keyboard. |
| **Dark Mode** | System-aware theme with an eye-friendly dark mode and a clean light mode. Toggle manually or follow system preferences. |
| **Docker Ready** | Single-command deployment with embedded SQLite. No external database required. |

---

## App Preview

<div align="center">
  <img src="screenshot_light.png" alt="Fochus Light Mode" width="80%" style="border-radius: 12px;">
  <br>
  <em>Clean and spacious Light Mode</em>
  <br><br>
  <img src="screenshot_dark.png" alt="Fochus Dark Mode" width="80%" style="border-radius: 12px;">
  <br>
  <em>Stylish and focus-enhancing Dark Mode</em>
</div>

---

## Spotlight

Access your notes, tasks, and settings in seconds without lifting your hands from the keyboard. Spotlight is a command palette that lets you search, create, and navigate the entire app with just the `/` key.

<div align="center">
  <img src="spotlight.png" alt="Spotlight Search" width="60%" style="border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.3);">
</div>

---

## Quick Start

Download the portable package for your platform from the [latest release](https://github.com/sudoeren/fochus/releases/latest) and run:

### Linux / macOS

```bash
curl -L https://github.com/sudoeren/fochus/releases/latest/download/fochus-linux-x64.tar.gz | tar xz
cd fochus-linux-x64
./start.sh
```

### Windows

```powershell
# Download fochus-win-x64.zip from the latest release and extract
cd fochus-win-x64
.\start.bat
```

> Once started, open **http://localhost:5800** in your browser. Data is stored in `data/fochus.db` next to the package.

---

## Other Ways to Run

### Docker Compose

```bash
git clone https://github.com/sudoeren/fochus.git
cd fochus
cp .env.example .env
docker-compose up -d --build
```

Open **http://localhost:5800**.

### Development

```bash
# Terminal 1: Backend
cd backend
cp .env.example .env
npm install
npx prisma db push
npm run dev      # http://localhost:3001

# Terminal 2: Frontend
npm install
npm run dev      # http://localhost:5800
```

---

## Project Structure

```
fochus/
├── src/              React 19 SPA with Vite, Tailwind 4, TanStack Query
│   ├── components/   Reusable UI components
│   ├── pages/        View pages (Dashboard, Notes, Tasks, Settings, etc.)
│   ├── hooks/        Custom hooks (useTasks, useNotes, usePomodoro, etc.)
│   ├── services/     API client and external service integrations
│   ├── locales/      i18n translations (Turkish, English)
│   └── lib/          Utility functions
├── backend/          Express 5 REST API
│   ├── src/
│   │   ├── routes/   API route handlers
│   │   ├── middleware/  Auth, admin, error handler
│   │   └── lib/      Prisma client
│   └── prisma/       SQLite schema and migrations
├── public/           Static assets and service worker
├── docker-compose.yml  Full-stack deployment
├── Dockerfile        Single image (backend + frontend)
└── install.sh        One-line setup script
```

---

## Uninstall

Delete everything with a single command.

**Portable** — Inside the fochus folder, run:

```bash
./uninstall.sh      # Linux / macOS
.\uninstall.bat     # Windows
```

This removes your data and the entire folder.

**Docker Compose** — Inside your repo clone, run:

```bash
bash uninstall.sh
```

This stops the container, removes the image, and deletes the data volume.

---

## License

Distributed under the [MIT License](./LICENSE).

---

<div align="center">
  <sub>Built with React, Express, Prisma, SQLite — and a lot of focus.</sub>
</div>
