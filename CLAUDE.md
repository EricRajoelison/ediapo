# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repository is

`ediapo` is the **reference repo** for eDiapo, a web tool that builds the slide deck for a Sunday church service, lets a creator edit it, and lets a validator review it before export to PDF. It holds no application code. Read these first:

- `SPEC.md` — MVP scope, integrations, what is out of scope.
- `GLOSSARY.md` — project vocabulary. Use it exactly: *diapo* is the whole deck, *étape* is one element of the service, *slide* is one page.

## Three-repo layout

Siblings under `eDiapo/`: `ediapo` (this repo), `ediapo-backend` (Java 21, Spring Boot, Maven, PostgreSQL, REST API), `ediapo-frontend` (React, TypeScript, Vite). Claude Code works in one directory at a time, so open a session per repo. Cross-repo decisions belong in `SPEC.md` here.

The backend and frontend repos do not exist yet.

## Constraints that are easy to get wrong

- The browser never calls YouVersion; the backend does, with the app key from an environment variable that is never committed.
- Bible readings store only the reference (version + book + chapter + verses), not the verse text, pending a read of YouVersion's terms of use.
- The fihirana.org songs API currently returns HTTP 500 and its JSON shape is undocumented: develop against mock data behind an interface.
- No accounts: the role (créateur or validateur) is a plain field, access is by private link.
- User-facing text is French only.
