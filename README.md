# MLSC-25-26

An interactive MLSC website with a retro-desktop home experience, a registration flow, and a cinematic 3D timeline powered by WebGL scroll animations and `.glb` scene assets.

## Project Overview

MLSC-25-26 is a Node.js and Express website built for the Microsoft Learn Student Chapter. It combines a polished UI with dynamic client-side interactions, server-side rendering through EJS, MongoDB-backed registration handling, and a visually rich timeline experience that loads 3D models and HDR environments for a more immersive presentation.

The site includes:

- A desktop-style landing page with movable UI elements and popups
- A registration experience with validation, autosave, and animated preference panels
- A dedicated timeline page featuring WebGL-based 3D visuals and scroll-driven motion
- Team and about sections with reusable popup-driven content

## Tech Stack

- Node.js
- Express
- EJS templates
- MongoDB and Mongoose
- Express Session and Connect-Mongo
- bcrypt
- Helmet
- express-rate-limit
- Multer
- Nodemailer
- Google APIs / Google Sheets integration
- Pino and pino-http logging
- Tailwind CSS
- GSAP-powered timeline animation bundle
- WebGL / 3D scene rendering with `.glb` and `.hdr` assets

## Key Features

- Interactive homepage with custom desktop-inspired UI behavior
- Registration form with client-side validation, autosave, and preference logic
- Animated 3D timeline experience with scroll-based storytelling
- Support for large media assets such as `.glb`, `.hdr`, `.webp`, and `.png` files
- Responsive layouts for mobile, tablet, and desktop screens
- Team and about popups that reuse scoped styling and modular scripts
- Production-minded server setup with security middleware and session storage

## Local Setup

### Prerequisites

- Node.js 18 or newer
- npm
- MongoDB connection string if you want registration data persistence

### Install Dependencies

```bash
npm install
```

### Environment Variables

Create a `.env` file in the project root. At minimum, the app expects the following values depending on the features you use:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
SESSION_SECRET=your_session_secret

# Optional email configuration
SMTP_HOST=your_smtp_host
SMTP_USER=your_smtp_user
SMTP_PASS=your_smtp_password
MAIL_FROM=your_sender_email

# Optional Google Sheets integration
GOOGLE_SHEET_ID=your_sheet_id
GOOGLE_SERVICE_ACCOUNT_JSON=your_service_account_json
# or GOOGLE_SERVICE_ACCOUNT_FILE=path_to_service_account_json
# or GOOGLE_SERVICE_ACCOUNT_JSON_BASE64=base64_encoded_json
```

If you already have an `.env.example`, use it as a template and fill in the values above.

### Run the App

Start the server:

```bash
npm start
```

For development with auto-reload:

```bash
npm run dev
```

### Optional CSS Build Workflow

If you are editing the Tailwind source stylesheet, you can rebuild the compiled CSS with:

```bash
npm run build:css
```

For continuous rebuilds during development:

```bash
npm run dev:css
```

## Available Scripts

- `npm start` - starts the Express server
- `npm run dev` - starts the server with nodemon
- `npm run dev:css` - watches and rebuilds the Tailwind CSS bundle
- `npm run build:css` - produces a minified Tailwind CSS build

## Project Structure

```text
server.js                 # Express application entry point
public/                   # Static assets, images, styles, JS, and timeline bundle
views/                    # EJS templates and reusable fragments
server/src/models/        # Mongoose models
server/src/utils/         # Shared utilities such as mailer and logger
scripts/                  # Maintenance and operational scripts
```

## Notes

- The timeline page loads prebuilt assets from `public/timeline/`, including the WebGL bundle, HDR environment maps, and 3D models.
- Registration and admin features depend on environment variables and external services such as MongoDB, email, and optionally Google Sheets.
- Static assets are served directly from `public/`, so keep optimized media files in that folder for browser delivery.
