## Toolkit AI

Toolkit AI is a full‑stack AI creation platform built with a **React (Vite + Tailwind)** frontend and an **Express** backend.  
It lets users generate and manage AI content (articles, blog titles, images, resume reviews, etc.) with authentication, usage limits, and premium features.

---

### Overview

- **AI content tools**
  - **Write Article** – long‑form AI articles.
  - **Blog Titles** – catchy AI‑generated blog titles.
  - **Generate Images** – text‑to‑image using the ClipDrop API (premium only).
  - **Remove Background** – background removal via Cloudinary (premium only).
  - **Remove Object** – object removal via Cloudinary generative transformations (premium only).
  - **Review Resume** – upload a PDF resume for AI feedback (premium only).
- **User dashboard**
  - Total creations, recent creations, likes, and publish options.
- **Authentication & plans**
  - Auth handled via **Clerk**.
  - Free tier with limited usage; **premium** plan unlocks advanced tools.
- **API & documentation**
  - REST API with routes under `/api/ai` and `/api/user`.
  - Built‑in **Swagger UI** docs under `/api-docs`.

---

### Tech Stack

- **Frontend (`client/`)**
  - React 19 + Vite
  - React Router
  - Tailwind CSS
  - Clerk React SDK
  - Axios, React Hot Toast, React Markdown

- **Backend (`server/`)**
  - Node.js + Express
  - Clerk Express SDK (auth & user metadata)
  - Neon/PostgreSQL (`@neondatabase/serverless`)
  - OpenAI SDK (used with Google Gemini via `baseURL`)
  - Cloudinary (image hosting & transformations)
  - ClipDrop Text‑to‑Image API
  - Multer (file uploads), `pdf-parse` (PDF text extraction)
  - Swagger (`swagger-jsdoc`, `swagger-ui-express`)

---

### Project Structure

- **`client/`** – React frontend
  - `src/App.jsx` – routes for public pages and `/ai` app:
    - `/` – landing (`Home`)
    - `/plan` – pricing/plans
    - `/contact` – contact page
    - `/features` – features page
    - `/ai` – authenticated layout with:
      - `/ai` (index) – `Dashboard`
      - `/ai/write-article`
      - `/ai/blog-titles`
      - `/ai/generate-images`
      - `/ai/remove-background`
      - `/ai/remove-object`
      - `/ai/review-resume`
      - `/ai/community`
  - `src/pages/*` – page‑level UI for each tool.
  - `src/components/*` – shared components (navbar, hero, plans, sidebar, testimonials, etc.).
  - `src/assets/*` – images, icons, and asset definitions.

- **`server/`** – Express backend
  - `server.js` – app entrypoint:
    - Sets up Express, CORS, JSON parsing.
    - Connects to Cloudinary.
    - Mounts **Swagger UI** at `/api-docs`.
    - Protects `/api/ai` and `/api/user` with Clerk `requireAuth`.
  - `routes/aiRoutes.js`
    - `/api/ai/generate-article`
    - `/api/ai/generate-blog-title`
    - `/api/ai/generate-image`
    - `/api/ai/remove-image-background`
    - `/api/ai/remove-image-object`
    - `/api/ai/resume-review`
  - `routes/userRoutes.js`
    - `/api/user/get-user-creations`
    - `/api/user/get-published-creations`
    - `/api/user/toggle-like-creation`
  - `controllers/aiController.js` – core AI logic (Gemini, ClipDrop, Cloudinary, resume review with PDF).
  - `controllers/userController.js` – fetching and liking creations.
  - `middlewares/auth.js` – attaches Clerk user info, plan, and free usage to the request.
  - `configs/db.js` – Neon/Postgres connection.
  - `configs/cloudinary.js` – Cloudinary configuration.
  - `configs/multer.js` – file upload configuration.
  - `configs/swagger.js` – Swagger setup and OpenAPI spec.

---

### Prerequisites

- **Node.js** (LTS recommended)
- **npm** (comes with Node)
- Accounts / keys for:
  - **Clerk** (authentication)
  - **Google Gemini** (via `GEMINI_API_KEY`)
  - **ClipDrop** (image generation)
  - **Cloudinary** (image hosting & transformations)
  - **Neon/PostgreSQL** (or any PostgreSQL database)

---

### Installation

Clone the repository and move into the folder:

```bash
git clone https://github.com/<your-username>/Toolkit-AI.git
cd Toolkit-AI-main
```

Install dependencies for the **client**:

```bash
cd client
npm install
```

Install dependencies for the **server**:

```bash
cd ../server
npm install
```

> There is no root‑level `package.json`, so installs are done separately in `client/` and `server/`.

---

### Environment Variables

#### Client (`client/.env` or `client/.env.local`)

Create an env file in the `client` directory and configure:

- **`VITE_CLERK_PUBLISHABLE_KEY`** – Clerk frontend key.
- **`VITE_BASE_URL`** – Base URL of the backend API, for example:
  - `http://localhost:3000`
  - or your deployed server URL.

`Dashboard.jsx` uses:

```js
axios.defaults.baseURL = import.meta.env.VITE_BASE_URL
```

so this **must** be set correctly.

#### Server (`server/.env`)

In the `server` directory, create a `.env` file with at least:

