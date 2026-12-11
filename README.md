# PulseBytte - AI & Automation Studio

**Suggested project name:** PulseBytte - AI & Automation Studio

The official website for PulseBytte, a Micro-SaaS studio creating practical AI and automation products for small businesses and entrepreneurs. Built with Next.js and intended for Node.js hosting, including Hostinger plans that support Node.js applications.

## What the site includes

- An overview of PulseBytte, its product portfolio, and services
- Portfolio sections for AI agents, AI workflows, AI routines, and ontology-driven knowledge maps
- A consultancy request form and contact information
- A consultancy payment page with a Razorpay hosted payment button

## Tech stack

- Next.js 16 with the App Router
- React 19
- Tailwind CSS
- Razorpay payment button

## Run locally

You need Node.js and npm installed.

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) to view the site. The consultancy request form submits through Web3Forms and requires an internet connection.

## Available commands

```bash
npm run dev    # Start the development server
npm run build  # Create a production build
npm run start  # Serve the production build
npm run lint   # Run ESLint
```

## Deploy

This is a Next.js application that requires a Node.js runtime; do not deploy it as a static-only site. For Hostinger, use a plan that supports Node.js applications:

1. Upload or connect the repository to your hosting account.
2. Install dependencies with `npm install`.
3. Build the application with `npm run build`.
4. Configure the application to start with `npm run start` and connect it to your domain.

Follow Hostinger's current Node.js hosting instructions for the supported Node.js version and application configuration.

## Project structure

```text
app/
  api/          API route handlers
  consultancy/  Consultancy payment and success pages
  page.js       Home page
  layout.js     Root layout and metadata
public/         Static assets, including the ontology map
```

## Contact

For consultancy or project inquiries, email [info@pulsebytte.com](mailto:info@pulsebytte.com).