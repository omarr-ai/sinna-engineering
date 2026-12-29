<p align="center">
  <img src="assets/chat.jpg" alt="Sinna's opening screen: a chat box over a blue sky, with quick starts for writing, planning, marketing and brand work." width="100%">
</p>

# Sinna: engineering notes

A small business that wants to market itself needs a writer, a designer, a video maker and a brand guide. Most have none of them.

**Sinna is an AI platform for marketing, in Arabic and English.** You can talk an idea through, turn it into images and video, build a brand identity, and work on it with your team, all in one place.

I'm the developer behind Sinna and responsible for all of its development. A front-end designer worked on some parts of the interface with me. I built the rest.

The first commit was on April 23, 2026, and the release line now holds 502 of them.

The product's source code is private. This repository explains how it works, which problems were hard, and what I traded away to solve them.

[Website](https://trysinna.ai) · [About me](https://github.com/omarr-ai)

| Images | Video | Camera |
|---|---|---|
| <img src="assets/studio-image.jpg" alt="The studio in image mode, with a brief on the left and templates on the canvas."> | <img src="assets/studio-video.jpg" alt="The studio in video mode, with ratio, duration and social formats."> | <img src="assets/camera.jpg" alt="Camera settings for a video: shot size, angle, lens, aperture, shutter, look and lighting."> |

## What it does

| Part | What it's for |
|---|---|
| **Chat** | Ask, research with sources, read files, and get a finished PDF or Word document back |
| **Studio: images** | Posters, product photos, logos and more, from a written brief, a template or reference pictures |
| **Studio: video** | Short clips from text or a photo, with real camera settings such as lens, angle and lighting |
| **Brand identity** | A few questions become colors, fonts, a logo and a guidelines book |
| **Spaces** | A shared place for a team: chat, voice calls and notes |
| **Library** | Content to browse and reuse, and links that others can read but not change |

## How it's built

- **App:** one full-stack application in TypeScript, with Next.js and React
- **Data:** PostgreSQL and Drizzle, and private file storage
- **Tests:** Vitest
- **AI:** every model sits behind one layer, so a model can be replaced without rebuilding the product around it

**Why one application?** A small team moves faster with one codebase, one database and one release. Splitting it into services would have added network failures and deployments without solving a problem we had.

## Four problems worth explaining

### 1. Checking the budget before a request runs

A chat message costs very little. A video costs a lot. If the price is only checked afterwards, someone can press the button ten times and spend a budget they never had.

So each request **has to pass a budget check first**. If there isn't enough left, it doesn't start. A chat request also holds the rest of the budget while it runs, because its final cost can't be known in advance. When a request finishes, its cost is recorded once, and only once.

**The trade-off:** each person can run one chat request and one video at a time. If a chat request is cut off halfway, its hold on the budget can stay in place until the 24-hour window ends. I chose a limit that is sometimes too careful over a bill that is sometimes a surprise.

### 2. Long videos, no background server

A clip takes minutes to make, much longer than a web request should stay open. The usual answer is a separate server that waits for it.

Sinna doesn't have one. A video is a saved job that **moves forward each time its owner looks at it**. Two open tabs could finish the same job at once, so one has to claim the clip before it may save it. That way a clip is never saved twice or charged twice.

**The trade-off:** a clip that nobody comes back to doesn't finish. For a studio where people wait for their result, that's a fair price for one less system to run and repair.

### 3. Arabic that prints correctly

Arabic letters change shape and join their neighbors, and the text runs from right to left. Many tools that make PDFs break this: the letters come out separate, or in the wrong order.

Browsers already do it well. So Sinna draws each document as a page in **a real browser, closed off from the network and with scripts turned off**, and saves that page as the PDF. Arabic and English come out the way they look on screen.

**The trade-off:** a whole browser uses far more memory than a small PDF library, and the first document takes longer to start.

### 4. A steady brand from an unpredictable model

Ask a model for a brand twice and you get two different brands. A brand has to be the same everywhere.

I split the work in two. **The model makes the creative choices**, such as the main colors and the fonts. **Ordinary code does everything that must be exact**: the lighter and darker shades, the contrast between text and background, and the versions of the logo. The same choices always lead to the same result.

**The trade-off:** the model has less freedom, so it can't surprise you with something wild. For a guidelines book, I'd rather have consistent than surprising.

## The size of it

Measured from the code of release 2.1, in December 2026.

| | |
|---|---:|
| Commits, April 23 to November 25, 2026 | 502 |
| Lines of application code | about 169,800 |
| Lines of test code | about 28,400 |
| Automated test cases | 1,829 |
| Pages | 35 |
| API endpoints | 183 |
| Database tables | 66 |

<sub>Commits are counted on the release line. Counting every branch gives 655. The code counts include features that are built but not switched on yet.</sub>

## Where it stands

Sinna is **live as a beta** at [trysinna.ai](https://trysinna.ai), and you can try it as a guest.

The features on this page are all switched on today. This page makes no claims about users, traffic or results.

## My role

I'm Omar, an AI researcher from Jordan. Sinna belongs to a team of partners, and I'm its developer, responsible for all of its development.

I'm happy to talk through any of these decisions in more depth. You can find me on [GitHub](https://github.com/omarr-ai).

---

<sub>© 2026 Sinna. This repository contains documentation only. The product's source code is private.</sub>