- **Clerk**
  - `CLERK_SECRET_KEY` – Clerk backend secret key.
- **Database / Neon**
  - `DATABASE_URL` – connection string for your Postgres/Neon instance.
- **AI / external APIs**
  - `GEMINI_API_KEY` – key used via the OpenAI SDK with `baseURL` pointing to Gemini.
  - `CLIPDROP_API_KEY` – key for ClipDrop text‑to‑image.
- **Cloudinary**
  - `CLOUDINARY_CLOUD_NAME`
  - `CLOUDINARY_API_KEY`
  - `CLOUDINARY_API_SECRET`
- **General**
  - `PORT` – (optional) port for the Express server, defaults to `3000`.

> Never commit your real `.env` files to GitHub.

---

### Running the Project Locally

#### 1. Start the backend

From the `server` folder:

```bash
cd server
npm run start    # or: npm run server   (uses nodemon)
```

By default this starts the API on `http://localhost:3000` and exposes:

- `GET /` – health check: `"Server is Live!"`
- `GET /test-public` – test public route.
- `GET /api-docs` – Swagger UI documentation.

All `/api/ai/*` and `/api/user/*` routes are **protected** by Clerk’s `requireAuth()` middleware (Bearer token required).

#### 2. Start the frontend

In a separate terminal, from the `client` folder:

```bash
cd client
npm run dev
```

This starts the Vite dev server (typically on `http://localhost:5173`).  
Make sure `VITE_BASE_URL` in the client env points to your running backend (e.g. `http://localhost:3000`).

---

### API Overview

All protected routes expect an **Authorization** header:

```http
Authorization: Bearer <Clerk_JWT_token>
```

- **AI routes (`/api/ai`)**
  - `POST /api/ai/generate-article`
    - Body: `{ "prompt": string, "length": number }`
    - Uses Gemini to generate article content.
    - Saves the result in the `creations` table as type `article`.
    - Free users are limited (e.g. `free_usage >= 10` → upgrade required).
  - `POST /api/ai/generate-blog-title`
    - Body: `{ "prompt": string }`
    - Generates shorter blog title suggestions via Gemini.
  - `POST /api/ai/generate-image` (premium only)
    - Body: `{ "prompt": string, "publish": boolean }`
    - Calls ClipDrop text‑to‑image → uploads to Cloudinary → stores URL in DB as type `image`.
  - `POST /api/ai/remove-image-background` (premium only)
    - `multipart/form-data` with `image` field.
    - Uploads to Cloudinary with background removal transformation.
  - `POST /api/ai/remove-image-object` (premium only)
    - `multipart/form-data` with `image` file and JSON body containing `object` (to remove).
    - Uses Cloudinary `gen_remove:<object>` transformation.
  - `POST /api/ai/resume-review` (premium only)
    - `multipart/form-data` with `resume` (PDF).
    - Reads PDF via `pdf-parse`, sends text to Gemini, returns structured feedback.

- **User routes (`/api/user`)**
  - `GET /api/user/get-user-creations`
    - Returns all creations for the logged‑in user, ordered by `created_at DESC`.
  - `GET /api/user/get-published-creations`
    - Returns all creations where `publish = true`.
  - `POST /api/user/toggle-like-creation`
    - Body: `{ "id": string }` (creation ID).
    - Adds/removes the current user’s ID in the `likes` array and returns `"Creation Liked"` / `"Creation Unliked"`.

All routes are documented via Swagger annotations in `aiRoutes.js` and `userRoutes.js` and rendered at `/api-docs`.

---

### Frontend Behaviour (Key Screens)

- **Home / Landing (`/`)**
  - Marketing page that explains Toolkit AI and links into the app and plans.

- **Dashboard (`/ai`)**
  - Shows **Total Creations** and **Active Plan**:
    - Uses `<Protect plan="premium" fallback="Free">` from Clerk to show whether the user is premium.
  - Lists recent creations using the `CreationItem` component.

- **Plan page (`/plan`)**
  - Shows pricing and encourages users to upgrade to premium for advanced tools and higher limits.

- **AI tools under `/ai/*`**
  - Each tool page (write article, blog titles, images, background/object removal, resume review) interacts with the corresponding backend route using Axios, showing status via `react-hot-toast`.

---

### Swagger API Docs

Once the server is running:

- Visit **`http://localhost:<PORT>/api-docs`** in your browser.
- You can explore all endpoints, request/response schemas, and test calls from the UI (you’ll still need a valid Bearer token for protected routes).

---

### Deployment Notes

- **Frontend**
  - Built with Vite and can be deployed to Vercel, Netlify, or any static hosting.
  - Use environment variables for `VITE_BASE_URL` and `VITE_CLERK_PUBLISHABLE_KEY` in your hosting platform.

- **Backend**
  - Can be deployed to Vercel/Render/Fly.io or similar Node hosting.
  - Ensure environment variables are configured in the hosting dashboard.
  - Update the client’s `VITE_BASE_URL` to the deployed backend URL.

---

### Contributing

- **Fork** the repository.
- **Create a branch** for your feature or bugfix:

```bash
git checkout -b feature/my-new-feature
```

- **Commit** your changes and push the branch.
- Open a **Pull Request** on GitHub.

---




