# Cuca English Project

An educational web application commissioned by an English teacher to organize classes, exercises and learning activities. This paid freelance project was developed independently with AI assistance.

## Features

- Administrative dashboard for managing classes and exercises.
- Student access and exercise participation.
- Exercise formats including flashcards, matching, translation, multiple choice and fill-in-the-blank.
- Authentication and data integration with Supabase.
- Rich text editing with Tiptap.

## Technology stack

JavaScript, React, Next.js, Tailwind CSS, Supabase and Tiptap.

## Project structure

- `src/app/`: application routes, dashboard and student pages.
- `src/components/`: reusable interface and exercise components.
- `src/hooks/`: application hooks.
- `src/lib/`: authentication, Supabase integration and utilities.

## Local development

Install Node.js and npm, then run:

```bash
npm ci
npm run dev
```

Configure a local `.env.local` file with your own Supabase project settings:

```dotenv
NEXT_PUBLIC_SUPABASE_URL=your-project-url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your-public-anon-key
```

A compatible database schema and access policies are required for the complete application. Do not use production credentials or student data for local testing.

Open http://localhost:3000.

## Application

https://english-by-cuca.vercel.app

## Development context

This project was delivered as a freelance engagement using AI-assisted development. The repository documents the application stack rather than implying independent mastery of every dependency.
