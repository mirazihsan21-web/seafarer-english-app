# English-learning app for seafarers

A mobile app that teaches English to Bangladeshi seafarers. It is a paid client project, built by [ConsoleLog Studio](https://consolelog.studio/), a two-person team.

**The code is private because it belongs to a client project.** This page describes the app and the parts I worked on.

**Status:** in development

## What I built

### Staff panel (Next.js)

The website the team uses to prepare lessons.

- Staff check each item in a phone preview, then approve it, correct it, send it back or reject it
- A lesson is published after its last approval, and reloading a lesson file never overwrites a correction made in the panel
- Pages for student batches with invite codes, staff roles, problem reports, running costs, failed jobs and account deletion requests

### Grammar and listening steps (React Native)

- Grammar and listening exercises inside each lesson, including dictation
- They also work offline
- Staff can check, correct and preview them in the panel before they are published

### Lesson videos

- 120+ animated lesson videos, made to written briefs and client approval

## Built with

TypeScript, Next.js, React Native (Expo), Supabase

## Team

- **Md. Miraz Ihsan Chowdhury** ([@mirazihsan21-web](https://github.com/mirazihsan21-web)): the parts listed above
- **Shawal Kabir Chy** ([@shawalkabirchy](https://github.com/shawalkabirchy)): the rest of the app
