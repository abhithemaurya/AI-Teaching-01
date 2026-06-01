# Project Installation Guide

## Prerequisites

Make sure the following are installed on your system:

* Node.js (Recommended: v18 or above)
* npm
* PostgreSQL

Check installation:

```bash
node -v
npm -v
```

---

# Clone the Project

```bash
git clone <your-repository-url>
```

Move into the project folder:

```bash
cd <project-folder-name>
```

---


# Install Dependencies

Run the following command to install all required packages:

```bash
npm install
```

---

# Environment Variables

Create a `.env` file in the root folder and add the required environment variables.

Example:

```env
DATABASE_URL=
JWT_SECRET=
EMAIL_USER=
EMAIL_PASS=
NEXT_PUBLIC_APP_URL=http://localhost:3000

# OpenAI
OPENAI_API_KEY=
OPENAI_MODEL=gpt-4

# xAI / Grok
XAI_API_KEY=
XAI_MODEL=llama-3.3-70b-versatile
```

---

# Database Setup

After configuring the `.env` file, run the following commands:

Generate Prisma Client:

```bash
npx prisma generate
```

Push Prisma schema to the database:

```bash
npx prisma db push
```

---

# Run the Development Server

Start the project using:

```bash
npm run dev
```

---

# Open in Browser

After running the server, open:

```bash
http://localhost:3000
```

---

# Build for Production

```bash
npm run build
```

---

# Tech Stack

* Next.js
* React.js
* Prisma
* PostgreSQL
* Tailwind CSS

---

# Additional Notes

* Make sure PostgreSQL is running before starting the project.
* Restart the server after updating environment variables.
* Use `npm run dev` during development.
* Run `npx prisma db push` whenever schema changes are made.
* Run `npx prisma generate` after updating Prisma models.
