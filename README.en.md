<h1 align="center">Simo</h1>

<p align="center"><b>An interactive learning engine: pour any teaching into it and it teaches that — not only language.</b></p>

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-beta%20%C2%B7%20private%20code-orange">
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white">
  <img alt="NestJS" src="https://img.shields.io/badge/NestJS-E0234E?logo=nestjs&logoColor=white">
  <img alt="By Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

<p align="center"><img src="assets/home.jpg" alt="Simo home screen" width="360"></p>

Simo looks like Duolingo: short lessons, practice and repetition. But what we built is the learning engine itself. The engine is not tied to one subject; pour any educational content or course into it and Simo teaches exactly that, in the same interactive way. Its first course is language learning, but it is not meant to stay limited to language.

The name "Simo" is short for "Simurgh", the symbol of knowledge. That is why we chose it.

Built by [Toraj Mohseni](https://torajmohseni.ir) — I design and develop the engine and the app.

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [Gallery](#gallery)
- [What the admin panel can do](#what-the-admin-panel-can-do)
- [Architecture and technology](#architecture-and-technology)
- [Status and roadmap](#status-and-roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Work with us](#work-with-us)

## The problem

Building an interactive learning app for every subject from scratch is expensive and slow. Most ready-made tools are built for a single subject, for example only language. Someone who has educational content — a course, a skill, a specialist training — usually has no ready engine to pour it into and get a real learning app out.

## How it works

1. **Content enters the engine** — a course is split into chapters and lessons, and each lesson goes into the engine.
2. **The engine makes it interactive** — practice, questions and repetition in one consistent format for every course.
3. **The learner learns in the app** — short lessons, a placement test and progress tracking.
4. **Next course, no new app** — the subject changes, the engine stays the same.

## Features

| Feature | Benefit |
| --- | --- |
| Subject-independent learning engine | Any teaching can be poured in; not only language |
| Chapters and lessons | Each course keeps its own structure, the user experience stays consistent |
| Placement test | Learners start at the right place |
| Interactive practice and repetition | Learning by doing, not only reading |
| Android app | Learn on the phone, anywhere, anytime |
| Content admin panel | Courses and lessons managed without touching code |

## Gallery

| Home | Learning path | Lesson |
| --- | --- | --- |
| ![Home](assets/home.jpg) | ![Path](assets/path.jpg) | ![Lesson](assets/lesson.jpg) |
| Daily goal and word of the day | Chapters and lessons | Practice and review |

| Club | Friends | Sign in |
| --- | --- | --- |
| ![Club](assets/club.jpg) | ![Friends](assets/friends.jpg) | ![Login](assets/login.jpg) |
| Progress and daily quests | Invites and duo challenge | Sign in to Simo |

## What the admin panel can do

| Capability | Description |
| --- | --- |
| Course, chapter and lesson management | Build and edit each course structure |
| Import educational content | Pour a new course into the engine |
| Test question management | Placement and practice questions |
| User management | View and manage user accounts |

## Architecture and technology

Android app in Flutter, server in NestJS, web admin panel. The learning engine is separate from course content; a new subject means new content, not a new app.

```mermaid
flowchart LR
  C[Course content] --> E[Simo learning engine]
  E --> A[Android app]
  E --> P[Admin panel]
```

## Status and roadmap

Simo is in beta: the Android test build is ready and the first language course, chapter one, runs on the beta server. It will launch publicly in the future, with various courses and teachings added.

## FAQ

**Is Simo only for language learning?**
No. Its first course is language, but the engine is built for any teaching; any course can be poured into it.

**Why is it called Simo?**
Short for Simurgh, the symbol of knowledge.

**Can I use it now?**
It is in beta for now; the public launch is in the future.

**Can I collaborate with you?**
Yes — see the collaboration section below.

## Why the code is not public

The Simo engine and code are private and not published here; this page only introduces the project.

## Work with us

If you have educational content or a course you want inside Simo, or want to collaborate in any other way, message us so we can talk it through and find the way: [torajmohseni.ir](https://torajmohseni.ir)
