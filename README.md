# BlogApp

A small React + Vite blog application demonstrating CRUD-style flows using Redux Toolkit and React Router. Styled with Tailwind CSS and configured for fast local development with Vite.

**Tech stack:**
- **React**: UI library
- **Vite**: dev server and build tool
- **Redux Toolkit**: state management (see `src/features/blogslice.js`)
- **React Router**: routing
- **Tailwind CSS**: utility-first styling

**Contents:**
- Source: `src/`
- Store: `src/app/store.js`
- Blog slice: `src/features/blogslice.js`
- Dockerfile: [Dockerfile](BlogApp/Dockerfile)

**Getting Started**

1. Install dependencies:

```bash
npm install
```

2. Run the dev server:

```bash
npm run dev
```

Open http://localhost:5173 in your browser (Vite default).

**Build for production**

```bash
npm run build
npm run preview
```

The project scripts (from `package.json`) include:

- **dev**: runs the Vite dev server
- **build**: builds the production bundle
- **preview**: locally previews the production build
- **lint**: runs ESLint

**Docker**

A simple Dockerfile is included at [Dockerfile](BlogApp/Dockerfile). It installs production dependencies and exposes port 3000. Example build and run commands:

```bash
# build image (run from repository root)
docker build -t blogapp:latest -f BlogApp/Dockerfile BlogApp

# run container
docker run --rm -p 3000:3000 blogapp:latest
```

Note: The Dockerfile exposes port 3000 — ensure the start script used in container serves on that port or adapt the Dockerfile as needed.

**Environment & Configuration**

- No required environment variables are included by default. If you add API endpoints or keys, document them here and in a `.env` file.

**Project Notes**

- Routing and views live under `src/components/`.
- The Redux store is configured in `src/app/store.js` and the blog state is in `src/features/blogslice.js`.
- Tailwind configuration is at the project root if you need to adjust styles.

 
