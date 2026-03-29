# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Expense tracker starter project for a Claude Code course. Intentionally contains bugs, poor UI, and messy code — meant to be improved as a learning exercise.

## Commands

- `npm run dev` — Start Vite dev server (http://localhost:5173)
- `npm run build` — Production build
- `npm run lint` — ESLint
- `npm run preview` — Preview production build

## Architecture

Single-page React 19 app built with Vite 7. Plain CSS styling, no UI or state management libraries.

All application logic lives in `src/App.jsx` as a single component — state management, form handling, filtering, and rendering are co-located there. There is no routing, no backend, and no persistent storage. Transactions are held in React local state with hardcoded sample data.

Categories are hardcoded: food, housing, utilities, transport, entertainment, salary, other.

## ESLint

Uses flat config format (ESLint 9+) with React hooks and React refresh plugins. Uppercase unused variables are allowed.
