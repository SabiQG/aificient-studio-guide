# Aificient Studio User Guide

Last reviewed: December 19, 2026 (app version 2.0.0).

This guide explains how to use Aificient Studio in its two apps, AIFICIENT DESKTOP (the desktop app and the web app) and the AIFICIENT IOS APP (iPhone and iPad). It focuses on visible screens, menus, controls, generation workflows, editing tools, GPU management, settings, and common troubleshooting.

## Two Apps, One Account

Aificient Studio comes as **two apps that share one account**: the same projects, characters, voices, skills, credits and plan in both. They make the same kinds of project, but their screens are built differently, so **where a control sits and the steps to reach it often differ**. Every answer about *where* something is or *how* to reach it must use the steps of the app the person is using. This section says how the guide marks the two apps and how to tell which one the person has.

### The Two Apps

| | AIFICIENT DESKTOP | AIFICIENT IOS APP |
| --- | --- | --- |
| What it is | The computer app: the **desktop app** for Windows and macOS (download at aificient.io/download) and the **web app** in a browser at app.aificient.io. Both show the same interface; where they differ, the guide says `Desktop app:` or `Web app:` | The native app for **iPhone and iPad** (iOS 17 or later), from the App Store |
| What you see | A window with a **left sidebar** (`New project`, `Character list`, `Generation assets` or `Aificient Cloud`, your projects, your profile row), the creation chat or an open project's **canvas** of nodes in the middle, a **right sidebar** with the project's tabs and its `Download` / `Publish` buttons, and `Ask AI` at the top-right | Full-screen pages. The **side menu** opens from the three-bar button at the top-left (or a swipe in from the left edge). An open project is **one scrolling page with tabs** (for example `Scenes`, `Cast`, `Assets`, `Music`, `Settings`), one wide button with the next step, and the `Edit with AI` capsule in the project's **top bar, at the right**. Settings open from your initials at the foot of the side menu. On an iPad the side menu stays open as a sidebar |
| How you act | Click, right-click, hover, drag and drop, keyboard shortcuts (`Ctrl` / `⌘`) | Tap, long-press, swipe, sheets that slide up from the bottom, the share sheet |
| Where videos render | Your own GPU or a rented GPU (desktop app only), or Aificient Cloud | Aificient Cloud only |
| How plans are bought | On the web (card payment, the plans modal) | Through the App Store (Apple in-app purchase) |
| Following a render | The project's dot in the left sidebar, the run card, the bell at the top-right, desktop or browser notifications | The run card on the project page, `Generations`, Live Activities on the Lock Screen and in the Dynamic Island, iOS notifications, the bell |

> **Phone browser.** The **web app opened in a phone's browser** is still AIFICIENT DESKTOP, squeezed into a narrow layout: the left sidebar becomes a drawer behind a menu button, composer pills fold into an `Options` sheet, and the right sidebar becomes a `Details` sheet. Notes headed **Phone browser** in this guide describe that layout. They are not the iOS app. Someone who installed Aificient from the App Store is using the AIFICIENT IOS APP.

### How the Guide Marks Each App

- **Platform line.** Every numbered section starts with a **Platform:** line: `AIFICIENT DESKTOP and AIFICIENT IOS APP`, `AIFICIENT DESKTOP only` or `AIFICIENT IOS APP only`. A section marked for one app does not exist in the other. Its platform line says what the other app offers instead, if anything.
- **Labelled parts.** When a feature exists in both apps but works differently, the section has subheadings that begin with `AIFICIENT DESKTOP:` and `AIFICIENT IOS APP:` (for example "AIFICIENT DESKTOP: Email Code" and "AIFICIENT IOS APP: Signing In"), the desktop part first. Everything under such a subheading, down to the next subheading of the same level, belongs to that app only. Inside a paragraph, a table or a list, a lead-in in bold (**AIFICIENT DESKTOP:** / **AIFICIENT IOS APP:**) does the same job.
- **Unmarked text.** What a feature *is* and what it *does* (prices, credits, limits, what the AI makes, how a plan or a scene works) is true in both apps unless the text says otherwise. Places on screen and click-by-click steps with no label (the left sidebar, the canvas, a node, the right sidebar, a pill below the prompt, right-click, `Ctrl` / `⌘`, `Esc`) describe **AIFICIENT DESKTOP**. For the iOS app, use the section's `AIFICIENT IOS APP` part, "The AIFICIENT IOS APP at a Glance", and the `AIFICIENT IOS APP` column of "Where To Find UI Options".

### Which App Is the Person Using?

The same help assistant answers in the desktop app, in the web app, in the iOS app and on aificient.io. The question does not say where it came from, so read the conversation:

| Signals of AIFICIENT IOS APP | Signals of AIFICIENT DESKTOP |
| --- | --- |
| iPhone, iPad, iOS, "on my phone" with the App Store app, App Store, TestFlight | Computer, PC, laptop, Mac, Windows, desktop app, browser, web, Chrome, Safari on a computer, app.aificient.io |
| Tap, long-press, swipe, side menu, three-bar button, "my initials", sheet | Click, right-click, hover, drag, sidebar, canvas, node, window, keyboard shortcuts, `Ctrl` / `⌘` |
| Live Activity, Lock Screen, Dynamic Island, Face ID, Apple ID or Apple Account, `Restore`, `Manage subscription`, Family Sharing, Ask to Buy, iPhone Duo | GPU, NVIDIA, RTX, runtime, Vast.ai, rented instance, installer, `.exe`, `.dmg`, `Generation assets` |
| iOS-only words: `Support`, `Generations` and `Characters` in the side menu, the `Edit with AI` capsule in the top bar, a project's `Scenes` / `Cast` / `Kit` / `Assets` / `Music` / `Settings` tabs, the next-step button (`Generate the video`, `Render the video`, `Join the final video`, `Animate N scenes`), `In line · N`, `Previous versions`, `How your videos are made` | Desktop-only words: `Character list`, `Resume Generation`, `Stitch Final Video`, the right sidebar's `Schema` tab, the `Details` pill, `Settings > Model Config`, `API Keys`, `GPU Config` |

How to answer:

1. **One app is clear.** Answer with that app's steps and places only. Never send someone on the iOS app to the left sidebar, the right sidebar, the canvas, a node, a right-click or a keyboard shortcut. Never send someone on a computer to the side menu, a long-press or the App Store.
2. **The feature is only in the other app.** Say so plainly, then say where it is. For example: "Renting a GPU is only in the desktop app for Windows or macOS. Your projects and credits are the same there." Or: "Live Activities are only in the iPhone app."
3. **Nothing tells which app, and the steps differ.** Give both, briefly, as two labelled parts, the desktop or web app first and the iOS app second. Write the labels in the person's language: in English, "In the desktop or web app" and "In the iPhone app". If either answer would be long, ask which app they use instead.
4. **The answer is the same in both apps** (prices, credits, what a feature does, limits). Answer once, with no labels.
5. **Questions from aificient.io**, often before the person has an account: describe what Aificient Studio makes, and mention that it runs in the browser, as a desktop app, and on iPhone and iPad with one account.

### The Same Place in Each App

| To… | AIFICIENT DESKTOP | AIFICIENT IOS APP |
| --- | --- | --- |
| Start a new project | `New project` at the top of the left sidebar (`Ctrl+N` / `⌘N` in the desktop app) | Side menu > `New project` (it opens Create with a clean chat); on Create, the round `New chat` button beside the capsule at the top-right |
| Pick the kind of project | The mode picker on the composer's top edge | The mode picker above the text box |
| See your projects | The left sidebar's sections (`Pinned`, `History`, `Posters`, `UGC ads`, `Faceless`) | The side menu's project sections |
| Search projects | The magnifying glass in the left sidebar's header | The round search button in the side menu |
| Rename, pin or delete a project | Right-click it in the left sidebar, or its `…` button | Long-press it in the side menu (`Pin to top`, `Rename`, `Delete`), or the project's `Settings` tab > `Project` card |
| See a project's scenes and parts | The canvas in the middle and the right sidebar's tabs | The project screen's tabs |
| Ask the AI to change a project | The `Edit with AI` bar at the bottom-right of the canvas (`Ctrl+K` / `⌘K`) | The `Edit with AI` capsule in the project's top bar, at the right (not in Faceless films) |
| Render what is missing | `Resume Generation` at the foot of the right sidebar | The next-step button on the project page (`Generate the video`, `Render the video`, `Animate N scenes`, `Finish the video`, `Join the final video`) |
| Stop a generation | `Stop Generation` at the foot of the right sidebar | `Stop` on the run card (`Stop generating?`) |
| Follow cloud renders | `Generation assets` (desktop app) or `Aificient Cloud` (web app) in the left sidebar | Side menu > `Generations` |
| Character library | `Character list` in the left sidebar | Side menu > `Characters` |
| Settings | Click your profile row at the foot of the left sidebar | Tap your initials in the side menu |
| Plans and credits | `Settings > Usage`, or any `See plans` button | Settings (the `Credits` card, `General`, `Usage`), or any `See plans` button |
| Download the finished video | `Download` at the foot of the right sidebar, or the Output node | The share button in the project's top bar (save to Photos or Files, or send it); a scene's picture or clip from the full-screen viewer's share button |
| Publish to TikTok, Instagram or YouTube | `Publish` beside `Download` at the foot of the right sidebar | The `Publish` pill under the finished video (see "AIFICIENT IOS APP: Publishing") |
| Add music | The `Music` node on the board, once the video is stitched | The project's `Music` tab, once the video is joined |
| Notifications list | The bell at the top-right of the window | The bell at the top-right (on Create, in the middle of the round capsule) |
| Help chat | `Ask AI` at the top-right of the window | Side menu > `Support`, or the atom at the top-right of `Generations` and Settings |
| Replay the introduction tour | `Settings > General > Introduction tour > Replay` | `Settings > General > Replay the introduction` |
| Update the app | It updates itself (desktop app) or asks you to refresh (web app) | The App Store |

---

## 1. What Aificient Studio Does

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP.

Aificient Studio helps you create AI-generated video from a written idea. You start in a creation chat, review the script and scenes the AI proposes, and render on your own GPU or on Aificient Cloud. You can:

- Brainstorm video ideas.
- Turn an idea into a structured story script.
- Create reusable characters, and add new ones to a story at any point.
- Build a project **asset base** (products, wardrobe, locations, props) that the script weaves into scenes and that characters can wear, so a real brand, outfit, or place stays consistent across the whole video.
- Generate scene images, narration, sound effects, video clips, and a final stitched video.
- Narrate in any of fifteen languages, picked by hand or read from what you wrote, with a narrator voice from the app's library, one of thousands more in the `Voice library`, or your own clone. You can change the narrator's voice at any time, from the project's `Settings` or from the canvas.
- Clone your own voice from a few recordings and narrate with it.
- Animate a poster, one you already have or one the app designs for you.
- Make a short creator-style ad (a **UGC ad**) for a product, a course, or an event from your photos or a product page, a creator, and a voice. Or open it on something impossible with `Crazy hook`.
- Make a long narrated film with no presenter (a **Faceless film**), 10 to 45 minutes: a documentary researched on the web and shown with real photos and footage, or a story told with pace.
- Review and edit individual scenes, recast them, change which assets they show, and have the AI write a newly cast character or asset into the scene's text, or take a deleted one out of it.
- Ask the in-project assistant (`Edit with AI`) to make changes for you: rewrite a scene, add one, change the voice, turn captions on, render what is missing.
- Teach the AI your own standing instructions once (your tone, your structure, what to avoid) as **Skills**, and switch them on in any chat.
- Choose how each scene comes in after the one before: a hard cut, a crossfade, a wipe, a zoom, and more.
- Regenerate only the parts that need changes.
- Render video with a local GPU runtime, rented GPU instances, or Aificient Cloud when that option is available.
- Claim free daily credits on a plan or trial, and try the app on a free trial before subscribing.

### Kinds of Project

You choose which kind of project you are making when you start the creation chat:

- **Shorts** (listed as `History` in the sidebar) — the original multi-scene flow. A brief becomes a script, characters, scene images, narration, sound effects, scene clips, and a final stitched video, made as AI video, as a 3D animation, or as an edit of real photos (see "Choosing a Format: Video, 3D Animation or Edit"). Everything in this guide applies to it unless a section says otherwise.
- **Poster** — a single poster brought to life as a short animated clip (5–15 seconds) with model-generated sound. There are no scenes, no narration, no captions, and no stitching. See "Poster Projects".
- **UGC ad** — a creator-style ad of one to ten short scenes, planned from what you sell. A creator speaks on camera (or a voice speaks off screen), every clip is rendered on Aificient Cloud from your photos and the voice's reading of each line, and the clips are stitched like a story. A `Crazy hook` ad opens on something impossible instead. See "UGC Ads".
- **Faceless** — a long narrated film with no presenter on screen, 10 to 45 minutes in chapters: a documentary researched on the web, with real photos and footage, or a story told with pace. You refine an outline and a style guide in chat; then the script, the narration, the pictures and the film are made step by step in the cloud. See "Faceless Films".

All four appear in the same project list, each in its own section (`History`, `Posters`, `UGC ads`, `Faceless`). Shorts and Poster projects render on your own GPU or on Aificient Cloud (a poster's `Pro` and `Max` modes on Aificient Cloud only); UGC ads render on Aificient Cloud only. A Faceless film's steps run in the cloud, and its AI video clips can also be made on your own GPUs from the desktop app.

### Your First Video, Step by Step

This is the shortest path through a History project. Each step has its own section later in the guide.

1. Sign in with the method offered to you: Google, Apple, or an email code (see "Signing In").
2. Click `New project` in the left sidebar. The home screen opens with the creation chat.
3. Pick **Shorts** above the composer and type what the video is about in the prompt box. If you have them, attach the products, wardrobe, or locations the video must feature. If you are not sure yet, ask for ideas and the assistant brainstorms before writing the script (see "Creating a New Project").
4. Review the plan card: the scenes, characters, and planned assets the AI proposes.
5. Continue to the render settings: aspect, resolution, `Lite` (fast and affordable) or `Pro` (maximum quality), and where to render, your GPU or Aificient Cloud (see "Render Settings").
6. Click `Start generation`. The app works through the stages in order: script, images, narration, scene videos, final cut.
7. Watch the result come together in the canvas and the scene sidebar (see "Center Canvas").
8. Fix what you want to change: rewrite a scene's text, recast it, add a character, or dress a character or a scene with assets (see "Editing and Regeneration").
9. Click `Resume Generation` to render only the parts you changed (see "Resume Generation").
10. Download the final video with `Download` at the bottom of the right sidebar, or from the Output node (see "Downloads and Sharing").

### Desktop App, Web App, Phone Browser, and iOS App

Aificient Studio is one account in two apps (see "Two Apps, One Account"):

- **AIFICIENT DESKTOP** is the computer interface. It runs as the **desktop app** (Windows and macOS) and as the **web app** in a browser, and both look the same. Where they differ:
  - **Web app.** It has no local or rented GPUs. Scene videos render on Aificient Cloud, and so does the final stitch (the desktop app stitches on your computer). GPU rentals are offered from the desktop app. The `Publish` dialog works the same in both. A Faceless film is encoded on your computer, at no cost, in the desktop app; the web app exports it in the cloud. Links from aificient.io and from Aificient emails open the web app (see "AIFICIENT DESKTOP: Links That Open the Web App").
  - **Phone browser.** The web app in a viewport narrower than 768 px keeps every feature but rearranges it. The left sidebar becomes a drawer behind a menu button at the top-left, most composer pills fold into an `Options` sheet, dropdowns become bottom sheets you can swipe away, and the right project sidebar is reached through a floating `Details` pill. Tablets and larger screens get the desktop layout. The exception is a Faceless film: in a phone browser you can read and listen to its script and watch the film, but you edit it on a computer (see "Faceless Films in a Phone Browser").
  - **Translated pages.** The interface is in English. If your browser translates the web app, it keeps working; at worst a translated word stays out of date until you reload the page.
- **AIFICIENT IOS APP** is the native app for iPhone and iPad from the App Store. It has its own screens, built for touch, and renders everything on Aificient Cloud. Plans bought in it are billed through the App Store. See "The AIFICIENT IOS APP at a Glance".

## 2. Signing In

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The desktop and web sign-in comes first; the iOS app's is under "AIFICIENT IOS APP: Signing In", followed by "AIFICIENT IOS APP: What Greets You When the App Opens" and "AIFICIENT IOS APP: Introduction Tour".

### AIFICIENT DESKTOP: The Sign-in Window

When you open the app, you may see a sign-in window. The sign-in methods available can include Google, Apple, and an email code.

- **Desktop app:** the card is headed `Sign in` with `We'll email you a code to sign in.`: an email field (`you@example.com`) with a round send button (`Send code`), then `or` and the `Google` and `Apple` buttons side by side. When email sign-in is not offered, the line reads `Continue with your Google or Apple account.` and the buttons read `Continue with Google` and `Continue with Apple`. The foot reads `By continuing you agree to our Terms of Service and Privacy Policy.` After you pick Google or Apple the card reads `Finish in your browser` (`Complete sign-in with <provider> in your browser.`, `Waiting for <provider>…`); `Go back` returns to the choice.
- **Web app:** the page reads `Sign in to start creating.` (or `Sign in to make your <short|ad|poster|film>.` with your brief in quotes when you came from a prompt on aificient.io; see "AIFICIENT DESKTOP: Links That Open the Web App"). After you pick Google or Apple it reads `Redirecting to <provider>` / `Finish signing in there and you'll come straight back.`

### AIFICIENT DESKTOP: Email Code

If email sign-in is available:

1. Enter your email address.
2. Click the send button (`Send code`).
3. On `Check your email` (`We sent a 6-digit code to <email>`), enter the code. The app verifies it automatically once all digits are entered (`Verifying…`).

| Control | What it does |
| --- | --- |
| `Expires in <m:ss>` | Time left on the code. Once it runs out the screen reads `Code expired, request a new one.` |
| `Resend code in <N>s` / `Resend code` | Sends a new code once the cooldown ends. After too many wrong attempts it reads `Request a new code`. |
| `Change email` | Goes back to the email field. |

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Enter a valid email address.` | The address is not complete or not valid. |
| `Incorrect or expired code.` | Check the digits, or request a new code. |
| `Too many incorrect attempts. Request a new code.` | The code is locked. Request a new one. |
| `Too many requests. Wait a moment before trying again.` | Codes were requested too fast. Wait, then try again. |
| `We couldn't send the email. Try again in a moment.` | The email could not go out. Try again shortly. |
| `Email sign-in isn't available right now.` | Use Google or Apple, or try again later. |
| `This app build can't sign in by email. Update or reinstall the app.` | Install the latest version of the app. |
| `Something went wrong, try again.` | An unexpected error. Try again. |

### AIFICIENT DESKTOP: Staying Signed In and Sign-in Messages

On the desktop app a sign-in is always remembered. The app renews its session in the background while it is open and when it starts, so a window left open overnight is still signed in the next morning. An app update does not sign you out either: the stored session is reissued for the new version. The web app does the same.

`Sign out` ends the session at the server as well, so it stops working everywhere.

Only two things end a session: the server rejecting it as no longer valid, or a closed account. A lost connection, a server error, a proxy or firewall answer, or an "update required" answer never signs you out; the app keeps the session and tries again.

While the sign-in screen is showing, the app keeps looking for the stored session by itself:

- Every few seconds at first, then less often (up to every two minutes).
- Whenever the window comes to the front.
- The moment the connection returns, so an app that starts offline signs you in once it is back.

> **Note:** On the web a sign-in has to finish in the browser tab that started it.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Your session expired. Sign in again.` | The server rejected the stored session as no longer valid, so the app signed out. Sign in again. |
| `Sign-in took too long or was already used. Sign in again.` | The sign-in failed. Start it again. |
| `That sign-in was not started from this app. Sign in again from here.` | The sign-in failed. Start it again from this app. |
| `Sign-in did not complete. Sign in again.` | The sign-in failed. Start it again. |
| `Couldn't reach the server to finish signing in. Check your connection and try again.` | The sign-in failed because the server could not be reached. Check your connection, then try again. |
| `Sign-in isn't available right now. Try again in a moment.` | Sign-in is not available at the moment. Try again shortly. |
| `An update is required to keep using Aificient Studio. Update to continue — you'll stay signed in.` | You signed in, but this build is too old. The required-update prompt opens over the sign-in screen (see "App Updates"); install it and the app comes back signed in, without signing in again. |
| `You're signed in, but your account couldn't be loaded yet. Aificient Studio keeps trying — no need to sign in again.` | You signed in, but the account details did not load yet. The app retries on its own. |
| `This version of Aificient Studio can no longer sign in. Update the app to continue.` | This old build can no longer sign in at all. Update the app. |
| `This account is closed and set to be deleted on <date>. To keep it, sign in to the Aificient iPhone app if that is where you asked for it, or write to info@aificient.io.` | The account was closed. It shows on the sign-in screens and, if it happens mid-session, as a toast before the app signs out. |

### AIFICIENT DESKTOP: Links That Open the Web App

Some links open the web app at a particular place. They work in the browser only. If you need to sign in first, the link waits through the sign-in (for up to 30 minutes) and is used as soon as you are in; the address bar is cleaned afterwards.

| Link from | What it opens |
| --- | --- |
| The "your video is ready" email | The project whose videos finished. This email goes to accounts on welcome credits about ten minutes after a project's videos are ready; watching one of them first (on any device) calls it off. |
| A prompt on aificient.io | The home screen in the prompt's mode, with the composer filled in (see below). |

#### Starting From a Prompt on aificient.io

When you click a prompt or a generate button on aificient.io, the web app opens on a fresh chat of that mode (Shorts, UGC, Poster or Faceless) with the brief in the composer and, when the link carries them, its settings: the Shorts format and style, the poster pipeline and design style, the Faceless kind of film, the UGC `Crazy hook` and angle, the length (rounded to the nearest one the mode offers) and the aspect ratio. For an ad, the product page the link names is imported into `Assets` by itself.

Nothing is sent. Read the brief, change anything you like, and press send. If a project was open, the app leaves it for the home screen; a chat you already had stays in `History`.

If you are not signed in, the sign-in page reads `Sign in to make your <short|ad|poster|film>.` and shows the brief in quotes.

> **Note:** A link older than 30 minutes, or opened in a different browser tab from the one you sign in with, is ignored. Click the prompt on aificient.io again.

### AIFICIENT DESKTOP: Introduction Tour

The first time a new account reaches the home screen, a short guided tour walks through the workspace. It dims the screen and spotlights the real control for each step. Each step's card opens with a short animated picture of that control, followed by a row of dots showing where you are, the step's title and a few lines about it.

The tour starts on its own when all of these are true:

- You are signed in.
- Your plan and credits have loaded.
- No project is open.
- The account is less than 14 days old.

#### The Steps

| Step | Title | What it points at |
| --- | --- | --- |
| 1 | `Welcome to Aificient Studio` | A centered welcome card: `Turn an idea into a finished video: a short, an animated poster, an ad or a long narrated film, with the script, cast, voice and render in one place. Here is a quick look around.` Its button reads `Show me around`. |
| 2 | `Five ways to start` | The mode picker above the composer. The card describes all five modes: Shorts (video or 3D animation), Poster, UGC, Faceless and Character. |
| 3 | `Start with a sentence` | The prompt box: `Describe what you want in plain words, or ask for ideas and it brainstorms five directions first. The script, the cast and the scenes come back as a plan you refine in chat. Nothing renders until you say so.` |
| 4 | `Shape it before you render` | The row of pills under the prompt: `Style, reference images, length and language, your characters and your skills (standing instructions, like a brand voice) all live in this row.` In a phone browser: `Style, length and language sit behind Options; reference images, your characters and your skills have pills of their own.` |
| 5 | `From script to video` | The send button. The card explains the stages (the script, the images and the voice, then each scene's video and the final cut). In the desktop app it adds that you can render on your own GPU or on Aificient Cloud; on the web it says videos render on Aificient Cloud. Either way: `Lite` is fast and affordable, `Pro` maximizes quality. |
| 6 | `Everything is saved` | The sidebar navigation: your projects grouped by mode, the character list and the render queue; reopen a project to redo a scene or let its assistant make the changes, then download or publish. In a phone browser it spotlights the menu button that opens the sidebar drawer. |
| 7 | `Ask AI, any time` | The `Ask AI` button at the top-right: `Not sure how something works? Ask AI answers questions about projects, scenes, characters and rendering, from any screen.` |
| 8 | Closing card | Depends on your account; see the next table. It has no dots. |

#### The Closing Card

| Your account | Card | What it offers |
| --- | --- | --- |
| Welcome credits available | `On the house` / `You have N free credits` | `Start creating` and `Compare plans`. |
| Free trial on offer | `<N> days on us` / `Try <Plan> free for N days` | `Start free trial` (marked with a gift-box glyph), which opens the trial checkout directly, and `See all plans`. Under them: `VAT will be charged based on your region at checkout.` |
| No plan, no credits, no trial | `One more step` / `Choose a plan to start creating` | `See plans` and `Not now`. |
| Subscribed | `<Plan> plan` / `You're all set` | Shows the plan's credits for the period, with `Start creating`. |
| Billing unavailable | `Ready` / `You're ready` | Points you to `Settings > Usage` for plan and credits, with `Start creating` and `See plans`. |

#### Moving Through the Tour

| Control | What it does |
| --- | --- |
| `Next` | Advances one step. On the first step the button reads `Show me around`. |
| `Back` | Goes back one step, from step 2 onward. |
| `Skip tour` (bottom-left) | Leaves the tour. If the account has welcome credits or a trial on offer, it jumps to the closing card instead, so you still see that information. |
| `×` (`Close the introduction`) | Closes the tour. On a step card it sits at the top-right, on the line of the dots; on the closing card, in its top-right corner. |
| `→` | Next. |
| `←` | Back. |
| `Esc` | Closes the tour. |
| `Enter` | Advances, because the primary button has focus. |

The spotlighted control cannot be clicked while the tour is open.

The tour is remembered **per account, per device or browser**. The same new account on a second computer or in another browser sees it again while it is still within its first 14 days.

> **Tip:** Replay the tour at any time from `Settings > General > Introduction tour > Replay`. Replay ignores the account-age rule, closes Settings, and returns you to the home screen.

### AIFICIENT IOS APP: Signing In

The app opens on the sign-in screen.

- **Top of the screen:** short videos of one idea in four styles (`Realistic`, `Anime`, `Watercolor`, `3D animation`). `Tap to switch style` changes the video.
- **Below it, a dark sheet:** the `Aificient Studio` logo and `Sign in to start creating.`

The sheet offers three ways in:

1. **Email.** Type your address in the field (`you@example.com`) and tap the round arrow at its end. `Check your email` slides in (`We sent a 6-digit code to <your address, partly hidden>`).
   - Type the six digits. The app checks them on the sixth (`Verifying…`).
   - A line counts down (`Expires in m:ss`). Once it runs out it reads `Code expired, request a new one.`
   - `Resend code in Ns` turns into `Resend code` after 30 seconds. A code lasts 10 minutes.
   - `← Change email` goes back.
2. **Google.** The `Google` pill, under the `OR` divider.
3. **Apple.** The `Apple` pill, beside Google.

The line under the buttons reads `By continuing you agree to our Terms of Service and Privacy Policy.`

**Where the sign-in sits.**

- On an iPhone it is a sheet rising from the bottom.
- On an iPad held in landscape, or on an iPhone Duo opened out, it is a panel on the right with the videos beside it.
- On an iPhone Duo held half open, it takes one half and the videos the other, split at the fold.

The session is remembered on the device.

#### Screens That Can Replace Sign-In

| Screen | When | What to do |
| --- | --- | --- |
| `This account is set to be deleted` | You asked to delete the account and the waiting period has not ended. | It explains what will be deleted (your projects, videos, voices and sign-in details are deleted for good) and shows your email. `Keep my account` cancels the deletion. If support closed the account, the button is `Write to support` instead. `Sign out` leaves it as it is. |
| `Your account is suspended` | The account was blocked for breaking the terms of use. | `Write to support` if you think it is a mistake. `Cancel subscription` appears if you have an App Store subscription. You can also `Sign out` or `Delete account`. |
| `Test build` / `No devnet access` | A test build, with an account not approved for its test environment. | `This account doesn't have access to the Aificient devnet yet. To request it, write to <support email>.` `Request access` opens an email (subject `Devnet access`), `Check again` retries, `Sign out` leaves. |
| `Time to update` | The app is too old for your account. | `This version of Aificient no longer works with your account. Update to version X to pick up right where you left off.` Tap `Update on the App Store`. This screen cannot be closed. |

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Enter a valid email address.` | Fix the address before sending it. |
| `Incorrect or expired code.` | Check the code, or tap `Resend code`. |
| `Too many incorrect attempts. Request a new code.` | Tap `Resend code`. |
| `That sign-in isn't set up for this app yet. Use your email below — it works everywhere.` | Google or Apple is not available for this app on this server. Use the email code. |
| `Sign-in didn't complete. Try again.` / `The provider couldn't complete sign-in. Try again.` / `Apple couldn't complete sign-in. Try again.` / `Apple didn't hand over a sign-in token. Try again.` | The Google or Apple step was cancelled or failed. Try again, or use email. |
| `Couldn't open the sign-in page.` | The Google page could not open. Try again, or use email. |
| `That sign-in method isn't available right now.` | Use another method. |
| `This build isn't allowed to sign in against that server.` | A test build is pointed at the wrong server. Install the App Store version. |
| `Your account will be deleted on <day>. Sign in before then if you want to keep it.` | Shown after you sign out of an account set to be deleted. |
| `Not yet: this account still doesn't have devnet access.` | `Check again` on a test build found no access yet. |
| `Our support team closed this account, so it is kept by writing to them.` | Use `Write to support`. |
| `The account is being deleted, and can no longer be kept.` | The waiting period is over. |

### AIFICIENT IOS APP: What Greets You When the App Opens

At most one of these appears each time you open the app, in this order of priority:

1. **AI data sharing**: `How your videos are made`.
2. The **introduction tour**.
3. The **welcome** card.
4. **Today's free credits**.
5. **What's new**.
6. The **free trial** offer.

**AI data sharing** comes first, before anything else.

- Title: `How your videos are made`, with `Aificient Studio works with AI partners to write, draw, voice and animate your videos.`
- Rows: `What they receive`, `Who receives it`, and `Only for your videos` (`Never sold, never used to train AI.`). `Details` / `Hide` shows the partners.
- Buttons: `Allow` or `Not now`, plus a `Privacy Policy` link. `You can change this anytime in Settings.` points to `Settings > General > AI data sharing` (see "AI Data Sharing" under "AIFICIENT IOS APP: Settings").

**What's new** is a card with:

- a picture or a clip
- a kicker with the date (for example `New · Dec 15`, or `What's new`)
- a title, a few lines, and ticked highlights
- one button, and an `×` in the corner

The button takes you where the news is: a mode in Create (sometimes with a brief already typed), that mode's examples, a Settings page, plans, the trial, today's credits, Characters, the voice library, your projects, the tour, the support chat, or a web page. When the place is not in the app (for example a Faceless feature), the button reads `Got it`.

Each card shows once per account. Once seen on one device it does not show on the others.

### AIFICIENT IOS APP: Introduction Tour

The tour runs once per account on each device, over an empty Create. Its steps (`Step N of 7`) point at the part of the screen they describe:

1. `Welcome to Aificient Studio`
2. `Four ways to create`, at the mode picker: Shorts, Poster, UGC, Character
3. `Start with a sentence`
4. `Shape it before you render`, at the box's buttons
5. `From script to video`
6. `Everything is saved`, at the menu
7. a closing card

The buttons are `Show me around` (first step), `Next`, `Back`, and `Skip tour`.

The closing card depends on your account:

| Account | Card | Buttons |
| --- | --- | --- |
| Free credits | `On the house` / `You have N free credits` | `Start creating`, `Compare plans` |
| Trial on offer | `N days on us` / `Try <Plan> free for N days` | `Start free trial`, `See all plans` |
| No plan, no credits | `One more step` / `Choose a plan to start creating` | `See plans`, `Not now` |
| Subscribed | `<Plan> plan` / `You're all set` | `Start creating` |

A purchase waiting for a parent's approval shows `Waiting for approval` / `Your purchase is waiting for approval. We'll add it as soon as it goes through.` Replay the tour from `Settings > General > Replay the introduction`.


## 3. Main Workspace and Getting Around

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The window, sidebar and notifications bell of AIFICIENT DESKTOP come first; the iOS app's side menu, search, bell and device layouts are under "AIFICIENT IOS APP: Getting Around".

### AIFICIENT DESKTOP: The Window

After you sign in, the left sidebar stays visible while the main area changes with what you are doing.

| Area | What it holds |
| --- | --- |
| Left sidebar | Primary navigation, your projects by type, project search, generation assets, and the user/settings area. |
| Home/new-project screen | Shown in the main area when no project is open. It contains the Shorts, Poster, UGC, Faceless, and Character creation chats. Brainstorming happens inside Shorts: ask for ideas and the assistant brainstorms before writing the script. |
| Center canvas | Shown when a project is open. It displays the project's visual flow and generated assets. Its bottom-right corner holds the `Edit with AI` bar, the in-project assistant that changes the project for you (see "Edit with AI"). |
| Right project sidebar | Shown with an open project, 280 px wide. It contains the project outline, asset browser, project-specific settings, and resume, `Download` and `Publish` actions. |
| Top-right area | Window controls to minimize, maximize/restore, or close the app (desktop only), the `Ask AI` button that opens the Support Assistant, an in-app help chat (see "Support Assistant (Ask AI)"), and the notifications bell (see "The Notifications Bell"). |

The right sidebar's tabs and outline follow the project type:

- History project: `Schema` / `Assets` / `Settings`.
- Poster: `Plan` / `Assets` / `Settings`.
- UGC ad: `Scenes` / `Assets` / `Settings`.
- Faceless film: `Outline` / `Sources` / `Style`; in the film's timeline, `Edit` / `Media` / `Music` / `Project` / `AI`. Its left edge drags to make it wider (`Drag to resize`; double-click goes back to the standard width).

When no project is selected, the main area shows the home/new-project screen instead of an empty canvas. The left sidebar stays available, so you can open an existing project, search, manage characters, or inspect generation assets without closing the creation screen.

#### Hiding the Sidebars

On wider screens you can tuck either sidebar away to give the canvas more room:

| Control | What it does |
| --- | --- |
| `Hide sidebar` | In the left sidebar's header. The sidebar slides away; a small tab on the window's left edge, `Show sidebar`, brings it back. |
| `Hide panel` | On the right sidebar's title row. A tab on the right edge, `Show panel`, brings it back. |

Each choice is remembered on this device. In a phone browser the web app always uses the drawer and the `Details` sheet instead.

#### After a Reload or a Long Pause

- A long job on one item (changing a scene's animation, fixing words in a UGC clip, drawing a Faceless picture, making music, a poster image, and similar) keeps running on the server if the app reloads, restarts or updates. Reopen the project and its card shows the job in progress again. This is remembered on the device or browser that started it; another device does not show it.
- Pictures, clips and voices of an open project, and of the character library, keep loading after the app has sat open for a long time or the computer slept. You do not need to reload.

> **Note:** In a phone browser `Ask AI` and the notifications bell are round icon-only buttons at the top-right, and a menu button at the top-left opens the sidebar drawer.

### The Notifications Bell

The bell at the top-right of the window, just right of `Ask AI`, is your account's notifications. It collects what happened while you were looking at something else: a generation that finished or went wrong (on this computer, another computer, the web app, the iOS app, or Aificient Cloud), a clip that would not render, a payment, or storage running out. It is on every screen while you are signed in, in the desktop app, on the web and in a phone browser. Hover it for `Notifications`.

While anything is unread, a small lime badge on the bell shows how many (`9+` above nine). The list is the same everywhere you are signed in: reading or clearing a notification here reads or clears it in the web app, the desktop app and the iOS app too.

#### When a Notification Comes In

- **With the app in front:** the bell swings and a banner drops in under it, showing the notification's mark, its title and what happened. It leaves after about five seconds, or stays while the pointer rests on it. Click the banner to open what it is about; its `×` (`Dismiss`) sends it away. Either way the notification stays in the list. With `Sound` on (see "Notifications" under "Global Settings") a soft chime plays: a rising note for something made, a lower, softer one when something went wrong. Several notifications in a row chime once.
- **With the app in the background or minimized:** the same news comes as a desktop alert (a browser alert in the web app), as long as `Project finished` is on in `Settings > Notifications`. Generations that finished on this computer are not announced twice.
- **About the project you have open:** news about the project on screen arrives already read, with no banner and no chime.

In a phone browser the banner hangs across the top of the screen, under the bell.

#### The List

Click the bell to open the list (in a phone browser it opens as a bottom sheet you can swipe away). Its header reads `Notifications` with `<n> unread`, or `All caught up` once everything has been read.

| Control | What it does |
| --- | --- |
| A row | Opens what it is about and marks it read: the project (even one that isn't loaded in the sidebar yet), or Settings for a payment or storage notice. |
| `Mark all as read` (double tick) | Marks every notification read. Shown while some are unread. |
| `Clear all` (trash) | Asks first, with `Cancel` and `Clear all`. Removes every notification, on every device. |
| `×` on a row (`Clear`) | Removes that notification. On a computer it appears in place of the row's time when you hover the row; on a touch tablet it is always shown; in a phone browser there is none, so use `Clear all`. |
| `Load more` | At the foot of a long list: brings older notifications. |

Rows are grouped under `Today`, `Yesterday`, `This week` and `Earlier`, newest first. Each row shows:

- A round mark: the project's type mark (Shorts, Poster, UGC or Faceless), a card for a payment, or a drive for storage. A small badge on it says how it went: a green tick when something was made, a red cross when something went wrong, an amber `!` when it needs you.
- The project's name (or the notice's subject), when it came (`now`, `5m`, `2h`, `3d`, then the date), and a white dot while it is unread.
- What happened, in one line.
- For a generation, where it ran: for example `Aificient Cloud`, `Aificient Cloud · <device>`, `<GPU> · <device>`, or `Rented <GPU> · <device>`.

Opening a project marks all of its notifications read, here and on your other devices. Notifications are kept for 30 days.

While the list loads it shows placeholder rows. An empty list reads `Nothing new` — `When a generation finishes or goes wrong — here, on your phone or in the cloud — it shows up here.`

#### What the Bell Can Tell You

A generation you stop yourself is never announced.

| Notification | What it means |
| --- | --- |
| `Your video is ready`, `Your ad is ready`, `Your poster is animated`, `Your clips are ready`, `The storyboards are ready`, `The assets and the voice are ready`, `The stills are ready`, or `Images and voices are ready` | A generation finished, on any device. The line says how far it went. |
| `Finished with problems` | A generation ended, but something did not come out. Open the project to see what (see "Generation Error Summary"). |
| `Paused. Lost contact with <device>` / `Paused. Lost contact with the device running it` | The computer running the generation stopped answering (closed, asleep, or offline). Open the project to carry on (see "Resume Generation"). |
| `Paused. Open the project to carry on` | A generation started in the iOS app paused. Open the project to carry on. |
| `The clips are ready. Open the project to finish the video` / `The animation is ready. Open the project to finish the poster` | A generation started in the iOS app has its clips back from Aificient Cloud; the captions and the final cut wait for the project to be opened. |
| `<n> clips are ready`, `Scene <n>'s clip is ready`, or `Your clip is ready` | Clips sent to Aificient Cloud on their own (a UGC ad's scenes, or a scene rendered again) are back. It comes once the last of them has ended. |
| `Scene <n>'s clip didn't render. Credits refunded`, `<n> clips didn't render. Credits refunded`, or `A clip didn't render. Credits refunded` | A cloud clip sent on its own failed, and its credits came back. Clips that fail one after another in the same project are counted on one notification, which moves back to the top. |
| `Your final video is ready` | A final cut made on its own (a UGC ad's, or one you asked for) is ready. |
| `The final video didn't come together. Try again from the project` | That final cut failed. Open the project and try again. |
| `Your payment didn't go through` — `Update your payment method to keep your plan` (`Update your payment method in the App Store to keep your plan` for a plan bought on the iPhone) | A renewal charge was refused, so the plan is off. Clicking it opens `Settings`; the way back is in the plans modal and `Settings > Usage` (see "Renewals and Failed Payments"). |
| `Payment received` — `Your plan is active again` | A refused renewal was paid after all. |
| `Your plan renewed` — `Your monthly credits are in` | The plan renewed. Clicking it opens `Settings > Usage`. |
| `Your plan has ended` — `You can pick a plan again any time` | A cancelled plan reached its end. |
| `Your storage is full`, `3 days left to free up space`, or `Last day to free up space` — `Free up space or upgrade before <date>, or older files will be removed` | The same warnings as the storage emails (see "Emails From Aificient"). Clicking one opens `Settings > Storage`. |

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Couldn't load your notifications.` | The list did not load. Click `Retry`. |

### AIFICIENT IOS APP: Getting Around

There is no tab bar. The app opens on **Create**, and the **side menu** is how you move around.

- **On an iPhone:** tap the menu button at the top-left (three stepped bars), or swipe in from the left edge of a main screen. Tap or drag the strip of screen that stays visible to close it.
- **On an iPad or an iPhone Duo opened out:** the menu is a sidebar that stays open on the left. The same button reads `Hide menu` / `Show menu` and folds it away or brings it back.

#### The Side Menu

From top to bottom:

| Part | What it is |
| --- | --- |
| The Aificient title and a round search button | The search button opens `Projects` search (see below). |
| `New project` | Back to Create. |
| `Characters` | Your character library. |
| `Generations` | Your cloud renders. While something renders it shows `N rendering` or `N waiting` at the right. |
| `Support` | The Support Assistant, in a sheet over what you are doing. |
| `Pinned`, `Shorts`, `Posters`, `UGC ads`, `Faceless` | Your projects by kind. Each section head shows a count; tap it to fold the section (the phone remembers). `Pinned` appears only when you have pinned projects. `Faceless` appears only when you have Faceless films. `Load more` brings more. |
| Your initials, in a ring of your plan's colours | Settings. |
| The main button | `New project`, which starts a clean chat. When today's free credits are waiting it reads `Claim N free credits` and claims them in place; it reads `+N credits added` for a moment, or `Try again` if the claim failed. When a free trial is on offer it reads `Try N days free`. |

**The dot before each project:**

- green: the final video exists
- an empty ring: waiting
- a light running round the ring: generating, on this device or elsewhere

**Long-press a project** for:

- `Pin to top` / `Unpin`
- `Rename` (`Rename project`, field `Name`, `Cancel` / `Rename`)
- `Delete` (`Delete this project?`, with `Its scenes, images and videos are removed for good.`)

With no projects the list reads `No projects yet` / `Your video projects will appear here`. If the list fails to load, the error shows with `Try again`.

#### Searching Your Projects

The round button at the top of the menu opens the search sheet. It shows:

- eyebrow `Search`, title `Projects`
- a count line such as `4 shorts · 2 posters · 1 ads` (or `Every project, by name`)
- the field `Search projects`, ready to type

The filter chips are `All`, `Shorts`, `Posters`, `UGC`, and `Faceless` (only if you have one).

Results:

- are grouped by kind, each group with its count, and the letters you typed are in bold
- each row shows the kind, the state (for example `Final video`) and how long ago it changed, with `Open` at the end
- under `All`, each group has its own `Load more`; with one kind chosen, the list keeps loading as you scroll

| Empty state | Meaning |
| --- | --- |
| `No projects yet` / `Your video projects will appear here.` | Nothing made yet. |
| `No matching projects` / `Try another name.` | Nothing matches the name. |
| `Search isn't answering` | The search failed; the error follows. Try again. |

#### The Bell (Notifications)

The bell holds the same account notices as in AIFICIENT DESKTOP (see "The Notifications Bell" and "What the Bell Can Tell You"). On iOS:

- **Where:** the last button at the top-right of `Generations`, `Characters`, Settings and every project (after Share). On Create, in the middle of the top-right capsule, between the bulb and History.
- **Unread:** a red dot on its shoulder, not a number. A new notice makes the bell swing.
- **The sheet:** `Notifications` with the unread count and `Generations and account news, from every device.` (`You're all caught up.` once read). Its top-right button marks all read (double tick) while any are unread; otherwise it is a bin: `Clear all notifications?` — `They go from every device. The projects they're about stay as they are.` → `Clear all` / `Cancel`.
- **Each notice** is a pill: the round mark with a green, red or amber light, the title and how long ago, what happened, and where it ran (for example `Aificient Cloud · iPhone`). Unread ones look brighter.
- **Tap** opens the project, or `Settings > General` (payment and plan notices), `Settings > Usage` (`Your plan renewed`) or `Settings > Storage`. **Touch and hold** for `Mark as read` and `Clear`.
- **Empty:** `Nothing new` — `When a generation finishes or goes wrong — here, on your computer or in the cloud — it shows up here.` If it can't load: `Couldn't load your notifications.` with `Try again`.
- **On the phone:** each notice also arrives as an iOS notification (see "Notifications" under "AIFICIENT IOS APP: Following a Render").

#### Generations

`Generations` in the side menu lists your Aificient Cloud renders from every device: what renders now, `Up next`, and the history by project. See "The Generations Screen" under "AIFICIENT IOS APP: Following a Render" (section 8).

#### Support

`Support` in the side menu opens the Support Assistant as a sheet over what you are doing. So does the atom at the top-right of `Generations` and Settings. See "AIFICIENT IOS APP: Support Assistant" (section 33).

#### iPhone, iPad and iPhone Duo

| Device | What changes |
| --- | --- |
| iPhone | Portrait only. The menu slides over the screen. Pickers (style, voice, length, characters…) open as sheets from the bottom. On Create, the examples hide behind `See examples`. |
| iPad | Any orientation. The menu is a sidebar that stays open (`Hide menu` / `Show menu`). Pickers open as small windows beside the button you tapped. On Create, the words sit on the left and the examples play on the right, always open. The text box is a little larger, in a centred column. |
| iPhone Duo, closed | Like an iPhone. |
| iPhone Duo, opened out | Like an iPad: sidebar, side-by-side Create, sign-in panel on the right. |
| iPhone Duo, half open | Create spreads across both halves and splits at the fold. A project spreads across both pages: its title and video on one, the rest on the other. The menu steps aside. Sign-in takes one half. |
| iPhone Duo inner screen, newer iOS | The top buttons stand in a vertical strip along the side. The Ask AI atom sits under the menu button there, on Create and Characters too. |


## 4. Left Sidebar

> **Platform:** AIFICIENT DESKTOP only. The AIFICIENT IOS APP has a side menu instead (see "AIFICIENT IOS APP: Getting Around", section 3).

The left sidebar is how you move around the app: primary navigation at the top, your projects in the middle, and your profile row and `Sign out` at the bottom. It stays visible whatever the main area shows, unless you hide it with `Hide sidebar` (see "Hiding the Sidebars").

### Primary Navigation

The top of the sidebar contains:

- `New project` — leaves the currently open project, shows the home/new-project screen in the main area, and starts a fresh creation chat when needed. In the desktop app the shortcut is `Ctrl+N` (⌘ + N on a Mac); the button shows it in a small key pill.
- `Character list` — opens the reusable-character library over the current screen.
- `Generation assets` (desktop) — opens a flyout beside the sidebar with Aificient Cloud jobs, the local GPU, rented GPU instances, and the create-instance action.
- `Aificient Cloud` (web) — takes the place of `Generation assets`. There are no GPUs to manage, so it opens the cloud render queue directly and shows a rendering / queued / history count badge. The flyout's footer on the web offers `Download desktop app` for GPU rentals.

#### Project Search

The magnifying-glass button in the sidebar header opens project search.

- The box reads `Search projects…`. With an empty search it lists your most recent projects; type to search by name. The search covers every project on your account, not only the ones loaded in the sidebar.
- Results are grouped by project type, each group with its total. The filters (`All`, `History`, `Posters`, `UGC`, `Faceless`) narrow the search to one type; hover one to see how many projects it holds (`<n> projects`). They exist only inside the search dialog and never filter the sidebar list.
- `All` shows up to 5 results per type and a single type up to 10; `Load more` under a group brings 10 more.
- While it looks, the dialog reads `Searching…`; with no match, `No matching projects`.
- Click a result, or use the up/down arrow keys and `Enter`. The footer shows the key hints (`navigate`, `open`, `esc close`). A project you open from the search is added to its sidebar section.
- Press `Esc` or click outside the dialog to close it.

### Promo Slot, Profile Row, and Sign Out

Just above the profile row, the sidebar has one slot that shows, in this priority:

- `Daily credits ready` — the daily-credit claim card, when today's free credits are still unclaimed (see "Daily Credits").
- `Try <Plan> free` — the free-trial card, when the account has no subscription and a trial is on offer (see "Free Trial").
- `Download the desktop app` / `For the full experience` — on the web only, when neither of the above applies.

The bottom row shows your avatar initial, your name, and your plan line (for example `Pro · Free trial`, or `Gift Trial` while you are on welcome credits). **Clicking anywhere on that row opens Settings.** The separate `Sign out` button sits beside it.

### Project List

Your projects are listed in sections: `Pinned` first, then `History`, `Posters`, `UGC ads` (crazy hooks are UGC ads too) and `Faceless`. Click a row to leave the home screen and open that project's canvas.

Each section:

- Shows its total number of projects beside the heading.
- Folds and unfolds from its heading (the chevron). Each section's fold is remembered on this device.
- Shows the 8 most recent projects first; `Load more` at its foot brings 16 more each time.
- Is hidden entirely when it has no projects, so a workspace with no posters shows no `Posters` heading.

A project you pin (see "Project Menu") moves to `Pinned`, the most recently pinned first, and is listed only there. Pins are saved on your account, so they show on every device.

While the list loads it shows placeholder rows; an empty workspace reads `No projects yet` / `Your video projects will appear here`.

Each row starts with a small dot in the colour of its project type:

| Dot | Meaning |
| --- | --- |
| Filled (`Final video ready`) | The project has its finished video. |
| Ring (`No final video yet`) | Nothing final yet. |
| Blinking (`Generating…`) | The project is generating: here, on Aificient Cloud, on a GPU queue, or on another device (another computer, the web, or the iOS app). A project that already has its final video blinks too while it renders new clips or a new final cut. Work running on the server shows from the moment the app opens, even for a project nobody has opened since. |

The open project's row is highlighted.

When you open a project, an overlay shows its name (or `Opening project`) and moves through `Loading project`, `Checking for active renders`, `Building canvas`, and `Preparing scenes`, ending on `Ready`. Media previews load in a controlled queue during this process, so large projects do not try to decode every image and video at once.

There is no progress bar. Instead, the canvas's dot grid flies together into the Aificient logo as the project loads (the share of dots in place is the progress), ripples while the scenes decode, snaps into place when the project is ready, and scatters back into the grid as the overlay fades.

### Project Menu

Right-click a project, or click the `…` (`Project options`) control on its row, to open its menu. The `…` control appears on hover on the desktop and is always visible on touch screens. The menu is headed with the project's type mark and name.

- `Pin to top` / `Unpin` — moves the project to the `Pinned` section, or back to its own section. If the change cannot be saved, the pin goes back and the app shows `Could not update the pin`.
- `Rename` — opens the `Rename project` dialog (subtitled with the current name) with a `New name` field (`Project name`, hint `Enter to save`). Select `Rename`, or press `Enter`, to save it; `Cancel` closes it.
- `Delete` — opens `Delete project?` with the text `The project and everything generated for it — images, narration, clips and final videos — are removed from your library.`, a red `This cannot be undone.` line, and `Cancel` / `Delete project` buttons. Deleting first stops anything the project is generating on this computer, and frees the space a Faceless film's files took on it.

There is no duplicate action.

> **Warning:** Deleting a project is permanent from the app's point of view. Use it carefully.
## 5. GPU and Runtime Manager

> **Platform:** AIFICIENT DESKTOP only: your own GPU and rented GPUs are managed in the desktop app (the web app shows `Aificient Cloud` instead). The AIFICIENT IOS APP renders everything on Aificient Cloud and has no runtime to manage.

A runtime is the GPU that renders your scene videos: your own machine's GPU (local) or a remote GPU instance you rent (rented). Rendering a video for the first time on a GPU you manage needs a ready runtime.

**Where:** `Generation assets` in the primary sidebar navigation.

A project whose images and audio are already ready can also use subscription-backed Aificient Cloud rendering through `Resume Generation`, without a ready runtime of your own (see "Aificient Cloud Rendering").

The `Generation assets` flyout appears beside the sidebar and closes when you select an item, click elsewhere, or press `Esc`. Inside it:

- The `Generation assets` row can show compact counts for resources that are actively working and resources that are ready.
- Select the local GPU or a rented instance to open its detail view.
- If cloud jobs exist, the flyout also includes `Aificient Cloud`.

The manager groups resources by status:

- Running/ready.
- Starting or installing.
- Stopped/inactive.
- Error.

### Local Runtime

The local runtime renders videos with your own GPU. It runs the same MiniMax-H3 engine that Aificient Cloud uses, so the picture you get for a given seed is the same; what changes is the time per clip (minutes rather than seconds) and the hardware it asks for.

| Requirement | Minimum | What the app says if it is not met |
| --- | --- | --- |
| Platform | The Windows desktop app | The web app and macOS show `Download the desktop app to generate locally` or `Generation not available on macOS` instead. |
| GPU VRAM | **24 GB** (the check accepts 23 GB, because a 24 GB card reports about 23.6) | The sidebar row reads `Needs 24 GB VRAM`; the detail view shows `insufficient VRAM` with `The local runtime needs at least 24 GB of VRAM to render MiniMax-H3. This GPU has N GB.`, and `Install Drivers` and `Start` are disabled. |
| System RAM | **24 GB** (not for the GPU, but because the model's weights stream through it) | Checked when you click `Install Drivers` or `Start`; see the messages table below. |
| GPU generation | An NVIDIA card from the RTX 30 series (Ampere) or newer. Older cards such as a Titan RTX are refused even with 24 GB | The runtime stops at start; its logs say the card `needs 8.0+ (Ampere or newer) for bf16 tensor cores` and suggest Cloud Render or a rented GPU. |
| Disk space | About 90 GB free on the model folder's drive, or about 126 GB when the PC has less than 94 GB of RAM (the engine then keeps a working copy of the model on disk). The model files themselves are around 76 GB and download on the first start; weights already there count. Use a fast internal drive, not an external USB one | The runtime stops before the download: `Not enough disk space: ~<n> GB still needed, <n> GB free under <folder>`. |
| Git | Git for Windows installed (the installer uses it to download the engine). The default install folder is found even if you install Git while the app is open | Checked when you click `Install Drivers` or `Start`, before anything downloads: `Git for Windows is not installed. The local runtime's installer uses it to download the video engine. Install it from git-scm.com/download/win (the default options are fine), then try again. If you install it in another folder, restart Aificient Studio first.` |

The model download folder is set in `Settings > Model Config`.

On a 24 GB card the model does not fit entirely on the GPU, so the engine streams parts of it over PCIe every step. A 5-second clip takes about 4.5 minutes on an RTX 4090 at 720p, and 1080p roughly doubles that (see "The 1080p Warning"). From about 40 GB of VRAM upward the whole model sits on the card.

From the local runtime detail view, you can:

- `Install Drivers` — install or prepare the runtime.
- `Start` — start it.
- Stop it.
- Watch setup progress and the live log.
- View logs if something fails (`Error — last 12 lines`, with `Copy logs`).

> **Note:** Local and rented renders make clips the same way Aificient Cloud does. Each scene clip is animated from its image with a length derived from the narration (whole seconds between 4 and 15), and the narration is not baked into the clip — it is mixed over it at stitch time.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This machine has N GB of system RAM. The local runtime needs at least 24 GB — not for the GPU (<GPU> is fine), but because the model's weights stream through it. Use Cloud Render, or rent a GPU from the Vast.ai tab.` | The system RAM check failed when you clicked `Install Drivers` or `Start`. "The Vast.ai tab" means the rented-GPU tools: `Create instance` in `Generation assets`, and the `Vast.ai` key under `Settings > API Keys`. |
| `<GPU> has N GB VRAM. The local runtime needs at least 24 GB to render MiniMax-H3 — use Cloud Render, or rent a 24 GB+ GPU from the Vast.ai tab.` | The VRAM check failed at the same point. |
| `Setup failed. View details` | The sidebar row after either check fails. The message itself lands in the detail view's red `Error` block, with a `Copy logs` button. |

### Rented GPU Instances

Rented GPU instances are managed from the sidebar and the create-instance modal (see "Renting a GPU"). Only ready instances can be selected for video rendering.

From an instance detail view, depending on state, you may be able to:

- View setup progress.
- View logs in the `Instance logs` panel.
- Start.
- Stop.
- Reboot.
- Destroy.

The `Instance logs` panel shows each line's final state (a download progress bar is one line, not every redraw) with colour codes stripped. `Copy logs` copies that same text and reads `Copied` once it worked.

When an instance is running, its detail view also shows a render queue for that GPU (see "Render Queue").

### Render Queue

Each GPU has its own render queue, and every scene video becomes a job that waits its turn on the GPU you chose for it.

GPUs are not locked to a single project: several projects can line up on the same GPU at once, and a busy GPU is still a valid choice — your videos render after the ones already ahead of them.

The final stitch does not use a GPU: it runs locally in the app once all of a project's scene clips are ready.

Local stitches and caption burns share one local queue that runs one job at a time. If several projects finish rendering around the same time, their stitches run one after another (see "Stitch Node").

The render queue appears in the local runtime and rented instance detail views while the GPU is ready/running. For each GPU it shows:

- Jobs grouped by project, in the order they will run.
- The job currently rendering, with a live progress bar and percentage.
- Queued jobs marked as waiting, with their position in line.

From the render queue you can:

- `X` on a job's row — remove a single queued video, or cancel the one that is currently rendering.
- `Cancel all` next to the project name — cancel all of that project's videos across every GPU at once.

> **Tip:** The `Generation assets` flyout shows a small `N queued` count next to each local or rented GPU, so you can see at a glance how loaded it is without opening the detail view.

### Aificient Cloud Rendering

Eligible projects can render scene videos on `Aificient Cloud` instead of a GPU you manage. It can appear as a runtime on the initial render-settings screen, and later in the selected project's `Resume Generation` menu once source images and audio are ready.

Before submission, the Aificient Cloud option shows the project's `Lite` or `Pro` tier, resolution, and estimated credit cost. It requires:

- An active subscription and enough credits.
- Each scene's image.
- For scenes whose script has spoken text, the narration generated first, because the narration decides the clip's length.

| Limit | Value |
| --- | --- |
| Scenes per submission | Up to 32 missing scenes |
| Narration length per scene | At most 13 seconds |
| Clip length | Whole seconds between 4 and 15, derived automatically from the narration (voice delay + narration + a short tail); a scene with no spoken text renders as a 5-second clip |
| Default resolution for new projects | `720p`, which is much cheaper than `1080p` with very similar quality; `1080p` stays available as an explicit choice and costs more per clip |

Aificient Cloud is selected by itself; it cannot be combined with local or rented GPUs in the same submission.

> **Cost:** If your credits do not cover the whole submission, the app sends the scenes one at a time, in order, until the next one is refused for credits. The scenes it could pay for render; the rest are listed in the generation report so you can render them from the scene panel once you have more credits.

How a cloud clip is made:

- The video model animates the scene image and composes the clip's own soundtrack — quiet ambience and sound effects implied by the visible action only, never speech or music.
- Your narration is **not** baked into the clip; it is mixed over it later, in the preview and in the final stitch.
- Renders made on gift credits carry a small visible Aificient watermark; paid renders do not.

Once submitted, each scene appears as a separate cloud job, and the app refreshes completed clips into the project automatically. If the service answers that some of the scenes are already rendering elsewhere (on your own GPU, or on another device), the submission is retried once without them and nothing is charged for those scenes.

A single queued scene can be taken out of the queue from its video node with `Remove from queue`, which refunds it, and rendered again later with `Resume Generation`, even while the rest of the queue is still running.

> **Note:** Poster projects can also render on Aificient Cloud — and in the `Pro` and `Max` modes they render there only. A poster is a single clip, so the scene-count and scene-length limits above do not apply; it submits one job that carries the project's saved mode, resolution, and duration, and the delivered clip already includes its generated audio.

#### Cloud Queue and History

When cloud jobs exist, open `Generation assets > Aificient Cloud` to view the current session's queue and history. The window shows queued, running, completed, failed, and cancelled jobs with progress and status messages.

- Remove an individual queued job from its row.
- `Cancel queued` — cancels all queued jobs in a project.
- Reserved credits are refunded when a cloud job fails or is cancelled.

While cloud clips are queued or rendering, the center canvas keeps showing the project's overall generation progress, and the bottom of the right scene sidebar shows the Aificient Cloud queue/rendering status. Cancel queued cloud clips from `Generation assets > Aificient Cloud`; the canvas progress bar does not include a cloud-cancel button.

For account-wide cloud render history, including settled prices, use `Settings > Usage > Load latest generation jobs`.

## 6. Renting a GPU

> **Platform:** AIFICIENT DESKTOP only (the desktop app). The AIFICIENT IOS APP renders everything on Aificient Cloud; `Settings > Desktop app` there only explains these pages.

Rent a remote GPU instance when you want to render without using your own card. Every tier renders the same picture; they differ in time and price.

**Where:** `Generation assets`, then `Create instance` (desktop only)

Clicking `Create instance` opens the `Available Instances` modal. The web offers `Download desktop app` instead, with `GPU rentals run from the desktop app`. If no Vast.ai key is configured, the flyout shows `Add Vast.ai key` instead.

### GPU Tier Cards

The modal header shows the selected tier, its disk, and your price ceiling (for example `RTX 5090 · 140 GB disk · up to $5.00/hr`). On its right:

| Control | What it does |
| --- | --- |
| `Popular` / `More` | Switches the row of cards between the four popular tiers (`RTX 4090`, `RTX 5090`, `RTX PRO 6000`, `H100`) and the other four (`RTX 3090`, `L40S / A6000`, `A100`, `H200`). The modal opens on the page that holds your saved tier. |
| Gear (`Search settings`) | Opens `Settings > GPU Config` over the modal; the offers refresh with what you change there. |
| `Refresh` | Searches the offers again. |
| `×` | Closes the modal. |

`RTX 5090` is the default tier. Click a card to pick its tier; only the picked tier is searched. Each card shows:

- A photo of the card.
- Its price word (`Cheapest`, `Budget`, `Balanced`, `Value`, `Pro`, `Premium`).
- The best live price for the picked tier (`$X.XX /h`, tooltip `Cheapest offer right now`), or the usual price for the others (`from $X.XX /h`, tooltip `Usual price on Vast.ai`).
- The tier name and `<memory> VRAM · <time> per clip` (the time for a 5-second clip).

Hover a card for a note on what that card does with the MiniMax-H3 model.

| Tier | Memory | Price word | Usual price | Per 5 s clip | What to expect |
| --- | --- | --- | --- | --- | --- |
| `RTX 3090` | 24 GB GDDR6X | `Cheapest` | $0.25 /h | 7–14 min | Clears the floor, but the model streams and the card has no hardware fp8, so every step is slower. Best for overnight batches. |
| `RTX 4090` | 24 GB GDDR6X | `Budget` | $0.50 /h | 4.5 min | The value pick, measured at about 4.5 min for a 5-second clip (about 13 min at 15 s). The model still streams; VRAM peaks near 23.3 GB, so nothing else can use the card. |
| `RTX 5090` | 32 GB GDDR7 | `Balanced` | $0.65 /h | 2–4 min | Bigger blocks and fewer round trips per step; comfortable 1080p headroom. |
| `L40S / A6000` | 45–48 GB | `Value` | $0.60 /h | 1–3 min | The first tier where the whole model sits on the card and stops streaming — usually the cheapest row per GB. |
| `A100` | 40–80 GB HBM2e | `Pro` | $0.65 /h | 1–2 min | Fully resident with room for long clips; no hardware fp8, so not automatically faster than an L40S. Pick it for 15-second clips and large batches. |
| `RTX PRO 6000` | 96 GB GDDR7 | `Pro` | $1.25 /h | 1–2 min | Holds everything at once, nothing streams or is re-read between clips; 15-second clips and the 1080p pass are routine. |
| `H100` | 80–94 GB HBM3 | `Premium` | $2.60 /h | 40 s–2 min | What Aificient Cloud runs on. Rent it when the wait matters more than the bill. |
| `H200` | 141 GB HBM3e | `Premium` | $4.00 /h | 35 s–2 min | An H100 with more memory bandwidth; worth it for 15-second clips and back-to-back batches. |

> **Note:** Usual prices are a guide; the live price on the picked card and the offers table are what you pay.

### Offers

The search only returns offers that meet all of these:

- At least 23 GB of GPU memory.
- An Ampere or newer card.
- At least 100 GB of disk.
- At least 32 GB of host RAM.
- Your `Settings > GPU Config` price and reliability limits.

While it searches the list reads `Searching offers…`. The offers table has these columns:

- `GPU` — the model, its memory, and the number of GPUs when there is more than one (`x2`).
- `Price` — per hour.
- `RAM` — the host's system memory.
- `Upload` and `Download` — speed in Mbps and transfer cost per TB.
- `Score` — the host's reliability.
- `Rent` — rents that offer.

Under the table a line reads `<n> offers · sorted by price`, next to the `Network rates` legend for the coloured dots.

### Download Quality Indicator

The `Download` column shows a small colored status dot next to the speed and cost. It is a quick visual hint for how well an offer can pull large model and asset files, balancing download speed against transfer cost. The `Network rates` legend under the table names each colour.

| Dot | Legend | Hover text | Threshold |
| --- | --- | --- | --- |
| Green | `Great value` | `Fast & cheap download` | At least 1500 Mbps and under $3/TB |
| Amber | `Fair` | `Moderate download speed/cost` | At least 900 Mbps and under $6/TB |
| Red | `Poor value` | `Slow or costly download` | Everything else |

Greener dots generally mean faster instance setup and cheaper data transfer; red dots can mean slower setup or higher costs.

#### If No Offers Match

The list reads `No <tier> offers under $X/hr right now` with `Try again` and `Change settings`. `Change settings` (like the gear in the header) opens `Settings > GPU Config` on top of the modal; the offers refresh with your new limits.

If GPU rentals are paused for maintenance, the modal shows `Under maintenance` — `GPU rentals are paused while the generation framework is upgraded. Renders keep working on Aificient Cloud in the meantime.` — instead of the cards and offers.

## 7. Render Settings

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS app's choices are under "AIFICIENT IOS APP: Render Settings".

Before starting generation, the app shows render settings. This section describes the Shorts render-settings screen for the `Video` format. A `3D Animation` short and an `Edit` have their own rows (no resolution, quality or runtime) — see "Choosing a Format: Video, 3D Animation or Edit" and "Edit". A poster has its own, shorter version of the same screen — see "Creating a Poster Project" — and a UGC ad has `Video settings` — see "Video Settings for a UGC Ad".

The screen's header reads `Render settings` with the video's title, and its back button is `Back to chat`. The rows go `Aspect ratio`, `Quality`, `Resolution`, `Images and audio only`, `Runtime`, `Style` and `Voice`: `Style` and `Voice` come last because the script has already chosen them.

### Format

- `Aspect ratio` — `Portrait` (default, `Portrait — TikTok, Reels and Shorts.`) or `Landscape` (`Landscape — YouTube and desktop.`). Use portrait (9:16) for vertical/social video and landscape (16:9) for widescreen video.
- `Resolution` — `1080p` (`Full HD output.`) or `720p` (`HD output — faster to render.`). `720p` is selected by default.
- `Style` — the art style of the pictures and clips. It starts on the style the script was written in; click it to pick another one before you start. The words of the script stay the same, and changing it here costs nothing. Shown only when the service offers it.
- `Voice` — who narrates, with the flag of what the voice speaks and its gender. It opens the voice picker, with `Automatic` for a female or a male voice. The row is not shown when a character picked from your library narrates with a voice of their own.

> **Cost:** `720p` is much cheaper to render with very similar quality; `1080p` costs more per clip.

### Runtime

For the first generation, choose one or more ready GPUs, or select `Aificient Cloud` if it is available for your account. The row's line reads `Pick one or more GPUs — scene videos are split across them to finish faster.` (or `Where the scene videos are rendered.` when there is a single choice). The row is not shown with `Images and audio only` on.

- Each ready local or rented runtime is listed with a checkbox; tick every GPU you want this project to use. Each option shows how many jobs are already `in queue` on it.
- By default the app pre-selects the lightest-loaded GPU.
- Aificient Cloud is a separate, mutually exclusive target: selecting it clears the local/rented GPU selection. Its row shows the selected `Lite` or `Pro` tier, resolution, and estimated credit cost.

What each choice does:

- **One GPU selected:** all scene videos render on that GPU, in queue order.
- **Several GPUs selected:** the scene videos are split across the chosen GPUs so the project finishes faster.
- **Aificient Cloud selected:** scene videos are submitted to the cloud after their source images and audio are prepared; the app continues through captions and final stitching as the clips arrive.

| Situation | What you can do |
| --- | --- |
| No local/rented GPU and no Aificient Cloud option | Generate images and audio only, review assets, edit scenes, and prepare the project for later video rendering. |
| Local GPU ready | Render video, if the app shows the local runtime as supported and ready. |
| Rented GPU ready | Render video on any selected rented instance. |
| Aificient Cloud available | Render scene videos without starting your own GPU runtime. |
| Busy GPU | Select it anyway: GPUs are queued rather than blocked, so your videos go into its queue behind the work already running. Select additional GPUs to spread the work and finish sooner. |

#### The Action Button

The button at the bottom of the screen reads:

- `Start generation` — the default.
- `Start images and audio` — when `Images and audio only` is on.
- `Queue on N GPUs` — when several GPUs are selected.

It comes with a summary line of the chosen aspect, resolution, tier and target, for example `9:16 · 720p · Lite · Aificient Cloud`, `… · <GPU>`, `… · N GPUs · split`, `… · No GPU`, or `… · Images + audio`.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `No GPU is ready right now. Start your local runtime or spin up a rented instance before generating.` | No local or rented runtime is ready. |
| `Aificient Cloud is unavailable right now. Try again in a moment.` | Aificient Cloud cannot be used at the moment. |

### Quality

Two tiers are shown as labelled buttons, each with an icon. The line under the row describes the one you pick:

- `Lite` — `Lite renders faster and runs on smaller GPUs.`
- `Pro` — `Pro takes longer but gives the best quality.`

These two tiers are those of a Short in the `Video` format. Other projects have their own levels: a `3D Animation` short has `Animation quality` instead — `Low` (about 1 minute a scene), `Medium` (2 to 6 minutes, the default) or `Max` (about 9 minutes), see "Choosing a Format" under Shorts Mode; an `Edit` has none; posters and UGC ads have the modes `Lite`, `Pro` and `Max`.

The default depends on your account: trial accounts (welcome credits, no plan) start on `Lite`, and accounts on a paid plan start on the quality set in `Settings` (`Pro` unless you changed it). You can switch either way before starting the generation.

When a selected GPU has less than 31 GB of VRAM, an amber line adds `<GPU> has N GB of VRAM — Lite is recommended under 31 GB.`

Suggested use:

- `Lite` for previews and quick feedback, and on a 24 GB card when time matters.
- `Pro` for finished videos.

On every runtime the tier is a step-count knob, not a precision setting: `Lite` renders each clip with a few fast steps, `Pro` with many more. Any tier can run `Lite`, including an A100.

The engine decides how much of the model to keep on the card from its VRAM, so the picture for a given seed is the same on every GPU — only the time changes.

> **Cost:** On Aificient Cloud, `Pro` uses about a third more compute than `Lite` and is priced accordingly.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `<GPU> has less than 23 GB of VRAM, which MiniMax-H3 cannot render on even with every block streamed. Use Cloud Render, or pick a 24 GB+ GPU (RTX 3090 / 4090 or better).` | You queued onto a card under 24 GB (a 3080, a 4070, a T4, a V100, …). The app refuses a GPU that is plainly too small. |

### Images and Audio Only

Enable this option (`Stops after script, images and audio; skips video and stitch.`) when you want to generate only:

- Character references.
- Scene images.
- Narration.
- Sound effects.

Video rendering and final stitching are skipped, and the `Runtime` row is hidden.

> **Tip:** Use it to review assets before spending GPU time.

> **Note:** A `3D Animation` short has `Voices only` instead: `Stops after the narration, so you can hear it before paying for the animations.`

### AIFICIENT IOS APP: Render Settings

In the iOS app every video renders on **Aificient Cloud**. There is no runtime to choose, no GPU of your own, and nothing to download or install.

**Where you set them.**

- **Before the first render:** the sheet that opens from the plan card's button: `Render settings` for a Short, `Video settings` for a poster or a UGC ad. See "The Plan Card" under "AIFICIENT IOS APP: Creating a Project" (section 11) and, for ads, "AIFICIENT IOS APP: UGC Ads" (section 24).
- **Afterwards:** the project's `Settings` tab, in the `Video` card (an `Animation` card in a 3D animated Short, an `Edit` card in an Edit). Changes wait in a bar at the foot of the screen until you tap `Apply changes`, or `Save settings` on a poster.
- **Defaults for new Shorts:** `Settings > Video` (`Render quality`, `Timing`, `Captions`) and `Settings > Audio`. These defaults are kept on this iPhone, not on your account (see "AIFICIENT IOS APP: Settings", section 26).

| Project | Quality | Resolution | Notes |
| --- | --- | --- | --- |
| Video Short | `Lite` or `Pro` | `720p` or `1080p` | No `Max` on the phone. A new Short starts on `Pro` only if you have an active plan and `Settings > Video` is on `Pro`; otherwise on `Lite`. |
| 3D animated Short | `Animation quality`: `Low`, `Medium` (default) or `Max` | None to choose | `Low` takes about 1 minute a scene, `Medium` 2 to 6 minutes, `Max` about 9 minutes. |
| Edit Short | None | None to choose | Each scene costs the same whatever the effort. |
| Poster | `Lite`, `Pro` or `Max` | `720p` or `1080p` | Length 4–15 seconds. The shape is set by the poster. |
| UGC ad | `Lite`, `Pro` or `Max` (always starting on `Lite`) | `720p`, or `1080p` on `Pro` and `Max` | `Lite renders at 720p. 1080p is Pro or Max.` |

The **aspect ratio** is chosen when the project is made and is read-only afterwards (`Set when the project was made.`, or `Set by the poster.`).


## 8. Resume Generation

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. `Resume Generation` and the generation footer are AIFICIENT DESKTOP. The iOS app uses one next-step button per project and follows runs with the run card, `Generations` and Live Activities: see "AIFICIENT IOS APP: The Next-Step Button" and "AIFICIENT IOS APP: Following a Render".

`Resume Generation` is the button at the bottom of the right sidebar. It lights up amber when a project has missing or invalidated assets. The app reuses existing completed assets where possible and only regenerates missing or affected parts.

Once a final video exists, `Publish` sits beside it in the same row, each taking half (the button's words shorten to `Resume` or `Stitch` there). When nothing is left to make, the button turns into a sky-blue `Download` (`Download the final video`), still beside `Publish`. Before there is a final video, `Publish` is not shown.

In a `3D Animation` short the button acts at once: the missing voices and animations are made in the cloud, so there is no GPU to pick and no menu opens.

### When to Use It

Use `Resume Generation` after:

- Stopping generation.
- Deleting an image, audio, or video.
- Rewriting scene text.
- Editing character visuals, changing a scene's cast, or changing an outfit or a scene's assets.
- Adding a character or an asset.
- A generation failure.
- Running images/audio first and rendering video later.
- Removing a queued clip from a GPU or cloud queue, or cancelling one cloud scene while the others render.

> **Note:** A new character that is **not in any scene yet** also counts: its reference image is missing, so the button stays active even on a project whose final video is already finished, and `Images + Audio only` renders it for preview without touching the video.

### The `Generate video on` Menu

Clicking the button opens the `Generate video on` menu, which contains:

- `Generation changes pending to be saved!` — a warning shown when the `Settings` tab has unapplied changes. The render action stays blocked until you apply or discard them.
- The runtime list — `Aificient Cloud` (with tier, resolution, and estimated credits) and each ready local or rented GPU (with its queue depth). Tick one or more GPUs to split the missing videos across them, or Aificient Cloud by itself. When nothing is available the list reads `No GPU available — start a runtime to render video.`
- `Add to render queue` (or `Queue on N GPUs`) — renders the missing scene videos on the selected runtime(s). Missing images and audio are generated first automatically.
- `Images + Audio only` / `Skip video rendering` — generates missing images, character references, project assets, and audio without rendering video. It stays available while the cloud queue is busy, so a failed narration can be regenerated while clips render.

While images or narration are still missing, the `Aificient Cloud` row reads `Lite · 720p · generates the missing images/audio first` (or `Pro · …`) instead of a price. Picking it generates those assets first and queues the clips only if every one of them succeeds.

> **Note:** Like a GPU run, a failed asset stops before any clip is paid for, and the failure is in the generation report.

When every raw clip is ready and only caption burns or the final stitch remain, the button acts directly instead of opening the menu: it runs the remaining caption burns and final stitch locally, and no GPU is needed for that work. If only the final stitch is left, it is labelled `Stitch Final Video`.

In a phone browser the button is a floating `Resume` / `Stitch` pill (or `Download`, once the video is done) beside the `Details` pill, and the menu opens as a bottom sheet. `Publish` stays in the footer of the `Details` sheet. While clips render on Aificient Cloud, the floating `Cloud` pill (it opens the render queue) shrinks to its icon and count and moves left so the `Resume` pill fits beside it; the `Resume` pill then shows as its icon alone.

On a poster project the same menu offers a single runtime choice plus `Images only` — see "Rendering and Resuming a Poster".

#### Messages You May See

| Message | Where it appears |
| --- | --- |
| `All scene clips are ready — stitch the final video` | Tooltip of the button when only the stitch is left. |
| `N captioned clips are missing — resume local generation` | Tooltip of the button when captioned clips are missing. |
| `Some generated assets are missing` | Tooltip of the button when other assets are missing. |
| `Generate missing images, character references, and audio without rendering video` | Tooltip of `Images + Audio only`. |
| `Images, character references, and audio are already ready` | Tooltip of `Images + Audio only` when there is nothing of that kind to do. |

### Resume Beside a Live Cloud Queue

A busy Aificient Cloud queue does not hide `Resume Generation`. When at least one scene has no clip and is not in the queue — because you removed it, cancelled it, or deleted its clip — the button stays available. Its tooltip reads `N scene videos are missing and not in the cloud queue — render them while the queue runs`.

The opened menu notes `Renders only the N missing scene videos. The scenes already in the cloud queue keep rendering there; the final video is stitched once every clip is in.`

The resumed run renders only those scenes, on the cloud or the GPUs you tick. It never pays twice for a scene already queued, waits for the cloud clips, and then runs the captions and the stitch itself.

> **Note:** If a cloud job you were waiting on ends without a clip, that scene's video phase reports `The Aificient Cloud render ended without a clip`.

### Generating on Another Device

Every client — this app, the web, the iOS app — registers the generation runs it starts, so the others can show them. Each reports its progress within each step every few seconds, so the percentage moves smoothly; the iOS app also follows the run scene by scene on the lock screen.

If a device crashes mid-run, the scenes it held are freed within about two minutes.

While another device is generating the open project, the sidebar footer shows a sky-blue chip instead of the generate controls: `Generating on <place> N%`. The place is `<GPU name> · <device>`, `a rented <GPU> · <device>`, or `Aificient Cloud · <device>`, with a phone, cloud, or chip icon.

The project row in the left sidebar blinks like any other running project.

The chip's tooltip adds the current stage and `a new generation of this project waits until it is done.` (or, when that device is only waiting for its clips in the Aificient Cloud queue, `scenes that are not in its queue can still be rendered from here.`). The stages are:

| Project | Stages |
| --- | --- |
| Short | `Drawing the images`, `Recording the voices`, `Rendering your clips`, `Putting your video together` |
| UGC ad | `Preparing the assets`, `Reading the lines`, `Sketching the storyboards`, `Rendering your clips`, `Putting your ad together` |
| Poster | `Drawing the poster`, `Drawing the first frame`, `Animating the poster` |

A run only lists the stages it makes: a UGC run that only prepares the assets, or only draws the storyboards, names only those. When the run ends, the other devices read how it went, for example `Your video is ready`, `Your ad is ready`, `The storyboards are ready`, `The assets and the voice are ready`, `Your clips are ready`, `Your poster is animated` or `The stills are ready`.

> **Note:** There is nothing to stop here: the device running it is the one that stops it. `Resume Generation` is hidden meanwhile, and starting a run anyway is refused with `This project is being generated on <place>.`

When the other device is only waiting for its clips in the Aificient Cloud queue, the scenes that have no clip and are not in that queue can still be rendered from here, on Aificient Cloud only: your GPUs are greyed out with `Another device's clips are in the Aificient Cloud queue — render the rest there too`. While the cloud queue pill shows, the other device is named in its tooltip (`Started on <place>.`).

This applies only to a `Video` short. An animated short (`3D Animation` or `Edit`) running on another device has no queue to share: it is made where it started, and nothing of it can be rendered from here until it finishes.

Nothing about other devices' runs is stored on this one; the list is rebuilt from the server every time the app starts.

### The 1080p Warning

When you queue scene videos at `1080p` onto a GPU that has to stream the model — any card under 40 GB of VRAM, which covers every 24–32 GB card, local or rented — the app asks first. The dialog is titled `1080p will be slow on <card>` (several cards are joined as `A, B and C`).

It explains: `It cannot hold the whole model, so every step pulls it back over PCIe — and 1080p renders twice the pixels. Expect clips to take up to twice as long, and anything past ~6 seconds not to fit at all.`

Your choices:

- `Switch to 720p` (`Switching…`) — saves the project's resolution as `720p` and then queues the same GPU selection. If the save fails nothing is queued.
- `Keep 1080p` — queues the render as selected.
- Clicking outside the dialog — cancels and queues nothing.
- `Don't ask again` — stops the dialog for good on this computer.

> **Warning:** `Don't ask again` applies to every account on this computer, and there is no setting to turn the dialog back on.

> **Note:** The dialog never appears for Aificient Cloud, for `Images + Audio only`, or for cards from 40 GB upward (L40S, A100, RTX PRO 6000, H100, H200).

### What Resume Can Run

| Work | Needs |
| --- | --- |
| Images and audio only | No ready video GPU. |
| Scene video rendering | At least one ready local or rented runtime. You can select several GPUs to split the remaining scene videos across them. |
| Aificient Cloud scene rendering | Eligible source assets, a subscription, enough credits, no more than 32 missing scenes, and supported scene lengths. It does not require your own ready GPU. |
| Missing captioned clips | No GPU. Uses saved word timings when available and burns captions locally. |
| Final stitching | The scene videos ready. It then runs locally in the desktop app without using a GPU. |
| Recovery after failure | Reruns only the missing or failed stages where possible. |

If the project already has images and audio, Resume moves directly toward video rendering once you pick Aificient Cloud or one or more of your own GPUs; if only video is missing, the app does not need to recreate the whole concept. Work sent to your GPUs is added to their render queues, so it starts even if a GPU is currently busy.

In a video Short, the narration is recorded while the scene images are drawn, and each scene's clip starts the moment that scene has both its image and its voice, so the first clips render while later images are still being drawn. A scene whose image or voice fails holds back only its own clip; the others render, and `Resume Generation` makes the missing one later. In a `3D Animation` Short a scene is ready for its animation as soon as it has its voice.

### AIFICIENT IOS APP: The Next-Step Button

The iOS app has no `Resume Generation` or `Stop Generation` buttons. Each project page has **one next-step button** that always offers what the project needs next, with its price: for example `Generate images & voices`, `Render the video`, `Animate N scenes`, `Generate the video`, `Finish the video` or `Join the final video`. Each project kind's buttons are listed under "AIFICIENT IOS APP: Video Shorts", "AIFICIENT IOS APP: 3D Animated Shorts and Edits" (section 18), "AIFICIENT IOS APP: Poster Projects" (section 21) and "AIFICIENT IOS APP: UGC Ads" (section 24). Pressing it again after a stop or a failure makes only what is still missing.

### AIFICIENT IOS APP: Following a Render

On iPhone every video renders on Aificient Cloud. You follow it on the project's **run card**, in **`Generations`**, in the **Live Activity**, in iOS **notifications**, under the **bell**, and by the project's dot in the side menu (see "The Side Menu").

#### The Run Card in a Project

**Where:** in a Short or UGC ad, under the final video (or the strip of scene frames), above the next-step button; in a poster, under the heading. It shows while anything happens on the project and stays after a run until you tap `Done`.

Three lines:
1. What is happening (for example `Generating images · 3 of 8`) and the percentage, large, on the right.
2. The route: one bar per step, its name under it. The current step is white with the Aificient mark riding it; done steps carry a tick; steps to come are grey.
3. The foot, with `Stop` while it runs and `Done` once it is over.

**The foot while it runs:**
- **Apple logo + your phone's chip** (`A17 Pro`, `A18`…, or `iPhone`) `· <what it is doing>`: your iPhone leads the run while the app is open. For example `A17 Pro · directing scene 3`; also `directing scenes 1, 2 and 3`, `directing N scenes`, `sending to the cloud`, `following the render`, `directing the final cut`, `directing the run`, `waiting its turn`, or `then your latest changes` (a change you made mid-run gets another pass after).
- **Aificient Cloud logo + `· you can close the app`**: you left the app and the cloud is finishing the run.

**Stopping:** `Stop` → `Stop generating?` → `Stop` / `Cancel` (see "AIFICIENT IOS APP: Stopping a Generation"). A final join or caption burn stopped before it ends is not charged. `Stop` also stops a run the cloud is finishing for you.

**When it is over:** `Finished` — ✓ `Everything is in the project` (green); `Finished with problems` — `One thing didn't come out` / `N things didn't come out` (amber), each listed below as a sentence (see "Messages You May See"); `Stopped` — `What was made so far is kept` (grey); `Generating on another device` (amber). `Done` clears the card.

| Project | Route | First line |
| --- | --- | --- |
| Video Short | `Images`, `Voices`, `Video`, `Stitch` (images and audio only: first two) | `Preparing`, `Drawing the assets`, `Drawing characters · N of M`, `Generating images · N of M` (` · narration N of M`), `Generating narration · N of M`, `Sending to Aificient Cloud`, `Queued in Aificient Cloud · N clips`, `Rendering in Aificient Cloud · N/M`, `Rendering captions`, `Joining the final video` |
| 3D animated Short | `Voices`, `Animation`, `Stitch` (voices only: `Voices`) | `Generating narration · N of M`, `Building the kit`, `Animating N scenes`, `Animating · N of M scenes ready`, `N of M scenes ready`, `Rendering captions`, `Joining the final video` |
| Poster | `Poster`, `Frame`, `Animation` (my poster: no `Poster`; images only: no `Animation`) | `Drawing the poster`, `Drawing the first frame`, then the cloud lines |
| UGC ad | `Assets`, `Lines`, `Sketches`, `Clips`, `Final` (`Generate storyboard only`: first three; chosen scenes again: no `Sketches`; clips all in: `Final`) | `Preparing the assets`, `Adding the missing place photos`, `Generating references · N of M`, `Reading the line(s)`, `Sketching the storyboard(s)`, `Waiting for another render of this ad to be sent`, the cloud lines, `Preparing the finish`, `Generating word timings`, `Burning captions and texts on Aificient Cloud`, `Stitching on Aificient Cloud` |
| One clip from a scene | `Video` | the cloud lines |

`Waiting for the work already under way`: a picture or voice you asked for by hand is still being made; the run waits instead of paying twice.

**Other faces:**
- **Another device's run:** see "Runs on Another Device".
- **A change outside a run** (3D Short, or `Edit with AI` working), with no `Stop`: titled with what is done (`Animating scene 3`, `Adjusting scene 3`, `Writing scene 3 again`, `Updating scene 3`, `Changing scenes 2 and 3`, `Changing the whole film`, `Filming again in the new font`, `Edit with AI is working`), a running clock (a whole-film change: a percentage, steps `Kit`, `Scenes`), and a line like `A few minutes, you can keep working` or `Usually 2 to 4 minutes` or `Thinking…`.
- **Clips in the cloud queue** (Shorts, ads): beside a run, a line under the route (`Aificient Cloud · Rendering N clips`, `… N clips queued`, `… Rendering N · N queued`); with no run, the whole card (`Aificient Cloud` logo, percentage, a ruler of ticks, `N rendering` / `N waiting`). Tap it for the render queue.

**The render queue** (`Aificient Cloud` / `Render queue`): `N running · N queued`, and `Remove queued` when two or more wait. Rows read `Waiting in the cloud queue`, the stage, `Render completed`, `Cancelled · credits refunded`, `Lost by the render service · credits refunded`, `<reason> · credits refunded`, or (ad) `Discarded — the scene changed while it rendered`, with the percentage, `Remove` (waiting clips only; a rendering clip can't be stopped), or `N cr` / `Done`. Empty: `No renders for this project yet.` (`… this ad yet.`)

**Place in line:** a waiting clip shows `In line · N` on its scene card, its `Clip` step and a poster's frame (`Animating · N%` once rendering). N counts this project's clips only. On another device's GPU the `Clip` step reads `<GPU> · in its queue` or `<GPU> · rendering`.

#### If You Leave the App During a Run

- **Shorts and posters:** the run passes to Aificient Cloud, which finishes it and keeps the Live Activity moving.
- **UGC ads:** sent clips keep rendering (`Rendering your clips`, then `Clips ready`), but the final video waits for the app. When all clips are in: `The clips are ready. Open Aificient to finish the video.`; opening the ad finishes it. With nothing rendering and the app away about 20 minutes, the run closes (bell: `Paused. Open the project to carry on`; Lock Screen: `Stopped`). Open the app; only the gaps are made.
- **App closed mid-run** (swiped away, updated): the next launch picks the run up.

#### The Generations Screen

Side menu → `Generations` (the row shows `N rendering` / `N waiting`). The latest 50 cloud renders of your account, from every device:
- the `Aificient Cloud` card: `Rendering`, `Waiting`, `Done` counts;
- a card per clip rendering now (scene, project, `Rendering`, stage, percentage);
- **`Up next`**: waiting clips numbered `1`, `2`, `3`… in start order across your projects; the × (`Remove from queue`) removes one at once, credits refunded (not a row with no project);
- history by project: ✓, ✕ or !, the scene, its line, and `N cr`, `Done`, `Cancelled` or `Failed`.

Pull down to refresh (it refreshes itself every ~12 s while rendering). Empty: `Nothing in the cloud`. Neither `Up next` nor `In line · N` counts other people's renders.

#### Live Activities and the Dynamic Island

A card appears when a generation starts on the phone (any project, even one clip), and for runs on your other devices on **iOS 17.2 or later**. One per project.

- **Lock Screen:** the still being made (scene number, up to four cast faces; a dark tile with the mark until there is one), `Aificient Studio`, the percentage, the headline, the project's name, and the route with step names.
- **Dynamic Island:** compact = mark + percentage; minimal = mark; expanded (touch and hold) = all of it.
- White while working, green finished, amber problems, grey stopped. Tap to open the project.

Headlines and last words are those in "Generating on Another Device" (AIFICIENT DESKTOP), plus `Animating your scenes`, `The voices are ready` (3D), `Images and voices are ready`, `Your clip is ready`, `Clips ready`, `Finished with problems`, `Stopped`. Another device's run uses that device's steps.

It stays 30 minutes after `100%`, an hour after `Finished with problems`; a stopped one leaves at once (30 minutes if it lost its phone). Swipe it away any time. No news for 15 minutes: `Open to refresh` — open the app.

> **Note:** Allow Live Activities for Aificient in iOS Settings, or no card shows (the run goes on). Signing out removes every card. There are no other widgets.

#### Notifications

iOS asks permission at your first generation, or on a switch or `Send test notification` in `Settings > Notifications` (declined: `Notifications are off for Aificient`, `Open iOS Settings`). Banners show even in the app, except for the project on screen. They use the standard iOS sound. Tapping one opens it and marks it read on all devices.

| Notification | When | Off with |
| --- | --- | --- |
| `Project finished` — `The final video of <name> is ready.` | A run on this phone made a final video, app open. | `Project finished` switch (on) |
| `Video ready` — `<scene> · <project> finished rendering.` | A cloud clip finished, app open. | `Video ready` switch (off) |
| `<project>` — `Your video is ready` (or the run's last words) / `Finished with problems` | A run ended on another device, or the cloud finished yours after its Live Activity was gone. | iOS Settings |
| `<project>` — `The clips are ready. Open Aificient to finish the video.` (`The animation is ready. …`) | Your run's clips are in, app away. | iOS Settings |
| `Your video is ready. Tap to watch it.` / `Almost finished! N of M scenes ready. …` / `Your N videos are ready` / `Your videos are almost finished!` | Welcome credits, no plan: ~10 minutes after a project's last render while you are away, unless you watched ~5 s of it. | iOS Settings |

Every bell notice also arrives as a notification. The page is "Notifications" under "AIFICIENT IOS APP: Settings"; its switches only control the two alerts the app makes itself.

#### Runs on Another Device

Every device registers its runs, UGC ads included (see "Generating on Another Device"). The phone shows another device's run as the project's running ring, on its run card, as a Live Activity (iOS 17.2+), and under the bell once it ends. Your iPhone appears to others as `iPhone`.

The run card reads `Generating from <device>` (cloud) or `Rendering on <device>` (that computer's GPU), with that run's percentage and route and a foot like `Rendering your clips` or `<GPU> · scene 3`. No `Stop`: stop it on that device. A Faceless film made on the desktop shows this card too.

Meanwhile:
- Generating here is refused: `Generating on another device` — `<place> is generating this project. It can be changed again once that's done.`, and any Live Activity it opened ends as `Stopped`.
- Edits wait (`Wait for the generation to finish, then try again.`, `This project is generating. Wait for it to finish first.`).
- A scene on its GPU shows `Waiting on another device` / `Rendering on another device`.

If another device took the project over while the phone was away: `<place> took this project over, so this run stopped.` Generate again afterwards to fill any gaps.

#### Messages You May See

| Message | What to do |
| --- | --- |
| `Out of credits — <item> and everything after it wasn't generated.`, `Out of credits — the clips weren't rendered.`, `Not enough credits for every scene: N of M were sent to Aificient Cloud. …` | Get credits (the plans sheet opens), then generate again: only what is missing is made. |
| `<scene title> has no narration yet, so it wasn't rendered.` | Record the voice, then render. |
| `Scene N's narration runs X s — … past the 15 s a clip can last, so it wasn't rendered. …` | Shorten the script, or the voice delays in the project's `Settings`. |
| `No scene was ready to render — every one needs its image first.` | Generate the images. |
| `Scene(s) N came back without a clip, so the final video wasn't joined. …` / `Scene N has no clip yet — render it, then resume.` | Render that scene again, then finish the video. |
| `Captions couldn't be made for scene(s) N, so the final video wasn't joined. …` | Join again, or turn captions off. |
| `Scene(s) N has/have no animation, so the final video wasn't joined. …` | Animate the scene (3D; also when its voice failed). |
| `<scene title>: <reason>. The reserved credits were refunded.` | Render it again. |
| `Aificient Cloud's queue couldn't be read, so nothing was sent …` | Try again in a moment. |
| `The renders couldn't be followed from here. They carry on in Aificient Cloud — see Generations.` | Check `Generations`. |
| `Scene(s) N is/are rendering on <place>.` | Nothing to do. |
| `No video was rendered: the lines need to be read first.` / `<what is missing> No video until then.` | Ad: fix what it names, then generate. |
| `Aificient Cloud: <message>` | Fix what it says, try again. |
| `The project couldn't be opened to start generating.` | Pull down to refresh, retry. |
| `This film is made and edited in the Aificient Studio.` | Faceless: use the desktop or web app. |


## 9. Stop Generation

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. `Stop Generation` is AIFICIENT DESKTOP; for the iOS app see "AIFICIENT IOS APP: Stopping a Generation".

When generation is active, the sidebar shows `Stop Generation` (`Stopping...` while it stops) or, for work running as a runtime task, `Cancel Generation`. A status pill floats at the top centre of the canvas meanwhile: the current step, a progress ring, and a square stop button (`Stop generation`, or `Cancel generation`). You can usually continue later with `Resume Generation`.

Stopping generation:

- Stops the current app-side generation flow.
- Attempts to cancel active video work.
- Marks unfinished phases as cancelled.

> **Note:** This stop action is for video and asset generation. To cancel a brainstorm, story, or character request on the creation home screen, use the stop button that replaces the chat's send button (see "Stopping an In-Progress Chat Request").

### AIFICIENT IOS APP: Stopping a Generation

Tap `Stop` on the project's run card. It asks `Stop generating?` — `Nothing more will be made. What was made so far is kept.` — with `Stop` or `Cancel`. Clips already waiting or rendering on Aificient Cloud keep going; take waiting ones out from the render queue (tap the `Aificient Cloud` card) or with the `×` in `Generations`. A clip that is already rendering can't be stopped. You can't stop another device's run from the phone. See "AIFICIENT IOS APP: Following a Render" (section 8).


## 10. Generation Error Summary

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The summary described here is AIFICIENT DESKTOP; for the iOS app see "AIFICIENT IOS APP: When Something Didn't Come Out".

When a generation finishes and one or more parts of it failed, the canvas shows an error summary box in the top-right corner. If everything succeeds, no box is shown.

- The box starts collapsed, showing only a header such as `Generation finished with 3 errors`.
- Click the header (or its chevron) to expand the full list, and click it again to collapse it.
- Click the trash/`Clear` button next to the header to dismiss the summary for the current project.
- The box stays on screen until you clear it, or until you start a new generation or resume the project.
- The box reports results for the currently selected project. Switching projects hides it; it reappears for the project it belongs to until you dismiss it or start a new run.

### What It Shows

When expanded, the box lists every failure from the most recent finished generation, grouped into two categories:

- `Runtime tasks` — work that runs on the GPU runtime (video generation and audio alignment) plus the final stitch, which runs locally in the app.
- `API tasks` — work that runs on the cloud service, such as character images, scene images, narration, and sound effects.

Each entry shows:

- The type of generation that failed (for example, `Video generation` or `Audio`).
- The scene it belongs to, when the failure is scene-specific.
- The reason reported for the failure.

If a reason is long, it is shortened with a `Show more` link. Click `Show more` to read the full text and `Show less` to collapse it again.

> **Note:** Cancelled steps are not listed as errors. If you stop a generation, the box still reports any real failures that happened before you stopped, but not the steps that were simply cancelled.

### What To Do With It

Use the summary to decide what to fix or rerun:

- `API task` failures (images, audio, characters) — review or rewrite the affected scene or character, then use `Resume Generation`.
- `Runtime task` failures (video, alignment) — check that a GPU runtime is ready and review its logs, then use `Resume Generation`.
- Stitch failures — these happen locally. Check your internet connection and disk space, then use `Resume Generation` to retry the stitch.
- A **409 error** — the runtime is busy with a task, possibly due to a state mismatch between the runtime and the UI. Wait a few minutes and try again; if the issue persists, restart the runtime.

### AIFICIENT IOS APP: When Something Didn't Come Out

When a run ends with problems, the run card's title reads `Finished with problems`, its foot `One thing didn't come out` or `N things didn't come out`, and each problem is listed under it as a sentence. `Done` clears the card. The sentences and what to do about them are in "Messages You May See" under "AIFICIENT IOS APP: Following a Render" (section 8).

## 11. Creating a New Project

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The steps and pills described first are AIFICIENT DESKTOP; the iOS app's Create screen is under "AIFICIENT IOS APP: Creating a Project".

Click `New project` in the left sidebar to open the creation home screen in the main workspace. The sidebar stays visible, and the creation screen replaces the project canvas until you open or create a project. Clicking `New project` while a project is open deselects that project and begins a fresh creation chat when needed.

The mode picker along the top edge of the chat composer offers five modes, in this order. Hover one for its description.

| Mode | What it makes | Project kind |
| --- | --- | --- |
| `Shorts` | One short video from a clear brief, refined in chat (or five brainstormed directions first, see "Brainstorm"), made as AI video, as a 3D animation, or as an edit of real photos (see "Choosing a Format: Video, 3D Animation or Edit") | History project |
| `Poster` | A few seconds of motion from a poster you already have, or from one the app designs from zero | Poster project |
| `UGC` (megaphone icon) | A creator-style ad for a product, a course or an event, from your photos, a creator and a voice | UGC ad |
| `Faceless` | `A long narrated film: a documentary researched on the web, or a story told with pace.` (see "Faceless Films") | Faceless film |
| `Character` | A reusable character (image and voice) for your library | Library character |

In a phone browser narrower than 480 px only the active mode shows its name; the others show their icon.

Each mode has its own home screen, composer controls and accent colour, so it is always clear which one is active: Shorts is sky blue, Poster violet, UGC rose, Faceless orange and Character emerald.

The same top edge holds your pinned characters as chips, and, at its right end, the control that picks how the active mode works: the format button in Shorts (`Video`, `3D Animation` or `Edit`, see "Choosing a Format: Video, 3D Animation or Edit"), `Crazy hook` in UGC, `I have a poster` / `From zero` in Poster. In a phone browser the UGC and Poster switches move to the top of the `Options` sheet.

Two things are shared by every mode:

- A `Skills` pill (puzzle icon) in the composer switches your saved standing instructions on for the chat (see "Skills").
- The prompt box grows with its text up to ten lines (six in a phone browser), then scrolls.

### The Home Screen

An empty creation chat shows the active mode's home screen, with the composer at the bottom:

- An eyebrow with the mode's mark and name (`Aificient Shorts`, `Aificient Poster`, `Aificient UGC`, `Aificient Faceless`, `Aificient Character`); in UGC it adds ` · Crazy hook` or ` · Silent` when they are on.
- The mode's title and a short explanation.
- One button to the mode's page on aificient.io: `See how Shorts work`, `See how Poster works`, `See how UGC ads work`, `See how Faceless works`, or `Read the character guide`. Beside it, `Learn the tricks ↗` opens the guides on aificient.io. Both open in your browser.
- On wide enough windows, a small showcase on the right: an example brief at the top, and demo clips playing in a glass frame. Click the example brief (`Start from this example`) to put it in the composer with the settings it was made with, then edit it or send it as it is. Under the frame, the speaker button (`Sound on` / `Mute`) plays the clip's sound (clips start muted), and a dot per demo jumps to it.

The home follows the control on the composer's top edge: each Shorts format (`Video`, `3D Animation`, `Edit`), a crazy hook, a poster from zero or a Faceless story shows its own examples. When the composer grows over it, the button and the showcase step aside. In a phone browser the showcase is left out.

The top strip holds `History` (see "Chat History"), and the chat's title once the conversation has started.

### Chat History

The top-right `History` control (`Chat history`) opens your previous creation chats. This is chat history, not the project list, which lives in the left sidebar.

- The dropdown is headed `Recent chats` with a count and a refresh button (`Refresh history`).
- Filters `All` / `Shorts` / `Poster` / `UGC` / `Faceless` / `Character` narrow the list. It opens pre-filtered to the composer's current mode. The `Shorts` filter also lists brainstorm chats, which keep their own icon.
- Each row shows the chat's icon, title, a preview and a relative time. Hover a row for `Delete chat`.
- The list shows 20 chats at a time; `Load more` at its foot brings the next ones of the selected filter.
- Empty states read `No saved chats yet` (`Conversations you start will appear here.`) or `No chats in this mode` (`Switch the filter to All to see every conversation.`). If the list fails to load, `Retry` tries again.
- In a phone browser the control is icon-only and the list opens as a bottom sheet.

The active conversation title appears in the top bar once the conversation has started.

### Shorts Mode

Use Shorts mode (formerly `Story`, and `Concept` before that) when you have a video idea, or only a topic. The mode's description reads `Write one short video from a clear brief and refine it in chat, as AI video or as a 3D animation. Not sure yet? Ask for ideas and it brainstorms five directions first.` A Short can also be made as an edit of real photos (see "Choosing a Format: Video, 3D Animation or Edit"). Your Shorts projects are listed under `History` in the left sidebar.

Its hero reads `Turn one clear brief into a polished short.`, with `Brief it in a line or two, or ask for ideas first. Script, characters, voice and captions are drafted in seconds, with the same faces in every scene. You direct every scene in chat. Nothing renders until you say so.` The composer placeholder is `Describe your video — or ask for ideas and I’ll brainstorm first.` and, once a script exists, `Refine the short: tighten the hook, shorten lines, change tone, add stakes...`. In the `3D Animation` and `Edit` formats the words change (see "Choosing a Format: Video, 3D Animation or Edit").

Typical workflow:

1. Enter your idea.
2. Choose the format (`Video`, `3D Animation` or `Edit`), style, duration, language, web search and optional characters.
3. Optionally attach the products, wardrobe or locations the video must feature (see "Attaching Assets to a Short").
4. Send the prompt.
5. Review the generated story script.
6. Ask for corrections, or edit the script directly with `Edit` (see "Reviewing and Editing the Generated Concept").
7. Continue to render settings.

**How the script is written.** In every format, the narration is written first, on its own, by the strongest writing model. The rest of the script (who is in each scene, the beats, how each line is said, what each scene shows) is then built around those words, without changing them. That is why the voice-over reads as one telling from start to finish. When you ask for corrections, the script is rewritten the usual way.

The generated story can include:

- Title.
- Artistic style.
- Narrator.
- Characters.
- Assets — the reference images you attached, plus any the script planned on its own.
- Scene list.
- Scene descriptions.
- Scene scripts.
- Sound effect cues.

#### Choosing a Format: Video, 3D Animation or Edit

A Short is made in one of three formats. Pick it with the **format button** at the right end of the mode strip, on the composer's top edge:

- The button shows the current format's icon and name. On a screen narrower than 480 px it shows the icon only.
- Hover it to read what the format makes.
- Click it to open the `Format` dialog.

**The `Format` dialog** shows one tall card per format, each playing an example made that way. The current format has a lime check and a lime rim, and the header names the format under your pointer, with what it makes underneath. Click a card to pick it and close the dialog. `Esc`, `Close` or a click outside closes it without changing anything. If your system is set to reduce motion, the cards show stills instead.

Pick the format before you send the brief. Once the script is written, the button is fixed, and it is also fixed while the first reply is being written, because a script is written for one format. Its tooltip then reads `This script is a video: start a new chat for another format.` (`an animation`, `an edit`).

| Format | What each scene is | Style picker |
|---|---|---|
| `Video` | `Each scene is an AI image brought to life by a video model, in the visual style you pick.` This is Shorts as it has always worked. | `Visual style` (Cinematic, 3D Animation, Anime...) |
| `3D Animation` | `Each scene is a 3D or 2D animation written in code and filmed, in sync with the narration.` | `Animation style` |
| `Edit` | `Real photos, cut out and cut together, with big captions behind and in front of the people. For biographies, explainers and motivation.` | `Edit look` |

`Edit` appears only when the service is making edits; otherwise the dialog shows two cards. Switching format puts the style back to that format's default (`Low-Poly` for 3D Animation, `Epic` for Edit), unless the look you had picked belongs to the new format.

##### 3D Animation: Composer, Looks, Render Settings and Animation Quality

In `3D Animation`:

- The hero reads `Turn one clear brief into an animated short.`, with `Every scene is built in code as a 3D or 2D animation, in the style you pick, and filmed in sync with the voice. You direct it in chat. Nothing renders until you say so. Then redo any scene before you publish.` The placeholder is `Describe your animated short — or ask for ideas and I’ll brainstorm first.`, and once a script exists `Refine the short: tighten the hook, change what a scene shows, try another look...`. While the first reply is written the chat says `Writing and directing your short`, and the first plan reads `I drafted the short and directed each scene's animation. You can refine the script, what a scene builds, or the look from here.`
- The Style pill shows the look's short name and opens the `Animation style` picker instead of `Visual style`. The picker's header names the look under your pointer (or the current one) with its tagline. Hover a card to watch a short clip of the look; the current look has a check. Click a card to pick it; `Esc` closes the picker. You can pick another look while refining the script; the correction directs every scene again for it. The default is `Low-Poly`. The picker lists only the 3D and 2D looks; the edit looks belong to the `Edit` format.

  | Card | Full name | What it looks like |
  | --- | --- | --- |
  | **3D** | *Built in three.js: lit, shaded and filmed by a camera in space* | |
  | `Low-Poly` | Low-Poly World | Faceted, flat-shaded worlds like folded paper, under warm sun |
  | `Diorama` | Tiny Diorama | An isometric miniature on a floating tile, with tilt-shift |
  | `Voxel` | Voxel World | Everything built from cubes, assembled block by block |
  | `Clay` | Soft Clay | A stop-motion plasticine set, animated on twos |
  | `Pop-Up` | Paper Pop-Up | A pop-up book: die-cut card that folds up from the page |
  | `Blueprint` | Blueprint | White linework on drafting blue: wireframes that become solid |
  | `Exploded` | Exploded View | A product film: one object comes apart into its labelled parts |
  | `Toon` | Toon 3D | A cel-shaded cartoon: hard shading, ink outlines, snappy mascots |
  | `Cosmos` | Cosmos | Planets, orbits and star fields, lit by one hard sun |
  | **2D** | *Flat motion design, drawn with shapes, lines and type* | |
  | `Flat` | Flat Motion | Classic 2D motion design: bold shapes that slide, morph and wipe |
  | `Cut-Out` | Paper Cut-Out | Layered cut paper with soft shadows and parallax |
  | `Line Art` | Line Art | Ink drawings that draw themselves and come to life, with people and animals who act |

- There is no `Characters` pill: an animated short is narrated by one off-screen voice and everything on screen is built in code, so it cannot keep a library character's likeness. For a story with characters, `Toon` draws its people as chunky toy figures with faces, and anything else that acts (a talking object, an animal) as a mascot with big eyes.
- The first scene is written as the hook: it opens on the most striking image of the story, with the camera already moving, so the Short grabs attention in its first second. *(3D and 2D looks only.)*
- Years and dates on screen are written as years (`1889`, never `1,889`).
- The `Assets` pill holds up to **3 pictures**: `Attach your logo or a product. The animation shows a logo exactly as it is, and builds a product from its photo.` The drop overlay reads `Attach to the animation`. The pictures go with the first message; a correction keeps the pictures the script was written with (see "Attaching Assets to a Short").
- The script card shows a chip such as `3D animation · Low-Poly` (or `2D animation · Flat`); hover it for the look's full name and tagline. Each scene's description is what its animator builds, moment by moment, tied to the words of the narration.
- `Generate` opens `Render settings` with:
  - `Aspect ratio` (`Portrait` / `Landscape`).
  - `Animation quality` — `Low`, `Medium` or `Max` (see below).
  - `Voices only` — `Stops after the narration, so you can hear it before paying for the animations.`
  - `Title font` — the font of the big words and numbers in every scene (see the **Title font** paragraph below). Shown only when the service offers it.
  - `Style` — the look, for example `Low-Poly`, under `3D scenes, in sync with the narration.` Click the look to pick another one: `Change look` asks for it in the chat, where every scene is directed again and the narration stays word for word. It costs the same as any other change to the script.
  - `Voice` — who narrates (see "Render Settings").

  There is no resolution or runtime to choose: animations are written and filmed in the cloud, so no GPU is needed. The button reads `Start generation` (`Start voices` with `Voices only` on), and its summary line reads like `9:16 · 3D Animation · Low-Poly · ≈ <credits>` (`… · Voices` with `Voices only` on, `Loading price…` until the price arrives).
- `Animation quality` is how hard each scene is worked, and what it costs. Under the switch the row says what the level is, how long a scene takes and what it costs: `<what it is> Takes <time> and costs <n> cr a scene, plus <n> to <n> cr once for what the scenes share.`

  | Level | What it is | Time per scene |
  | --- | --- | --- |
  | `Low` | `A quick draft. Nobody checks its frames. The cheapest.` | About 1 minute |
  | `Medium` | `Frames checked and fixed once. The default.` | 2 to 6 minutes |
  | `Max` | `A richer scene, checked like a director would and fixed twice.` | About 9 minutes |

  The `plus … once for what the scenes share` part appears only for a short of two scenes or more. Each scene is charged a flat price for its level, whatever its length. You can change the level later in the project's `Settings` tab, under `Animation` > `Quality`: it applies to the scenes animated from then on (`Use Redo on a clip to remake that scene at this quality.`).
- A short of two scenes or more also pays once, with its first scene, for the **film's assets**: the place and the things that come back, built once so they look the same in every scene. The estimate includes it.

##### How an Animated Short Is Made

**How an animated short is made.** The run goes voices, then the film's assets, then the scenes, then the final video:

1. Every scene's voice is recorded first. The animation is as long as the voice, and what it shows lands on the words.
2. The first scene starts alone and builds the film's assets. Meanwhile the `Film assets` card on the board shows them being built (`Building the assets every scene shares`, with the time so far), and the other scenes' clips say `Waiting for the film's assets`.
3. As soon as the first scene is past the assets, the others start. Up to six scenes are animated at a time, and each takes a few minutes.
4. Captions are burned in if they are on, and the final video is stitched as usual. The clip itself is silent: the narration is mixed in when the final video is stitched.

While a scene is being made, its clip lists its steps and lights the current one: `Scene before` (`starts where it ends`, only when it opens on the scene before), `Writing` (`the scene, as code`), `Checking` (`that it runs and fits`), `Looking` (`at its frames`), `Fixing` (`what it saw`, only when needed) and `Filming` (`frame by frame`, then `saving the clip`). Every animation is checked before it is kept; one that fails its checks is not charged, and `Resume Generation` tries it again. If a scene fails on the service's side, the scenes not started yet are left for the next run, and each says `Not started: scene N failed on our side. Try again in a while.`

##### An Animated Short on the Board

**On the board.** Each scene of an animated short is a description, a script, a voice and an `animation` clip, which shows its first frame until you play it. There is no image and no character reference. The scene card counts two steps, `Voice` and `Animation`, and its `Schema` row counts `n/2`.

The cast column holds the `Film assets` card:

| What it shows | When |
| --- | --- |
| `Built before the first scene: the place and the things every scene shares.` | Before the run. |
| An animated sketch and `Building the assets every scene shares` | While the first scene builds them. |
| The film's assets sheet, with the look's name in the header, `Shared by every scene` · `<n> things`, and a chip per thing | When they are ready. Click the sheet (`Open the film's assets`) to see it full screen. |
| `A film of one scene shares nothing: its scene makes its own assets.` | A short of one scene. |
| `No shared assets for this film: each scene makes its own.` | The assets could not be built; each scene builds its own. |

The `Schema` tab has a matching `Film assets` row: `Not yet`, `Building`, `Ready`, or `Not needed` for a one-scene short.

##### Joins Between Scenes

**Joins.** Where the story stays in one place, a scene opens exactly where the one before ended, so you see no cut between them (a seamless join). Where it jumps to another place, the scenes are joined by a transition, as in any short. At `Medium` and `Max` a seamless join is checked too: the last frame of one scene is compared with the first frame of the next, and a difference is fixed like anything else seen in the scene. You can switch any join between the two on the board (see "Seamless Joins in an Animated Short").

##### Changing an Animated Short

**Changing an animated short.** What the scenes share is not kept in any one scene: the things that come back (a rocket, a mascot), the world and the colours are built once for the whole film, and each scene only places and moves them. That is why the same rocket looks the same in every scene. It also means there are two kinds of change, and they have different buttons.

To change one scene, use the two buttons under its clip on the board:

| Button | What it does | Cost |
|---|---|---|
| `Adjust` (`Change this animation in words: the rest of the scene stays.`) | Opens `Adjust this animation`: `Say what to change in this scene. Everything else stays as it is.` For example `“Make the label bigger, and let the rocket leave sooner”`. Usually 2 to 4 minutes. | Shown on the button: `Adjust · ≈ <n> cr`. Lower than a scene. |
| `Redo` (`Write this scene's animation again from scratch, as it is or showing something else.`) | Opens `Redo this animation`: `Writes this scene again from scratch. Leave the box empty to keep what it shows, or say what it should show instead.` Saying what it should show (for example `Optional: “Show the volcano cut open instead, with the magma rising”`) also rewrites that scene's description. The three quality levels are shown in full, with time and price, and the project's own is tagged `this project's`: pick another for this scene alone. | Shown on the button: `Redo · ≈ <n> cr`, a scene at the quality you pick. |

Both dialogs take up to 600 characters; `Ctrl+Enter` (`⌘+Enter` on a Mac) sends. If the result fails its checks, nothing is charged. While a scene changes, its clip lights up and says what is happening (`Adjusting this animation`, usually 2 to 4 minutes; `Writing this animation again`, a few minutes, and you can keep working).

A scene you change keeps its joins: it still opens where the scene before ended and, when the next scene opens on its last frame, it is made to end where that one begins, so you do not have to redo the scenes after it.

An animated clip has no `Delete video` button: `Redo` makes it again. Recording a scene's narration again removes its animation too, because the animation is timed to the voice.

You can still change the narrator's voice of a finished short, in the project's `Settings` tab > `Narrator` > `Change`. The animations are kept: each scene is filmed again as it is, in time with the new voice, so it looks the same and costs a little a scene on top of the new narrations (see "Changing the Voice").

When a scene changes, its finished cut and the final video go with the old clip. Every dialog ends with `Rebuild the final with Stitch Final Video afterwards.`: use the button at the bottom of the right sidebar. The old clip is kept among the scene's earlier versions (see "Earlier Versions of a Scene").

To change something every scene shares, such as how a thing looks ("make the rocket red, with cream bands"), the world ("set it at night") or the colours, use `Change the whole film`. It is in the project's `Settings` tab, under `Animation`, and both dialogs above link to it (`Should it look different in every scene? Change the whole film`). Do not adjust such a thing scene by scene: an adjustment reaches its own scene only, so the rocket would turn red there and stay as it was everywhere else.

`Change the whole film` opens a dialog (`Every scene`): `Say what should look different in every scene: something that comes back, the world, the colours. Every scene is filmed again with it, and none is rewritten.` (placeholder `“Make the rocket red, with cream bands”`). It changes what the scenes share once and films every scene again with it. No scene is written again, so it costs far less than redoing each one: the price is the change plus a little for each scene animated so far, shown as a range on the button (`Change the film · ≈ <n> to <n> cr`) and in the settings (`≈ <n> to <n> cr for the N scenes animated so far.`). It takes a few minutes, and every clip shows `Changing the whole film` (`every scene again, a few minutes`) while it runs. If the change would break a scene, nothing changes and nothing is charged. It needs a short of two scenes or more. A scene made before the short had its shared assets is not reached and is left as it was: redo it to bring it in line.

##### Title Font

**Title font.** The big words and numbers of every scene are drawn in one font, the film's title font. `Default` is the animation's own (`The animation's own, tall and condensed`). You can pick it in `Render settings` (`Title font`, `The big words in every scene.`) or later in the project's `Settings` tab, under `Animation` > `Title font`. The list offers only the fonts that can write the script's language, each drawn in its own face.

- Before any scene is animated, picking a font only saves it, for free.
- Once scenes are animated, the app asks first: `Change the title font` — `The big words and numbers of every scene will be drawn in <font>. The N scenes animated so far are filmed again with it. Nothing else in them changes.` — with `Cancel` and `Change the font · ≈ <n> cr`. No scene is written again. While it runs, the field reads `Filming the scenes again with the new font…` and each clip shows `Filming again in the new font` (`every animated scene, about a minute each`). Then `Stitch Final Video` rebuilds the final video.
- The field is hidden when the service does not offer title fonts.

`Edit with AI` can do all of this for you in an animated short: adjust or redo a scene, change the whole film, change the title font, change the animation quality, make a scene open where the one before ended, animate the scenes that are missing, and tell you what any of it costs before doing it. Ask it for the change in your own words: it knows whether it belongs to one scene or to the film.

Animated shorts are created from the desktop app and the web app, and from the iOS app.

#### Messages You May See (3D animation)

| Message | What it means |
| --- | --- |
| `The animation did not pass its checks after its repair. Nothing was charged: try again, or say it another way.` | The new animation failed its checks even after a fix. |
| `The animation took too long to draw and was stopped. Nothing was charged: try again in a while.` | The scene ran out of time. |
| `Not enough credits for this animation.` | Your balance does not cover it. |
| `A subscription is needed to animate scenes.` | Animations need a plan. |
| `This scene has no narration audio yet: record its voice first, the animation is timed to it.` | Record the voice first (`Resume Generation`). |
| `This scene is already being animated (maybe from another window). Its new clip appears when that finishes; nothing more was charged.` | Another window or device is animating it. |
| `This film shares nothing that can be changed at once: it has one scene, or was made before films had a kit. Adjust or redo its scenes instead.` | `Change the whole film` cannot run on this short. |
| `That font cannot write this film's language. Pick one of the fonts listed for it.` | The title font does not cover the script's language. |
| `That font is not available for titles. Pick one from the list.` | The font is not one of the title fonts. |
| `This scene has no written animation to adjust yet: animate it first.` | `Adjust` needs an existing animation. |
| `Animations are not available right now. Try again in a moment.` | The service is unavailable. |
| `This scene's narration is too long to animate in one piece.` | Shorten the scene's script, or split it. |
| `Not started: scene N failed on our side. Try again in a while.` | A scene failed on the service's side; the scenes not yet started wait for the next run. |
| `The animation could not be changed.` | Any other failure. |

#### Edit

An **Edit** is a fast cut of real photos. The people, places and things the story names are found in photo libraries and cut out. They are then set against giant words that land as the narrator says them, with captions in front. It suits biographies, rivalries, comebacks, explainers, "five facts" lists and motivation.

**What you see while writing it.**

- The hero reads `Turn a story into an edit people stop for.`, with `Real photos are found, cut out and cut to the voice, with giant words behind the person and captions in front. You direct it in chat. Nothing renders until you say so. Then change any scene before you publish.`
- The placeholder is `Who or what is it about? A life, a rivalry, a comeback, five facts...`, and once a script exists `Refine the edit: tighten the hook, change who a scene shows, try another look...`.
- While the first reply is written the chat says `Writing and directing your edit`. The first plan reads `I drafted the edit and picked what each scene shows. You can refine the script, the pictures it uses, or the look from here.`
- Name names. Every person, place, year and figure in the script is something the edit can show, so a script full of names gives the richest edit.

##### Edit Looks

**The looks.** The Style pill shows the look's short name (tooltip `Edit look: <name>`) and opens the `Edit look` picker. It works like the `Animation style` picker: hover a card to watch the look, click to pick it, `Esc` closes. The default is `Epic`.

| Card | Full name | What it looks like |
| --- | --- | --- |
| `Epic` | Epic Edit | Dark and cinematic: giant words behind the person, hard cuts, rim light |
| `Magazine` | Magazine Cut-Out | Cut-outs with a paper edge on bold colour, tape and handwriting |
| `Case File` | Case File | A dossier on a desk: black-and-white photos, typed notes, red marker |
| `Hype` | Hype Facts | Loud pop colours and big stickers: fast facts, lists and rankings |

Each look has its own fonts; you don't pick a title font in an Edit. You can pick another look while refining the script.

##### Your Own Photos in an Edit

**Your own photos.** In an Edit the composer's assets pill is called `Photos`. It holds up to **3** of your own photos: `Attach your own photos: a person, a product, a place. The edit cuts them out and uses them beside the ones it finds.` The drop overlay reads `Attach to the edit`. As in 3D Animation, the photos go with the first message; a correction keeps the photos the script was written with. There is no `Characters` pill: the people in an edit are real photos, never library characters.

**The script card** shows a chip such as `Edit · Epic`; hover it for the look's full name and tagline.

##### Render Settings and the Cost of an Edit

**Render settings.** `Generate` opens `Render settings` with:

- `Aspect ratio` (`Portrait` / `Landscape`).
- `Voices only`: `Stops after the narration, so you can hear it before paying for the edit.`
- `Style`: the look, for example `Epic`, under `Real photos, cut to the narration.` The price depends on how many pictures each scene needs, and captions are part of the picture. Click the look to pick another one: `Change look` asks for it in the chat, where every scene is directed again and the narration stays word for word. It costs the same as any other change to the script.
- `Voice`: who narrates (see "Render Settings").

There is no `Animation quality`, no `Title font`, no resolution and no runtime. The summary line reads like `9:16 · Edit · Epic · ≈ <a> to <b> cr` (`… · Voices` with `Voices only` on).

**What an edit costs.**

- Each scene costs one flat price, whatever its length. Adjusting or redoing a scene costs the same scene price.
- The film's pictures are paid once, with the first scene: a small fixed part, plus a little for each photo found, plus a little more for each picture the image model has to make because no photo was found.
- Your own photos attached in the chat are not charged.
- The estimate is a range, because nobody knows before the search how many pictures will be found and how many made. You are charged for what was actually gathered, never more than the top of the range.
- An edit gathers at most 22 pictures at first, and a film keeps at most 40.

##### How an Edit Is Made

**How an edit is made.** The run goes voices, then the film's pictures, then the scenes, then the final video:

1. Every scene's voice is recorded first. Each cut lands on the words.
2. The first scene starts alone and gathers the film's pictures. This means planning who and what each scene shows, searching photo libraries for each one, choosing the best photo and cutting its subject out as a PNG. When no photo is found of a thing (not a person), the image model makes one. The `Assets` box shows `Finding the film's pictures and cutting them out` with the time so far, and the other scenes' clips say `Waiting for the film's pictures`. Gathering can take several minutes.
3. Then the scenes are cut, up to six at a time.
4. The final video is stitched as usual. There are no captions to burn: an edit's words are already part of its picture.

While a scene is being made, its clip lists its steps: `Editing` (`what each shot shows`), `Checking` (`that it runs and fits`), `Fixing` (`what did not fit`, only when needed) and `Filming` (`frame by frame`, then `saving the clip`). The bar fills by time, as filming takes most of it.

**Where the photos come from.**

- Real people, places and things are looked for in open photo libraries first (Wikimedia Commons, NASA, DVIDS, Pexels, Pixabay), then on the web.
- For a well-known person, as a last resort, the photo in their Wikipedia article is used.
- Every shot that shows found photos carries a small credit line at the top of the frame, for example `Photo: <author>, via Wikimedia Commons`.
- **Real people are never made or altered with AI.** If no photo of a person is found, they are left out of the film rather than invented.
- Only photos of public figures as adults are used: a photo that may show somebody under eighteen is skipped.
- Pictures the image model makes are only of things nobody photographed. A made picture that comes out with invented lettering on it, or with a person in it, is thrown away.

##### An Edit on the Board

**On the board.** Each scene of an edit is a description, a script, a voice and an `edit` clip. The scene card counts `Voice` and `Edit`. Between the project card and the script sits the **`Assets` box**, which holds the film's pictures. There is no `Project assets` card unless the edit has characters, and no `Film assets` card. Joins between scenes are always a transition or a cut: an edit has no `Seamless` switch.

The `Assets` box:

| What it shows | When |
| --- | --- |
| `Found with the first scene: real photos of who and what the film is about. Add your own whenever you want.` | Before the run. Your own photos from the chat already show, waiting. |
| A sketch animation and `Finding the film's pictures and cutting them out`, with the time so far | While the first scene gathers them. The add buttons are disabled meanwhile. |
| A grid of up to 9 tiles, each with the picture's name and, for a cut-out, a scissors mark | When they are ready. Past 9 pictures, `View all` (`See every picture of the film`) opens the full `Assets` window. |

On a tile:

- A dashed tile with `Not found` is a picture the film goes without.
- An **amber dot** means a scene still shows the old version of a picture you changed (`A scene still shows it as it was`).
- A **rose dot** means the last change to it failed.
- Hover a tile to read what it shows and where it came from.

At the bottom of the box, `Update scene N · <n> cr` (or `Update scenes 2, 4 and 5 · …`) appears when pictures changed since those scenes were cut (see "Changing an edit's pictures" below, in "Edit").

The box's header has two buttons:

- **Upload** (`Add your own images: each is cut out as a PNG · <n> cr`): pick one or more JPG, PNG or WebP images.
- **New** (`New asset: find a photo or make one with AI`): opens `New asset`.

When the film holds 40 pictures, both say `This film holds no more pictures`.

The **`Assets` window** (from `View all`) shows `<n> in the film · <m> not found`, with `Add` and `New` at the top. A `Not found` section lists the pictures the film goes without: `No photo of these was found. Open one to look again, make it with AI or bring your own.`

##### Adding and Changing an Edit's Pictures

**Adding a picture: `New asset`.** `A PNG for this film, ready to layer with its captions`.

1. Choose `Real photo` or `Made with AI`.
2. Say `What should it show?` (up to 600 characters), for example `“Kris Jenner on a red carpet, 2015”` or `“A stack of gossip magazines seen from above”`. With `Made with AI` the dialog reminds you: `Real people are never made with AI: if you name one, a real photo of them is looked for instead.`
3. Turn on `Keep the background` for a place or a full-screen photo (`For a place or a full-screen photo. Off, it is cut out as a PNG.`).
4. Click `Find it · <n> cr` or `Make it · <n> cr`.

The new picture joins the box. You are charged only if a picture comes out. A new picture is not in any scene yet: put it in one from its dialog, or let the next scene that is cut use it (`Joins the film's pictures with the next scene that is cut`).

**One picture's dialog.** Click a tile to open it.

- The title is the picture's name. Under it is `PNG, cut out of its photo`, `Whole photo` or `Not in the film yet`. Click the picture to see it full screen.
- `What it shows`: the description the scenes use. Correct it and `Save` (free).
- `From`: where it came from: `Yours`, `Made with AI`, a photo library, the photo's credit, or `From the web`, with ` (edited)` once it has been changed. It links to the source page when there is one.
- `In the film`: `Shown in scene N`, `No scene shows it yet`, or `The film goes without it: <reason>.`
- Three ways to change it:
  - `Regenerate` (`Get it` for a missing picture) gets another one. Leave `What should it show? (optional)` empty for another like it, or say what you want (`“younger, smiling, in the nineties”`). Then click `Find another photo · <n> cr` (a real photo) or `Make another · <n> cr` (a made picture).
  - `Edit with AI` changes the picture in words: `What should change?` (`“Make it gold, and turn it to the left”`), then `Edit it · <n> cr`. For a photo of somebody or something real it says: `This is a photo of somebody or something real, and those are never altered with AI. Regenerate it to get another real photo, or use your own.`
  - `Use my own` puts your image in its place: `JPG, PNG or WebP up to 20 MB. It is cut out as a PNG and takes this one's place.`, then `Choose image · <n> cr`.
- `Put it in a scene` (`The scene is cut again around it. Pick one.`): pick a scene number, then `Put it in scene N · <n> cr`. The scene is cut again with the picture in it, at the scene price, in a minute or two (`Cutting scene N…`, then `It is in scene N now.`).
- At the foot:
  - `Delete` asks `Delete <name> from the film?`. The scenes that show it keep showing it until you update them, and this cannot be undone. Choose `Keep it` or `Delete asset`.
  - `Previous version` brings back the picture before the last change, for free. Press it again to return.
  - `Done` closes the dialog.

While a picture is changing, its dialog says so (`Getting another one and cutting it out`, `Changing it and cutting it out`, `Cutting it out`) and the tile shows a spinner. You can close the dialog and keep working.

**Changing an edit's pictures.** A changed picture does not change the clips by itself. The scenes that show it keep the old version (amber dot) until you click `Update scene N · <n> cr` in the box or in the picture's dialog (`Films the same cut again with the pictures as they are now`). This films the same cut again with the new pictures, for a small price per scene, in under a minute each. While it runs the clip shows `Filming this scene again` (`the same cut with its new pictures, under a minute`). The button is unavailable while the project is generating (`The project is generating: wait for it to finish`).

##### Changing an Edit's Scenes

**Changing a scene.** Under each `edit` clip:

| Button | What it does |
|---|---|
| `Adjust` (`Change this scene in words: the rest of it stays.`) | Opens `Adjust this scene`: `Say what to change in this scene. Everything else stays as it is.` For example `“Put ‘BILLIONAIRE’ behind her instead, and use the photo of the house”`. Usually a minute or two. |
| `Redo` (`Cut this scene again from scratch, as it is or showing something else.`) | Opens `Redo this scene`: `Cuts this scene again from scratch. Leave the box empty to keep what it shows, or say what it should show instead.` For example `Optional: “Show the two sisters side by side, then the headline”`. There is no quality to pick. |

Both cost the scene price, shown on the dialog's button (`Adjust · ≈ <n> cr`, `Redo · ≈ <n> cr`). If a scene needs a picture the box doesn't have, it can look for up to 3 more, charged like any picture found or made. As in 3D Animation, rebuild the final with `Stitch Final Video` afterwards. An edit has no `Change the whole film`: to change a picture everywhere, change it in the `Assets` box and update the scenes.

**Settings tab.** An edit's `Settings` tab has `Format` (`Aspect ratio`), `Edit` (`<Look name>. The captions are part of the picture, so there are none to turn on. Use Adjust or Redo on a clip to change its scene.`), `Narrator` (the voice, with `Change`) and `Audio`. There is no `Captions` section, no quality and no title font. The look can't be changed in an existing edit: start a new Short for another look.

**Edit with AI in an edit.** The assistant's opening suggestions become `Which pictures does the film use?`, `Add a real photo of the main place in the story` and `Make scene 2 punchier`. On top of adjusting, redoing and making scenes, it can:

- list the film's pictures, with what each shows, where it came from and which scenes show it (free);
- add a picture: a real photo, or one made with AI (never a real person), with or without its background. It is charged only if a picture comes out;
- get another version of a picture, or change one with AI (never a photo of somebody or something real);
- correct what a picture shows (free), or bring back its previous version (free);
- delete a picture (it asks you first; this cannot be undone);
- put a picture in a scene that is already cut (the scene price, a minute or two);
- update the scenes that still show old pictures (a small price each, under a minute each; it asks you first).

It cannot upload your own photos: use the upload button on the `Assets` box. It refuses what an edit doesn't have (changing the whole film, a title font, a quality, seamless joins, captions) and says why. Before cutting, it can quote the cost as `<n> scenes × <p> cr + <range> once for the film's pictures, by how many are found`. See "Shorts (Edit)" under "Edit with AI".

##### Messages You May See (edit pictures)

| Message | What it means |
| --- | --- |
| `No usable photo was found. Nothing was charged: say it another way, or upload your own.` | The search found nothing that cuts out well. Describe it differently, or use your own image. |
| `Photos of real people are never altered with AI. Look for another photo, or upload your own.` | You asked to edit or make a real person. Use `Regenerate` or `Use my own`. |
| `That cannot be made. Nothing was charged: ask for something else.` | The image model refused the request. |
| `The picture could not be made. Nothing was charged: try again in a moment.` | The image model failed. |
| `That picture could not be read. Nothing was charged: try another file.` | Your file is damaged or not a real image. |
| `This asset is already being changed. Wait for it to finish.` | Another change on the same picture is running. |
| `The film's pictures are being gathered right now. Nothing was charged: try again when that finishes.` | Wait for the first scene to finish gathering. |
| `This film holds no more pictures. Delete one to add another.` | The film has 40 pictures. |
| `That asset is no longer in the film.` | It was deleted, perhaps from another window. |
| `There is no earlier version to go back to.` | `Previous version` has nothing to restore. |
| `Say what it should show.` | The description box is empty. |
| `The photo archive is not answering right now. Nothing was charged: try again in a few minutes.` | The photo library is busy. |
| `Edits are not available right now. Try again in a moment.` | The service can't make edits at the moment. |
| `Only JPG, PNG and WebP images can be added.` | Wrong file type. |
| `That image is over 20 MB.` | The file is too big. |
| `That file is empty.` | The file has no content. |
| `That took too long. Nothing was charged: try again in a moment.` | The request timed out. |
| `A subscription is needed to change the film's assets.` | Picture changes need a plan. |
| `The asset could not be changed.` | Any other failure. |

When a picture is `Not found`, its dialog gives the reason after `The film goes without it:`:

| Reason | What it means |
| --- | --- |
| `no photo of it was found` | Nothing usable turned up in the libraries or on the web. |
| `no photo of it was found and it could not be made` | No photo, and the image model could not make one either. |
| `the photo archive did not answer` | The library was busy while the film was gathered. `Get it` tries again. |
| `the picture is too small` | The only photo found is too small to fill the screen. |
| `the picture could not be read` / `it could not be read` | The file found was broken. |
| `the client's picture could not be read` | One of your own photos could not be read. |
| `it came with made-up writing on it, which reads as a brand nobody knows` | A made picture came out with invented lettering, so it was thrown away. |
| `it came with somebody in it, who would pass for a person of the story` | A photo of a thing showed a person who could be mistaken for someone in the story. |
| `it was not found` | The picture is listed but has no file. |

##### Messages You May See (an edit's scenes)

| Message | What it means |
| --- | --- |
| `No usable photos were found for this film. Nothing was charged: name other people, places or things in the script, or attach your own pictures.` | Gathering found nothing at all. Rewrite the script with more concrete names, or attach your own photos. |
| `The photo archive is not answering right now, so the people in this film could not be found. Nothing was charged: try again in a few minutes.` | The library was busy for every person in the film. Try `Resume Generation` later. |
| `This scene's voice changed since it was cut. Redo the scene: its new cut will use the new pictures too.` | `Update scene` can't run on a scene whose narration changed. Use `Redo`. |
| `An edit's words are already part of the picture: there are no captions to add.` | Captions can't be turned on in an edit. |
| `An edit's fonts belong to its look. Pick another look in a new Short to change them.` | There is no title font in an edit. |

#### Attaching Assets to a Short

A story can be built around real things: a product you sell, an outfit a character must wear, a location that has to look a certain way, a prop. Attach their images before you send the prompt and the script weaves them into the scenes.

Later, on the canvas, they form the project's **asset base** (see "Project Assets Node (Asset Base)").

The Shorts composer has an `Assets` pill (image-plus icon) with an `n/8` badge. Its tooltip reads `Attach products, wardrobe or locations the video must feature. The script weaves them into the scenes.` In the `3D Animation` format the same pill holds up to 3 pictures (`n/3`): `Attach your logo or a product. The animation shows a logo exactly as it is, and builds a product from its photo.` In the `Edit` format the pill is called `Photos` and holds up to 3 (`n/3`): `Attach your own photos: a person, a product, a place. The edit cuts them out and uses them beside the ones it finds.` The pill opens a panel headed `Assets` with the count, with:

- An `Add` button and a dashed drop target: `Drop PNG / JPG anywhere, or click to browse`, with `N more · up to 20MB each` underneath.
- A list of the staged files, each with a thumbnail (click for a full-screen preview), a humanized name (`lata-cocacola_final.jpg` becomes `lata cocacola final`) and a remove `×`.

You can also drag images anywhere onto the home screen. An overlay reads `Attach to the story` (`Attach to the animation` in `3D Animation`, `Attach to the edit` in `Edit`) with `Products, wardrobe or locations the video must feature · N more fit.` A refused drop shakes (see the messages below). There is no clipboard paste.

Rules:

- PNG or JPG only, up to 20 MB each.
- At most **8 assets per story request**, or **3 pictures** for a `3D Animation` short or **3 photos** for an `Edit`.
- In `Video`, assets attach on the first prompt **and** on corrections. Files you stage while refining ride the correction turn and join the plan's catalogue.
- In `3D Animation` and `Edit`, the pictures go with the first prompt only. A correction keeps the pictures the script was written with.
- The sent message keeps a compact row of what went with it: stacked avatars of the pinned characters, thumbnails of the attached images, and a puzzle glyph with a count when skills were on (hover it for their names; one deleted since shows as `Deleted skill`).
- Reopening a saved chat rebuilds that row from the plan. A file that is no longer in your storage keeps its slot as a placeholder with the tooltip `<name> · no longer in your assets`.
- When the service refuses an attachment, the assistant answers with a plain sentence instead of an error code (see the table below). The same sentences appear if `Create project` fails for one of those reasons.

The plan card the assistant replies with has an `Assets` block listing every asset: thumbnail, name, kind tag, a violet `AI planned` tag for ones the script invented on its own, and an amber `generated later` tag for ones that have no image yet (the app renders those at the start of the first generation run).

Each scene row in the plan also shows the asset chips it uses next to its character chips, so you can see where a product or outfit lands before rendering anything.

#### Messages You May See (attaching assets)

These appear while you attach assets, or when `Create project` fails for the same reason.

| Message | What it means |
| --- | --- |
| `Uploading…` | A file is in flight. |
| `No room left — remove one to add another` | The panel is full. |
| `At most 8 assets can be attached to one story.` | The 8-asset limit is reached. |
| `At most 3 pictures can be attached.` | The 3-picture limit of a `3D Animation` short is reached. |
| `At most 3 photos can be attached.` (`Only N more photo(s) fit — the extras were skipped.`) | The 3-photo limit of an `Edit` is reached. |
| `Only N more asset(s) fit — the extras were skipped.` (`Only N more picture(s) fit — …` in `3D Animation`) | You dropped more files than the free slots. |
| `Only PNG or JPG images` | The drop held another file type. |
| `The AI couldn't make out that image. Try a clearer picture, or try again in a moment.` | The service could not read the image. |
| `A project can hold at most 20 assets. Delete one to add another.` | The project's asset cap is reached. |
| `Only JPG and PNG images can be added.` | The service refused the file type. |
| `That image is over 20 MB.` | The file is over the size limit. |
| `That file is empty.` | The file has no content. |
| `That took too long. Try again in a moment.` | The request timed out. |

#### Start From an Example

The empty Shorts home has the hero words on the left and, on a wide enough window, a frame on the right that plays example shorts made in the app. For `Video` they are four shorts (the pyramids, the gold rush in pixel art, a car engine, a dog's wagging tail in 3D). For `3D Animation`, four: the Moon's phases in `Cosmos`, a `Cut-Out` short, a `Flat` short, and a `Toon` short about how a rocket reaches space. For `Edit`, four: why high heels were made for men in `Magazine`, the theft of the Mona Lisa in `Case File`, Niki Lauda's 42 days in `Epic`, and the secrets hidden in famous logos in `Hype`.

1. Watch the examples. Small markers under the frame (`Demo N of M: <title>`) jump between them, and the sound button reads `Sound on` / `Mute`.
2. Click the capsule at the top of the frame (`Start from this example`). Its brief lands in the composer **and** the example's style (or animation look) is selected.
3. Edit the text if you like, then send it.

Under the hero words, `See how Shorts work` opens the Shorts page on aificient.io in your browser, and `Learn the tricks ↗` opens the guides there.

The frame is hidden when the window is too narrow for it, and both the words and the frame give way once your prompt runs past two lines.

> **Note:** A blank brainstorm thread (reached only from a `What's new` link) shows the brainstorm hero, `Explore five creative directions before you commit.`, and a `Start from a subject` pill that cycles through example subjects (`Why octopuses feel like aliens`, `Bizarre facts about the Moon`, `How coffee changed history`, `The weird science of hiccups`). It holds still under the pointer; click it (`Use this subject`) to put that subject in the composer.

#### Brainstorm

There is no `Brainstorm` switch. The **first brief of a new Shorts chat** decides by itself: describe a video, or ask for one about a specific subject, and the assistant writes the script; ask for ideas, or send only a bare topic, and it brainstorms five directions first.

When your first message could mean either (for example `a reel for my shop`), the assistant asks which one you want. It writes the question for your message and in its language, says what each path gives you, and puts two buttons under it:

| Option | What happens |
| --- | --- |
| `Write the script` | The assistant writes the full script from your prompt as it is. |
| `See 5 ideas` | The assistant brainstorms five directions from your prompt. |

You can also answer by typing: say `ideas` or `write the script`, or add more about the video. What you type is added to your prompt. No script or ideas are written until you answer. A clear first message is never asked about.

Only that first message is routed this way. Corrections never are, and a chat seeded from a picked idea always writes the story.

When the assistant answers with ideas, the Shorts chat becomes a brainstorm chat: the eyebrow reads `Shorts · Brainstorm`, the accent turns amber, and the reply says `Here are five directions. Pick Write story to develop one into a script, or reply with a correction to rewrite the batch.`

Typical workflow:

1. Enter a topic or rough direction (for example "ideas for a coffee brand launch").
2. Review the five generated directions. Each is a title and a line or two on what happens in the video. On a computer they are a list; in a phone-sized browser window they are cards you swipe through sideways, one idea at a time, with dots under them that show which one you are on.
3. Ask for more options or corrections. The reply reads `Updated. These are the revised directions based on your latest correction.`
4. Click `Write story` on the idea you like. The app opens a Shorts chat seeded with that idea and writes the full script.

Starting a `New chat` from a brainstorm chat opens a fresh Shorts chat whose first brief decides again. Brainstorm chats are saved in the chat `History` under the `Shorts` filter with their own icon.

### Poster Mode

Use Poster mode to turn a still poster into a few seconds of motion. It is described in full under "Poster Projects".

Typical workflow:

1. Choose `I have a poster` (import finished artwork) or `From zero` (the app designs the poster first) at the right end of the composer's top row. In a phone browser, choose it in the `Options` sheet.
2. Attach the poster image, or describe the poster you want. For `From zero`, pick a design style (`Auto` by default) and add any reference images and pinned characters.
3. Set the clip length in the settings pill.
4. Send the prompt and review the generated poster plan.
5. Refine the plan in chat if needed, then click `Create project`.
6. On the `Video settings` screen, choose the aspect ratio (`From zero` only), the resolution, the mode (`Lite`, `Pro`, or `Max`), and where it renders, then `Start generation`.

### UGC Mode

Use UGC mode to turn what you sell — a product, a course, an event — into a short creator-style ad. The mode's description reads `Creator-style ads for a product, a course or an event, from your photos, a creator and a voice.` It is described in full under "UGC Ads".

Typical workflow:

1. Describe what you sell, who it is for, and the offer.
2. Attach up to 6 photos of the product and of the places to film in (no people), or paste the product's page into `Product URL` and `Import` it.
3. Optionally pin up to 2 characters from your library, people or animals. The first person leads and speaks on camera.
4. Pick a `Voice` and an `Angle` (`Silent` for an ad where nobody speaks), and the length, language and camera feel in the settings pill. Or switch on `Crazy hook` (at the end of the strip above the text box) to open the ad on something impossible, and pick a `Hook idea`.
5. Send the brief and review the scene-by-scene ad plan. Refine it in chat.
6. Click `Generate`, choose the aspect ratio, `Lite`, `Pro`, or `Max`, the resolution, captions, and whether to `Generate storyboard only`, then `Start generation`.

### Faceless Mode

Use Faceless mode to turn a subject into a long narrated film with no presenter on screen: 10 to 45 minutes, in chapters. The mode's description reads `A long narrated film: a documentary researched on the web, or a story told with pace.` It is described in full under "Faceless Films".

Typical workflow:

1. Pick `Documentary` or `Story` in the `Kind of film` pill.
2. Set the length (10 to 45 minutes) and the narration language in the settings pill, and optionally pin up to 4 library characters.
3. Describe what the film is about and send it. The app returns an outline and a style guide.
4. Refine the outline in chat, then click `Continue`.
5. On `Film settings`, pick the narrator, the look, how much is real or AI and how much is video, then click `Write the script`. The project opens and the script is written in the cloud.

### Character Mode

Use Character mode to create reusable characters for your library. Its hero reads `Design a character once. Reuse it across every video.` Open your existing characters from `Character list` in the left sidebar.

The composer placeholder is `Describe a character: 'A brave young woman detective with a red jacket'...`. Its controls are:

- The visual-style pill (see "Visual Style").
- A gender control offering `Auto`, `Female` and `Male`. `Auto` (the default) lets the app read the gender from your description and the reference image. Selecting a voice fixes the gender to that voice's, and the control is disabled while one is selected (`Set by the selected voice — clear the voice to choose.`).
- An `Image` pill for a reference image (`Add reference image`). Once set it reads `Reference` with a thumbnail and a clear `×`. You can also drop an image anywhere on the screen (the overlay reads `Use as the reference image` / `The character keeps this face, hair and build.`) or paste an image URL in the pill's popover.
- A `Voice` pill that opens the voice picker (see "Voice"). Once a voice is chosen the pill shows its name.

Typical workflow:

1. Describe the character.
2. Optionally set the style, gender, reference image and voice.
3. Send the message. This creates the character; when it is done the assistant replies `Created <name>. Available in your library.`
4. Refine conversationally ("older", "add a scar", "different jacket"). Every later message in the same chat is a correction that rewrites the character.

Each character gets **one reference image** (there is no turnaround or model sheet). Once created, the character can be pinned in a Shorts, Poster (`From zero`), UGC or Faceless composer, or added to an existing story from the `Add character` modal's `Library` tab.

### Stopping an In-Progress Chat Request

While a brainstorm, story, poster, UGC ad, Faceless outline or character request is being generated, the chat's send button turns into a stop button (a filled square, `Cancel generation`). Click it to cancel the request you just started.

When you cancel:

- The request stops and the chat shows a neutral `Generation canceled.` note instead of an error.
- A late or stale result is not applied after you cancel.
- If the request had already finished on the server, its real result is shown instead of being discarded.
- If the request is no longer available, the chat shows that it is no longer available.

Canceling affects only the single in-progress chat request. It does not remove previous messages, ideas, stories or characters you already created.

> **Note:** This stop button is separate from `Stop Generation` for video and asset rendering (see "Stop Generation").

### Reviewing and Editing the Generated Concept

You can change the script before you start generating. There are two ways, on two different screens of the creation flow; use either one, or both.

#### Ask the AI in the Chat

1. Stay in the Shorts chat conversation.
2. Type the change in natural language, for example "make scene 2 funnier", "rename the main character to Mia" or "shorten the narration".
3. Send it. The assistant rewrites the concept and the conversation updates with the result.

This is best when you want the AI to rework wording, tone or whole sections.

#### Edit by Hand on the Render-Settings Screen

1. Continue from the concept. The render-settings screen slides into the main workspace and a `Script` preview panel appears on the right.
2. Click `Edit` at the top-right of that panel. The panel switches into edit mode and the button changes to `Done`.
3. Make your changes.
4. Click `Done` to apply them and leave edit mode.

This is best for small, exact fixes, and it sits next to the render settings and the `Generate` button. Use the back arrow in the render-settings header to return to the chat.

In the hand editor you can change:

- Video title.
- Narrator voice profile (the short description of how the narrator should sound).
- Character names and descriptions.
- Which characters appear in each scene (toggle the character chips under `Characters in scene`).
- Each scene's title, description, and spoken line or script.

Notes:

- Library (global) characters and the narrator are locked in the hand editor. The panel labels them and points you to the character library to change a global character.
- Your edits, whether from the chat or made by hand, are applied to the concept that gets generated, so they directly affect the resulting video.
- This editing happens on the concept before generation. To change scenes or assets after generation, use the canvas nodes and rewrite tools (see "Editing and Regeneration").

### AIFICIENT IOS APP: Creating a Project

Create is the chat where every project starts; it stays as you left it when you visit other screens. What each mode makes is as in AIFICIENT DESKTOP (see "Creating a New Project" and "Creation Controls"). On the phone, a mode's controls sit **inside the text box**.

**Where things are on Create:**

- **Top-left:** the menu button.
- **Top-right:** a capsule with a **bulb** (the mode's guide on aificient.io, such as `Learn the tricks` or `How to make a creator-style ad`, opened in the app), a **bell** (`Notifications`) and a **clock** (`Chat history`). Beside it, **`New chat`** empties the chat and keeps the mode, without asking.
- **Middle:** the mode's hero (an eyebrow such as `Aificient UGC`, a title, a line) and, on an iPhone, `See examples`, until your first message.
- **Bottom:** the **mode picker**, with the mode's switch or bubble on its right, then the **text box**, its buttons along its bottom edge and the send arrow at the right.

The mode picker shows four marks; only the selected one shows its name. It locks once a chat has started: tap `New chat` to change mode.

#### The Four Modes

`Shorts`, `Poster`, `UGC` and `Character`, with the desktop's hero titles, but `Poster` reads `Bring a poster to life in a few seconds of motion.` and an Edit shows the animated title (`Turn one clear brief into an animated short.`). The line under the title is shorter on an iPhone; an iPad shows the desktop's.

#### Shorts

**Right of the picker:** in a **Video** Short, the **style bubble** (a palette, the style's name, and an animated mascot peeking over it) opens `Visual style`, with the twelve styles of "Visual Style". In **3D Animation** or **Edit**, the look bubble opens `Animation style` or `Edit look`: the desktop's looks in groups, each card playing its clip.

**The box's buttons, left to right:** `+` (`Photo Library` or `Files`; up to 8 images, counted on the button; in 3D Animation or Edit up to 3, and off once the first script exists), the **format** button (where offered; lit for an animation; opens `Format`), the **gear** (`Settings`), the **length dial** (`Target duration`, see "Duration"), **characters** (`Pin characters`; not in 3D Animation or Edit), and **Skills** (see "AIFICIENT IOS APP: Skills").

**The `Format` sheet** is a low sheet of playing 9:16 tiles, the chosen one checked. The line under them reads `AI images brought to life by a video model.` (`Video`), `Scenes animated in code, in sync with the voice.` (`3D Animation`), or `Real photos cut out and cut together, with big words.` (`Edit`, where offered). While the first reply is written: `The format can change once this reply is in.` Once a script exists it is fixed, for example `This script is a video: start a new chat for 3D Animation or Edit.`

**The `Settings` sheet** reads `Everything here goes with your message.` (once a script exists: `The first script settled its format and research.`).

- `Narration` (`Read from what you write` on Auto) opens `Narration language`: `Auto` (`From the prompt`) or a language of "Language".
- `Web search` (`Before the script is written`), where offered: `Auto`, `Always` or `Off`, as in "Web Search (Shorts)". After the first script: `Set by the first script of this chat.` Each new or reopened chat starts on `Auto`.

**Placeholders:**

| When | Placeholder |
| --- | --- |
| Empty chat (Video) | `Describe your video, or ask for ideas and I'll brainstorm first.` |
| Empty chat (3D Animation or Edit) | `Describe your animated short, or ask for ideas and I'll brainstorm first.` |
| After the ideas | `Refine the batch: make it funnier, darker, more absurd, more premium...` |
| Once there is a plan | `Ask for a change…` |

**While it writes:** `Writing your short` (`Writing and directing your short` for an animation), or `Processing ideas…`.

#### Ideas

Ask for ideas: the reply reads `Five directions. Swipe through them and write the one you like, or tell me what to change and I'll deal a new hand.` Swipe through five cards: each shows `01` … `of 5`, a title, a short description, the hook in quotes, and `Write this story`. A correction deals a new hand (`New hand, with your correction in. Swipe through them.`); earlier hands stay usable.

#### Poster

**Right of the picker:** `My poster` (`Animate a finished poster`: the `+` adds your poster; a new one replaces it) / `From zero` (`Describe it and I'll design it first`: the `+` adds up to 5 references, shared with characters).

**The box's buttons:** `+`, a palette for the poster style (`From zero` only), the length dial (5–15 s, 8 s to start), characters (`From zero` only, at most 3, inside the 5), and Skills.

**`Poster style`** works as on the desktop (see "Choosing a Design Style"), with sector chips. Tap a tile, then `Use <name>`, or tap it again. The chosen style shows over the text as a chip with `×` (`Back to Auto`). No match: `No style matches "q".` An iPad adds a preview pane.

A poster sent with no words sends `Animate my poster.`

#### UGC

The placeholder reads `What you sell, who it's for, and the offer…` (`Crazy hook` on: `What you sell and who it's for — we'll invent the chaos…`). The project screen is under "AIFICIENT IOS APP: UGC Ads".

- **`Crazy hook`** sits right of the picker (only its burst icon on a narrow phone): `Open on something impossible: an absurd event, filmed like real footage, that reveals what you sell`.
- **The box's buttons:** `+`, the voice (hidden for a silent ad), the gear, the length dial, characters, and Skills.
- **`+`** opens a menu headed `Up to 6 photos, no people` (then `N of 6 photos · N locations`, or `No room left — remove one to add another`): `Photo Library`, `Files`, `Product URL…` (`Replace the product…`).
- **Photo chips.** The pin at a photo's lower-left corner, or long-press › `Use as a location`, marks a place (a `Location` strip). Long-press also offers `Use as a product photo` and `Remove`.
- **A product page.** `Product URL…` opens `Import a product`: paste the page, tap `Import` (`Reading…`). Tap the product's chip to edit it: `Photos · n of m` (the first is `Main`), `Name`, `Brand`, `Price`, `Offer`, `Description`, `Key points · n/5`, then `Remove product` or `Save`. A page alone can be the brief (`An ad for <product>`).
- **Characters.** `Pin up to 2 characters from your library, people or animals. The first person leads and speaks on camera.` The first carries a `Lead` tag (`The first one leads, on camera.`).
- **Voice.** It opens the `Ad voice` picker. `Clear` shows only after you picked a voice by hand; otherwise the lead's own voice is used.
- **The gear** opens `Settings` (`Everything here goes with your first message.` or `An impossible event first, then what you sell.`): `Format` (the `Crazy hook` switch); for an ad, `Angle` (`Auto` — `The planner picks the angle`, the angles of "Angle", `Silent`) and `Camera`; for a hook, `Hook idea` and `Speech` (`Silent` or `Spoken`); and `Language`. Once a plan exists: `Set by the plan.` (`From the plan.` for its angle or hook idea). The shape is **not** set here.
- **Length dial:** as on the desktop; fixed once the plan exists.
- **While the planner works:** `Writing the ad…` or `Inventing the hook…`, with a `Stop` pill.
- **The plan card** shows `≈ N cr at Lite 720p · quality and captions next` under `Generate`.
- **`Generate`** opens `Video settings` (`Your ad`, `Your crazy hook`, or the plan's title), with the rows of "Video Settings for a UGC Ad". `Resolution` reads `HD — lighter files, faster to share.` / `Full HD, as HEVC with larger files.` (on Lite: `Lite renders at 720p. 1080p is Pro or Max.`). Then `Start generation` or `Create storyboards` (`Creating…`).

#### Character

- **Right of the picker:** the style bubble. It locks once the character exists.
- **Placeholder:** `Describe your character…` (later `Ask for a change…`).
- **The box's buttons, before the character exists:** `+` (a photo to draw from; a second replaces the first); **Sex** (`Auto` — `From the brief`, `Female`, `Male`; with a voice chosen: `Set by <voice> — clear the voice to choose`); **Voice** (once chosen: play, name, sex mark, `×` — `Clear the voice`); and Skills.
- **The voice picker** (eyebrow `Narrator voice`) works as on the desktop (see "Voice").

Designing one **costs credits from the first message**; with too few, the plans open. The reply reads `Meet <name>. They're saved to your library — ask for changes any time.` The card shows the portrait (`Character`, chips for kind, voice and style), the description, `Open in the library`, and `Saved to your library. Ask for a change below and Aificient redraws them, keeping the same character.` Then only `Skills` stays in the box; a change replies `Updated <name>. Every project that casts them follows the change.`

#### See Examples

On an iPhone, `See examples` sits under the hero, below a pile of playing clips that tilts with the phone. In the stage it opens, each example plays with its brief typing itself in a box, three settings down its right edge (`STYLE` / `Cinematic`…), and a dot per example; swipe or tap a dot to change. **Tap an example's box to start from it:** its brief and settings fill your composer. `Hide examples` closes the stage.

On an iPad, or an iPhone Duo opened out, the examples are always open on the right. Clips start muted and never stop your music; tap the speaker in a clip's lower-left corner to hear one. Nothing plays while the keyboard is up, with Reduce Motion, or in Low Power Mode.

#### The Plan Card

A Short's or a poster's plan arrives as a card, after two sentences on why it is told that way, in the language you wrote in (after a correction, what changed and why). When they cannot be written the line is `Here's your short. Ask for changes, or create it.` (`Here's your poster. …`):

- `Short plan` or `Poster plan`, the title and its facts (a poster's style, or `From zero` / `Imported poster`); for an animation, a strip such as `3D animation · Low-Poly` or `Edit · Epic`.
- `N sources` (or `Web search`) for a script written from a search: tap it for `Sources · searched <day>`.
- Sections: `Narrator`, `Characters`, `Assets` (`AI planned` marks the plan's own) and `Scenes` (`Show N more scenes` / `Show less`); for a poster, `Poster` or `Assets · N`, `Characters`, and `Prompts`.
- `Create short` or `Create poster`: `Creating it is free. Images, voices and video cost credits as you generate them.`

The button opens `Render settings` for a Short (`Aspect ratio` `Portrait` / `Landscape`, `Quality` `Lite` / `Pro`, `Resolution`, `Images and audio only`, `Style` where offered, and `Voice` unless a library character narrates with their own; for an animation, `Animation quality` where offered, not for an Edit, `Voices only`, `Title font` where offered, not for an Edit, `Style`, the look (tap it to ask for another one in the chat), and `Voice`) or `Video settings` for a poster (`Aspect ratio`, `Mode` `Lite` / `Pro` / `Max`, `Resolution`, `Video duration`, `Images only`). It ends in `Start generation` (or `Start images and audio`, `Start voices`, `Start images`) over a summary line. The quality starts on `Pro` if you have an active plan and chose Pro in `Settings > Video`, otherwise on `Lite`. Starting opens the new project and empties Create; it runs on Aificient Cloud.

#### Credits Cards in the Chat

A message refused for lack of credits gets a credits card in the reply's place, and is sent again by itself once credits arrive. See "Running Out of Credits on iPhone".

#### Chat History

The clock opens `History` (`Pick a chat up where you left it.`), with a refresh button and pills `All`, `Shorts`, `Poster`, `UGC`, `Character`. Chats sit under `Today`, `Yesterday`, `This week`, `Earlier`, with title, last request (or `N exchanges`) and time; `Load more` brings older ones. Faceless chats are not listed.

Tap a chat to continue it, plan included; a character's next message refines it instead of making (and charging for) a new one. Long-press for `Delete` (`Delete this chat?` — `The conversation goes for good. Anything it already made stays.`). Empty: `No saved chats yet`; an empty filter: `Nothing in this mode`.

#### Messages You May See While Creating

Attachment and import messages are the desktop's (see "Attaching Assets to a Short", "Photo Messages", "Import Notices", "Import Errors").

| Message | What to do |
| --- | --- |
| `That chat has nothing to pick up.` | The chat is empty. |
| `Ideas generation failed. The API returned an error.` (or `UGC plan …`, `Crazy hook …`), `The plan didn't pass its checks. …`, `This plan can't be turned into a project. …` | Try again, or send a correction. |
| `That image could not be uploaded.` / `That poster could not be uploaded.` / `That photo could not be uploaded.` / `Your storage is full. Free some space in Settings → Storage.` | Try another file; free space, or upgrade. |
| `An animated Short is drawn in code and casts no characters. …` / `This server can't make animated Shorts yet. …` | Unpin the characters, or start a new chat for Video. |
| `Choose Female or Male — Auto isn't on this server yet.` | Pick a sex. |


## 12. Creation Controls

> **Platform:** AIFICIENT DESKTOP for the pills, menus and shortcuts described here; what each setting does is the same in both apps. The iOS app's controls sit inside its text box: see "AIFICIENT IOS APP: Creating a Project" (section 11).

The creation controls sit in and directly below the chat composer at the bottom of the home screen. Switch modes along the composer's top edge; use the pills below the prompt for style, the technical settings (length, language), pinned characters, attachments, skills and mode-specific options. The aspect ratio is not in the composer: Shorts picks it on the render-settings screen, and Poster and UGC on their video settings screen.

Only the controls that mean something for the active mode are shown. Poster mode, for example, has no visual-style preset (the look comes from your prompt or the imported artwork) and no language control, but it adds a pipeline switch on the composer's top edge and an image-attachment pill.

### The Pill Row at a Glance

The full pill row, left to right:

| Pill | Where it appears (modes) | What it does |
| --- | --- | --- |
| `Options` | Phone browser only (icon-only in UGC) | Folds several controls into a bottom sheet (see "Options Sheet (Phone Browser)") |
| `Kind of film` | Faceless | `Documentary` or `Story` (see "Faceless Films") |
| Style pill (`Style`, or the current style's short name) | Shorts, Character | Opens the `Visual style` picker (see "Visual Style"); in a 3D Animation Short it picks the animation style, in an Edit the edit look |
| `Assets` (`Photos` in an Edit) | Shorts, UGC | Attaches reference images the script must feature (see "Assets (Shorts and UGC)") |
| `Hook idea` or `Angle` | UGC | Picks the ad's angle, or a hook idea when `Crazy hook` is on (see "UGC Ads") |
| Poster style pill | Poster (`From zero`) | Picks the poster's design style (see "Poster Projects") |
| `Poster image` / `Assets` | Poster | Image-attachment pill: the poster to import (`I have a poster`), or reference images (`From zero`) (see "Poster Projects") |
| Settings pill | Shorts, Poster, UGC, Faceless | Target duration, narration language, camera feel and some mode options in one panel (see "Settings Pill") |
| `Characters` | Shorts (Video), Poster (`From zero`), UGC, Faceless | Pins library characters (see "Pinned Characters") |
| `Voice` | UGC | Opens the voice picker for the ad (see "Voice"); hidden for a silent ad |
| Gender control (`Auto` / `Female` / `Male`) | Character | Sets the character's gender (see "Character Mode") |
| `Image` | Character | Attaches the character's reference image (see "Character Mode") |
| `Voice` | Character | Opens the voice picker for the character (see "Voice") |
| `Skills` | Every mode | Switches your standing instructions on (see "Skills Pill") |
| Credit chip | Shorts | Shows the price per generation (see "Credit Chip") |
| Send button | Every mode | Sends the prompt; it becomes a stop button while a request runs (see "Stopping an In-Progress Chat Request") |

The mode controls (the Shorts format button, `Crazy hook`, `I have a poster` / `From zero`) sit on the composer's top edge, not in this row (see "Creating a New Project").

### Settings Pill

The technical knobs share **one settings pill**. Its label sums them up: `30s · Auto` for a story or an ad, `8s` for a poster, `20m · Auto` for a Faceless film. A picked language shows as its flag, and a UGC camera feel or a mode option you changed from its default shows as a small glyph after the text.

Its tooltip spells every one out (`Length 30s · Language Spanish · Camera Auto`, plus any mode option). The pill opens a panel with the sections the mode uses:

- `Target duration` — a slider over the mode's lengths, with the range shown above it (see "Duration").
- `Narration language` — a row that opens the language list (see "Language").
- `Camera feel` — UGC ads only, not with `Crazy hook` (see "UGC Ads").
- Mode options, each with a one-line hint: `Web search` in Shorts (see "Shorts Mode") and `Speech` in a crazy hook (see "UGC Ads").

The aspect ratio is not here: a story picks it on the render-settings screen, and a poster or an ad on its video settings screen (`Aspect ratio`).

> **Note:** Once a plan exists in the conversation, the whole panel locks for that chat and shows the plan's values.

### Credit Chip

In Shorts mode a small `N cr` chip sits next to the send button. Its tooltip reads `N credits per generation, corrections included. Creating the project is free.`

> **Cost:** The chat turns that write or rewrite a script are what is metered, not the `Create project` step.

Poster, UGC and Faceless show no chip: their plan turns are metered by how much the planner writes (and, for a Faceless documentary, the research it takes), so there is no fixed price to show. Creating a Poster or UGC project is free as well. A Faceless film's script is priced on the `Film settings` form before you start it (see "Film Settings").

### Options Sheet (Phone Browser)

In a phone browser the style, poster pipeline, mode options, language, gender and duration controls fold into an `Options` pill. It opens a bottom sheet titled `Options` (close it with `Close options`) with a row per control (`Visual style` opens the style picker; `Poster` picks `I have a poster` or `From zero`).

In UGC mode the `Options` pill is icon-only and the sheet opens with the `Crazy hook` switch, then `Angle` or `Hook idea`, `Camera`, `Language` and the duration slider.

In Faceless mode the sheet holds `Kind of film`, `Language` and the duration slider.

The `Assets`, `Characters` and `Skills` controls (and `Voice` in UGC) stay in the pill row, and their popovers open as bottom sheets.

### Assets (Shorts and UGC)

- In Shorts mode the `Assets` pill attaches up to 8 PNG/JPG reference images — products, wardrobe, locations, props — that the script must feature, or up to 3 pictures (a logo or a product) in the `3D Animation` format. See "Attaching Assets to a Short".
- In UGC mode the same pill holds up to 6 photos of the product and of the places to film in, plus the `Product URL` import. See "Creating a UGC Ad".

### Visual Style

The style pill shows the short name of the current style, or `Style`. It opens a `Visual style` picker of twelve tiles, each with a one-line tagline, in this order:

| Pill name | Full name | Tagline |
| --- | --- | --- |
| `Cinematic` | Cinematic Realistic | Photoreal, filmic lighting |
| `3D Animation` | 3D Animation | Glossy, expressive 3D animation |
| `Collage` | Editorial Collage | Cut-paper news explainer collage |
| `Stickman` | Stickman Animation | Simple stick figures, flat worlds |
| `Rubber Hose` | Rubber Hose Cartoon | Bendy 1930s toons, inked & grainy |
| `Cartoon` | Classic Cartoon | Bold, bouncy hand-drawn toons |
| `Anime` | Japanese Anime | Painterly anime warmth |
| `Pixel` | Retro Pixel Art | Crunchy retro pixel art |
| `Comic` | Comic Book / Manga | Inked panels & halftones |
| `Watercolor` | Artistic Watercolor | Soft, flowing watercolor |
| `Low Poly` | Low Poly / Geometric | Faceted geometric shapes |
| `Isometric` | Isometric Animation | Clean isometric dioramas |

`Collage`, `Stickman` and `Rubber Hose` are the newest. `Rubber Hose` draws the 1930s golden-age cartoon look: noodle limbs, pie-cut eyes, white gloves, painted backgrounds and film grain. The style affects concept writing and visual generation.

> **Tip:** You can change the style while refining a concept in the chat: pick a different style and send a correction, and the new style is applied to the refined concept. If you change it more than once, the most recent selection wins.

### Duration

The `Target duration` slider in the settings pill steps through the mode's lengths:

| Mode | Lengths |
| --- | --- |
| Shorts | 15 seconds to 3 minutes in 5-second steps (30 by default). The slider shows the range as `15s–3m`. |
| Poster | Whole seconds from 5 to 15 (8 by default), because a poster is a single clip rather than a set of scenes |
| UGC ad | 15 seconds to 1 minute in 5-second steps (30 by default) |
| UGC crazy hook | 10, 15, 20, 25 or 30 seconds (15 by default) |
| Faceless | 10, 15, 20, 25, 30, 40 or 45 minutes (20 by default) |

> **Note:** Longer videos usually mean more scenes, more assets and more render time.

### Web Search (Shorts)

A script is written by a model whose knowledge stops months before today. For a Short about the news, something recent, or figures that change, the app can look the subject up on the web first and write from what it found. Set it in the settings pill, in the `Web search` section, before you send the first message:

| Setting | What it does | Default |
| --- | --- | --- |
| `Auto` | `Searches only when the video cannot be right without it: the news, something recent, a figure that must be today's.` | Yes |
| `Always` | `Searches before writing, whatever the subject. Takes about half a minute longer.` | |
| `Off` | `Writes from what the model already knows, which stops months ago.` | |

When the service publishes the price, the section adds it: `About N credits when it searches.` (`Auto`) or `About N credits a search.` (`Always`). `Off` costs nothing extra. A pick other than `Auto` shows on the settings pill as its icon (a globe for `Always`, a locked globe for `Off`). Like the rest of the settings pill, the pick is fixed after the first message.

While it searches, the chat's progress reads `Searching the web`, `Reading the sources`, then `Checking dates and figures`.

A script written from a search says so on its plan card: a `N sources` chip (tooltip `Written from a web search on <day>`) that opens the list of pages it was read on (`Sources · searched <day>`), or a plain `Web search` tag when no pages are listed. A correction keeps what was found, and when you ask for a fact the search did not cover, it looks that up too.

### Language

The `Narration language` row of the settings pill sets the narration language. It opens a `Narration language` list with `Auto` at the top, kept apart from the rest because it is a different kind of answer, followed by the catalogue, each row with its flag and its native name:

English, Spanish, Arabic, Dutch, French, German, Hindi, Indonesian, Italian, Japanese, Korean, Polish, Portuguese, Russian and Turkish.

`Auto` is the default: the app reads the language from your brief, in this order:

1. An explicit request in the brief ("write it in Japanese").
2. The language you wrote the prompt in.
3. English, when neither says anything.

The settings pill wears the chosen flag, or the word `Auto` while it is set to detect. In a UGC ad the same setting is the language the lines are spoken in.

Language affects:

- Script text.
- Narration.
- Scene wording.
- Captions and their word timings.

> **Note:** The setting locks once a plan exists in that chat. From then on the plan card in the chat shows the script's language as a code chip (`EN`, `ES`, `JA`, …).

### Pinned Characters

The `Characters` pill (its badge counts the pinned ones) opens the `Pin characters` panel:

- A header with the pinned count (`2/3` where a limit applies) and a `Create` shortcut that jumps to Character mode.
- A `Search characters` box.
- Your library as a list of rows: thumbnail, name, and either the character's description or its type and gender.
- Pinned rows carry a check and always stay in view. The rest load ten at a time behind a `Load more · N left` button at the foot of the list.
- The empty state reads `No characters yet` / `Design one once and pin it into any story.` with a `Create a character` button. A search with no hits reads `No characters match`.

Pinned characters are included in the concept so the generated story uses them. Limits per mode:

| Mode | Limit | Notes |
| --- | --- | --- |
| Shorts | No limit | |
| UGC | Up to 2 creators | `Pin up to 2 creators from your library. The first one leads and speaks on camera.` The first chip carries a `Lead` tag (see "Creating a UGC Ad"). |
| Poster (`From zero` only) | Up to 3 | Each one spends a slot from the poster's shared reference budget (see "Reference Images and Characters"). |
| Faceless | Up to 4 | Fixed by the first outline: the pill then reads `Characters: fixed by the outline.` To change who is in the film, start a new chat. |

Poster mode pins only in the `From zero` pipeline: a character has to be placed into a poster while it is being designed, and an imported poster is already finished.

In Poster mode the panel spells the budget out above the list — `Each character uses one reference-image slot · N left.`, or `Characters share the reference-image budget, and it is full — remove a reference image to pin one.` — and greys out the rows you cannot pin.

A library character remembers the visual style it was drawn in. If you pin one made in a different style from the one selected in the composer, its chip gets an amber outline and a warning icon (`Made in <style> — this project uses <style>`).

A line under the composer explains it: `<Name> was made in a different style than this project (<Style>), so it may look out of place in the scenes.`

> **Tip:** If the style mismatch matters, pick the character's own style, or make a `Project variant` later.

### Voice

When you assign a voice, the app opens the voice picker. It is reached from `Character` mode, the `Voice` pill of a UGC chat, the character editor, the `Narrator` card on the canvas, a UGC ad's character modal, or Settings. The app never names the voice provider: the voices are just "the library" and "my voices".

#### Tabs

The header has two text tabs, `Library` and `My voices` (with a count), when you can keep voices of your own; otherwise it is a plain `Voices` list.

- `Library` — the app's curated narration voices. While the server narrates on the voice library, this tab shows the multilingual narrators, or, when the picker is opened from the `Narrator` card, the voices native to the script's language. Voices you saved from the `Voice library` are listed under `My voices` instead, so each one appears once. On a server without the voice library this tab is the fixed list of thirty built-in voices.
- `My voices` — your own voices, in two sections when both exist: `Cloned` (the voices you cloned in `Settings > Voices`) and `Saved` (library voices you bookmarked in the `Voice library`). Clones native to the narration language are listed first. A clone whose model is being rebuilt carries a `Rebuilding` tag (`Rebuilt automatically the next time it narrates`) and stays selectable.

A `Clear` link at the top-right removes the selection where a voice is optional. Where a voice is required (the `Narrator` card, the default voices in Settings) there is no `Clear`.

#### Search and Filters

Above the list sits a search box (`Search voices`, or `Search your voices`) with two gender toggles folded into it. Their titles read `Female voices only`, `Male voices only` and `Show every voice`. Where the gender is fixed by the field, a static `Female voices` / `Male voices` mark is shown instead.

With no gender chosen, the list is grouped under sticky `Female`, `Male` and `Other` headers with counts. The arrow keys move between rows and `Enter` picks; the current pick is scrolled into view when the picker opens.

#### Each Row

Each row shows:

- A play button (`Play preview` / `Stop preview`, or `No preview`). Click it to hear a short preview and click it again to stop.
- The voice name.
- Trait pills: `Female` or `Male`, then the accent with its country flag, `Global` with a globe for a multilingual narrator, or the language with its flag for a clone.
- A one-line description.

The `Library` tab can also offer `Automatic` rows. In the default-voice fields of Settings there is a single `Automatic` (`The best library voice for the script's language and accent`); on the `Narrator` card there is one per gender (`The default female narrator for the language` / `The default male narrator for the language`).

A voice id the library no longer holds is also displayed as `Automatic`.

#### Footer

The footer carries `Browse thousands more voices` (compass icon), which opens the `Voice library` explorer (see "Voice Library (Explorer)"). On `My voices` it also has a `Clone` link to `Settings > Voices`.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `No voices of your own yet` with `Clone your voice, or save voices from the library.` | `My voices` is empty. The `Clone a voice` button opens `Settings > Voices`. |
| `No voices match` with `Try another name or clear the gender.` | The search or gender toggle has no hits. |
| `No <Language> voices on the shelf yet.` | A language-scoped library has nothing native. The `Browse <language> voices` button opens the `Voice library` on that language. |

### Voice Library (Explorer)

The `Voice library` dialog is where you browse the full voice catalogue. It is offered while narration runs on the voice library, and it is full screen in a phone browser. Its subtitle reads `Every voice can narrate in any language.`

**Where:** `Browse thousands more voices` at the foot of any picker, `Browse <language> voices`, or `Explore` in `Settings > Voices`.

#### Tabs and Search

- Two tabs: `Explore` and `Saved` (with a count).
- A search box: `Search by name or style — warm, deep, calm…` on `Explore`, or `Filter saved voices` on `Saved`.

#### Filters

`Explore` has five filters. A `Clear` link appears once a filter is active, and results load thirty at a time as you scroll.

| Filter | Options | Notes |
| --- | --- | --- |
| `Language` | Every narration language, with its flag | Opens on the language of the field you came from |
| `Accent` | `Any accent` plus the accents the service offers for that language | Hidden when there are none |
| `Gender` | `Any voice` / `Female` / `Male` | Locked when the field fixes it |
| `Best for` | `Any use`, `Storytelling`, `Explainer`, `Conversational`, `Social media`, `Characters`, `Entertainment`, `Advertising` | |
| `Sort` | `Trending` (default), `Most used`, `Most added`, `Newest` | |

#### Each Row

Each row has a preview button, the name, trait pills and a `<use case> · <tagline>` line.

- Hover a row for `Use`. Click it (or press `Enter`) to pick that voice for the field you came from. The dialog closes and the voice is saved to your shelf at the same time.
- The bookmark button (`Save voice` / `Remove from saved voices`) saves a voice without picking it.

Saved voices appear under `My voices` in every picker and speak every language. Removing one from the shelf does not affect scripts that already use it. The shelf has a cap set by the service.

#### Messages You May See

| Message | What to do |
| --- | --- |
| `The voice library could not be reached.` with `Check your connection and try again.` | Click `Retry`. |
| `No voices match` with `Try another search or clear the filters.` | Change the search or clear the filters. |
| `Nothing saved yet` with `Bookmark voices while you explore; they show up under My voices in every picker.` (on `Saved`) | Your shelf is empty. Use the `Explore voices` button to find voices to bookmark. |
| `You already keep N voices. Remove one to save another.` | The shelf cap is reached. Remove a saved voice before saving another. |
| `That voice could not be saved. Try again.` | Any other save failure. Try again. |

### Skills Pill

The `Skills` pill (puzzle icon, with a count badge once any are on) sits in every mode's pill row. Its tooltip reads `Your skills: standing instructions the AI follows`, or `N skills on`.

It opens a searchable checklist of your skills, grouped by your sections. Tick up to 10 to have the AI follow them in this chat and in the ones after it. The selection is remembered on this device until you switch it off, and it is shared by every mode, Faceless included. In a phone browser the pill stays in the pill row; it is not in the `Options` sheet. The pill is disabled while a chat request is running.

Skills are created and edited in `Settings > Skills` (see "Skills").

## 13. Character Library

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS library is under "AIFICIENT IOS APP: Characters".

The character library stores reusable characters. Open it from `Character list` in the left sidebar; it appears as an overlay without leaving the current home screen or project.

A character can include:

- Name.
- Description.
- Type.
- Gender.
- Voice.
- Visual image.
- Style information.

### Library Actions

The all-characters view (headed `Characters` with a count) lets you:

- Create a new character with `New character`. This closes the library and opens Character mode on the home screen.
- Search characters (`Search characters…`).
- Filter by type, by gender and by voice.
- Open details (tall portraits are framed whole, not cropped).
- Rename characters from their detail view.
- Preview images (`View image` on a card).
- Delete characters (`Delete character` on a card).

> **Warning:** The delete confirmation is headed `Delete character?` with the character's name, reads `The character and its generated reference image are removed from your library.` with a red `This cannot be undone.` line, and offers `Cancel` / `Delete character` (`Deleting…` while it runs).

(delete this paragraph)

### Getting a Character into the Library

- Create it in Character mode on the home screen (see "Character Mode").
- Save a project character from its canvas card with the `Library` button. It copies the character **including its reference image** into the library under a new id, and the project copy is untouched. The button reads `Saved` for a moment afterwards, and it is disabled until the character has an image (`Generate the character image first`).
- A character created in a story stays a project character until you save it this way.

### Using a Library Character

- Pin it in the Shorts, Poster, UGC or Faceless composer before the script is written (in a UGC ad it becomes one of the creators on camera; a Faceless film takes up to 4).
- Add it to an existing story from the `Add character` modal's `Library` tab (see "Add a Character to a Project"), or to a UGC ad from `Add character` > `Gallery`.
- It arrives in the project as a **global** character.

> **Note:** Library characters are treated as global references. On the canvas they show a `global` badge and cannot be edited, deleted or dressed with project assets from the project; their card offers `Project variant` instead, which gives the project its own editable copy (see "Project Variant of a Library Character").

### AIFICIENT IOS APP: Characters

`Characters` in the menu opens your library.

- **Toolbar:** the menu button at the top-left; at the top-right, the bell and a `+` (`Design a character`), which opens Character mode in Create.
- **Search and filters:** `Search characters`, then up to three filter pills, each shown only when your library has something to sort by:
  - `Type` (`All types`)
  - `Gender` (`Any gender`)
  - `Voice` (`Any voice`, a voice, or `No voice`)
  
  An `×` clears search and filters.
- **The grid:** cards with the portrait and the name. Long-press a card for `Rename` (`Rename character`) or `Delete` (`Delete this character?`, `Projects that already cast them keep their own copy.`). Pull down to refresh.
- With no match: `Nothing matches` / `No character fits what you are looking for. Clear a filter to widen it.`
- With no characters yet: a fanned hand of scenes behind one of the sample characters, `No characters yet`, `Design a character once and cast it in Shorts or UGC. It keeps the same face in every scene.`, and the button `Design a character`.

**A character's page** shows:

- the portrait
- the name with chips: kind, sex, style, and voice
- the `Description` in full
- `Refine character`, which reopens the Character composer on this character

The pencil (`Rename`) and trash (`Delete character`) are at the top-right.

## 14. Center Canvas

> **Platform:** AIFICIENT DESKTOP only. In the AIFICIENT IOS APP a project opens as one page with tabs instead of a canvas (see "AIFICIENT IOS APP: Video Shorts", section 18).

The canvas shows the project as a connected visual flow. You can pan, zoom, and use the mini-map to navigate larger projects. The `Edit with AI` bar in the bottom-right corner opens the in-project assistant (see "Edit with AI").

The node groups, left to right:

| Column | What it holds |
| --- | --- |
| Project info | The `Project` card. |
| Project assets | The asset base card, right after the project card. |
| Character references | The cast column, with `Add character` under the last card. In a `3D Animation` short, the `Film assets` card instead; in an `Edit`, the `Assets` box (see "Edit"). |
| Narrator | The narrator-voice card. The script text opens from the project card. |
| Scenes | One card per scene. |
| Scene text/details | The editable scene text. |
| Images | The generated scene images. |
| Audio | The scene audio tracks. |
| Video clips | The generated scene clips. |
| Transitions | One join node between each pair of scenes, when the project has two or more. |
| Stitch | The final-video stitching status. |
| Music | The `Music` node: songs laid over the stitched video (see "Music Node"). |
| Final output | The final video. |

These node groups are the Shorts flow. A `3D Animation` short has no `Images` column and no character-reference text: each scene is a description, a script, a voice and its animation. An `Edit` is the same, with an `edit` clip per scene and the `Assets` box between the project and the script. A poster project uses the same canvas with its own, much shorter chain — see "AIFICIENT DESKTOP: The Poster Canvas". A UGC ad has its own board — see "AIFICIENT DESKTOP: The UGC Board".

## 15. Canvas Nodes

> **Platform:** AIFICIENT DESKTOP for the nodes themselves; what each step makes is the same in both apps. In the AIFICIENT IOS APP the same steps appear as tabs, scene cards and a scene's `Summary` (see section 18). The iOS app's music is under "AIFICIENT IOS APP: The Music Tab", right after "Music Node".

Each node on the canvas is a card for one part of the project. The entries below list what each card shows, the actions it offers, and what to watch for.

### Project Info

The `Project` card shows the project name, `Ns · N scenes` with the script status icon, and the `Style` (long style text is clamped to three lines; hover for the full text). While the script is being written the status icon reads `Writing the script…`; if it fails, `Script generation failed`.

**Actions**

- `View script` — appears once the script is complete. Opens the read-only `Script` modal: `Ns · N scenes`, the `Style`, and one block per scene with its number and title, its length, its visual description, and its narration in quotes.

### Narrator

The card between the cast column and the scenes is the project's narrator voice (formerly the `Script` card; the script text opens from the `Project` card's `View script` button). Its header shows how many scenes are narrated (`N scenes`) and the script status: `Waiting for the script…` while the script is being written, or `Script generation failed`.

Once the script is ready, the card shows:

- The current voice's name, with a preview button.
- The voice's description.
- Trait chips: `Female` / `Male`, and `Global` (a multilingual voice), the accent with its flag, or the language.
- A notice box when the service switched the voice while creating the project — for example because the voice you picked does not narrate in the script's language, so the automatic voice for that language is used instead.

When the narrator is on `Automatic`, the card asks the service which library voice the narration really uses for the script's language, the narrator's gender, and (for Spanish or English) the accent set in `Settings > Audio Config > Automatic voice accent`. It shows **that** voice, with a small `Auto` tag (`Picked automatically for the language, the gender and the accent`) and a working preview.

If the lookup fails (for example offline), the card falls back to `Automatic` with `The best library voice for the script's language and accent` and no preview.

**Actions**

- `Change voice` (`Change the voice`) — a full-width button that opens the voice picker. Disabled with `Wait for the generation to finish` while a run is active.

#### Changing the Voice

1. Click `Change voice`. The voice picker opens, scoped to the script's language, with an `Automatic` row per gender and no `Clear` (see "Voice").
2. Pick a different voice. The `Change narrator` confirmation opens, headed with the voice's name and gender. It reads `The narrator will speak with <name>` (` — the default <gender> voice for the language` for `Automatic`) and says what happens to existing narration (see the messages below).
3. Click `Change and re-record` (or `Change voice` when nothing was recorded yet) to confirm, or `Cancel`.

Confirming saves the narrator. When narration existed, a run starts right away to re-record it.

The same voice and picker are in the project's `Settings` tab, under `Narrator` > `Change`.

**In a `3D Animation` short or an `Edit`,** the clips are timed to the voice, so they are made again with it, but the animations are kept: each scene is filmed again as it is, in time with the new voice. Nothing is written again, so it looks the same.

- When every scene had its clip, the run goes on to the end: the new narrations, every scene filmed again, and the final video.
- When only some scenes were animated, only the voices are recorded now. The scenes that were animated are filmed again when you finish the film with `Resume Generation`.
- `Change` is off while a scene is being animated (`Wait for the generation to finish`).

> **Cost:** Re-recording costs the audio price times the narrated scenes, plus a little for each animated scene filmed again; the confirmation shows the total as `About N credits.`

#### Messages You May See

| Message | What it means |
| --- | --- |
| `The narration of N scenes is re-recorded` | Narration exists. The confirmation adds `About N credits.` and `Scene images and rendered clips are kept; a clip is only re-rendered if its new narration no longer fits in it. The final video is stitched again.`; in a 3D Animation or Edit Short, `The animations are kept: the N scenes are filmed again in time with the new voice, and the final video is stitched again.` |
| `No narration was recorded yet: every scene is narrated with this voice when you generate.` | Nothing is recorded yet, so nothing is re-recorded. |
| `Cannot change the narrator while a generation is running` | The change is refused while a generation is running. |
| `The narrator could not be changed.` | The change failed; the card shows this text. |

### Scene

The scene card shows the scene number, title, and duration, plus three step chips (image, audio, video) whose tooltips read `ready`, `generating`, `failed`, `skipped`, or `pending`. Under them sit two strips:

- `Cast` — one chip per character in the scene (narrator chips are marked `· narrator`), ending in an `Add cast` / `Edit cast` button.
- `Assets` — one chip per project asset assigned to the scene, ending in an `Add assets` / `Edit assets` button. The strip appears once the project has an asset base. Assets that have no image yet show as muted chips with the tooltip `<name> · pending generation`.

**Actions**

- `Add cast` / `Edit cast` — opens the cast picker (see "Change a Scene's Cast").
- `Add assets` / `Edit assets` — opens the asset picker (see "Dress a Scene or a Character with Assets").

### Description, Character Reference, and Script Nodes

These nodes show editable scene text.

**Actions**

- Click the node — opens the rewrite tools, when generation is not active.

### Project Assets Node (Asset Base)

The `Assets` card sits in its own column right after the project card. It holds the project's **asset base**: reusable reference images — a branded product, a wardrobe item, a location, a prop — that scenes and characters reference by id. The asset base exists in History (story) projects only.

#### What It Holds

When a scene image or a character image is rendered, the assigned assets are attached to the image model as visual references, so the same bottle, jacket, or storefront appears the same way in every shot. Typical uses:

- Product placement for a brand video: upload the packshot, let the script place it, then keep it in every scene where it matters.
- A character's signature wardrobe: a jacket or uniform assigned as their outfit, so it survives every regeneration.
- A real location or set (a shop front, a kitchen, a stage) that several scenes share.
- A prop that must look identical each time it appears.

Each asset is a tile with a thumbnail and its name (hover for the description):

- A dashed tile with an atom glyph is an asset that has no image yet (`pending`) — typically one the script planned. It is rendered at the start of the next generation run, before characters and scenes.
- A small `AI` corner badge marks assets the script planned on its own.
- A spinner covers a tile while that asset is being generated or updated.

The empty state reads `Products, wardrobe, locations…` / `Upload an image or create one with AI.` Finished project assets also appear in the right sidebar's `Assets` tab under `Project asset`.

#### Adding Assets

The header shows the asset count and two buttons:

- `Upload an image` (tooltip `Upload an image — it's named and described from the picture`) — a file picker for PNG/JPG images, several at a time (they upload one after another). The service looks at each picture and writes the asset's name, kind, and description itself, so the file name never names an asset.
- `Create from a prompt` (atom icon) — opens `New asset from a prompt` (`The image model renders it in the project's artistic style`), with `Name`, a `Kind` chip row (`Product`, `Wardrobe`, `Location`, `Prop`), and `What it looks like` (`A complete visual brief: shape, colors, materials, branding…`). `Create & generate` creates the entry and renders its image right away.

Uploaded assets are ground truth: they are never regenerated, so what you upload is exactly what the image model is shown. Asset changes are blocked while a task runs.

> **Cost:** Describing an uploaded picture is one small, charged AI call per image.

#### The Asset Detail Modal

Click a tile to open its detail modal, titled with the asset's name and subtitled `Planned by the script` or `Your asset`. It holds:

- The image (click it, or `View full screen`, to open the viewer) and tags: `AI planned` / `User`, the kind, and `pending` or `uploaded`.
- `Used in` — for example `Scenes 2, 4 · worn by Maya`, or `Nowhere yet — pick it from a scene card, or place it with AI below.`
- `Generate image` / `Regenerate image` — for generated assets only; uploaded assets have no regenerate button.
- `Details` — name, kind, and description (`What the models read about this asset. Editing these regenerates nothing.`). A `Save` button appears once something changed.
- `Place with AI` — describe where the asset belongs (`e.g. "show it wherever the chemist is drinking"`); the model picks the scenes (and the character, for wardrobe) and those scenes regenerate. When something changed, the generation run starts automatically.
- `Delete from project` — asks first, with `Keep it` / `Delete asset`. An unassigned asset is simply removed.

If the name or description were filled in while the modal was open, the `Details` fields update unless you had already edited them.

> **Warning:** Deleting an assigned asset also deletes the generated image and video of every scene that uses it, and everything featuring any character that wears it (including that character's image). Narration and caption timings are kept; the confirmation spells out what goes.

If scenes had the asset assigned to them directly, the app then offers to rewrite their text without it (see "Rewrite Scenes After a Delete").

#### Limits

All caps are fixed by the service and are not project settings.

| Limit | Value |
| --- | --- |
| Assets per project | 20 |
| Attachments per story request in the composer | 8 |
| Assets per scene | 5 |
| Assets per character | 3 |
| Upload formats | PNG or JPG |
| Upload size | Up to 20 MB per image |

#### Messages You May See

Upload and creation errors are plain sentences in the app's error toast. Running out of credits opens the out-of-credits card.

| Message | What it means |
| --- | --- |
| `A project can hold at most 20 assets. Delete one to add another.` | The project is at the 20-asset cap. |
| `Cannot update assets while a task is in progress` | Asset changes are blocked while a task runs. |
| `The AI couldn't make out that image. Try a clearer picture, or try again in a moment.` | The service could not describe the uploaded picture. |
| `Only JPG and PNG images can be added.` | The file is not a JPG or PNG. |
| `That image is over 20 MB.` | The file is too large. |
| `That file is empty.` | The file has no content. |
| `That took too long. Try again in a moment.` | The call took too long. |
| `The AI isn't available right now. Try again in a moment.` | The service is unavailable. |
| `Give the asset a name.` | A prompt-made asset needs a `Name`. |
| `Describe what the asset looks like.` | A prompt-made asset needs `What it looks like`. |
| `That name is too long — shorten it and try again.` | The prompt-made asset's name is too long. |
| `The image could not be added.` | Any other upload failure. |
| `The asset could not be created.` | Any other creation failure. |
| `Now in scenes 2, 3.` | `Place with AI` result: the asset was placed in those scenes. |
| `Not placed in any scene.` | `Place with AI` result: the model placed it nowhere. |
| `Its details were filled in from its image.` | Added to the `Place with AI` result when the service described the asset on the way. |

### Character Node

Each cast card shows the character's reference image, its name, badges — `narrator`, `global` for a library character, and the type (`person` / `animal` / `object`) — and its description. Click the image to open the full-screen viewer, subtitled `Character reference`.

A card whose reference image is being generated shows an active state; a new character with no image yet shows the card without artwork until its first generation run.

For project characters, an `Outfit` strip sits under the description: one chip per project asset the character wears, ending in an `Add outfit` / `Edit outfit` button. It appears once the project has an asset base.

**Actions**

- `Add outfit` / `Edit outfit` — changes which project assets the character wears (see "Dress a Scene or a Character with Assets").
- `Edit` — opens the character editor (see "Edit Character").
- `Library` — saves a copy, image included, to your character library, and reads `Saved` briefly afterwards. Disabled until the character has an image (`Generate the character image first`).
- Delete — removes the character from the project after a confirmation (`Remove character`). The confirmation names the affected scenes.
- `Project variant` — shown on a **global** (library) character instead of `Edit`, `Library`, and Delete: `Give this project its own editable copy of the character. The library entry stays as it is.` (see "Project Variant of a Library Character").

The action row is hidden while the project is generating.

A removed character leaves the script and the cast of every scene it was in. The narrator cannot be removed this way, and a library character leaves only this project. When the character was cast in any scene, the app then offers to rewrite those scenes' text without them (see "Rewrite Scenes After a Delete").

> **Warning:** Removing a character deletes its reference image and the generated image and video of every scene it was in, because they were drawn with it. Narration and caption timings are kept.

Under the last card of the cast column hangs a dashed `Add character` button (`Add a character to the script`); when the script has no characters yet it is a card of its own. It is disabled while a task runs (`Wait for the running task to finish`). See "Add a Character to a Project".

### Image Node

Shows the generated scene image.

**Actions**

- Preview fullscreen — opens the image in the fullscreen viewer.
- Retry loading — loads the image again.
- `Delete image` — `Deletes the scene image, raw clip, and final video. Use Resume Generation when you want to rebuild them.`

> **Warning:** Deleting a scene image means the dependent video assets must be regenerated.

### Audio Node

Shows the scene's available audio tracks.

**Actions**

- Play/pause — plays or pauses the track.
- Seek — jumps to a point in the track.
- Retry loading — loads the audio again.
- `Delete narration` / `Delete audio` — `Deletes narration, generated audio, raw clip, and final video. The scene image is kept. Use Resume Generation when you want to rebuild them.`

Regenerating audio can affect later video stages, because video timing depends on audio. For cloud-rendered scenes the rule is forgiving:

- If the new narration (plus the voice delay and tail) still fits inside the rendered clip, the clip is **kept**. The scene plays longer or shorter at the next stitch, with no re-render.
- Only when the new narration outgrows the clip is the clip deleted, with a warning, so the scene can be re-rendered at the right length.
- Captions' word timings and the final video are always refreshed after an audio change.

### Video Node

Shows a generated scene video clip. When captions are on, each scene has two video boxes: `raw clip` and `captioned clip`. In a `3D Animation` short the first is headed `animation` (`edit` in an Edit), and it has `Adjust` and `Redo` under it instead of `Delete video` (see "Choosing a Format: Video, 3D Animation or Edit" and "Edit").

When the scene keeps earlier versions, a small dark pill sits in the top-left corner of the raw clip with a history icon and their number; hover it to read `N previous versions`. Click it to open them (see "Earlier Versions of a Scene").

**Actions**

- Play/pause — plays or pauses the clip.
- Seek — jumps to a point in the clip.
- Fullscreen preview — opens the clip in the fullscreen viewer.
- Narration mute toggle (`Narration on — click to mute` / `Narration off — click to unmute`) — lets you hear the clip's own soundtrack alone.
- `Delete video` (raw clips only) — `Deletes scene video clips and final video.` Asks first (see below).
- `Cancel` — shown on a captioned clip while its caption burn is running.
- `Remove from queue` — shown while the clip is queued (see below).
- Thumbs up / thumbs down — rates the clip. A dislike can include an optional preset reason or custom comment; select the active rating again to clear it.

#### Queued Clips

While a clip is waiting in a local, rented, or Aificient Cloud render queue, the node's header shows `In line · N` with a clock icon instead of its normal status icon, in the GPU's colour (sky blue for Aificient Cloud). N is the clip's place in that line, 1 being next; the tooltip says it in words (`Queued — next in line`, `Queued — 2nd in line`). On Aificient Cloud the place counts only this project's clips. Once rendering starts, it switches to the normal active/progress state.

A queued clip carries a `Remove from queue` button (`Removing...` while it works). Its tooltip depends on the queue:

- GPU queue: `Takes this scene's clip out of the GPU's render queue. The other scenes keep rendering.`
- Aificient Cloud: `Takes this scene's clip out of the Aificient Cloud render queue, refunding it. The other scenes keep rendering.`

The button is not offered once the clip is rendering. A removed scene is rendered again by `Resume Generation`, which can run beside the live queue (see "Resume Generation").

#### Deleting a Clip

`Delete video` asks first: `Delete this video?` (subtitle `Scene N`) — `The video is deleted and the next Resume Generation renders it again. The old one is kept in its earlier versions, so you can bring it back.` and `Rendering it again costs credits again.` — with `Cancel` / `Delete video`.

> **Warning:** Deleting a scene video means the final video must be regenerated.

> **Note:** Despite the dialog's wording, the deleted clip (with the picture it was made from) is kept among the scene's earlier versions, so you can bring it back from there (see "Earlier Versions of a Scene").

#### Previewing a Cloud-Rendered Scene

For cloud-rendered scenes, pressing play previews the clip and its narration **together**: the voice enters after the configured voice delay, the clip's own soundtrack plays underneath at the project's `SFX volume`, and playback stops where the final video will cut the scene. What you hear, and where it ends, is what the stitched video keeps.

#### Earlier Versions of a Scene

A Shorts scene keeps its last 10 versions. A version is the scene's clip with what it was made from: in a `Video` short, its clip and its picture; in a `3D Animation` short, its animation. A version is kept whenever the scene's picture or clip is deleted or replaced: `Delete image`, `Delete video`, an edit that sends the scene back to be made again (its description, its assets, its cast), a new render over the old clip, or an animation adjusted, redone or filmed again. Nothing is kept when new narration no longer fits the clip, or when the scene itself is deleted.

To see them, click the dark pill in the top-left corner of the scene's raw clip (a history icon and a number; hover it for `N previous versions`). The `Earlier versions` dialog opens, subtitled `Scene N · <title>`: `Using an earlier version swaps it with the current one, which stays in this list. The last 10 are kept.`

- The first tile is what is on show now, marked on its picture. Every tile is numbered by when it was made (`Version 1` is the oldest), with its age (`just now`, `12 min ago`, `3 h ago`, `yesterday`…) and, in a `Video` short, what it holds (`Clip · Picture`). With nothing on show the first tile reads `Nothing on show`.
- Click a tile's picture to play it.
- `Use this one` (`Put this version on show; what is on show now is kept in this list`) swaps it with the current one and closes the dialog.
- The trash button (`Delete this version`) asks again: `Delete for good` or `Keep`.

Using an earlier version also removes the scene's finished cut and the final video: rebuild them with `Resume Generation` (or `Stitch Final Video`).

> **Note:** You cannot swap versions while the scene is being made (`This scene is being made right now. Its earlier versions can be used again once it is done.`). An animation goes back only onto the narration it was made for, and a video clip only when it is still long enough for the scene's narration.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This scene is being made right now. Its earlier versions can be used again once it is done.` | A run or a change is working on this scene. |
| `Wait for the current generation to finish first.` | A generation is running on the project. |
| `This version was animated to another narration of the scene, so it would not match the voice now. Make the scene again instead.` | The scene's narration changed since that animation was made. |
| `This version's clip is shorter than the scene's narration now. Render the scene again instead.` | The narration grew past that clip's length. |
| `This scene is rendering. Wait for it to finish.` | The scene is being rendered. |
| `That version is no longer there.` | It was deleted meanwhile, for example from another device. |
| `Could not restore that version.` / `Could not delete that version.` | Any other failure. |
| `No earlier versions left.` | You deleted every earlier version. |

### Stitch Node

Shows the final video stitching status. The stitch runs locally in the desktop app (no GPU needed) as soon as every scene clip is ready; on the **web** it runs on Aificient Cloud instead.

**Actions**

- `Stitch Final Video` — the action at the bottom of the right sidebar when every required scene clip is ready but the final video is missing. Starts the local stitch without choosing a GPU.

#### What the Stitch Does

- Downloads the clips and, for cloud-rendered scenes, their narration tracks.
- Mixes each narration over its clip's own soundtrack; the model's ambience dips under the voice, scaled by the project's `SFX volume`.
- Trims each narrated scene to end a beat after its voice finishes. The rendered clip is an oversized canvas; the narration decides the scene's real length.
- Joins the scenes with the transition you set for each cut, or the project's crossfade where you set none (see "Scene Transitions").
- Writes the provenance watermark and uploads the final video to your project.
- In a Short or a UGC ad with music, lays the music over the new final video (see "Music Node"). This runs on Aificient's servers, takes seconds, and leaves the picture untouched. If it fails, the stitch still counts: the video is kept without its music, and the `Music` node offers to mix it in again.

#### Steps Shown While It Runs

1. Downloading scene videos (`Downloading scene video N/M`) and, for cloud-rendered scenes, their narration (`Downloading narration N/M`).
2. Analyzing scene videos.
3. Stitching scene videos, with live progress.
4. Joining scene videos.
5. Writing the provenance watermark.
6. Uploading the final video, with real upload progress.
7. Mixing the music (`Mixing the music`), when the project has music. On the web the cloud stitch does this as part of the same job.

Scenes are normalised two at a time into segments and the crossfades are encoded separately, so a long project needs about 2.8 GB of memory at the peak for thirty 1080p scenes. The final file goes straight to storage; the upload cap is 1 GB.

#### States

| State | Meaning |
| --- | --- |
| Queued | Waiting for another local stitch to finish, or preparing to start. The node shows `Queued` with `Waiting for another render to finish` until it is its turn. |
| Waiting | Waiting to start. |
| Running | The stitch is in progress. |
| Completed | The final video is stitched and uploaded. |
| Error | The stitch failed. |
| Skipped | The stitch did not run. |

#### The Local Queue

Only one local job runs at a time; stitches and caption burns share the queue. If several projects finish rendering around the same time, their stitches queue up and run one after another. Cancelling a generation also removes its stitch from the queue.

Local stitching needs a working internet connection to download the clips and upload the result, plus temporary free disk space. Temporary files are cleaned up after the stitch finishes.

> **Cost:** On the web the stitch runs on Aificient Cloud (`Stitching on Aificient Cloud · <elapsed>`) at 0.1 credits per stitch. The server applies its own limit on scenes per stitch and shows its own message if a project exceeds it.

### Transition Node

With two or more scenes, a column of join nodes sits between the last video column and the Stitch node, one per cut. Each is headed `Scene N-1 → N` and has one row: the transition's icon, its name (`Cut`, `Crossfade`, `Wipe`…), its length (`instant` for a cut, or for example `0.4s`) and an arrow.

In a `3D Animation` short the node also has a two-way switch, `Transition` | `Seamless` (see "Seamless Joins in an Animated Short"). An Edit has none: its scenes always cut.

**Actions**

- Click the row (`Change how scene N comes in after scene N-1`) — opens the transition picker. Locked while a generation is running (`Wait for the generation to finish to change the join`).

> **Note:** Changing a transition deletes only the final video — see "Scene Transitions".

### Music Node

Every Short (`Video` and `3D Animation`) and every UGC ad, crazy hooks included, has a `Music` node between the `Stitch` node and the `Output` node. Music goes over the finished video: you lay stretches of songs, called clips, on the parts of the video that should have music, and the gaps between them stay silent. A poster has no music node; its clip makes its own sound. A Faceless film has its own music, chapter by chapter (see "Music" in "Faceless Films").

The node's first line is `No music yet`, or how many clips there are and how much of the video they cover, for example `2 clips · 24 s`. The line under it says where the music stands:

| Status | What it means |
| --- | --- |
| `Once the video is stitched` | There is no final video yet. Music can only be placed on a stitched video. Music the assistant already laid waits and goes in with the first stitch. |
| `Mixed in after the stitch` | A stitch is running. The music goes into the new video when it ends. |
| `Add songs to parts of the video` | The video is stitched and has no music. |
| `Mixing into the video…` | Your last save is being mixed into the final video. |
| `In the final video` | The final video plays the music as you left it. |
| `Not mixed into the video yet` (amber), with `Mix in` | The music is saved, but the final video doesn't have it yet. Click `Mix in`. |
| A red reason, with `Retry` | The last mix failed, for example `The music couldn't be mixed into the video. Try again.` The same message appears in the error toast. Click `Retry` (`Mix the music into the video again`). |

**Actions**

- `Add music` (`Edit music` once there are clips) opens the music editor. Its tooltip reads `Place songs on parts of the video`. It is greyed out until the video is stitched (`Stitch the video first`).

> **Note:** Stitching the video again, for example after you change a transition, captions or a scene, lays the same music over the new video by itself. If the new video is shorter, clips past its end are cut there.

#### The Music Editor

The editor opens over the board with the title `Music` and a status beside it:

| Status | What it means |
| --- | --- |
| `No music yet` | No clips. |
| `Not saved` | You changed the clips since the last save. |
| `In the video` | The final video has these clips. |
| `Not mixed into the video yet` | The clips are saved but not in the final video yet. |
| `Saving…` | Your save is on its way. |
| `Mixing your last save into the video…` | An earlier save is still being mixed in. You can keep editing; you can save again once it is in. |
| `Adding TikTok sound…` | A TikTok sound is being saved to `My music`. |
| `Stitch the video first` | There is no stitched video to put music on. |

The window has four parts:

- **The bar at the top:** `Undo (⌘Z)` and `Redo (⇧⌘Z)` (Ctrl+Z and Ctrl+Shift+Z on Windows), the main button (`Save to the video`, or `Mix into the video` when nothing changed but the music isn't in the video yet), `Fill the window` / `Back to its size`, and `Close`. Double-click the bar to fill the window or bring it back. Drag the editor's sides, bottom or bottom corners to resize it; it stays centred and remembers its size next time.
- **The video:** your stitched video, without its music, with the music played over it as it will sound (`Loading the video` while it loads). Click the video to play or pause. Under it: the time (`<m:ss.t> / <length>`), `Back to the start`, `Play` / `Pause` (`Play / pause (Space)`), the music's mute button (`Hear the video without the music` / `Play the music`), `Zoom out`, `Zoom in`, and a keyboard icon whose tooltip lists the gestures.
- **The songs panel on the right:** two tabs, `My music` and `Library` (see "My Music" and "The Library (TikTok Sounds)").
- **The timeline at the bottom:** a ruler, the video as a strip of frames (`The video`), and the music lane (`The music`). An empty lane reads `Drag a song here, or press + on one`. Drag the ruler or the playhead's handle (`Drag to scrub`) to move through the video; click the lane to move the playhead and deselect the clip. Zoom goes up to 12×.

In a phone browser or a narrow window the songs panel sits under the video, and the editor can't be resized.

#### Placing a Song

- Press a song's `+` (`Add at the playhead`) to lay it at the playhead, or drag the song onto the music lane where you want it.
- The clip plays the song from its beginning, as much of it as fits before the next clip or the video's end, and fades out over its last 1.5 seconds (less on a very short clip).
- If the playhead is on another clip, the song goes to the next free stretch after it. With no room left after that point: `There's no room on the video there. Shorten or remove a clip first.`
- Clips never overlap and a song never loops: when it ends, the video is silent until the next clip. To keep music going, lay the same song (or another) again after it.

#### Editing a Clip

On the lane, a clip shows its song's waveform under a line that is its level. As in a desktop video editor:

| Gesture | What it does |
| --- | --- |
| Drag the clip | Moves it along the video, between its neighbours. |
| Alt-drag the clip (Option on a Mac) | Slides the song inside the clip, to choose which part plays (`From <m:ss.t> of the song`). |
| Drag a side | Makes the clip shorter or longer (`<n.n> s`), within its song. |
| Drag a small square at a top corner | Fades in or out (`Fade in · drag right, double-click to remove`, `Fade out · drag left, double-click to remove`). |
| Drag the level line up or down | Changes the clip's volume (`Volume <n> dB · drag up or down, double-click for 0 dB`). Hold Shift for fine steps. |

Edges snap to the playhead, to the other clips and to the video's ends. Every drag is one step to undo.

Click a clip to select it. A bar opens above the timeline:

- The song's name and where the clip plays on the video (`<m:ss.t> – <m:ss.t>`). A song that was deleted shows `Missing song`.
- `Split` (`Split at the playhead (S)`) cuts the clip in two at the playhead; the first half keeps the fade-in, the second the fade-out.
- The bin (`Remove the clip (Delete)`).
- The whole song's waveform with the part the clip plays framed. Drag the frame to choose another part (`Drag to choose the part of the song this clip plays`; `The clip plays the whole song` when there is no other part). The time beside it is where in the song the clip starts.
- `Volume`, from −24 dB to +8 dB (`0 dB` is the normal level), and `Fade in` / `Fade out`, from 0 to 10 seconds. Double-click a slider to reset it.

Before mixing, every song is brought to the same loudness, well under the voices; a clip's volume is your change on top of that. In the final video the music also dips by itself while the video speaks. The editor's preview does not do that dip, so music can sound a little louder there than in the final video.

#### Keyboard Shortcuts

| Key | What it does |
| --- | --- |
| `Space` | Play or pause |
| `S` | Split the selected clip (or the one under the playhead) at the playhead |
| `Delete` / `Backspace` | Remove the selected clip |
| `⌘Z` / `Ctrl+Z` | Undo |
| `⇧⌘Z` / `Ctrl+Shift+Z` | Redo |
| `Esc` | Close the editor |

#### Saving and Mixing Into the Video

Nothing reaches the video until you click `Save to the video`. The editor closes as soon as your clips are saved, which takes a moment, and the mixing goes on by itself: the `Music` node reads `Mixing into the video…`, then `In the final video`. Mixing takes seconds, runs on Aificient's servers on the desktop and the web alike, and is free. It goes on if you close the project or the app reloads.

- The picture is not encoded again: only the sound is mixed.
- The video without music is kept beside the final one, so you can change or remove the music at any time. Remove every clip and save to get the video back exactly as it was stitched.
- Wait for `In the final video` before you download or publish: until then the final video has the music of your previous save.

If you close the editor with unsaved changes, `Leave without saving?` asks first (`The music you changed isn't on the video yet. Save it to mix it in.`): `Keep editing` or `Discard changes`.

#### My Music

`My music` holds your own songs: every song you compose with AI, every file you import, and every TikTok sound you save. They belong to your account, so they are there in every Short and UGC ad you make, on every device. The tab opens with two tiles:

| Tile | What it does |
| --- | --- |
| `Create with AI` (`<price> cr a song`, for example `0.7 cr a song`) | Opens the composer (see "Composing a Song With AI"). |
| `Import` (`MP3, WAV, M4A`) | Picks an audio file from your computer (MP3, M4A, AAC, WAV, FLAC, Ogg or AIFF), up to 60 MB and 15 minutes. Free. Its tooltip reads `Upload only music you made or have the rights to use`. While it reads the file the tile says `Reading the file…` and the list shows `Importing <file name>…`. The song is named after the file. |

Under them, `Your songs` with their count, newest first, and `Search your songs`, which finds a song by its name or by the words it was composed from (capitals and accents don't matter). Each row has:

- a play button (`Listen to <song>`, then `Stop`)
- the song's name, and a line with its length and where it came from: `Composed with AI` or `AI · <its description>`, `Your file`, or `From TikTok`
- on hover, `Rename` (up to 80 characters; `Save the name` or `Cancel`) and `Delete` (`Delete from My music`)
- `+` (`Add at the playhead`)

A song that one of your videos plays can't be deleted: the bin is greyed out with `On this video: take it off first` or `On <n> of your videos: take it off first`. Remove its clips, save, and delete it then. Deleting is immediate and can't be undone.

With no songs: `No songs yet` — `Create one with AI or import your own. They stay here for all your videos.` A search that finds nothing: `No songs match` — `Try other words.`

Your songs, and the copy of the video kept without music, use your account's storage (see "Storage"). An account holds up to 500 songs.

#### Composing a Song With AI

Click `Create with AI`. The composer has two tabs:

**`From my video`** — AI reads your video's script and writes the description of the music for you, and a name for the song.

1. Click `Write it for me` (`· <n> cr`, about 0.1 credits). It shows `Reading your video…` while it reads: in a Short, the title, the look and each scene's narration and picture; in an ad, the product, the offer, the lines, the on-screen texts and each scene's action.
2. Read what it wrote, under `Written by AI from your video`: the song's name, then its description (genre, tempo, instruments, how it moves).
3. Keep it, or click `Rewrite` (`Have AI write it again`, about 0.1 credits each time) for a different take, or `Edit` (`Change it before composing`), which moves the text to `My own idea` so you can change it.
4. Click `Compose`.

What it wrote stays in the composer for that video while the app is open, so reopening the editor doesn't charge you again.

**`My own idea`** — describe the music yourself in up to 400 characters (`The mood, the instruments, the pace.`), then click `Compose` (or press Ctrl+Enter / ⌘Enter). The song is named after the first words of your description.

`Compose` shows its price (`· <n> cr`, 0.7 credits) and reads `Composing, about a minute` while it works; the tile reads `Composing…` and the list `Composing your song…`. The new song appears at the top of `Your songs`, highlighted. It is **not** laid on the video by itself: press its `+` or drag it onto the lane.

Every song is:

- **instrumental**: no singing, no lyrics, no voice, whatever you describe;
- made for this video: a little longer than it (at least 45 seconds, at most 3 minutes), so you can choose the part you like. Under voices it is made as a supporting bed with no busy melody; in a silent ad, where nobody speaks, it is made to carry the video with a clear melody;
- yours to use in any video, here or anywhere else. It is made for you and isn't registered with any content-ID system, so it doesn't bring copyright claims.

Describe the sound, not an artist or a song: a description that names one is refused (`That description can't be used. Describe the sound instead of naming an artist or a song.`).

#### The Library (TikTok Sounds)

The `Library` tab plays sounds from TikTok's catalogue. It opens on recommended sounds right under the search box; type in `Search sounds` to look for a song or an artist (`Search results` with their count). Each row has the sound's cover on its play button (`Listen to <sound>`), its name and length, and `+`.

- `+` (`Save to My music and add at the playhead`) saves a copy of the sound to `My music`, free, and lays it at the playhead. You can also drag a sound onto the lane. Once saved, the row shows `In My music` and its `+` reads `Add at the playhead`; in `My music` the song reads `From TikTok`.
- Some sounds can only be listened to: their `+` is greyed out (`Preview only`). Their owners don't allow downloads.
- A sound that can't be played shows `Preview unavailable`.
- `Load more` brings the next results.

If TikTok doesn't answer: `TikTok isn't answering` — `Its sounds can't be loaded right now.` with `Retry`. With nothing found: `No sounds found` — `Try another song or artist.` With no recommendations: `Nothing recommended yet` — `Search for a song or an artist.`

#### Music Limits

| What | Limit |
| --- | --- |
| Clips on one video | 60 |
| Shortest clip | 0.25 s |
| A clip's volume | −24 dB to +8 dB |
| A fade | 0 to 10 s (both fades together no longer than the clip) |
| A file you import | Audio up to 60 MB and 15 minutes |
| A description you write | 400 characters |
| A song's name | 80 characters |
| A composed song | About the video's length plus 15 s, between 45 s and 3 minutes; always instrumental |
| Songs in `My music` | 500 per account |

> **Cost:** Composing a song costs 0.7 credits. Having AI write its description from your video (`Write it for me`, `Rewrite`) costs about 0.1 credits each time, by what it reads. Importing a file, saving a TikTok sound, laying, editing and mixing music are free.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `There's no room on the video there. Shorten or remove a clip first.` | The video has no free stretch after that point, or it already holds 60 clips. |
| `That file is over 60 MB.` | Import a smaller file. |
| `That song is too long. Choose one under 15 minutes.` | Import a shorter file. |
| `That file has no music we can read.` | The file has no sound the app can read. Use an MP3, M4A, WAV or similar. |
| `The file couldn't be used.` | The import failed. Try again or use another file. |
| `Your music is full. Delete a song you don't use to make room.` | `My music` holds 500 songs. Delete some. |
| `That song is on one of your videos. Take it off first.` | Remove its clips from the videos that play it, save, then delete it. |
| `That song is no longer there.` | The song was deleted. Pick another. |
| `The song couldn't be renamed.` / `The song couldn't be deleted.` | Try again. |
| `Your music couldn't be loaded.` | `My music` didn't load. Close the editor and open it again. |
| `That description can't be used. Describe the sound instead of naming an artist or a song.` | Describe the genre, mood, tempo and instruments instead. |
| `The song couldn't be composed. Try again.` / `The song couldn't be composed.` | Composing failed. Try again. |
| `Making music isn't available right now.` | Composing (or reading files) isn't available on the server at the moment. Try later. |
| `This video has no script to read yet.` | `Write it for me` needs the script. Use `My own idea`. |
| `AI couldn't describe the music for this video. Try again.` / `The music couldn't be written from the script.` | Try again, or describe it yourself. |
| `This sound couldn't be imported.` | Saving the TikTok sound failed. Try again. |
| `TikTok imports are busy. Try again in a few seconds.` | Many sounds are being saved at once. Wait a few seconds. |
| `This link expired. Reopen the TikTok library and try again.` | The search results are more than 30 minutes old. Search again. |
| `TikTok couldn't deliver this sound. Try another track.` | TikTok didn't send the file. Pick another sound. |
| `Stitch the video first.` | There is no stitched video to mix the music into. |
| `The music couldn't be saved.` | Your clips weren't saved. Try again. |
| `The music couldn't be mixed into the video. Try again.` | The clips are saved but the final video doesn't have them. Click `Retry` on the `Music` node. |
| `Your music is saved. It goes into the video once mixing is back.` | Mixing is unavailable on the server for now. The music is kept; click `Mix in` on the node later. |
| `The music is still being mixed into the video. Try again in a moment.` | Wait for the current mix to finish. |
| `You've used up all the credits on your current plan. Upgrade to keep generating — you'll get more credits instantly.` | Not enough credits to compose or write a description. |

### AIFICIENT IOS APP: The Music Tab

Shorts (video, animated and Edit) and UGC ads have a `Music` tab; posters and Faceless films don't. Music works as in "Music Node" above: songs laid over the joined video, instrumental, mixed in when you save. The iOS screens differ:

**The stage.** The finished video plays at the top (tap it to play). Without a joined video the tab reads `Stitch the video first` and `The music is set over the finished video: you hear it on the picture as you place it, and it's mixed in when you save.` Under the video: the time (`m:ss / m:ss`), play, `Undo`, `Redo`, and the speaker (`Hear the video without its music` / `Play the music`).

**The lane.** Your songs sit on a lane under the video (`No music yet`: `Choose a song below: it plays from the start of the video.`).
- Tap a song to select it and open its sheet (`Tap a song for its volume, fades and part.`).
- Drag the selected song to move it, or its ends to trim it (`Drag the chosen song to move it, or its ends to trim it.`).
- There is no playhead: `+` on a song lays it after the last song, or in the first free stretch. Up to 60 songs per video.

**`My music`** keeps your songs for all your videos.
- `Create with AI` (`X cr a song`, `Instrumental, by AI`) and `Import` (`MP3, WAV, M4A`, under 60 MB and 15 minutes).
- A row shows play, the name, and `2:31 · AI · <description>` or `Your file`. A ✓ means it's on this video; `+` adds it.
- Long-press a song for `Rename` or `Delete from my music` (`Delete this song?` — `It goes from your music for good.`). A song on a video can't be deleted.
- A new song goes to the top. If the video has no music yet, it's laid on the video by itself.
- Empty: `No songs yet.` / `Create one with AI or upload your own. They stay here for all your videos.`

**`Library`** holds TikTok sounds: `Search songs or artists`, rows `<artist> · m:ss` or `Preview only`, `+` to save a sound to `My music` and lay it on the video, and `Load more`.

**`Create with AI`** opens `New song`:
- **`From my video`** (`AI describes the music from your video. You read it, then compose.`): tap `Write it for me · X cr` (`Reading your video…`). The text is marked `Written by AI from your video`; tap `Rewrite` for another, or `Edit` to change it.
- **`My own idea`**: describe the mood, the instruments and the pace (up to 400 characters). Songs are always `Instrumental`.
- Then `Compose · X cr` (`Composing your song. It takes about a minute.`).

**A song's sheet:**
- The name and `On the video m:ss – m:ss · N s`.
- `Part of the song`: drag the waveform to pick the part (`Whole song` from the start). Buttons go back to the start, play the part, and switch `With voice` / `Music only`.
- `Volume`: `Default`, or −24 to +8 dB, with `Quieter` / `Louder` and `Reset`.
- `Fade in` (`Starts at once` / `Comes in slowly`) and `Fade out` (`Stops at once` / `Goes out slowly`; 1.5 s by default), each `Off` up to 5 s.
- `Remove from the video`.

**Saving.** The foot bar holds `Discard` and `Save to the video`; changes stay while you visit other tabs. `Mixing into the video` then shows on the tab and the tab bar, and goes on if you leave. With a mix pending, the button reads `Mix into the video`.

`Edit with AI` can also list, compose, add and remove music.

#### Messages You May See

Most messages are those of "Music Node". If a mix fails, tap `Mix into the video`. Without enough credits to write or compose a song, the plans screen opens. Also:

| Message | What to do |
|---|---|
| `The video couldn't be played. Open the Music tab again.` | Reopen the tab. |
| `The video has no room for more music. Shorten or remove a song first.` | Trim or remove a song. |
| `That file couldn't be read.` / `That file is over 60 MB. Choose a shorter song or a smaller file.` | Use an MP3, WAV or M4A under 60 MB. |
| `That sound is no longer offered. Search again and add it.` / `This sound couldn't be imported. Try another.` | Search again, or pick another sound. |
| `Search with fewer words.` / `No sounds found. Try another song or artist.` | Change the search. |
| `TikTok sounds are unavailable right now.` | Try again later. |
| `Your music didn't load.` · `Check your connection and open the tab again.` | Check your connection. |
| `Music isn't on Aificient's servers yet. It comes with the next update.` | Wait for the update. |


### Output Node

Shows the final video when available. When the project has no poster image (the first scene image was deleted, or a UGC ad, which has none), the node previews the video's first frame instead.

**Actions**

- Play — plays the final video.
- Seek — jumps to a point in the video.
- Fullscreen — opens the video in the fullscreen viewer.
- Download — saves the final video.
- Thumbs up / thumbs down — rates the final video, optionally adding a reason when you dislike it.

> **Note:** In a Short or a UGC ad, the final video plays and downloads with its music once the `Music` node reads `In the final video` (see "Music Node").

## 16. Fullscreen Media Viewer

> **Platform:** AIFICIENT DESKTOP only. In the AIFICIENT IOS APP, the full-screen button on a scene's stage opens the viewer, with a share button (see "AIFICIENT IOS APP: A Video Short's Scene Page", section 18).

Images and videos can open in fullscreen, from the canvas nodes, from a character card's reference image, and from the asset detail modal.

One bar at the top-left holds the icon, the title and subtitle, and the actions; it stays on screen while the viewer is open:

- `Download`.
- `Share`.
- `Close`.

> **Note:** If sharing is not available on your system, the app falls back to copying or opening the media link.

## 17. Right Scene Sidebar

> **Platform:** AIFICIENT DESKTOP only. In the AIFICIENT IOS APP the project's tabs (`Scenes`, `Cast` or `Kit`, `Assets`, `Music`, `Settings`) do this job (see section 18).

The right sidebar appears when a project is selected. For a History project it has three tabs: `Schema`, `Assets`, and `Settings`.

A poster project uses the same column with a `Plan` tab in place of `Schema` and a much smaller `Settings` form — see "AIFICIENT DESKTOP: The Poster Sidebar". A UGC ad has `Scenes`, `Assets`, and `Settings` tabs of its own — see "AIFICIENT DESKTOP: The UGC Sidebar".

### Schema Tab

The `Schema` tab is a project outline. It shows:

- Project, characters, scenes, and the final video. Clicking an item focuses the related node on the canvas.
- Scene rows: the scene's number and title, its duration (`≈` while it is only an estimate), and how many of its steps are ready, for example `2/3` (image, audio, video) or `1/2` in a `3D Animation` short or an `Edit` (voice, animation or edit).
- In a `3D Animation` short, a `Film assets` row before the scenes: `Not yet`, `Building`, `Ready`, or `Not needed` for a one-scene short.
- In an `Edit`, an `Assets` row instead: `Not yet`, `Finding` or `Ready`.
- The `Final Video` row: `Missing`, `Stitching`, `Ready`, or `Failed`.
- A scene whose clip is queued on Aificient Cloud is drawn as waiting, with a dashed, pulsing border.
- A scene whose clip is rendering on Aificient Cloud gets the same sky-blue glow as a scene this computer is generating.

### Assets Tab

The `Assets` tab groups generated files. Common groups:

- Scene images.
- Character images.
- Narration.
- Sound effects.
- Generated audio.
- Raw clips.
- Final video.
- Project assets (each labelled `Project asset`).
- Metadata.

From each entry you can focus the related node or download the asset.

### Settings Tab

The `Settings` tab controls project-specific video settings, in five sections: `Format`, `Model` (`Animation` in a `3D Animation` short, `Edit` in an Edit), `Narrator`, `Audio`, and `Captions` (none in an Edit, whose words are part of the picture).

| Setting | What it does |
| --- | --- |
| Aspect ratio | `Vertical 9:16` or `Widescreen 16:9`. |
| Resolution | `1080p` or `720p`. Not shown in a `3D Animation` short. |
| Quality | `Model` > `Quality`: `Lite` or `Pro`. |
| `Animation` > `Quality` (3D Animation only) | `Low`, `Medium` or `Max`. Saved as soon as you pick it; the line under it says what the level is, how long a scene takes and what it costs. It applies to scenes animated from then on. |
| `Animation` > `Title font` (3D Animation only) | The font of the big words and numbers in every scene. Changing it once scenes are animated asks first, with a price (see "Choosing a Format: Video, 3D Animation or Edit"). |
| `Animation` > `Change the whole film` (3D Animation, two scenes or more) | Opens the dialog that changes something every scene shares, with its price under the button. |
| `Narrator` | The narrator's voice, with a preview and `Change`. It is saved after its own confirmation, not with `Apply changes`, and records the narration again (see "Changing the Voice"). |
| Speech pace | How fast the narration is spoken. |
| Voice delay and scene tail | How long the voice waits before it enters a scene, and how long the scene runs on after it ends. |
| SFX volume | How loud the video model's own soundtrack (ambience and effects) plays under your narration, in the preview and in the final stitch. Default 20%. |
| Transition duration | The length of the project's default crossfade, used at every cut that has no transition of its own (see "Scene Transitions"). |
| `Burn-in captions` | Whether captions are burned into this project's videos. |
| Caption position, font, size, and colors | The caption style, with a live `Preview` (its sample words are in the script's own language and script) and a `Reset` that returns the style to your preset. |
| `Font` | Offers only the fonts that can write the project's language — the ones made for its script first, then the Latin display fonts that also cover it — each drawn in its own face. |

If the stored font cannot write the language, the picker shows the font that will really be used and notes `<Font> has no <Language> characters, so captions use <Font>.` (see "Caption Fonts" under "Global Settings").

The sticky footer has `Discard changes` and a primary button that reads `No changes to apply`, `Apply changes`, `Applying`, then `Applied`.

> **Note:** Apply settings before rendering video. While there are unsaved changes the `Resume Generation` menu shows `Generation changes pending to be saved!` and its render action is blocked.
## 18. Editing and Regeneration

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The canvas and sidebar steps are AIFICIENT DESKTOP; the iOS project page, scene page and animated Shorts are under "AIFICIENT IOS APP: Video Shorts", "AIFICIENT IOS APP: A Video Short's Scene Page" and "AIFICIENT IOS APP: 3D Animated Shorts and Edits".

Aificient Studio lets you change individual parts of a project without starting from scratch. Some edits are manual, some are AI-assisted, and some trigger regeneration because later assets depend on the edited part. This section covers editing from the canvas after generation.

To edit the concept before generation (title, characters, scenes, scripts), continue from the creation chat to render settings and use the `Edit` button in the right-side `Script` panel (see "Reviewing and Editing the Generated Concept").

Three words come up throughout:

- **Manual edit** — you type the replacement yourself.
- **AI edit** — you describe the change you want and the app rewrites that component.
- **Regeneration** — the app recreates missing or invalidated assets and keeps completed assets that are still valid.

### Rewrite Scene Text

**Use it when:** a scene's text needs different wording. Editable fields are Description, Character reference, and Script; each can be rewritten manually or with AI.

**Steps**

1. Click the scene text node on the canvas.
2. Choose manual edit or AI rewrite.
3. Enter the replacement text or the rewrite instruction.
4. Confirm the change.
5. Regenerate the affected assets when prompted.

**What regenerates:** rewriting a field removes the generated assets that depend on it, so the project stays consistent.

- Description — usually a new image and video.
- Script — usually new narration and video.
- Character reference — usually new visuals.

### Add a Character to a Project

**Use it when:** the story needs someone who was not there at the start — a rival who appears halfway through, a mascot, a narrator's sidekick. You can add a character at any point after the project exists.

**Steps**

1. Click `Add character` under the last cast card (or the `Add character` card when the script has no cast yet). A modal titled `Add character` with the project name opens.
2. Pick one of the three tabs and fill it in (see the table below).
3. Click the tab's button. A summary card confirms the addition, with `Close` and `Regenerate images + audio`.
4. To see the character before placing them, click `Regenerate images + audio` there, or later use `Resume Generation > Images + Audio only`. The sidebar button stays active for an uncast character with no image even when the project's final video is already done, and the card shows the generation progress.
5. Cast them from the `Cast` strip of the scenes they belong in (see "Change a Scene's Cast").

| Tab | What you fill in | Button |
| --- | --- | --- |
| `Manual` | `Name`, `Gender` (None, Female or Male), `Type` (Person, Animal or Object), a `Humanized` checkbox, and a `Description` (`A stable visual identity the image model can repeat: age, build, face, hair, wardrobe and colors, distinguishing marks`). Below it, `Reference images (optional, up to 3)` — PNG or JPEG photos of the character or of what they wear | `Add character` |
| `AI` | A single `Prompt` (`Who should join the story? e.g. a rival chemist in her fifties: sharp grey suit, silver bob, rimless glasses`) plus the same reference-image strip. The model reads the whole script for context and writes the character | `Write & add` |
| `Library` | `Your library`: pick one of your library characters (ones already in the script are hidden). It arrives as a **global** character with its library image | Pick the character |

**What regenerates:** nothing now. The character is in no scene until you cast them; their reference image renders on the next run, and each recast scene regenerates its image and video on the next run.

> **Note:** There is no voice field here. Voice is only editable later, and only for the narrator.

> **Note:** Reference photos you attach are uploaded to the project asset base first and become the character's outfit references (`They join the project's assets and the character is drawn from them.`).

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Nothing regenerates now. The new character is in no scene until you cast them from a scene card; their reference image renders on the next generation run.` | The modal's rule. |
| `<Name> joined the script` / `Not in any scene yet: cast them from a scene card. Their reference image renders on the next generation run, or right away with Regenerate.` | Confirmation after saving. |
| `The AI writes the character from these images; the prompt adds what they cannot show.` | `AI` tab, once reference images are attached. |
| `Every library character is already in this script.` | `Library` tab: nothing left to add. |
| `Your library is empty. Create characters from the home screen in Character mode.` | `Library` tab: no library characters yet. |

### Change a Scene's Cast

**Use it when:** a scene should show a different set of characters.

**Steps**

1. On the scene card, click `Add cast` or `Edit cast` in the `Cast` strip. The `Scene N cast` picker opens: a checklist of `Characters in this project (N in scene)` with avatar, name, and `narrator` / `library character` labels. There is no per-scene limit.
2. Tick or untick characters. As soon as the selection changes, the picker warns `This scene regenerates with the new cast`.
3. If your pick adds someone the scene did not have, or takes out someone it had, decide whether the AI should also rewrite the scene's text (see "Write Changes into the Scene"). The button then reads `Save and write in` or `Save and rewrite`.
4. Click `Save cast` (or the write-in button).

**What regenerates:** the scene's image and videos; narration and caption timings are kept. The scene's `Character Reference` text is kept in step with the new cast.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This scene regenerates with the new cast` — `Saving deletes this scene's image and videos so the next generation draws exactly these characters. Narration and caption timings are kept.` | Warning shown as soon as the selection changes. |
| `This script has no characters yet — add one from the board first.` | The project has no characters; add one before casting. |

### Dress a Scene or a Character with Assets

**Use it when:** a scene image should include specific project assets, or a character should wear them (see "Project Assets Node (Asset Base)").

Both use the same picker: a checklist headed `Assets in this project (n/max selected)` with thumbnails and each asset's description or kind, or `Pending generation` for one with no image yet. Entries are disabled once the cap is reached. Buttons: `Cancel` / `Save assets`.

| Target | Card buttons | Picker title | Limit | How the assets are used |
| --- | --- | --- | --- | --- |
| Scene | `Add assets` / `Edit assets` | `Scene N assets` | Up to 5 | Attached to the image model when the scene image is rendered. |
| Character | `Add outfit` / `Edit outfit` | `<Name> · wardrobe` (`Assets applied to this character's appearance`) | Up to 3 | Attached when the character's reference image is rendered; they travel with the character into every scene they appear in. |

**Steps**

1. Open the picker from the scene card or the character card.
2. Tick the assets you want.
3. On a scene, decide whether newly added assets should be written into the scene's text and removed ones written out of it (`Save and write in` / `Save and rewrite`, see "Write Changes into the Scene"). A character's outfit picker does not offer this.
4. Click `Save assets`.
5. Rebuild the affected images with `Resume Generation` (or `Images + Audio only`).

**What regenerates:** for a scene, its image and videos (narration and caption timings are kept); for a character, their image and the media of every scene they appear in (narration is kept).

> **Note:** Library (global) characters cannot wear project assets. Make a `Project variant` first (see "Project Variant of a Library Character").

> **Tip:** Open an asset's detail modal from the `Assets` card and use `Place with AI` to let the model decide which scenes (and which character, for wardrobe) should carry it.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This scene regenerates with the new set` — `Saving deletes this scene's image and videos so the next generation uses the new references. Narration and caption timings are kept.` | Warning in the scene picker. |
| `The character regenerates with the new wardrobe` — `Saving deletes this character's image and the media of every scene they appear in, so the next generation applies the new wardrobe everywhere. Narration is kept.` | Warning in the wardrobe picker. |
| `This project has no assets yet — add one from the Assets card first.` | The project has no asset base yet. |
| `Pending generation` | The asset has no image yet. |

### Write Changes into the Scene

**Use it when:** attaching or detaching a character or asset should also change what the scene's text says. Attaching only hands the image model a reference, and detaching only takes it away: the text may still describe it, so the next image would draw it from the words.

When your draft changes who or what the scene holds, the cast and scene-asset pickers show a card: a `New in this scene` row with a chip per addition, a `Leaving this scene` row with a struck-through chip per removal, and a switch, on by default, whose wording follows the change:

| Your draft | Switch | When on | When off |
| --- | --- | --- | --- |
| Adds only | `Write them into the scene` (`Write it into the scene` for a single asset) | `The AI rewrites the scene description and the character reference so the shot shows where they are and what happens.` | `Attached as a reference only — the scene's text stays as it is.` |
| Removes only | `Take them out of the scene` (`Take it out of the scene` for a single asset) | `The AI rewrites the scene description and the character reference without them, so the image stops drawing them from the words.` | `Detached as a reference only — the scene's text may still describe them.` |
| Adds and removes | `Rewrite the scene` | `The AI rewrites the scene description and the character reference: the new ones in, the others out.` | `The references are swapped only — the scene's text stays as it is.` |

**Steps**

1. Change the cast or the assets in the picker. The card appears as soon as your draft adds or removes something.
2. Leave the switch on. Optionally add a two-line note under `How the scene changes` (up to 600 characters). Its placeholder reads `Optional — e.g. she walks in from the left and waves`, `Optional — e.g. it sits on the table and she picks it up`, or, for a swap, `Optional — e.g. he walks in where the other one stood`.
3. Click `Save and write in` (additions only) or `Save and rewrite` (anything removed), both with the atom icon. With the switch off the button stays `Save cast` / `Save assets`.
4. Wait for the rewrite. The cast or asset list is saved first (`Cast saved` / `Assets saved`), then the modal shows `Writing into the scene` — `Rewriting the scene description and the character reference…` — and cannot be closed until it finishes. The pick is already saved at that point, so a failure never loses it.
5. Read the result. On success the new `Scene description` and `Character reference` are shown read-only, with `<name> · described from its image` for any asset the service named from its picture. Footer: `Close` / `Regenerate images + audio`.

**What regenerates:** only the scene's description and character reference are rewritten; its image and clips regenerate on the next run. No scene is added and numbering does not change.

> **Cost:** The rewrite is a charged scene rewrite (no price is shown in the picker). Nothing is charged twice if you save again while an earlier rewrite is still running.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Written into the scene` (or `Taken out of the scene` when you only removed things) | Success, for example `Ana is part of the shot now. Leo is out of it. The scene's image and videos regenerate from the new text; narration is kept.` |
| `Not written in yet` | Failure, with the reason and `The scene keeps its text, with the new references attached.` (or, when you only removed things, a note that the scene keeps its text and may still draw them from it). The note box reopens with `Leave as it is` / `Try again`. |
| `Wait for the generation to finish, then try again.` | A generation is running; wait for it to end. |
| `The AI could not rewrite the scene this time. Try again, or say how it should change.` | Retry, or add a note under `How the scene changes`. |
| `The scene still holds what you took out. Reload the project and try again.` | Reload the project and retry. |
| `The scene changed since this was opened. Reload the project and try again.` | Reload the project and retry. |
| `You're out of credits for this rewrite.` | You have no credits left for the rewrite. |
| `Scene rewriting isn't available right now.` | The service is unavailable; try later. |
| `The scene could not be rewritten. Try again.` | A general failure; retry. |
| `This scene is still being rewritten from your earlier save. Its new text shows here when it is done — there is no need to try again.` | You saved again while an earlier rewrite of the same scene was still running (typically after a network error). The card keeps the `Writing into the scene` spinner, offers only `Close`, re-reads the project for about two minutes, and switches to the success view as soon as the new text arrives. |

A full sentence sent by the service is shown as it comes.

### Rewrite Scenes After a Delete

**Use it when:** you have just deleted a project character (`Remove character`) or a project asset (`Delete asset`). The delete removes its images, but the text of the scenes it was in may still describe it, and the next scene image would draw it again from the words.

The offer appears right after the delete when the character was cast in at least one scene, or the asset was assigned directly to at least one scene (scenes that only had it through a character's outfit do not count).

**Steps**

1. Delete the character or asset. The modal `Rewrite without <name>` opens, subtitled `Scene 2` or `Scenes 2, 4`, with a `Deleted` caption over the item's struck-through chip.
2. Optionally add a note under `How the scenes change` (up to 600 characters). The placeholder is `Optional — e.g. she finishes the call alone at the counter` for a character, `Optional — e.g. her hands are empty now; she just waves` for an asset.
3. Click `Rewrite N scenes` (atom icon), or `Leave as it is` to skip. While it works the button reads `Rewriting…` with `Rewriting N scenes…`, and the modal cannot be closed.
4. Review the result. On success the title becomes `Taken out of the scenes` and each scene's new description is shown read-only. Footer: `Close` / `Regenerate images + audio` (an images-and-audio-only run).

**What regenerates:** descriptions and character references are rewritten; narration is kept. The scenes' images and videos regenerate from the new text.

> **Cost:** Each scene is a small AI edit, charged on its own.

> **Note:** If you choose `Leave as it is`, you can still clean a scene up later from its cast or asset picker, or by rewriting its text.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Their images are gone, but the text of scenes 2, 4 may still describe them, and the next image would draw them from the words. The AI rewrites each one without them.` | The modal's explanation, worded for one scene or for an asset as needed. |
| `Each scene is a small AI edit, charged on its own. Descriptions and character references are rewritten; narration is kept.` | The modal's cost and scope line. |
| `Rewritten` — `N scenes no longer describe them. Their images and videos regenerate from the new text; narration is kept.` | Success (green block). |
| `Scenes 3, 5 kept their text` — `They may still be drawn there. Try again for those scenes.` | Only some scenes failed; `Try again` retries just those. |

The failure reasons are the same as for a write-in (see "Write Changes into the Scene").

### Project Variant of a Library Character

**Use it when:** you need to edit, delete, or dress a library character inside one project. A library character on the canvas is **global**: it cannot be edited, deleted, or dressed inside the project, so every project using it stays consistent. Its card offers `Project variant` instead.

**Steps**

1. Click `Project variant` on the character card. The modal explains: `This project gets its own copy of <name>: same look, same scenes, but editable here and able to wear project assets.` and `Your library character stays untouched, and so does every other project using it. Nothing regenerates now — the scenes keep their images until you change something about the variant.`
2. Click `Create variant`. The library reference is swapped for a project character that starts from the library image.

**What regenerates:** nothing now; the scenes keep their images until you change something about the variant. If the library entry had no image, the next run renders one.

### Edit Character

**Use it when:** an editable project character should change — their identity, their look, or (for the narrator) their voice. `Edit` on the card opens the `Edit character` editor with two tabs:

| Tab | What you fill in |
| --- | --- |
| `Manual` | The portrait beside `Name`, `Gender`, `Type`, and `Humanized` (`A non-person that behaves like a person`). A `Look` section (`What the image model draws: a stable visual identity, plus the project assets the character wears.`) holds the `Description` and the `Outfit` chips. A `Voice` section appears only if this character is the narrator. Only the fields you actually change are applied. |
| `AI` | An `Instruction` (`The model rewrites this character from your note, keeping the identity details image generation relies on.`, e.g. `make her older, silver hair, add a leather jacket`) and a `Keep the current look as reference` toggle (`The current image is saved as a project asset and shown to the image model, so the rewritten character stays recognizable.`). That reference uses one outfit slot. |

On the `Manual` tab, changing the outfit is saved on its own and regenerates the character and the scenes they appear in.

The `Voice` section (`This character narrates. A new voice re-records the narration and re-renders the videos; artwork stays.`) uses the voice picker described under "Voice"; its button shows the voice's name, or `Select a voice`. A voice change is saved through the narrator, exactly like `Change voice` on the `Narrator` card.

**Steps**

1. Click `Edit` on the character card.
2. On `Manual`, change the fields you want; on `AI`, write the `Instruction` and decide whether to keep `Keep the current look as reference` on.
3. Read the editor's warning box: it says what will be invalidated before you confirm (see the table below).
4. Click `Rewrite character`, then `Confirm rewrite` on the `Confirm the rewrite` panel (`The affected visuals are deleted now and rebuilt on the next generation run.`).
5. On success the editor reads `Character updated` and offers `Regenerate images + audio`.

**What regenerates:** it depends on what you change.

| You change | What is deleted | What is kept |
| --- | --- | --- |
| A visual field (name, gender, type, humanized, description, outfit) or an AI rewrite | The character's reference image and the visuals of every scene it appears in | Narration and generated audio |
| The voice only | The narration of every narrated scene, recorded again with the new voice | Scene images, the reference image and rendered clips |
| A visual field and the voice | Both of the above | Only what both rows above keep |

> **Note:** After a voice change a clip is re-rendered later only if its new narration no longer fits inside it; the final video is stitched again.

> **Tip:** Use `Manual` for exact name, type, description, or voice changes. Use `AI` to keep the character idea but change the style, personality, appearance, or level of detail.

The footer also has a `Regenerate image` button for when the character is right but the picture is not. It changes nothing about the character: it deletes the reference image and the visuals of the scenes the character appears in, starts an images-and-audio-only run, and closes the editor.

The card shows the progress and the new image lands when the run finishes.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Visuals will be regenerated` | Warning before confirming a visual change or an AI rewrite. |
| `The narration will be re-recorded` — `The narration of every narrated scene is deleted and recorded again with the new voice; scene images, the reference image and rendered clips are kept.` | Warning before confirming a voice-only change. |
| `…and the narration of every narrated scene is re-recorded with the new voice.` | The warning's ending when a visual change is combined with a voice change. |
| `Outfit is full (n/max): remove an asset to keep the current look as a reference.` | The outfit slots are full; free one to use `Keep the current look as reference`. |
| `No reference image yet: the new look is drawn from the description alone.` | The character has no image yet, so there is nothing to keep as a reference. |
| `Global characters cannot be edited from the jamboard` | A library (global) character. Change it in the character library, or make a `Project variant`. |

### Delete Assets

**Use it when:** one generated piece is wrong and you want only that piece rebuilt. Some nodes let you delete specific assets; after deletion, use `Resume Generation` to regenerate what is missing.

| Action | Effect |
| --- | --- |
| Delete image | The scene image is removed; the video for that scene may need to be regenerated. |
| Regenerate audio | The narration is recreated. A cloud-rendered clip survives if the new narration still fits inside it, and is deleted with a warning when it does not. |
| Delete video | Asks first (`Delete this video?`), then removes the scene clip and the final video. The final video must be regenerated. |
| Delete character | The character leaves the project and every scene's cast; its reference image and the images and videos of the scenes it was in are removed. Narration is kept. The app then offers to rewrite those scenes' text without them (see "Rewrite Scenes After a Delete"). |
| Regenerate a character's image (`Edit` > `Regenerate image`) | The reference image and the visuals of the scenes it appears in are removed and rendered again immediately, images and audio only. |
| Delete a project asset | The asset is removed together with the generated image and video of every scene that uses it and everything featuring any character that wears it (including that character's image); narration and caption timings are kept. An unassigned asset is removed and nothing else changes. When scenes had it assigned directly, the app offers to rewrite them without it. |
| Regenerate character visuals | Character reference imagery and affected scene visuals may need to be regenerated. |

### Regenerate vs Resume Generation

**Use it when:** you want the app to rebuild what an edit or a delete invalidated. The app does not intentionally regenerate everything: it keeps valid completed assets and focuses on the missing or affected stages.

| Button | Use it when | What it does |
| --- | --- | --- |
| `Regenerate` | A modal or node offers it right after an edit. The write-in and rewrite results, `Rewrite without <name>`, `Add character`, and the character editor all end with `Regenerate images + audio`. | Continues from the change you just made. |
| `Resume Generation` | You have stopped generation, fixed errors, deleted assets, or generated images and audio first. | Scans the project and continues whatever is missing. |

You can also ask for any of these in plain words with `Edit with AI` (see "Edit with AI").

### AIFICIENT IOS APP: Video Shorts

A **Video Short** is scenes, each with a picture, narration and clip, joined into one final video. What each part does and what a change deletes are as in AIFICIENT DESKTOP (see "Canvas Nodes" and "Editing and Regeneration"). An animated Short or an Edit uses this page too, with the differences under "AIFICIENT IOS APP: 3D Animated Shorts and Edits".

#### Opening a Short

Tap the Short in the menu. Top down:

1. **Heading.** `Video Short` and the style, the title, then chips: language, shape (`9:16`), resolution (`720p`), scenes (`7 scenes`).
2. **Video.** The final video with `Publish` under it (see "AIFICIENT IOS APP: Publishing"). Before that, a sideways row of scene frames (number, green tick once the clip is in; tap one to open the scene), with `N of M clips ready` and `Final video not joined yet`.
3. **The next-step button**, with the run card above it while something runs (see "AIFICIENT IOS APP: Following a Render").
4. **Tabs:** `Scenes`, `Cast`, `Assets`, `Music` (see "AIFICIENT IOS APP: The Music Tab"), `Settings`. The tab bar stays pinned at the top; a tab with unapplied changes shows an amber dot.

Top bar, right: share, once the final video exists (see "AIFICIENT IOS APP: Saving and Sharing"), `Edit with AI` (see "AIFICIENT IOS APP: Edit with AI") and the bell. Pull down to reload.

On an iPhone Duo held half open, the Short opens as a book: heading and video on the left; button, run card and tabs on the right, scrolling on its own.

#### The Next-Step Button

It offers the step the Short needs next, with an estimated price (`≈`). It is hidden during a generation, when there are no scenes, and while a scene change is saving.

| Missing | Button | Line under it |
| --- | --- | --- |
| Pictures and narration | `Generate images & voices` | `A picture and a voice-over for N scenes` or `N pictures and N voice-overs to make` (no price: each is charged as made) |
| Pictures | `Generate the image` / `Generate the images` | `A picture for the scene still without one` / `A picture for the N scenes still without one` |
| Narration | `Record the voice-over` / `Record the voice-overs` | `Narration for the scene still silent` / `Narration for the N scenes still silent` |
| Clips | `Render the video` | `N clips in the cloud, then the final cut` (`All N clips …`) `· ≈ N cr` |
| The final join | `Join the final video` | `N clips, transitions in one cut` (`… transitions and captions …` with captions) `· ≈ 0.1 cr` |

Under the first three, `Or make everything, up to the final video` runs the whole Short (hidden while clips render). Everything renders on Aificient Cloud; you can leave the app. Out of credits, the credits card opens; clips already sent keep rendering.

#### The Scenes Tab

Each card: `Scene N`, title, narration (or `Silent scene`) with a player; marks `Image` (`Drawing…`), `Voice` or `Silent` (`Recording…`), `Clip` (progress, or `In line` / `In line · N`), `Captions` when on; `On <device>` when another of your devices renders it; up to five cast faces. Tap to open the scene (see "AIFICIENT IOS APP: A Video Short's Scene Page"). A new scene is outlined in white.

**Join rows.** Between cards, a `Transition` row (`N → M`) reads `Hard cut` or the transition and length (`Dip to black · 0.6s`, `· from left` for slides and wipes). A cut on the project's crossfade is tagged `Default`. Tap the row to change it (see "AIFICIENT IOS APP: Transitions"); long-press for `Use the project's crossfade`. During a run: `Wait for the generation to finish to change the transition.`

##### Adding, Moving and Deleting Scenes

Long-press a card, or use the `…` menu on a scene's page. A greyed line at the top says why an item is off.

- `Add a scene after this one` (scene 1 also: `Add a scene before this one`).
- `Move up` / `Move down`: transitions move with their scene; the narration isn't rewritten. With a final video it asks `Move scene N up?` (`It becomes scene M. The final video is deleted, to be joined again in the new order. …`).
- `Delete scene…` asks `Delete scene N?` (`"<title>" leaves the story. Its image, narration, clip and captions are deleted, and so is the final video. …`) → `Delete scene`. With one scene: `A story needs at least one scene`.

The list ends with `Add scene` (`Say what happens — the AI writes it into the story`). Up to 32 scenes.

##### The Add a Scene Sheet

`Add a scene`, subtitled `Between "A" and "B"`, `At the end, after "A"`, `At the start, before "B"` or `The story's first scene`.

1. `What happens`: a line or two, up to 2,000 characters.
2. `Let AI smooth the narration around it` (on; shown when there is a neighbour) rewords the scenes either side; they are recorded again, images and clips kept.
3. `Add scene`. `Writing the scene` shows (up to a minute).

A `Scene N is in` banner says `"<title>" is written; its image and narration are still to make.` and which neighbours were reworded: tap `Generate image & narration`, or `×`. The scene comes in on the crossfade. Writing it costs a fraction of a credit; it deletes the final video.

#### The Cast Tab

**Narrator.** The voice, its narrated scenes and traits; `Auto` means it was picked for you. `Change voice` → `Change narrator`, with the cost (see "Narrator") → `Change and re-record` (`Change voice` if nothing was recorded). During a run: `Wait for the generation to finish`.

**Characters.** Rows with portrait, name, `Narrator` or `Library` tag, and scenes (`Scenes 1, 3`, `In no scene yet`). Tap to open; long-press for `Remove from story` (not the narrator; see "Character Node").

**`Add character`** (fields as in "Add a Character to a Project"):
- `Manual` (`You describe them`): `Name`, `Gender`, `Type`, `Humanized`, `Description`, up to 3 photos → `Add character`.
- `With AI` (`From a note and photos`): `Who should join?`, up to 3 photos → `Write & add`.
- `Library` (`Someone you made`): tap a character.

They are in no scene yet: cast them from a scene's `Cast` fold. Their portrait is drawn next run, or now with `Draw what's missing now`.

**A character's page:** `Draw portrait` / `Redraw portrait`, `Save to library` (needs a portrait), `Who they are` (`Manual` / `AI`), `Voice` (narrator only), `Outfit` (up to 3 assets), `Appears in`. What a change deletes: see "Edit Character". A library character can't be changed or dressed: tap `Make a project variant`. During a run: `A generation is running`.

#### The Assets Tab

See "Project Assets Node (Asset Base)". The tab shows `N of 20`, `Upload` (JPG or PNG up to 20 MB) and `Create with AI` (`Name`, `Kind`, `What it looks like` → `Create & draw`). Tile marks: `AI`, `Not drawn` (dashed), `Unused` / `Used N×`. A tile opens `Draw it` / `Redraw it` (not for uploads), `Used in`, `Name` / `Kind` / `Description` (`Save`), `Place with AI` and a bin at the top right.

After deleting an asset or character that scenes describe: `Rewrite without <name>` → `Rewrite N scenes` or `Leave as it is`, then `Regenerate images + audio` (see "Rewrite Scenes After a Delete").

#### The Settings Tab

Changes wait for the foot bar's `Discard` / `Apply changes`, even across tabs.

| Card | Settings |
| --- | --- |
| `Video` | `Quality` (`Lite` / `Pro`), `Resolution` (`1080p` / `720p`), `Aspect ratio` (`Set when the project was made.`) |
| `Audio` | `Speech pace` (`Fast` to `Slow`), `Start voice delay`, `End voice delay` (0.05–3 s), `Transition duration` (0.05–1 s), `SFX volume` |
| `Captions` | `Burn-in captions`, `Position`, `Font`, `Size`, `Text`, `Highlight`, `Outline`, `Background box`, live preview |
| `Narrator` (3D and Edit; a video Short has it in `Cast`) | The narrator's voice and `Change voice`. It applies at once, after a confirmation |
| `Project` | `Rename`, `Delete project` |

See "Settings Tab" (section 17). Audio settings apply to narration recorded and scenes joined from then on. `Font` opens `Caption font` (see "AIFICIENT IOS APP: Captions and Fonts"). Notes above `Project` say what a caption change deletes: `The final video is deleted — join it again with captions on/off.`, `… to show the new style.`, `Captioned clips are deleted and burned again in the new style.`, `Word timings are deleted with the captions.` `Delete project` asks `Delete this project?` (`… Queued renders are refunded. This can't be undone.`).

#### Messages You May See

Also for animated Shorts and Edits. Upload and asset-limit messages are as in "Project Assets Node (Asset Base)"; sharing messages are under "AIFICIENT IOS APP: Saving and Sharing".

| Message | What to do |
| --- | --- |
| `This project is gone` | It was deleted. Pick another. |
| `The project couldn't be opened` | `Try again`, or pull down. |
| `Wait for the generation to finish, then try again.` / `Wait for the clips rendering now to finish — scenes can't be added, moved or deleted meanwhile.` / `Wait for the images and voices being made to finish, then try again.` | Wait, or `Remove` waiting clips. |
| `A story holds at most 32 scenes.` | Delete one first. |
| `The AI couldn't write the scene this time. Try again, or put it another way.` / `The AI wrote someone into the scene who isn't in the cast. Try again, naming characters the way the Cast tab does.` | Reword, using Cast tab names. |
| `The answer didn't come back, but the story has N scenes now — the new one is most likely in.` | `See the scenes` before adding it again. |
| `The scenes' files couldn't all be moved, so the story was left as it was.` / `The scene changed since this was opened. Pull to refresh and try again.` | Pull down, check, retry. |
| `Generate the scene's image first — the clip starts from it.` / `Generate the scene's narration first — the clip's length comes from it.` | Make it, then `Render`. |
| `This scene is already rendering on Aificient Cloud.` / `The final video is already being joined. Wait for it to finish.` / `This scene's image has just been drawn. Have a look before drawing it again.` | Wait, or look first. |
| `A scene can show at most 5 assets.` / `A character can wear at most 3 assets.` | Take one out. |
| `An uploaded photo is kept as it is — it can't be redrawn.` | Upload a new photo. |
| `A library character can't wear project assets. Make a project variant first.` | `Make a project variant`. |
| `The narrator can't be removed from the project.` / `Generate this character's portrait first.` | The narrator stays; draw a portrait before `Save to library`. |
| `Rendering is temporarily unavailable. Try again shortly.` / `Something went wrong on our side. Try again in a moment.` | Try later. |

### AIFICIENT IOS APP: A Video Short's Scene Page

One scene of a **video Short**. For an animated Short's, see "AIFICIENT IOS APP: 3D Animated Shorts and Edits"; for a UGC scene's, "AIFICIENT IOS APP: UGC Ads" (section 24).

The page is titled `Scene N`. At the top right are the `…` menu (`Move up`, `Move down`, `Delete scene…`; see "Adding, Moving and Deleting Scenes") and arrows to the previous and next scene. A moved scene's page follows it (`This is scene N now. …`); after a delete you go back to the project.

#### The Stage

The stage is the large top frame. Once a clip exists, a switch above it moves between `Image`, `Clip` and `Captions` (when on). Clips play with the narration mixed in, as in the final video. Empty frames read `No image yet`, `No clip yet` or `No captioned clip yet` (`Drawing this scene…` while drawing).

- **Top right**, a glass pill with two buttons:
  - **Redo** draws the picture (on `Image`) or renders the clip (on `Clip`), or does it again. The first time it asks with the price: `Draw this scene?` or `Render this clip?`.
  - **Full screen** opens the viewer. Pinch a picture to zoom; the share button is at the top right, next to `×`.
- **Top left**, a numbered history badge when there are earlier versions.

Under a clip, `How is this clip?` has thumbs up and down; tap the chosen one again to clear it. A thumbs down is saved at once and opens `Why the dislike?` with optional reasons: `Low motion — the video barely moves`, `Blurry or distorted movement`, `Incoherent or unnatural movement`, or `Something else…` (`Describe what went wrong…`). Tap `Send`, or `Done` with no reason.

#### Summary

Each step has its state and a button, off during a generation.

| Step | States | Button |
| --- | --- | --- |
| `Image` | `Not drawn yet · ≈ N cr`, `Drawing…`, `Ready` | `Generate` / `Redo` |
| `Voice` | `Not recorded yet · ≈ N cr`, `Recording…`, `Ready` (with a player), `Silent scene — nothing to say` | `Record` / `Redo` |
| `Clip` | `Not rendered yet · ≈ N cr`, `Needs the image first`, `Needs the voice first`, `Sending to the cloud…`, `In line` / `In line · N`, `Rendering in the cloud`, `Rendering on another device`, `Waiting on another device`, `Render failed · refunded`, `Ready` | `Render`, `Remove` (while in line), `Redo` |
| `Captions` (when on) | `Burned in when the video is joined`, `Burned into the clip` | — |

`Remove` takes a waiting clip out of the Aificient Cloud queue. Each `Redo` asks first and says what it deletes, as in "Delete Assets": `Draw a new image?` → `Draw again`; `Record the narration again?` → `Record again` (the clip stays if the new narration fits); `Render the clip again?` → `Render again`. The old picture and clip go to earlier versions.

#### Settings (the Folds)

One fold opens at a time; a closed one shows a summary.

| Fold | Shows | Button |
| --- | --- | --- |
| `Script` | Narration (`Silent`) | `Edit` |
| `What happens` | Description (`Not provided`) | `Edit` |
| `How the cast looks` | Look notes for the people | `Edit` |
| `Cast` | Who is in it (`Nobody`) | `Add` / `Edit` |
| `Assets` | Assets shown (`None`) | `Add` / `Edit` |
| `Transition` | How it comes in (not on scene 1) | `Change` |

**Text.** `Edit` offers `Manual` (`Write the new text.`) → `Save`, or `AI` (`The AI rewrites it from your note.`) → `Rewrite with AI`. Empty the `Script` for a silent scene. The sheet warns what goes: for `Script`, the narration, word timings, captioned clip and final video (the clip stays if the narration still fits); for `What happens` and `How the cast looks`, the image, both clips and the final video (the narration stays).

**Cast or assets.** The picker reads `Scene N cast` (`N selected`) or `Scene N assets` (`N of 5 selected`; undrawn ones say `Not drawn yet`). Saving redraws the scene (see "Change a Scene's Cast"). When your pick adds or removes something, `Place with AI` (`Rewrite with AI` after a removal) rewrites the text too (see "Write Changes into the Scene"): optionally say `How it appears` / `How they appear` / `How the scene changes`, then tap `Place in the scene`, `Rewrite the scene` or `Take out of the scene`. When done (`Scene rewritten` / `Taken out of the scene`), tap `Regenerate images + audio` or `Done`; on failure, `Leave as it is` or `Try again`.

**Transition.** A sample of how the scene comes in, with its name (`The project's own crossfade` by default); hold it to play. `Change` opens the picker (see "AIFICIENT IOS APP: Transitions").

#### Earlier Versions of a Scene

The history badge opens `Previous versions` (`Using one swaps it with the current version.`). The top card is the one on show (`Version N`, `Current`, its age, `Clip · Picture`). Each tile under `Earlier versions` has `Use this one` and a bin (`Delete` / `Keep`). The last 10 are kept. Using one deletes the final video (joined again next run). During a run: `This Short is generating. Wait for it to finish to change versions.`

### AIFICIENT IOS APP: 3D Animated Shorts and Edits

Make one from the `Shorts` composer by picking the `3D Animation` format (or `Edit`, where offered); see "AIFICIENT IOS APP: Creating a Project". What each format makes, its looks, how a run goes and what changes cost are as in AIFICIENT DESKTOP (see "Choosing a Format: Video, 3D Animation or Edit" and "Edit" under "Shorts Mode"). A script keeps its format: `This script is an animation: start a new chat for Video or Edit.`

The page works like a video Short's (see "AIFICIENT IOS APP: Video Shorts"). Only the differences are below.

#### The project screen

- **Heading.** The kind and look, for example `3D Short / Low-Poly World`, `2D Short / Flat Motion` or `Edit Short / Epic Edit`. Chips: language, shape, quality (`Low`, `Medium` or `Max`; none in an Edit) and `N scenes`.
- **Run card.** Its steps (`Generating narration · 0 of N`, `Building the kit`, `Animating · R of N scenes ready`…) and the changes it follows outside a run (`Adjusting scene 2`, `Writing scene 2 again`, `Changing the whole film`…) are under "AIFICIENT IOS APP: Following a Render".
- **Video.** As in a video Short: the final video with `Publish`, or the first frames with `N of M clips ready`.
- **The next-step button:**

| Button | When | Notes |
|---|---|---|
| `Animate N scenes` (an Edit: `Cut N scenes`) | Scenes lack an animation | Records missing voices, builds the kit if needed, animates, then joins. The line under it gives the quality (`Medium quality`; an Edit: `Its photos found first` or `From its photos`), `, a voice first` / `, N voices first`, and `≈ X cr` (`≈ X to Y cr` when the kit's cost depends on what it builds). Below it: `Or record the voice only` / `Or record the voices only`. |
| `Record the voice-over` / `Record the voice-overs` | Voices missing, animation not offered now | Lines as in a video Short. |
| `Join the final video` | Every scene animated and voiced, no final video | Lines as in a video Short. |

Without credits for the most a step can cost, the plans screen opens instead.

#### Tabs

An animated Short has `Scenes`, `Kit`, `Assets`, `Music` and `Settings`; an Edit has no `Kit`. For `Music`, see "AIFICIENT IOS APP: The Music Tab".

**`Scenes`.** Cards show the narration (or what it shows, or `Silent scene`) and the marks `Voice` (or `Silent`), `Animation` and, with captions on, `Captions` (`Recording…`, `Animating…` meanwhile). While a scene animates, its card lights the live steps `Scene before`, `Writing`, `Checking`, `Looking`, `Fixing`, `Filming` (an Edit: `Editing`, `Checking`, `Fixing`, `Filming`), with a timer; a step done twice reads `· again`. `On <device>` shows when another device works on it. You can't add, move or delete scenes: no long-press menu, no `Add scene`. Join rows work as in a video Short and may read `Crossfade · 0.2s`, `Hard cut` or `Seamless · one shot`.

**Seamless joins (iOS app).** In an animated Short, where offered, the transition picker opens with a `Transition` | `Seamless` switch (see "Seamless Joins in an Animated Short").
- `Seamless` plays a sample and says `One shot with scene N`: `Scene M picks up on the last frame of scene N, so no cut is seen.` `Apply` changes only the later scene's script.
- If that scene is already animated, the row and sheet say `Redo scene M for it to show.`
- Switch back to `Transition` for a regular transition.
- A changed join deletes the final video (`Transition saved. The final video was deleted, to be joined again with it.`): join it again.

**`Kit`** (not in an Edit). What every scene shares, built with the first scene (the desktop's `Film assets`). The card reads `Built before the first scene: the place and the things every scene shares.`, then `Building the kit every scene shares` with a timer. When ready: the look's name, a picture of the kit (tap for full screen), and `Shared by every scene` with `N things`. One scene: `A film of one scene needs no kit: its scene builds its own pieces.` None built: `No kit for this film: each scene builds its own pieces.`

**`Assets` (animated Short).** The video Short's tab, capped at 3 pictures: `An animated Short holds at most 3 pictures. Delete one to add another.`

**`Assets` (Edit).** A card of the film's real photos (what each action does: see "Edit"). While gathering: `Finding the film's pictures and cutting them out`.
- **Adding.** The `New asset` menu (top right of the card) offers `Upload photos` (up to 8 at once), `Find a real photo` (describe it, e.g. `“Kris Jenner on a red carpet, 2015”`) and `Make with AI` (a real person named is looked for as a photo instead). `Keep the background` keeps the whole photo; off, it is cut out as a PNG. Confirm with `Find it` or `Make it` and the price.
- **The grid.** Three across. `Not found` marks a missing picture; an amber dot, a scene still showing the old version; a red dot, an error. After changes, `Update scenes N… · X cr` films those scenes again.
- **One photo.** Tap it. The top line reads `Not in the film yet`, `Not found`, `PNG, cut out of its photo` or `Whole photo`; its round button brings back the `Previous version`. Then:
  - `WHAT IT SHOWS` (edit, `Save`), `FROM` (the source link), `IN THE FILM` (`Shown in scenes …` / `No scene shows it yet`).
  - `Regenerate` (`Get it` when missing): `Real photo` or `Made with AI`, optional `What should it show?`, then `Find another photo` / `Make another`.
  - `Edit with AI`: `What should change?` → `Edit it` (never on photos of real people or things).
  - `Use my own`: `Choose image` (JPG, PNG or WebP up to 20 MB), cut out as a PNG.
  - `PUT IT IN A SCENE`: a `Scene N` chip → `Put it in scene N · X cr`.
  - `Delete from the film` asks `Delete <name> from the film?`; scenes keep it until updated. It can't be undone.

**`Settings`.**
- **`Animation`** card:
  - `Quality` (`Low` / `Medium` / `Max`, `≈ X cr a scene`; levels as on the desktop). It applies from now on: `Scenes animated already keep theirs until you Redo them.`
  - `Title font` opens the `Title font` sheet. Before any scene is animated it is free; after, it asks `Change the title font` → `Change the font · ≈ X cr`.
  - `Change the whole film` (`≈ X cr for the N scenes animated so far`).
  - `Aspect ratio`: `Set when the project was made.`
- **`Edit`** card, in an Edit instead: the look and `Its words are part of the picture, so it has no captions.`
- **`Narrator`** card: the voice and `Change voice`. It asks `Change narrator` with the cost. The animations are kept: each scene is filmed again as it is, in time with the new voice (see "Changing the Voice"). Shown when the service offers it.
- `Audio`, `Captions` (not in an Edit), `Project` and the `Discard` / `Apply changes` bar: as in a video Short.

#### A scene's page

As a video Short's (see "AIFICIENT IOS APP: A Video Short's Scene Page" for the arrows, full-screen viewer, `How is this clip?` and `Previous versions`), except:

- **Stage:** `Clip` (and `Captions` when on), or `Not animated yet`.
- **`Summary`:**
  1. `Voice`: `Not recorded yet · ≈ X cr` → `Record`; `Ready` → `Redo`. Redoing asks `Record the narration again?` → `Record again`: the animation, its captions and the final video go too, so animate the scene again.
  2. `Animation`: `Not animated yet · ≈ X cr` → `Animate`, which asks `Animate this scene?` (`Scene N is written and filmed at medium quality (≈ X credits).`, plus `It builds what every scene of the film shares first.` when the kit is still to come). An Edit asks `Cut this scene?`. Other states: `Needs the voice first`, `In line in the run`, `Waiting for the kit` (an Edit: `Waiting for the film's pictures`), `Writing and filming…`, `Ready`. Once animated: `Adjust` and `Redo`.
  3. `Captions`: `Burned into the clip` or `Burned in when the video is joined`.
- **Folds:** `Script` (saving deletes the narration, word timings, captions and final video; the animation goes once the voice is re-recorded), `What happens` (deletes the animation, captions and final video; the narration stays), and from scene 2 `Transition` (`Comes in with` and `Change`, or `Seamless`: `Plays as one shot with scene N`). `Edit` offers `Manual` or `AI`.

#### Adjust, redo, or change the whole film

Open `Adjust` or `Redo` from a scene's `Summary`, and `Change the whole film` from `Settings`. What each does and costs is under "Choosing a Format: Video, 3D Animation or Edit".

| Sheet | Button |
|---|---|
| `Adjust this animation` (an Edit: `Adjust this scene`) | `Adjust · ≈ X cr` |
| `Redo this animation` (an Edit: `Redo this scene`), with a `Quality` choice | `Redo · ≈ X cr` |
| `Change the whole film` | `Change the film · ≈ X to Y cr` |

Notes take up to 600 characters. Join the final video again afterwards. With two scenes or more, the adjust sheet links to `Should it look different in every scene? Change the whole film`. `Edit with AI` can do all of this too (see "AIFICIENT IOS APP: Edit with AI").

#### Messages You May See

Shared messages are under "AIFICIENT IOS APP: Video Shorts". The animation, title-font and Edit-picture messages read as on the desktop (see "Choosing a Format: Video, 3D Animation or Edit" and "Edit"), and run results as under "AIFICIENT IOS APP: Following a Render". Also:

| Message | What to do |
|---|---|
| `This Short is animated: it has no stills or rendered clips. Adjust or redo a scene's animation instead.` / `This Short is animated: it has no cast, and its scenes are written animations.` / `This Short is animated: that can't be changed on it here yet.` | Use `Adjust`, `Redo` or `Change the whole film`. |
| `Scenes of an animated Short can't be added, moved or deleted yet.` | `Redo` a scene, or start a new Short. |
| `The narrator of an animated Short can't be changed: every scene's animation is timed to its voice.` | The service does not offer it yet. Try later. |
| `The project is generating. Wait for it to finish, or stop it first.` / `The whole film is being changed. Wait for it to finish first.` / `A scene of this film is being animated. Wait for it to finish first.` / `This scene is already being animated. Its new clip appears when that finishes.` | Wait, or tap `Stop` on the run card. |
| `The animation's quality and seamless scenes can't be changed here yet.` | Try later, or use the desktop. |
| `Scene N has no animation, so the final video wasn't joined. Animate it from the project.` (or `Scenes N, M have no animation, …`) | Tap `Animate N scenes`. |
| `Captions couldn't be made for scenes N, M, so the final video wasn't joined. Join it again with captions from the project, or turn captions off in Settings.` | Tap `Join the final video`, or turn captions off. |


## 19. Project Settings

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS app keeps a project's settings in its `Settings` tab (see each project kind's iOS part) and its caption choices under "AIFICIENT IOS APP: Captions and Fonts".

Project settings affect the selected project and can override the global defaults for that project.

| Setting | What it controls |
| --- | --- |
| Aspect ratio | The shape of the frame. |
| Resolution | The output resolution (not in a `3D Animation` short). |
| Quality | `Lite` or `Pro`; in a `3D Animation` short, the animation quality `Low`, `Medium` or `Max` (none in an Edit). |
| Title font | `3D Animation` only: the font of the big words and numbers in every scene. |
| Speech pace | The pace of the narration. |
| Voice delays and scene tail | The delays around the voice and the tail of each scene. |
| SFX volume | The level of the video model's own soundtrack under the narration; default 20%. |
| Transition duration | The default crossfade at cuts that have no transition of their own. Per-cut transitions are set on the canvas (see "Scene Transitions"). |
| Burn-in captions | Whether captions are burned into the video, on or off. Not in an Edit. |
| Caption position, font, size, and colors | Where burned-in captions sit and how they look. |

In a `3D Animation` short, `Change the whole film` also sits in the `Animation` section (see "Choosing a Format: Video, 3D Animation or Edit").

### AIFICIENT IOS APP: Captions and Fonts

**Where captions are set.**

| Where | What it sets |
| --- | --- |
| `Settings` › `Video` › `Captions` (see "Video" under Settings) | The style a **new** Short (and a new UGC ad's `Video settings`) starts with, kept on this iPhone |
| A Short's `Settings` tab › `Captions` card | That Short's captions: `Burn-in captions`, `Position`, `Font`, `Size`, `Text`, `Highlight`, `Outline`, `Background box` (see "The Settings Tab" under "AIFICIENT IOS APP: Video Shorts") |
| A UGC ad's `Settings` tab › `Captions` card | That ad's captions, with the `Classic` / `Dynamic` style choice and the templates (see "The Settings Tab" under "AIFICIENT IOS APP: UGC Ads") |
| A UGC scene's `Texts` fold | The scene's own on-screen texts (see "Texts on iPhone") |
| An animated Short's `Settings` › `Animation` › `Title font` | The big words and numbers in every animated scene (see "AIFICIENT IOS APP: 3D Animated Shorts and Edits") |

An `Edit` Short has no captions: its words are part of the picture.

**Caption templates** (`Dynamic`: `Editorial`, `Bold stack`, `Pop chaos`, `Signature`) are offered in UGC ads only, the same as on the desktop. A Short's captions are always one font with the spoken word highlighted.

**When captions are burned in.** In a Short, captions are burned into each scene's clip and the final video on Aificient Cloud. A scene's `Summary` shows `Burned in when the video is joined` until then, and `Burned into the clip` afterwards. Turning captions on or off, or changing their style, deletes the captioned clips and the final video; join it again with `Join the final video`. In a UGC ad, captions and texts are burned in when the video is finished, and the clip itself never renders again for them.

**The font pickers.** Every font list on the phone is a sheet with the same layout:

- At the top: what you are picking, and the font in use, written large in its own face.
- `Search fonts`. It matches a font's name, its kind of type, or an app it looks like (`serif`, `tiktok`, `iphone`). With nothing found: `No font matches that search.` — `Try a name, a kind of type like serif, or an app like TikTok.`
- Group chips (`All` and the groups) narrow the grid while nothing is typed.
- A grid of tiles, each showing a sample in its own face. Tap one to use it.

| Sheet | Opened from | Notes |
| --- | --- | --- |
| `Caption font` | `Font` in a Short's or an ad's `Captions` card, or in `Settings` › `Video` | In a project the subtitle reads `Fonts that can write <Language>`, and only those fonts are offered, the language's own first. In Settings, every caption font is offered, with the note `A project in a language this font cannot write uses that language's own default instead.` |
| `Text font` | `Font` in a UGC text's sheet | `The face this text is burned in`. The tiles show your own words. |
| `Title font` | `Title font` in an animated Short's `Animation` card | `Default` is the animation's own tall, condensed type. Changing it after scenes are animated films them again and costs credits; see "AIFICIENT IOS APP: 3D Animated Shorts and Edits". |

The groups are `Social apps`, `Sans`, `Condensed and impact`, `Serif`, `Rounded and fun`, `Handwriting`, `Script`, `Typewriter and pixel`, `Display`, `Japanese`, `Korean`, `Arabic` and `Hindi`. The fonts are the same as on the desktop (see "Caption Fonts"). Each one's licence is in `Settings` › `About` › `Font licences`.

If the chosen font can't write the project's language, the `Font` row says which font is used instead (`<font> has no <Language> characters, so captions use <other font>.`).


## 20. Scene Transitions

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS picker is under "AIFICIENT IOS APP: Transitions".

Every cut between two scenes can have its own transition — how the next scene comes in. Transitions exist in stories and UGC ads (a poster has only one clip), on the desktop, the web, and the iOS app. A Faceless film uses the same picker between its shots (see "Transitions, Subtitles, and Layers").

### Setting a Transition

- **On the canvas** — the join node between two scenes (`Scene N-1 → N`) shows the current one (for example `Cut` · `instant`, or `Crossfade` · `0.4s`). Click that row (`Change how scene N comes in after scene N-1`).
- **In a UGC scene's editor** — the `Comes in with` box in the `Scene` tab, from scene 2 on. This changes the draft and is saved with the scene (`Saved. No clip needed to change; finish the video to see the new transition.`).
- **With `Edit with AI`** — "suggest a transition into scene 4", or "use a dip to black before the last scene".

The picker (`Transition`, `Scene N-1 → Scene N`) is a grid of fourteen tiles; each plays a sample when you hover it.

| Transition | What it does | Default length |
| --- | --- | --- |
| `Cut` | A hard cut, straight to the next shot | instant |
| `Crossfade` | A soft blend from one shot into the next | 0.4 s |
| `Dip to black` | A short fade through black, for a time skip | 0.6 s |
| `Flash` | A quick white flash, for a reveal | 0.3 s |
| `Slide` | The next shot slides in | 0.4 s |
| `Wipe` | A clean edge sweeps the next shot in | 0.5 s |
| `Zoom` | Punches in to the next shot | 0.5 s |
| `Circle` | Opens from the centre like an iris | 0.6 s |
| `Dissolve` | A grainy, film-like blend | 0.6 s |
| `Pixelate` | Breaks into pixels and back | 0.6 s |
| `Blur` | A soft motion-blur swap | 0.5 s |
| `Radial` | A clock-hand sweep | 0.6 s |
| `Mono fade` | Drains to black and white, then blends | 0.7 s |
| `Squeeze` | Squeezes one shot into the next | 0.5 s |

Below the grid:

- `Length` slider — 0.2–1.5 seconds, from `Snappy` to `Smooth`, with a link back to the default.
- `Comes in` direction — for `Slide` and `Wipe` only: `From right` (default), `From left`, `From below`, or `From above`.
- With `Cut` selected the picker reads `Straight to the next shot, no overlap. Hover a transition to see it.`
- Footer: `Only the final video is rebuilt — no scene renders again.` — `Cancel` / `Apply`.

### What Changes

Applying a transition saves it at once and deletes **only the final video**: no clip, captioned cut, or storyboard is touched, and nothing is charged beyond the stitch. Rebuild the final video with `Stitch Final Video` at the bottom of the sidebar, or ask `Edit with AI` to stitch. A transition has to be shorter than both scenes it joins.

> **Note:** Transitions cannot be changed while a generation is running (`Wait for the generation to finish to change the join`).

### Defaults

| Project kind | Default at a cut |
| --- | --- |
| Any project, first scene | Never has a transition. |
| UGC ad | A hard cut until you choose otherwise. |
| Shorts | The project's crossfade, whose length is the `Transition duration` setting (shown on the node as `Crossfade · <length>s`). |

Once you apply a transition to a cut, that cut keeps its own and stops following the setting.

### Seamless Joins in an Animated Short

In a `3D Animation` short (not an Edit) a scene can open on the last frame of the scene before it, so the two play as one shot and no cut is seen. The script decides this for each scene where the story stays in one place, and the join node on the board shows it with a switch:

| Switch | What it means | What the node shows under it |
| --- | --- | --- |
| `Transition` | `Scene N comes in after scene N-1 with a transition (or a cut).` | The transition row, as in any short. |
| `Seamless` | `Scene N opens on the last frame of scene N-1, so the two play as one shot.` | `Plays as one shot with scene N-1`. |

Flipping the switch saves at once, but the clip still shows what it was made as: the node says `Redo scene N for it to show.` Use `Redo` on that scene's clip. The switch is locked while a generation is running (`Wait for the generation to finish to change the join`).

You can also ask `Edit with AI` to make a scene open where the one before ended.

### AIFICIENT IOS APP: Transitions

Tap a join row on the Scenes tab, or `Change` in a scene's `Transition` fold. The `Transition` sheet opens, headed `Scene A → Scene B` (`How scene B comes in after scene A.`).

- **Tiles.** Fourteen tiles in three columns, from `Cut` to `Squeeze` (see "Scene Transitions" for the list and their default lengths). The chosen tile plays its sample. Hold any other tile to see it.
- **`Length`.** A slider from 0.2 to 1.5 seconds. A chip resets it to the tile's default.
- **`Comes in`.** For `Slide` and `Wipe` only: `From right` (default), `From left`, `From below` or `From above`.
- **`Apply`.** Saves the transition. It is dimmed until you change something.

Applying deletes only the final video: `Transition saved. The final video was deleted, to be joined again with it.` Tap `Join the final video` to rebuild it.

To put a cut back on the project's crossfade, long-press its join row and choose `Use the project's crossfade`. The crossfade's length is `Transition duration` in the Settings tab.


## 21. Poster Projects

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS poster page is under "AIFICIENT IOS APP: Poster Projects".

A poster project turns a single poster into a short animated clip. It has no scenes, no narration track, no captions, and no final stitch: the animation the app produces **is** the final video, and the video model generates its soundtrack.

Everything else works as in a History project. Posters live in the same project list, use the same credits, and use the same canvas and right-sidebar layout. In `Lite` a poster renders on your own GPU or on Aificient Cloud; in `Pro` and `Max` it renders on Aificient Cloud only. You can download the finished animation and publish it like any final video.

### The Two Poster Pipelines

Poster mode has a segmented toggle with two pipelines. It sits at the right end of the composer's top row, beside the mode picker. In a phone browser it is the `Poster` row of the `Options` sheet.

| Pipeline | How it works |
| --- | --- |
| `I have a poster` | You attach finished artwork and describe how it should move. The app derives an opening frame from your poster and animates towards it. The aspect ratio comes from the image itself; reference images and characters are not used. |
| `From zero` | You describe the poster you want. The app designs the poster first, derives the opening frame from it, then animates it. You can pick a design style, attach reference images, pin library characters, and choose the aspect ratio on the `Video settings` screen. |

> **Note:** Once a plan exists in the conversation, the toggle locks for that chat. To switch pipelines, start a new poster chat.

### Writing the Poster Prompt

| Control | Pipeline | What it does |
| --- | --- | --- |
| Pipeline toggle | Both | Switches between `I have a poster` and `From zero`. At the right end of the composer's top row; in a phone browser, the `Poster` row of the `Options` sheet. |
| Style pill (palette icon) | `From zero` | Opens the `Poster style` picker. It shows the chosen style's short name, `Auto` by default (see "Choosing a Design Style"). In a phone browser it is the `Visual style` row of the `Options` sheet. |
| `Poster image` | `I have a poster` | Picks the JPG or PNG to animate (up to 20 MB). The file is uploaded to your assets folder before the prompt is sent. The pill then shows the file name; in a narrow phone browser it reads `Poster`. |
| `Assets` | `From zero` | Attaches JPG or PNG images (up to 20 MB each) that guide the design. The pill shows a `used/5` badge; in a narrow phone browser it reads `Images`. |
| `Characters` | `From zero` | Pins up to 3 library characters to be placed into the poster. |
| Settings pill | Both | The clip length (`Target duration`): whole seconds from 5 to 15, 8 by default. The pill's label is the length, for example `8s`. |

For `From zero` the prompt is required. For `I have a poster` the image is required, and the text describes the motion.

There is no aspect-ratio control in the composer. An imported poster keeps the shape of its image. A poster designed from zero gets its shape on the `Video settings` screen after `Create project` (see "Creating a Poster Project").

You can also drag images anywhere onto the home screen. With `I have a poster` the overlay reads `Use as the poster` (`The artwork decides the poster's shape.`); with `From zero` it reads `Add reference images` (`Up to 5 references, shared with pinned characters.`).

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Attach the poster you want animated.` | `I have a poster` needs the image before you send. |
| `Describe the poster you want designed.` | `From zero` needs a prompt. |
| `Only PNG or JPG images are accepted.` | Convert the file and attach it again. |
| `Image exceeds the 20MB limit.` | Use a smaller file. |
| `This image is <W>×<H>. Posters must be close to one of 9:16, 3:4, 1:1, 4:3, 16:9 — crop it and try again.` | An imported poster must be near one of the five poster shapes. Crop it closer to one of them. |
| `At most 5 references can be attached and each character counts as one — unpin a character to add an image.` | The shared budget is full. Unpin a character or remove an image. |
| `At most 5 reference images can be imported.` | Five images are already attached. |
| `Only <n> more reference(s) fit — the extras were skipped.` | You picked more images than the budget had room for; the first ones were attached. |
| `Some files were skipped: only PNG or JPG images are accepted.` | A drop mixed images with other files; only the images were attached. |
| `This turn would attach <n> references and the limit is 5 — characters count as references, so the <n> oldest image(s) will be dropped.` | A correction would push the plan past 5 references. Send it and the oldest images leave the plan, or remove some first. |
| `The poster took too long to generate. Reference images make it slower — try again, or with fewer of them.` | The plan timed out. Send again, with fewer references if it keeps happening. |

#### Reference Images and Characters

Reference images and pinned characters share **one budget of 5**. Each character counts exactly as much as an image, and characters have their own extra limit of 3.

| Example | Characters | Reference images |
| --- | --- | --- |
| Three characters pinned | 3 | 2 |
| Five images attached | 0 | 5 |

The composer shows one combined counter on the `Assets` pill and disables whichever side has run out of room. The pill's tooltip spells the count out, for example `4 of 5 references used — 2 images + 2 characters. Characters and images share the same limit.`

> **Note:** If a plan created before this shared limit existed holds more than 5 references, the app blocks `Create project` and tells you so. Send any correction in chat and the plan comes back trimmed and ready to create.

### Choosing a Design Style

A poster designed from zero takes a **design style**. Click the style pill (palette icon) below the prompt; in a phone browser, open `Options` and tap `Visual style`. The `Poster style` picker opens.

- **`Auto`** (the default, first tile: `Picks the style for your brief`). The planner reads your brief and picks the style that fits it, or none when your brief already describes its own look. The plan card names the pick (`Auto · <style>`).
- **One of 32 styles.** 10 looks that suit many sectors, and 22 styles made for one sector.

A style decides the layout, typography, palette, light, and rendering, and how the poster is revealed in the animation. It never changes what is shown: your subject, products, reference images, and characters stay recognisable.

| Picker part | What it does |
| --- | --- |
| Sector rail (`All styles`, then `By sector`) | `Food & drink`, `Fashion`, `Luxury`, `Beauty`, `Sport & fitness`, `Music & events`, `Tech & apps`, `Travel & hotels`, `Real estate`, `Kids & family`, each with its count. A sector lists the styles made for it first, then the looks that suit it (`made for it first, then looks that suit it`). In a phone browser the sectors are a row of chips. |
| `Your brief` dot | Marks the sector your prompt is about; the picker opens on it. |
| `Search styles` | Searches names, descriptions, and sectors across every style. With no match: `No style matches "<query>". Use Auto and the planner picks one for your brief.` |
| Tiles | An example poster per style, made for the open sector. `In use` marks the style the chat uses now. |
| Preview pane (wide screens) | The selected style large, its description, and its sectors (click one to open it). For `Auto` it plays a short demo and reads `Any sector: the plan names the style it chose, and you can switch it later.` |
| `Use <style>` / `Keep <style>` | Applies the selected style (`Use` / `Keep` in the bottom bar on narrower screens). A double-click on a tile applies it at once (`Double-click a style to use it`). |

| Style | Look | Suits |
| --- | --- | --- |
| `Neo Brutalism` | Giant grotesk type, editorial grid, acid colours | Tech & apps, Music & events, Fashion |
| `Bold Typography` | One or two huge words fill the poster | Sport & fitness, Music & events, Fashion, Tech & apps |
| `3D Elements` | Felt, glass and soft-plastic objects on pastel | Tech & apps, Kids & family, Beauty |
| `Retrofuturism` | 70s airbrush, chrome and glowing light | Music & events, Fashion, Tech & apps |
| `Vibrant Gradient` | Luminous fluid colour blooming around the subject | Tech & apps, Music & events |
| `Textures` | Fluted glass and liquid waves, minimal type | Tech & apps, Music & events, Luxury |
| `Swiss` | Strict grid, bold shapes, clean grotesk | Real estate, Food & drink, Music & events |
| `Cut-paper collage` | Halftone cut-outs, torn paper and tape | Fashion, Music & events |
| `Risograph` | Two overlapping inks, grain and misregistration | Music & events, Food & drink, Kids & family |
| `Cute 3D Mascot` | An original glossy 3D character as the hero | Kids & family, Tech & apps, Food & drink |
| `Splash` | The dish with its ingredients flying around it | Food & drink |
| `Dark & moody` | One dish under soft side light on dark slate | Food & drink |
| `Pop flat lay` | Overhead on a bold colour, graphic layout | Food & drink |
| `Magazine cover` | Studio portrait under a serif masthead | Fashion, Beauty |
| `Streetwear drop` | Hard flash, grain and sticker labels | Fashion, Sport & fitness |
| `Monochrome tonal` | Subject, set and type in one colour family | Fashion, Luxury, Real estate |
| `Quiet luxury` | One product, warm neutrals, lots of air | Luxury, Beauty, Fashion |
| `Noir & gold` | Black, gold foil and dramatic rim light | Luxury, Beauty, Music & events |
| `Art Deco` | 1930s travel-poster geometry and sun rays | Luxury, Travel & hotels, Music & events |
| `Water splash` | The product inside a frozen water splash | Beauty, Food & drink |
| `Texture macro` | An extreme close-up of the product's texture | Beauty, Food & drink |
| `Pastel podium` | The product on pastel podiums and spheres | Beauty, Tech & apps |
| `Raw motion` | Motion blur, grain and distressed type | Sport & fitness, Fashion |
| `Torn paper` | Black-and-white cut-out over torn colour | Sport & fitness |
| `Gig poster` | Screen-printed vintage concert poster | Music & events |
| `Festival collage` | Stickers, cut-out photos and a lineup | Music & events, Kids & family |
| `Chrome rave` | Liquid chrome lettering and lasers on black | Music & events |
| `Keynote reveal` | The product floating on black under rim light | Tech & apps, Luxury |
| `Glass & gradient` | A thick frosted glass slab with prismatic edges | Tech & apps |
| `Vintage travel` | Mid-century flat-colour illustration | Travel & hotels |
| `Golden hour` | Warm sunset editorial photography | Travel & hotels, Real estate |
| `Architectural minimal` | A bright building photo over a white band | Real estate, Travel & hotels |

The first ten are the looks. The pill shows a short name for some styles (`Bold Type`, `3D`, `Gradient`, `Collage`, `Mascot`, `Flat lay`, `Magazine`, `Streetwear`, `Tonal`, `Podium`, `Festival`, `Chrome`, `Keynote`, `Glass`, `Architectural`).

`Neo Brutalism`, `Bold Typography`, `Swiss`, `Magazine cover`, `Streetwear drop`, `Gig poster`, `Festival collage`, `Chrome rave`, and `Architectural minimal` are made of lettering: picking one puts words on the poster, and `Auto` never picks them for a poster you described without words.

**Changing the style of a plan.** After a reply the pill shows the plan's style (`Auto` when the planner picked it). Pick another style and send a correction (for example "try this style"): the poster prompt and the video prompt are rewritten in the new style, keeping the subject, the text, and the references. A correction sent without picking another style keeps the plan's style. The style pill is disabled while a reply is being written.

### The Poster Plan

The reply in the chat is a **poster plan** card. It shows:

- Its title and a chip for the pipeline used (`From zero` or `Imported poster`).
- Duration and aspect-ratio chips, and for a poster designed from zero a style chip: the style's name, or `Auto · <style>` when `Auto` picked it.
- The imported poster (`Poster`), or the reference images (`Assets · <n>`, numbered `Asset 1`, `Asset 2`…, the way the prompts refer to them) and the pinned characters.
- Three collapsible prompts: `Poster prompt` (only when designing from zero), `First frame prompt`, and `Video prompt`.
- The `Create project` action (`Creating…` while the project is made).

Keep typing in the chat to refine the plan ("snappier reveal", "different typography", "add light jazz music") and it is rewritten. You can attach new images with a correction; they are merged into the plan. If that pushes past the 5-reference budget, the oldest ones are dropped.

The plan that comes back is always the accurate record of what survived, so read the card rather than what you attached. The composer clears its attachments after every turn for exactly this reason.

> **Cost:** Writing a poster plan is a metered charge. The prompt-writing model reads your reference images, so more of them makes the plan cost more and take longer to produce.

### Creating a Poster Project

`Create project` opens the `Video settings` screen (with the plan's title beside it, and a back arrow, `Back to chat`). The plan preview (`Poster plan`) sits beside the form on wide screens and below it on narrow ones.

| Setting | What it does | Default |
| --- | --- | --- |
| `Aspect ratio` | From zero: `9:16`, `3:4`, `1:1`, `4:3`, or `16:9` (`The poster's shape, and the animation's.`). Imported poster: read-only, `Set by the poster itself.` | The plan's shape (`3:4` for a poster designed from zero) |
| `Mode` | `Lite`, `Pro`, or `Max` (see "Lite, Pro, and Max"). The line under it describes the chosen mode. | `Lite` |
| `Resolution` | `1080p` (`Full HD output.`) or `720p` (`HD output — faster to render.`). | `720p` |
| `Video duration` | A slider, `How long the animation runs, 1–15 seconds.` | The plan's length |
| `Images only` | `Stops after the poster images; skips the animation. Render it later from the project.` | Off |
| `Runtime` | `Where the poster animation is rendered.` A poster is one clip, so this is a **single choice**: one GPU (`Local GPU`, or a rented one, with `busy` or `<n> in queue` when it has work) or `Aificient Cloud`. The `Aificient Cloud` row reads `<Mode> · <resolution> · <n>s · ≈ X cr`, the estimated cost of these settings. Hidden while `Images only` is on. | `Aificient Cloud`, when it is available |

The aspect ratio you choose here is final: once the project exists it is read-only. The resolution, mode, and length can be changed later in the project's `Settings` tab.

On the web there is no local or rented GPU, so `Aificient Cloud` is the only runtime.

Creating the project also **starts its generation immediately**: the button reads `Start generation`, or `Start images` when `Images only` is on, with a summary such as `3:4 · 720p · Lite · 8s · Aificient Cloud`. If no runtime is chosen, the screen says `No render runtime is selected. You can still create the project with images only and render the animation later.`

| Notice | What it means |
| --- | --- |
| `No GPU is ready right now. Start your local runtime or spin up a rented instance before generating.` | `Lite` has nowhere to render: no GPU is running and Aificient Cloud is not available. Turn on `Images only`, or start a runtime. |
| `<Mode> renders on Aificient Cloud, which is not available right now. Pick Lite to render on your own GPU.` | `Pro` and `Max` need Aificient Cloud. Switch to `Lite`, or turn on `Images only` and render later. |

#### Lite, Pro, and Max

| Mode | What it gives | Where it renders |
| --- | --- | --- |
| `Lite` | `Lite renders fast and also runs on your own GPU.` The cheapest mode. | Your GPU (local or rented) or Aificient Cloud |
| `Pro` | `Pro gives smoother, more detailed motion. Renders on Aificient Cloud.` | Aificient Cloud only |
| `Max` | `Max gives the best motion and detail. Renders on Aificient Cloud.` | Aificient Cloud only |

Every new poster starts on `Lite`, on every plan. Picking `Pro` or `Max` hides the GPUs and selects `Aificient Cloud` for you.

> **Cost:** `Pro` costs more than `Lite`, and `Max` more than `Pro`; `1080p` costs more than `720p`, and in `Pro` and `Max` several times more. The `Aificient Cloud` row updates its `≈ X cr` estimate as you change the settings, so check it before you start. The charge is settled when the render is submitted.

> **Note:** On Aificient Cloud an animation is a whole number of seconds from 4 to 15. A length under 4 seconds renders as 4 seconds.

### AIFICIENT DESKTOP: The Poster Canvas

The canvas shows the poster's own chain, left to right: project, assets, poster prompt, poster image, first frame prompt, first frame, video prompt, and final video.

- The references design the **poster**. The **first frame** is derived from the finished poster alone, not from the references or character faces. The animation then runs between the frame and the poster.
- An imported poster has no `poster prompt` step, so that column is closed up and the artwork sits one step after the assets box.
- The project card's `Style` row reads `Imported poster`, or `Designed from zero` followed by the design style (for example `Designed from zero · Splash`).
- The three prompt nodes are clickable and open the rewrite modal (see "Editing a Poster").
- The media nodes (`Poster`, `First frame`, `Final video`) show the designed or imported poster, the first frame, and the final animation, each with a progress state while it is being generated.
- Under each finished media node there is a `Download` button and a delete button (an imported poster has `Download` only; it is your own file). The `Final video` node has a download icon, `Publish` (`Publish this video to TikTok, Instagram Reels, or YouTube Shorts`), and the delete button.
- The `Final video` node plays inline (play/pause and a seek bar) and carries the like/dislike controls in its header once the clip is playable. Click any preview to open it full screen.
- The poster's earlier versions open from a badge on the `Poster` node (the `First frame` node for an imported poster); see "Earlier Versions of a Poster".
- Poster previews are shown at their real proportions, so a `3:4` or `9:16` poster is not cropped to fit the node.

### AIFICIENT DESKTOP: The Poster Sidebar

The right sidebar of a poster project has three tabs: `Plan`, `Assets`, and `Settings`.

#### Plan

`Plan` is the outline. Click any row to centre the canvas on that node.

- `Project` and `Assets` (with a count of references).
- The three prompts: `Poster prompt` (from zero only), `First frame prompt`, `Video prompt`.
- The three generated items: `Poster image`, `First frame`, `Final video`.

Each generated item shows its state: `Not generated`, `Queued`, `Generating N%`, `Generated`, or `Failed`. For an imported poster, `Poster image` reads `Imported`.

#### Assets

`Assets` lists the poster's reference images together with whatever the generation has produced, with download and focus actions.

#### Settings

`Settings` is a poster's whole video configuration, and it is deliberately small. It shows the settings saved with the project.

- `Format` — `Aspect ratio` (read-only, `Set by the poster`) and `Resolution` (`1080p` or `720p`).
- `Render` — `Mode` (`Lite`, `Pro`, or `Max`, with the mode's one-line description under it) and `Video duration` (1 to 15 seconds).

Changes are staged until you select `Apply changes` (it reads `No changes to apply` when nothing changed, then `Applying` and `Applied`), or discard them with the circular-arrow button (`Discard changes`). While there are unsaved changes the footer warns `Unsaved video settings` and the render action is blocked, because a render always uses the **saved** settings: change the settings, `Apply changes`, then render. A save that fails shows its reason in the tab (`Unable to save video settings` when there is none).

New settings apply to the next render; an animation already rendered keeps its own. To get the new settings on an existing animation, delete it (or let `Edit with AI` regenerate it) and render again.

> **Note:** None of the History settings (captions, guidance scales, speech pace, voice delays, transitions) exist for a poster.

#### Sidebar Footer

The footer holds the same actions as a History project:

- `Stop Generation` while a run is active.
- An `Aificient Cloud` status chip while the clip is in the cloud queue: `Aificient Cloud: 1 in queue`, then `Aificient Cloud: rendering` with a percentage. Its tooltip reads `The poster animation is rendering on Aificient Cloud. It finishes automatically once the clip is delivered.` (prefixed `Started on <place>.` when another device started it).
- A `Generating on <place> N%` chip while another device is generating the poster. Starting a generation here then fails with `This project is being generated on <place>.`
- Otherwise, the `Resume Generation` menu. Once the animation exists, `Publish` sits beside it in the same row (and `Resume Generation` shortens to `Resume`).
- When everything has been generated, `Download` (tooltip `Download the animation`) takes the place of `Resume Generation`, beside `Publish`.

In a phone browser the sidebar is the `Details` sheet: the floating pill beside `Details` reads `Resume` (or `Download` when everything is generated), and `Publish` sits at the foot of the sheet.

### Rendering and Resuming a Poster

`Resume Generation` on a poster offers two actions:

- A **single** runtime choice (`Local GPU`, a rented GPU, or `Aificient Cloud` with `<Mode> · <resolution> · <n>s · ≈ X cr`) and `Add to render queue` to render the animation with the **saved** settings. Missing poster images are regenerated first automatically, so this is the "finish the poster" action.
- `Images only` (`Skip the animation render`), which fills in the missing poster and first frame without rendering the animation. These are cloud tasks and need no GPU.

The trigger's tooltip says where the project stands: `Some generated assets are missing`, or `Poster generation is complete`. Once everything has been generated, the trigger becomes `Download` (see "Sidebar Footer").

When the saved mode is `Pro` or `Max`, the GPUs stay listed but greyed out, with the tooltip `<Mode> renders on Aificient Cloud only. Switch to Lite in Settings to use this GPU.` If Aificient Cloud is not available its row reads `Unavailable` (`Aificient Cloud rendering is not available`).

`Add to render queue` is disabled while the `Settings` tab has unapplied changes (`Generation changes pending to be saved`; the menu also warns `Generation changes pending to be saved!`) and once the animation exists (`The animation is already rendered`).

GPU renders join the same per-GPU queue as History scene videos, so a busy GPU is still a valid choice. Cloud renders appear in `Generation assets > Aificient Cloud` alongside other jobs. Either way the finished clip lands as the project's final video; there is nothing to burn or stitch afterwards, so the project completes when the clip is delivered. With desktop notifications on, you are told `Poster ready` (or `Poster images ready` after an images-only run).

> **Note:** If you close the app while a poster render is in progress, reopening the project reattaches to it and the sidebar and canvas pick the progress back up. The same goes for the poster or its first frame while it is being drawn: the app follows that image again instead of drawing it twice. Starting a generation before it lands shows `The poster's picture is still being drawn. Wait for it to finish, then try again.`

> **Note:** In `Pro` and `Max`, a poster designed from zero that shows people can take a little longer to start: the app clears it with the video provider first, automatically. An imported poster that is a photo of a real person cannot be animated in `Pro` or `Max`; use `Lite`.

#### Messages You May See

These come back on the `Final video` node and in the generation error summary when a `Pro` or `Max` render is refused or fails. A render refused when it is submitted is not charged.

| Message | What it means |
| --- | --- |
| `The video provider doesn't take photos of real people in Pro or Max. Animate this poster in Lite instead.` | Your imported poster shows a real person. Switch the `Mode` to `Lite`, `Apply changes`, and render again. |
| `The video provider wouldn't approve the people in this poster. Animate it in Lite, or change the poster and try again.` | The people in a poster designed from zero were not accepted. Use `Lite`, or rewrite the poster prompt. |
| `The video provider refused the people in this poster. Animate it in Lite instead.` | The people could not be cleared right now. Use `Lite`. |
| `Too many images were registered with the video provider in the last few minutes. Try again shortly.` | A short wait is needed. Render again in a few minutes. |
| `Couldn't register this poster with the video provider. Try again in a minute.` | A passing failure. Render again shortly. |
| `This poster couldn't be animated in this mode. Try it in Lite.` | `Pro` and `Max` didn't take the poster image. Use `Lite`, or change the poster. |
| `The video provider's safety filter refused the animation's description. Change it and try again.` | Rewrite the video prompt. |
| `The video provider's safety filter blocked the finished animation. Render it again, or change the animation's description.` | The result was blocked after rendering. |
| `The video provider rejected this animation's settings. Try another mode or length.` | Change the mode or the length in `Settings`. |
| `Poster animation in Pro and Max is unavailable right now. Try again later, or animate it in Lite.` | The service is down for these modes. |
| `The video provider timed out before animating this poster. Render it again.` | Render again. |
| `The video provider no longer knows this animation. Render it again.` | Render again. |
| `The video provider couldn't animate this poster. Try again, or animate it in Lite.` | Any other refusal. |

### Editing a Poster

Click any of the three prompt nodes on the canvas to rewrite it. Type the replacement yourself, or describe the change and let the AI rewrite it. This is the same modal used for scene text in a History project.

Editing a prompt invalidates everything downstream of it. The modal spells out exactly what will be deleted **for this project as it stands today**.

| Prompt you rewrite | What is deleted | What is kept |
| --- | --- | --- |
| Poster prompt | The poster image, the first frame, and the animation | — |
| First-frame prompt | The first frame and the animation | The poster |
| Video prompt | The animation | Both images |

If nothing has been generated from that prompt yet, the modal says so and the edit only updates the plan. After a rewrite that removed images, `Regenerate images` in the modal refills them straight away. The animation is rendered from the sidebar's `Resume Generation` menu, where the runtime choice lives.

What a rewrite deletes is kept first as an earlier version of the poster, so you can bring it back (see "Earlier Versions of a Poster").

#### Deleting Generated Media

The delete buttons on the media nodes cascade the same way. Each button's tooltip states what it takes with it.

- Deleting the poster also removes the first frame and the animation.
- Deleting the first frame also removes the animation.
- Deleting the animation leaves both images.

> **Warning:** Deleting the animation asks first (`Delete this video?`, subtitled `The animation`: `The video is deleted and the next Resume Generation renders it again. The old one is kept in its earlier versions, so you can bring it back.`, with `Cancel` and `Delete video`). Deleting the poster or the first frame does not ask. Rendering again costs credits again.

Before any of these deletes, the poster as it was (poster, first frame, and animation) is kept as an earlier version, so you can put it back from the versions badge (see "Earlier Versions of a Poster").

`Edit with AI` works on a poster too. Ask it to rewrite a prompt, regenerate the poster, the first frame, or the animation, change the mode (`Lite`, `Pro`, or `Max`), resolution, or length, estimate the animation's cost, or render it on Aificient Cloud (see "Edit with AI").

### Earlier Versions of a Poster

Making a poster again never loses the previous one. Before the app replaces or deletes the poster's media, it keeps the poster as it was (the designed poster, its first frame, and its animation, whichever exist) as an **earlier version**. A version is kept when:

- the poster or the first frame is drawn again over an existing one;
- a new animation replaces the old one;
- you delete the poster, the first frame, or the animation;
- a prompt rewrite deletes what the prompt made.

The last **10** versions are kept; older ones are deleted for good. Keeping them costs no credits.

**Opening them.** When a poster has earlier versions, a dark badge (a clock-arrow icon and a number) sits in the top-left corner of the `Poster` node on the canvas (the `First frame` node for an imported poster, whose artwork never changes). Point at it and it reads `<n> previous versions`. Click it to open `Earlier versions` (subtitled `Poster`):

- `Using an earlier version swaps it with the current one, which stays in this list. The last 10 are kept.`
- The poster on show comes first, marked `Current`, with no button.
- Each version is numbered by when it was made (`Version 1` is the oldest kept), with its age (`just now`, `5 min ago`, `2 h ago`, `yesterday`, `3 days ago`, or a date) and what it holds (`Poster · First frame · Animation`). Click a video to play it, with sound; one plays at a time.
- `Use this one` (`Put this version on show; what is on show now is kept in this list`) puts that version back on the canvas.
- The trash button (`Delete this version`) asks again: `Delete for good` deletes it, `Keep` cancels.

**Restoring.** The poster on show becomes a version itself, so you can go back and forth. The canvas then shows exactly what the version had: a version without an animation leaves `Final video` empty, and you render it with `Resume Generation` (which costs credits). Restoring regenerates nothing and charges nothing.

You cannot restore or delete a version while the poster is being made; the dialog says `The poster is being made right now. Its earlier versions can be used again once it is done.` A failed action shows `Could not restore that version.` or `Could not delete that version.` When none are left the dialog reads `No earlier versions left.`

### What Posters Do Not Have

- **Captions.** There is no narration track to transcribe, so there is no caption step and no captioned-clip column.
- **Stitching.** A poster is one clip; the render is the final video.
- **Scene tools.** No scene list and no character node editing inside the project. A poster's characters come from your library at plan time.
- **Transitions.** There is only one clip, so there is nothing to join.
- **A design style for imported posters.** The style picker is for posters designed from zero; an imported poster keeps its own look.

### A Note on Poster Reference Images

Poster reference images stay in your **assets folder**; they are not copied into the project. The same image can therefore back several posters.

> **Warning:** Deleting an image from your assets breaks every poster that references it. The app tells you the reference is no longer in your assets folder; attach it again in a chat correction to continue.

### AIFICIENT IOS APP: Poster Projects

Open a poster from the side menu (`Posters`).

- **Heading.** `Poster` (or the style's name), with chips: `From zero` or `Imported`, the shape, the quality and resolution, and the length (`Ns`).
- **The run card**, while it generates: `Drawing the poster`, `Drawing the first frame`, `Sending to Aificient Cloud`, `Animating the poster`.
- **The animation.** It plays at the top. While it renders, the still shows `Animating · N%` or its place in the queue; before anything exists, `Nothing generated yet`.
  - A number on the frame opens the earlier versions (`Previous versions`, `Use this one`, `Delete`). During a run: `The poster is generating. Wait for it to finish to change versions.`
- **If the render failed:** a card says why (or `The animation didn't render.`) and `Its credits were refunded.` When the poster isn't set to `Lite`, the card offers `Animate in Lite` with its price.
- **Rating and publishing.** `How is this animation?` has thumbs up and down (a thumbs-down opens `Why the dislike?`). `Publish` (`Straight to your accounts`) posts the animation to TikTok, Instagram or YouTube.
- **The next step:**
  - Stills missing: `Generate the stills and the animation`, or `Or only the stills`.
  - Otherwise: `Animate the poster` (`Ns of motion, rendered in the cloud`, with the price).
- **`Stills`.**
  - The two pictures: `Poster` (or `Imported poster` when you brought your own) and `First frame`.
  - Each has a `…` menu with `Draw it` / `Draw it again` and `Delete`. An imported poster can't be drawn again.
  - `Draw the poster again?` deletes the poster, the first frame and the animation, then draws the poster and its first frame again.
  - `Draw the first frame again?` deletes the first frame and the animation. The poster is kept.
  - `Delete the poster?` deletes the poster, the first frame and the animation. `Delete the first frame?` keeps the poster.
- **`Settings`**:
  - `Prompts`: `Poster prompt`, `First frame prompt`, `Video prompt`. Each has `Edit`, by hand (`Manual`) or `AI` (`Rewrite with AI`).
    - Saving the poster prompt deletes the poster, the first frame and the animation.
    - Saving the first frame prompt deletes the first frame and the animation.
    - Saving the video prompt deletes the animation.
    - Drawing or rendering them again costs credits.
  - `Video settings` (its summary reads, for example, `Lite · 720p · 8s`, or `Unsaved changes`):

    | Setting | Options |
    |---|---|
    | `Quality` | `Lite` (renders fast and costs the least), `Pro` (smoother, more detailed motion), `Max` (the best motion and detail) |
    | `Resolution` | `1080p` / `720p` |
    | `Aspect ratio` | Read-only: `Set by the poster.` |
    | `Video duration` | 4–15 seconds |

    - Saving keeps the current animation (`Saving keeps the current animation. Render it again to apply the new settings.`).
    - `Render the animation again` (with its price) asks `Animate again?`: the current animation is deleted and the poster goes back to Aificient Cloud with the saved settings. The button waits until your changes are saved.
    - The foot bar has `Discard` / `Save settings`.
  - `References`: `None`, or `N images`, the references used to design the poster.
- **Sharing.** The toolbar's share button saves the animation (`<project>_poster_final.mp4`).
- **`Edit with AI`**, top right, can change prompts and render the animation for you, quoting the price first.

To delete only the animation and keep both stills, use the desktop or web app. On the phone, the animation goes when you draw a still again or render the animation again.

#### Messages You May See

| Message | When | What to do |
|---|---|---|
| `The animation didn't render.` · `Its credits were refunded.` | A render failed | Tap `Animate in Lite`, or `Render the animation again`. |
| `The poster is generating. Wait for it to finish to change versions.` | Earlier versions opened during a run | Wait. |
| `Nothing generated yet` | A new poster | Tap `Generate the stills and the animation`. |
| `Unsaved changes` | `Video settings` changed but not saved | Tap `Save settings` or `Discard`. |


## 22. Edit with AI

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. Both apps share the assistant and each project's conversation; the iOS app's sheet is under "AIFICIENT IOS APP: Edit with AI". The iOS app has no assistant in Faceless films.

`Edit with AI` is an assistant that edits the open project for you. Tell it what to change in plain words ("regenerate the image of scene 2", "make scene 3's narration more dramatic", "add a proof scene after scene 3", "turn captions on with a bold font").

It runs the same actions the board's own buttons run, then tells you what it did. It also answers questions about the project ("summarize scene 3", "how long is the video?", "what should I check before this goes out?").

It works in every kind of project: Shorts (`Video`, `3D Animation` and `Edit`), Poster, UGC, and Faceless films. It is on the desktop app and the web, in a phone browser (except in Faceless films, which a phone browser only reads), and in the AIFICIENT IOS APP except in Faceless films (see "AIFICIENT IOS APP: Edit with AI"). Your conversation with it is saved with the project and is the same in the desktop app, the web app, and the iOS app (see "Your Conversation Is Saved").

> **Note:** It is not the Support Assistant. `Ask AI` (top-right) answers questions about the app from this guide and never changes anything. `Edit with AI` works only on the open project, changes it, and can spend credits.

### AIFICIENT DESKTOP: Opening It

**Where:** the `Edit with AI` bar in the bottom-right corner of the board, once a project is open. In a Faceless film it sits in the bottom-right corner of the script view; in the timeline view the assistant is the `AI` tab of the right sidebar instead (see "In a Faceless Film").

1. Click the bar, or press `Ctrl+K` (`⌘K` on a Mac; the bar shows the shortcut). Focused, it reads `Ask AI to change anything…`; while the assistant works it reads `Working on your project…`.
2. Type a request and press `Enter` to send it and open the window. `Enter` on an empty bar just opens the window; `Esc` clears the bar. A request longer than about eight words opens the window while you type, and your text moves into the window's message box so you can keep writing.
3. The window grows from the corner, titled `Edit with AI` with `Short · <name>`, `Poster · <name>`, `UGC ad · <name>`, or `Documentary · <name>` (any Faceless film) under it.

Once there is a conversation, the bar shows an `Open the conversation` button (a small up chevron) that brings the window back. If the assistant finishes while the window is minimized, a small white check appears on the bar's atom until you open it: your answer is ready.

Window controls:

- Drag its top edge, its left edge, or their corner to make it bigger. It stays anchored to the bottom-right corner, within the board. The size is remembered on this device.
- `Start over` (the ↺ button, tooltip `Start over: delete this chat`) appears once there are messages. It deletes the conversation, so it asks first: the first click turns it into a red `Delete the chat?`, and a second click within a few seconds deletes it. Press `Esc`, click elsewhere, or wait, and nothing is deleted. The conversation goes on every device and cannot be brought back; the project itself is not changed. `Start over` is disabled while the assistant works.
- `Minimize (Esc)` (the minus button) or `Esc` folds the window back into the bar. The conversation, and any work the assistant is doing, carries on.
- While the window is open, `Ctrl+K` (`⌘K`) puts the cursor in its message box.

An empty window shows `Edit with AI`, one line for the project type, and three requests you can click to send:

| Project | First line | Suggested requests |
| --- | --- | --- |
| Shorts | `Tell me what to change in the story, or ask anything about it.` | `Regenerate the image of scene 2`, `Make scene 3's narration more dramatic`, `Turn captions on with a bold font` |
| Poster | `Tell me what to change in the poster, or ask anything about it.` | `Make the motion slower and more elegant`, `Regenerate the poster image`, `Set the animation to 8 seconds` |
| UGC | `Tell me what to change in the ad, or ask anything about it.` | `Make scene 1's hook punchier`, `Add a proof scene after scene 3`, `Draw the storyboards of every scene` |
| Faceless | `Tell me what to change in the script, or ask anything about it.` | `What should I check before this goes out?`, `Make chapter 1 open harder`, `Research chapter 3 again, more on the people` |

#### In a Phone Browser

In a phone browser (the web app narrower than 768 px) the bar is a pill labelled `Edit with AI` (`Working…` while busy) just above the `Details` pill. A small check on its atom means an answer is waiting. Tap it to open the assistant as a bottom sheet, and type your request there. The sheet has the same `Start over` (tap it twice) and minimize buttons as the desktop window. Tap outside the sheet, or the minimize button, to close it; the conversation stays.

A Faceless film shows no assistant in a phone browser, because a phone browser only reads Faceless projects. The AIFICIENT IOS APP has no assistant in Faceless films either; in its other projects it opens its own sheet (see "AIFICIENT IOS APP: Edit with AI").

#### In a Faceless Film

- **Script view:** the same `Edit with AI` bar and window as in other projects.
- **Timeline view:** the assistant is the `AI` tab (atom icon) of the right sidebar, after `Edit`, `Media`, `Music`, and `Project`. `Ctrl+K` (`⌘K`) switches to it and puts the cursor in its box. Once there is a conversation, a `Start over` button sits at the top of the tab: click it, then click `Delete the chat?` within a few seconds.
- Selecting something on the timeline switches the sidebar back to `Edit`. The conversation stays; click `AI` to return to it.
- Both views share one conversation per film.

### Talking to It

Type in `Tell me what to change…` and press `Enter` (`Shift+Enter` adds a line). A message can be up to 4000 characters; a counter (`<n>/4000`) appears near the limit. One message can ask for several things at once ("the image of 2 and the narration of 3 and 5"): the assistant handles each one and reports each outcome. It answers in the language you write in.

While it thinks it shows `Thinking…`; while it works, `Working on the project — you can keep using the board.` One message runs up to 12 steps; a bigger job stops there, and you can ask it to go on.

`Stop` (the square button) ends the current turn and shows `Cancelled.`; anything already produced is kept. Work it started that runs on its own, such as clips queued in Aificient Cloud or a job on a Faceless film, keeps going: ask the assistant to stop the generation (or the job), or stop it from the board.

When an answer is complete, a small check (`Answer ready`) shows under it. An answer that ends with a question for you has no check until you reply.

Under each answer a timeline lists every action it ran in plain words. The running one is marked with a small moving ring, sometimes with a progress note under it; a failed one turns red with its reason. Examples: `Reading scene 3`, `Rewriting the narration of scene 3`, `Adding a scene at position 4`, `Changing the narrator voice`, `Turning captions off`, `Estimating the render cost`, `Rendering the missing clips`, `Setting the transition into scene 4`, `Adjusting the animation of scene 2`, `Changing the whole film`, `Searching the web`, `Laying the song on the video`, `Composing a song`, `Fixing the pronunciation in scene 2`, `Editing chapter 3`, `Editing the timeline of chapter 1`, `Pricing the pictures`, `Asking you`, `Looking at scene 3`, `Looking at the film's pictures`.

The assistant remembers the last 10 messages of the conversation; repeat anything older that still matters.

### Your Conversation Is Saved

Each project keeps one conversation with the assistant, saved in your account each time it finishes answering (or fails, or you press `Stop`). Quitting the app or reloading the page does not lose it. It is the same conversation in the desktop app, the web app, and the iOS app (a Faceless film's only on a computer).

- The first time you open the assistant in a project after starting the app (or loading the web page), the window shows `Loading the conversation…` while it reads the saved conversation, then picks up where it left off. Wait for it to load before you type.
- Cards stay readable: questions show the answer you gave, and pictures the assistant looked at reopen from their card.
- A step that never finished shows `Stopped` in red, for example one cut off on another device.
- `Start over` deletes the conversation on every device. Deleting the project deletes it too.

### What It Can Do

What it can do depends on the kind of project. In every project it can also rename the project and answer questions about it.

#### Shorts (Video)

- Read a scene or the whole story, and summarize it.
- Rewrite a scene's narration, its description (what the first frame shows), or its character reference (each character's pose, expression, gaze, and action), word for word or from an instruction ("make scene 4 more dramatic"). What depends on it is made again.
- Regenerate the images or the narration of several scenes at once.
- Add a scene written from a brief at any position (by default it rewords the scenes on either side so the story flows), delete scenes, or reorder them.
- Change a scene's cast or assets.
- Create an asset, dress a character with up to 3 assets, or place an asset from one instruction ("Ana buys the watch instead of the stone in scene 3").
- Add, edit, or remove a character, or draw a character again (never the narrator, never a library character).
- Change the narrator's voice, or set the speech pace (slow to fast) for the whole project. There is no per-scene speed or emotion: for "more expressive" it rewords the narration or suggests another voice.
- Change the video settings: resolution, aspect ratio, `Lite` or `Pro`, the pause before the narration, the clip's own sound volume, the seconds kept after the narration, and the crossfade. They apply to future renders and the next stitch.
- Turn captions on or off and style them; list the caption fonts by kind ("the TikTok font", "something rounder"); make captions for scenes that already have clips.
- Run `Resume Generation` for the missing images and narration, or for the captions and the final video. Both run in the app; neither renders video.
- Estimate the cost and render the missing clips, or render chosen scenes again, on Aificient Cloud.
- Stitch the final video.
- Suggest and set transitions.
- Music: list your songs, put a song under the whole video or under a stretch of it (where it starts, how long it plays, and from which point in the song), make the music quieter or louder or change its fades, one clip or all of them at once ("the music a bit lower"), and take one clip or all the music out. All of this is free, and the final video is mixed again in seconds. It composes a new song with AI only after you confirm its price (see "Music Node").
- Suggest voices.
- Read the web research the script was written from, and look one more question up on the web (see "Looking Something Up in a Short").
- Stop a generation.
- Look at a scene's clip or picture before judging or fixing it (see "Looking at a Scene").

#### Shorts (3D Animation)

An animated short has no cast, no assets, no still images, and no rendered video clips, so the assistant refuses those requests and says what to use instead. Narration, voices, speech pace, captions, transitions, music, stitching, the web research, and adding, moving, or removing scenes work as in a video short. On top of that it can:

- Estimate what animating scenes costs, at the project's quality or another, or what adjusting them would cost instead.
- Animate the missing scenes: it records any missing narration, animates every scene without a clip, then makes the captions and the final video.
- Adjust a scene's animation in words ("make the label bigger, and let the rocket leave sooner"). Everything else in the scene stays; this is the cheaper change.
- Redo a scene's animation from scratch, as it is directed or showing something else ("show the volcano cut open instead", which also rewrites that scene's description), optionally at another quality for that scene alone.
- Change the whole film: how a thing that comes back looks, the world, or the colours ("make the rocket red", "set it at night"), for one flat price whatever the number of scenes. It needs a short of two scenes or more.
- Change the film's title font, the font of the big words and numbers in every scene (any caption font the short's language can use, or the animation's own). Scenes already animated are filmed again in the new font for a small price each; with nothing animated yet it is free. It is not the captions' font.
- Set the animation quality (`Low`, `Medium`, or `Max`) for the scenes animated from then on. This is free: nothing is animated again.
- Make a scene open on the last frame of the scene before, or cut to it. The scene must be redone for that to show.
- Look at a scene's animation, frame by frame, before judging or fixing it (see "Looking at a Scene").

If you ask one scene for a change that belongs to the whole film (the rocket's colour), it says so and offers the whole-film change instead. A changed scene loses its captioned cut and the final video; ask it to finish the video when you want the final.

#### Shorts (Edit)

An Edit is an animated short cut from real photos, so what the 3D Animation list says holds, with these differences:

- It has no captions to turn on or style, no title font, no animation quality, no whole-film change, and no scene that opens where the one before ended (every scene cuts). Its words are part of each scene's picture: to change a scene's words on screen, ask for that change in the scene.
- Adjusting a scene in words, or redoing it as directed or showing something else, costs one scene's price either way. Afterwards it tells you what the new cut shows next to the old one, shot by shot, and says so plainly when little changed.
- Ask what the missing scenes cost and it quotes one price per scene, plus the film's pictures once, with the first scene, priced by how many are found.

It also works on the film's pictures, the ones in the `Assets` box on the board:

- List them: what each one shows, where it came from, whether it is cut out, which scenes show it, which scenes still show an older version of it, which pictures were not found, and the prices. Free.
- Add a picture: a real photo found on the web (the default, for anybody or anything real) or one made with AI (for what does not exist). It is cut out as a PNG, or kept whole for a place or a photo that fills the screen. You are charged only if it comes out. A film holds a limited number of pictures; when it is full, delete one first. A new picture is used by the scenes cut from then on.
- Change a picture: get another one in its place, optionally described ("younger, smiling, in the nineties"). This is also how to get one that was not found. A picture made with AI can instead be edited in words ("make it gold, turn it to the left"). You are charged only if it comes out.
- Correct what a picture shows, in words ("Kim Kardashian, not Kourtney"), so the scenes cut from then on use it in the right place. Free.
- Bring back a picture's previous version (ask again to return to the newer one). Free.
- Delete a picture from the film. It is free but cannot be undone, so it asks first. Scenes that show it keep showing it until they are cut again.
- Put a picture into a scene that is already cut, where it fits what is said there. This adjusts that scene, at a scene's price, in a minute or two. A scene not cut yet needs nothing: every scene cut from then on can use every picture.
- Film again the scenes that still show a picture as it was before a change, with the pictures as they are now, for a small price per scene. No scene is rewritten. It offers this after you change a picture, and asks before it runs.

It never makes a real person with AI and never alters a photo of somebody or something real. For those it finds another real photo, or you upload your own in the `Assets` box (not from the chat). A changed picture does not change any clip until its scenes are filmed again. A scene filmed again loses the final video: ask it to finish the video when you want the final.

An empty window in an Edit suggests `Which pictures does the film use?`, `Add a real photo of the main place in the story`, and `Make scene 2 punchier`.

#### UGC Ads

- Read a scene or the whole ad, and summarize it.
- Rewrite a whole scene from one instruction ("make it funnier", "move it to the kitchen"), and render it right away if you ask.
- Set exact scene fields: title, beat, shot, camera, location, shot detail, where the product stands, how the line is spoken, the line, the silent seconds before it, action, sound, length, references, and the transition it comes in with.
- Set a scene's on-screen texts (up to 3, each with a position, style, size, font, and timing). Only the finished cut is redone; the clip is kept.
- Add (up to 10 scenes), delete, or move scenes.
- Edit the product (or service) facts: name, description, key points, offer, call to action, and for a product its real size and how it is used (in the hand, standing on a surface, or worn). A new size or way of use changes every scene's clip.
- Create a new reference image drawn with AI: an object the ad shows, another product photo, a new location, a new person on camera, or an animal that appears in more than one scene (it joins the cast and never speaks). An object, product photo, or animal can go straight into the scenes that show it, and those scenes' action is rewritten to show it. Your own photos are uploaded from the asset panel, not here.
- Draw a generated reference image again (never your own photos), optionally from a new description. To put something you have as a picture onto it, such as your logo, a pattern, or a print, name that picture. It can copy up to 3 of the ad's other reference images onto the new one exactly, instead of inventing them, for that drawing only. For an object, what the video reads it as is rewritten from the new picture, and its short name changes when the old one no longer fits. It then tells you which scenes use it: their clips need rendering again, and a scene whose action still describes the old look needs rewriting first, which it can do.
- Draw storyboards.
- Read the lines again or change the ad's voice.
- Fix words a clip says wrong, and cut out words it adds (a word said twice, an extra "la"), without rendering it again, for a fraction of a credit; or undo that fix for free, which puts the clip back as delivered (see "The Read Check").
- Change the render settings: `Lite`, `Pro`, or `Max`, the resolution (`Lite` is 720p only), and captions with their style. The style is either `Classic` (one font, the spoken word highlighted) or a template:

  | Template | What it looks like |
  | --- | --- |
  | `Editorial` | Creator style: bold and light words mixed with a big handwritten key word, all in one warm tone. |
  | `Bold stack` | Heavy capitals around one huge key word in your accent colour. |
  | `Pop chaos` | Cartoon capitals at playful tilts, the key word in a new colour every time. |
  | `Signature` | Clean capitals and serif words, the key word signed across them in script. |

  A template brings its own fonts and sizes. It keeps the position and the colours of the text and of the key word, and a newly picked template starts from its own colours unless you name others. If a template's fonts cannot write the ad's language, the captions come out as `Classic`. Turning captions on or off redoes the finished cuts and the final video; the clips are kept.
- Estimate and render scenes on Aificient Cloud.
- Delete one scene's clip.
- Suggest or set transitions.
- Music: list your songs, put a song under the whole ad or under a stretch of it, change its volume and fades, take music out, or compose a song with AI once you confirm its price (see "Music Node").
- Suggest voices.
- Stop a generation.
- Look at a scene's clip, or its storyboard before it has one, before judging or fixing it (see "Looking at a Scene").

In a silent ad nobody speaks: the assistant gives no scene a spoken line and the ad no voice, and changes what a scene says through its on-screen texts.

#### Posters

- Read the plan.
- Look at the poster and the animation's first frame as they are now, so you can point at what you see ("the title at the top", "the man on the stairs"). Words in the pictures are treated as part of the artwork.
- Rewrite the poster prompt (only for a poster designed from scratch), the first-frame prompt, or the video prompt, word for word or from an instruction.
- Regenerate the poster, the first frame, or the animation.
- Set the tier (`Lite`, `Pro`, or `Max`), the resolution, and the length (1 to 15 seconds).
- Estimate and render the animation.
- Stop a generation.

#### Faceless Films

The assistant works on the outline, the script, and each chapter's timeline. It never adds a figure, date, name, or claim that is not in the chapter's sourced facts; to bring in new facts, it researches the chapter again.

- Read a chapter in full, its sourced facts with the pages they come from, its timeline, or the film's thumbnails.
- Tell you what to check before the film goes out: paragraphs flagged for a figure with no source, or a figure the paragraph does not cite.
- Edit a paragraph's text. This is free; the paragraph keeps its citations and its figures are checked again.
- Edit the outline: the film's title, logline, or angle, or a chapter's title, goal, or length. This is free, and nothing is rewritten until you ask.
- Write the script that is missing, continue a paused job, or rewrite chapters, optionally with an instruction that researches them on the web again. This costs credits and runs on the server for several minutes.
- Narrate one paragraph now (the cheap way to fix a sentence you edited), or every paragraph not narrated yet.
- Plan the visuals of chapters, then draw the pictures the plan asks for. Before drawing, it tells you the archive films it would read (by name), the pictures, AI videos, and animations, and their price, and it starts only after you agree.
- Search the photo and video libraries (and the pages the chapter cites) and put a result in a shot, for free, whatever its licence. Each item is credited in the film.
- Draw one AI picture for a shot (the price of one image). It never draws a subject that must be real: it finds real media, asks you for an upload, or draws a stand-in that does not show the subject.
- Edit a chapter's timeline: split a segment, move a cut, delete or swap segments, show a project file in a shot or clear it, add, move, or remove overlays, set their position, and set transitions. Cuts snap to words, and each change is one step you can undo.
- Set the slow camera move over still pictures (free).
- Animations: add a template from the kit or change its words, values, or timing (free); improve an animation with AI, or write a new one made for its moment (a flat price by length, after you agree); switch an animation between over the picture and full screen; plan the animations of chapters (costs credits).
- Music: search the free music library and put a track under chapters, turn the music on or off, or set how loud it plays under the voice (all free). It composes AI music for chapters only when you ask (costs credits).
- Make YouTube thumbnail options (the price is quoted first; a film keeps 12 options at most).
- Export the film. On the desktop app the export is free; on the web a first export costs credits by the minute of film, and later exports pay only for what changed. If shots are empty or paragraphs are not narrated, it asks before exporting a draft.
- Stop the job running on the film (writing the script, narrating, planning the visuals, drawing the pictures, or exporting). What the job finished stays.

While a job is writing the script, the script cannot be edited. A paused job is waiting for credits.

#### Looking Something Up in a Short

A short whose brief was about the news or something recent was written from facts read on the web, and the project keeps them. The assistant reads those facts before it writes narration itself, and it never states something recent or changing from memory.

It can look one more question up on the web, add what it finds to the project's research, and then write the narration from it. A search costs credits whatever it finds and takes about half a minute, so the assistant searches only when you ask in so many words ("search", "look it up", "update it with the latest"), or when you agree to a search it proposes for something recent the research lacks. It runs one search per message, and searches nothing when the research already holds the answer. A search that finds nothing usable is still charged; the assistant says so and does not fill the gap from memory.

#### Looking at a Scene

In a Short (any format) and in a UGC ad, the assistant can look at a scene as it came out, not only read what the scene was asked to be. It looks before it judges or fixes a scene you say looks wrong, before it improves one, and when you ask about something on screen ("what is she holding in scene 2?"). It does not look when a request needs no eyes, such as a rename, turning captions on, or a voice.

- **A scene with a clip:** it looks at up to 16 frames from the start of the clip to the end, each numbered and timed, laid out on one picture. It looks at the clip as the video shows it, captions included if they are burned in.
- **A scene with no clip yet:** it looks at the scene's still picture. In a UGC ad, that is the scene's storyboard.

The timeline shows `Looking at scene <n>`, with `Taking its frames…` or `Opening its picture…` under it. Its answer carries a small card of what it saw: a thumbnail, `Scene <n>`, and `<n> frames · <s> s`, or `Its still · no clip yet` / `Its storyboard · no clip yet`. Click the card (`See the frames large`) to see the picture full size. Click anywhere, the close button, or press `Esc` to close it.

It then tells you what it sees, pointing at the moment when that helps ("from 2.4 s her hand melts into the cup"), and bases the fix on that. Ask it to improve a scene without saying how, and it picks the two or three changes that would help most and names them. It keeps the frames in view for that message and your next one; after that, it looks again.

> **Cost:** Looking is free: it uses no media credits. The frames are part of what the assistant reads, so they add a little to its own small charge for those steps.

A scene with no clip and no picture has nothing to look at yet, and the step turns red. On an old card in a saved conversation, `The frames are no longer kept` means the picture can no longer be shown.

The assistant does not look at scenes in posters (it already sees the poster and the first frame) or in Faceless films.

#### What It Does Not Do

- Publish, download, or share: use the board (`Publish`, the final video).
- Change what is fixed after creation: a short's visual or animation style, format, and language; a UGC ad's language, aspect ratio, and format; a poster's aspect ratio, references, and design style. In a short a new resolution or aspect ratio applies to future renders only.
- Upload or replace your own photos (use the asset panel; in an Edit, the `Assets` box).
- Read pictures you attach: its message box takes text only. It sees a poster's own pictures, and in a Short or a UGC ad it looks at a scene's frames itself (see "Looking at a Scene").
- Change one scene's narration speed or emotion: the pace is one for the whole project.
- Upload a song or search TikTok's sounds: use the music editor (see "Music Node").

#### Suggestions, Confirmations, and Refusals

Suggested voices (in Shorts and UGC ads) come as a card with one row per voice: a play button (`Play a sample`), the name, a line such as `Female · Young · Venezuela`, and a short description. Hover a row for `Use` (always shown in a phone browser); its tooltip reads `Use as narrator` or `Use for the ad`. One sample plays at a time. Ask in your own words ("a Spanish voice with a Korean accent", "something deeper and warmer"), or ask for your own saved and cloned voices.

Suggested transitions (in Shorts and UGC ads) come as a `Transition` card headed `Scene <n> → Scene <n+1>`: one row per option, with a sample of the two shots that plays while you hover it, the transition's name and length (`<n>s` or `instant`; `Project default` in a short), a one-line reason, and `Apply`.

Suggested songs (in Shorts and UGC ads) come as a card with one row per song, your own songs first: a play button (`Play` / `Stop`; `No sample` when there is none), the song's name, and a line such as `Composed with AI · 1:12` or `Your upload · 2:05` (a library song shows its mood). Hover a row for `Use` (`Use in the video`; always shown in a phone browser); clicking it sends `Put the song "<name>" (song <key>) under the video.` as your next message. A song the video already plays shows `In the video` instead. A song the assistant lays or composes comes back as a one-row card too.

The assistant works with the songs in `My music` (what you composed or imported, and the TikTok sounds you saved). It can't upload a file or search TikTok's sounds: do that in the music editor (`Import`, or the `Library` tab), and the song is then in `My music` for the assistant too. It can lay music before the video is stitched; the music goes in with the stitch.

Clicking `Use` or `Apply` sends that choice as your next message; the cards themselves change nothing.

It runs free edits, and single cheap regenerations you asked for (one image, one scene's narration, one scene's captions), without asking again. Before anything that renders video, regenerates media for more than three scenes, deletes finished clips, or costs more than about 5 credits at once, it asks you with a card (see "Questions With Buttons"). In particular it asks first before:

- Rendering video (in a UGC ad, unless you asked to render that scene right now).
- Changing the narrator's or the ad's voice, which re-records every line (unless you asked for exactly that).
- Deleting a scene that has a finished clip, removing a character, or deleting a UGC clip.
- Rendering or re-rendering a poster's animation.
- In an animated short: redoing more than one scene, or anything at `Max`; changing the whole film; a title font it suggested itself (a font you name yourself counts as your yes, and it tells you what it cost).
- In a Short or a UGC ad: composing a song with AI (always, even when you asked for it, with its price), and replacing or removing music you didn't ask to change.
- In a Faceless film: writing or rewriting the script, narrating the film, planning the visuals or the animations, drawing the pictures, writing or improving an animation with AI, composing AI music, exporting on the web, and making more thumbnails than you asked for.
- A web search it proposes itself.

A pronunciation fix in a UGC clip runs as soon as you ask, without a quote.

> **Cost:** Media it triggers costs exactly what the same action costs from the board. Video it renders in a short, a poster, or a UGC ad always goes to **Aificient Cloud**, never to your own GPUs. The assistant's own work is charged too: each step it takes (reading the project, deciding, answering) uses a small amount of credits, by how much it reads and writes, so a long conversation or a request with many steps costs a little more.

Anything that changes media is refused while something else is working on the project, and the assistant says which:

- A run is active in this app. It can stop it if you ask.
- Another device is generating the project. A run of a `Video` short started on another computer (the desktop or web app) that is only waiting for its clips in the Aificient Cloud queue does not block it: you can change and render what that queue does not hold. Another device's run of an animated short (`3D Animation` or `Edit`), a poster, a UGC ad, or any short started in the iOS app blocks media changes until it finishes.
- A task is running on the project.
- In a Faceless film, a job is running (writing, narrating, planning the visuals, drawing, or exporting). Wait for it, or ask it to stop the job first.

#### Questions With Buttons

When the assistant needs your yes, or wants you to choose, it asks with a card under its answer, not with a question in the text. The timeline shows `Asking you`, and the assistant stops there until you answer. Before the card it says in a sentence or two why it is asking: what it found, or what it has already changed.

- **To approve one action:** the card shows the question (for example "Render the 4 clips?"), sometimes a short line under it, and the plan you are agreeing to: up to four short points that say what will change ("Close-up on her face instead of the wide shot"). Under them are two buttons: the action with its estimated price, such as `Render 4 clips ≈ 12 cr`, and `Decline`. A free action shows no price. If the action deletes or overwrites finished work (a rendered clip, a scene, a voice), its button is red and has a bin icon.
- **To pick one of a few options:** the card shows two to four buttons, each with its price when it costs credits, and a last `Something else` button. What each option does differently is listed under the question; hover an option to see its note. `Something else` puts the cursor in the message box so you can write your own answer.

Clicking a button sends your answer as your next message: `Yes, go ahead: <action>.`, `No, leave it.`, or the option's name. If your browser or computer is set to Spanish, the answer is sent in Spanish. The card then shows the answer you gave in place of its buttons. You can also ignore the buttons and just type: the assistant reads what you write as your answer. Only the card on the latest message can be answered, and only while the assistant is not working. A card the conversation has moved past is dimmed, and its buttons are off.

If an action costs more than the credits you have, the card is replaced by the chat's credits card:

- With no free trial on offer, it reads `Not enough credits` and `<Action> needs ≈ <n> credits; you have <n>.`, then `A bigger plan brings more, instantly.` with `Upgrade plan`. If your account has never had credits, it reads `Choose a plan to get credits instantly.` with `See plans` instead.
- With a free trial on offer, it reads `Try <Plan> free for <n> days` with `Start free trial` and `See all plans`.

As soon as your balance covers the price, the question comes back with its buttons.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Loading the conversation…` | The window is reading the conversation saved with the project. Wait for it before you type. |
| `The assistant declined this request.` | The assistant refused to carry out the request. Rephrase it, or do it from the board. |
| `The assistant is not available right now.` | The assistant cannot be reached at the moment. Try again a little later. |
| `No connection. Check your network and try again.` | Your network connection is down. |
| `The assistant could not answer.` | The turn ended without an answer. Try again. |
| `The assistant came back empty.` | The answer arrived empty. Try again. |
| `conversation is too long` | The conversation outgrew what one request can carry. Click `Start over`, then `Delete the chat?`, and ask again. |
| `Out of credits` / `No credits yet` / `Try <Plan> free for <n> days` (a card) | You are out of credits. The assistant's own steps need credits too, so it cannot answer until you have more. Use the card's button (`Upgrade plan`, `See plans`, or `Start free trial`). |
| `You have credits again.` | Your balance grew after a request stopped for lack of credits. Click `Try again` to send it again. |
| `This request stopped: the account was out of credits.` | An earlier request in the conversation could not run for lack of credits. |
| `Not enough credits` (in place of a question) | The action the assistant asked about costs more than you have. The question comes back once your balance covers it. |
| `Cancelled.` | You pressed `Stop`. What it had already done stays. |
| `Cancelled` (under a step) | You pressed `Stop` while that step ran. |
| `Stopped` (under a step) | The step was cut off before it finished, for example on another device, and the conversation was saved that way. |
| `Scene <n> has nothing to look at yet: no clip and no picture.` | The assistant tried to look at a scene that has no clip and no still or storyboard yet. Generate it first. |
| `The frames are no longer kept` | An old card in a saved conversation whose picture can no longer be shown. Ask the assistant to look again. |

Where it helps, the error offers `Try again`, which sends your last message again.

### Skills in the Assistant

The assistant follows your skills too. Its own control sits in the hint row under its message box and reads `Skills`, or `<n> skills` when some are on; it opens a `Skills` popover with the same checklist as the composer's pill (and `Manage skills`). For each project it starts with the skills the project was planned with (or, if none were recorded, the composer's selection). Toggling skills here never changes the composer's selection. Your choice lasts until you quit the app; next time it starts again from the project's skills.

In a Faceless film, the skills switched on in its assistant are also the ones a script job writes with. See "Skills".

### AIFICIENT IOS APP: Edit with AI

#### Which App Is the Person Using?

| If the user mentions… | They are in… |
| --- | --- |
| A button **in the top bar** of a project, a sheet that slides up, `Start over` in the sheet's header, a stop disc with a square | **AIFICIENT IOS APP** (iPhone, iPad, iPhone Duo) |
| A floating command bar at the bottom of the canvas, `⌘K` / `Ctrl+K`, a window they can resize, the `AI` tab of a Faceless timeline | **AIFICIENT DESKTOP** (the desktop app or the web app) |
| A pill above `Details` in a narrow browser | **AIFICIENT DESKTOP in a phone browser**, not the iOS app |

Both apps share the same assistant and the same saved conversation for a project. What it can do, its cards and its questions with buttons are described in "Edit with AI" above. This part covers where things are in the iOS app. The differences are listed in "What Stays on AIFICIENT DESKTOP" (section 31).

It is in Shorts (video, 3D animated and Edit), posters and UGC ads. It is **not** in Faceless films: on the iPhone a Faceless film only plays, with `This film is made and edited in the Aificient Studio.` To change one with AI, use AIFICIENT DESKTOP.

#### Where to find it

1. Open a project from the menu.
2. In the **top bar, at the right**, next to the share button, tap the glass capsule with the atom and `Edit with AI`. On an iPhone Duo whose bar runs down the side, it is the atom alone. It appears once the project has loaded.
3. It is on the project's own page only. On a scene's page, or any page opened over the project, go back to the project to find it.
4. The assistant opens as a tall sheet. Swipe it down to close it (on an iPhone Duo, use the close X in the side strip).

Closing the sheet **does not stop** the assistant. While it works:
- the atom on the button spins;
- the status card at the top of the project page shows the step and its note, or `Edit with AI is working` / `Thinking…`, with a running time (`Asked in Edit with AI` when a step has no note);
- an answer that arrives while the sheet is closed puts a small white check on the atom until you open the sheet.

#### The sheet

- **Header:** the atom, `Edit with AI`, and `Short · <name>`, `Poster · <name>` or `UGC ad · <name>`. Once there are messages, `Start over` sits at its right.
- **Conversation:** your messages on the right, in bubbles; the answers on the left, by the atom.
- **Message box:** `Tell me what to change…`. Send with the white arrow disc at its right corner. The puzzle-piece button at its **bottom-left** opens the skills; a number on its corner says how many are on. Beside it a note reads `Thinking…` or `Working — closing this won’t stop it.`
- The first time in a session it may show `Loading the conversation…`.

#### Starting a conversation

An empty chat shows the Aificient mark, `Edit with AI`, one line, and three suggestions under `Try asking`. Tap one to send it at once. The line and the suggestions are the desktop's (see "AIFICIENT DESKTOP: Opening It"; an Edit-format Short has its own, see "Shorts (Edit)"). If the keyboard leaves no room, they hide while you type.

#### Writing a request

It works as in "Talking to It": up to 4000 characters, several things in one message, answers in your language, the last 10 messages remembered. Near the limit a counter `N/4000` shows before the send disc. It turns amber past 90% and red when you are over, and the send disc stays off until you are back under.

#### Watching it work

- A shimmering `Thinking…` line shows under your message.
- Each action is a step on a dotted line (`Reading scene 3`, `Rendering the missing clips`…). The running step has a pulsing dot, often with a shimmering note (`Searching the web…`, `Composing the song… about a minute`, `Queueing the clips…`). A finished step turns grey, a failed one red with its reason, and a stopped one reads `Cancelled`.
- A faint check under the latest answer means it is finished.
- One message runs up to 12 steps. For a longer job, send "continue".

#### Cards in the answers

The cards work as in "Suggestions, Confirmations, and Refusals" and "Questions With Buttons". Nothing changes until you tap a card's button, and the buttons hide while the assistant is busy. On iOS:
- **Voices, songs and transitions:** each option is its own glass bubble with its button at the right: `Use` for a voice (a clone reads `Your cloned voice`) or a song (up to 8; one already on the video reads `In the video · …`), `Apply` for a transition. Tap a play disc to hear a sample, again to stop. Tap a transition's 16:9 sample to loop it.
- **A scene it looked at:** a chip with a thumbnail, `Scene N` and what it saw. Tap it to open the frames full screen, titled `Scene N, as the assistant saw it`.
- **Questions:** the action is a lit chip, verb first, with `≈ N cr` (red with a bin icon when it deletes or overwrites finished work), next to `Decline`. A choice shows 2 to 4 option chips plus `Something else`, which puts the cursor in the box. Once answered, the card shows your answer with a check, or `Declined` with an X. A card the conversation has moved past turns grey and can't be tapped.

#### What it can do

The same as in AIFICIENT DESKTOP, project by project, with the same rule for asking first (see "What It Can Do"). Differences in the iOS app:
- No assistant in Faceless films, nor on a scene's page.
- In a 3D animated Short it **won't** add, move or delete scenes, or read every scene again at a new pace (it saves the pace for later recordings instead).

#### Web search on a Short

It works as in "Looking Something Up in a Short": one search per message, only when you ask (or agree), quoted first, about half a minute.

#### Credits and Prices

Prices show on question cards as `≈ N cr`. Free edits are not asked.
- A confirm you can't afford becomes **`Not enough credits`** with `<balance> / <price> cr` and `<action> needs about N more credits.`, then `Claim today's N credits and it's covered.` (`Claim N credits`), `The free trial brings N right away.` (`Start free trial`), `A bigger plan brings more every month.` (`Upgrade plan`) or `A plan brings them right away.` (`See plans`). See "Running Out of Credits on iPhone".
- A request that runs out of credits while it works ends with the chat's credits card (`Out of credits`, `No credits yet`, `Free credits available` or `Try <Plan> free`). After you top up it turns into `+N credits added` / `You're all set` with `Send again`. If the sheet was closed when it happened, the plans screen opens instead.

#### Stopping, Retrying, Starting Over

- **Stop:** while it works, the send disc becomes a **stop disc with a square**. Tap it: the answer ends with `Cancelled.`. Work already handed to the cloud (a render, an animation) keeps going, and any failure shows on the project page.
- **Try again:** a failed request shows a red alert icon, the message, and a `Try again` capsule when it can be retried. It sends your last message again.
- **Start over:** tap `Start over` at the right of the header, then `Delete this chat` (or `Cancel`). The chat is deleted on this device and in the Studio; the project is not touched. You can't start over while the assistant works.

#### One conversation on every device

As in "Your Conversation Is Saved": it is there after quitting the app, on another iPhone, and in AIFICIENT DESKTOP. Starting over deletes it everywhere.

#### Skills in the Assistant

The puzzle-piece button at the bottom-left of the box opens `Skills` for this project's assistant, subtitled `Standing instructions the assistant follows.`, or `On for this project's assistant.` once one is on. The first time, it starts from the skills the project was created with (or, if none, the ones on in Create). Changing it here never changes Create's selection, and the choice lasts until you quit the app. `Clear` leaves the assistant with none, even if Create has some on.

#### Messages You May See

The general errors (`The assistant could not answer.`, `No connection. Check your network and try again.`, `The assistant is not available right now.`, `The assistant declined this request.`) are in the desktop list: tap `Try again`, or rephrase. Also:

| Message | What to do |
| --- | --- |
| `Done.` | It finished without writing a reply. Check the steps above it. |
| `This conversation got too long. Tap Start over to keep going.` | `Start over`, then ask again. |
| `Unexpected answer from the server. (The assistant came back empty.)` | `Try again`. |
| `You've used up all the credits on your current plan. Upgrade to keep generating — you'll get more credits instantly.` | `Upgrade plan` / `See plans`. |
| `Your storage quota is full — free up space and try again.` | Free space (Settings › Storage). |
| `A generation run is active in this app; wait for it to finish or stop it …` / `Another device is generating this project right now; try again when it finishes.` / `A task is running on this project; wait for it to finish.` | Wait. It can stop a run in this app if you ask. |
| `Wait for the generation to finish, then try again.` / `Wait for the change to the scenes to finish, then try again.` / `Wait for the clips rendering now to finish — scenes can't be added, moved or deleted meanwhile.` / `Wait for the images and voices being made to finish, then try again.` | Adding, moving or deleting a scene while something is made. Wait, then ask again. |
| `Scenes of an animated Short can't be added, moved or deleted yet.` | Not on iPhone. Change a scene with `Redo`, or start a new Short. |
| `This project is an animated Short: it has no stills or rendered clips. …` / `…it has no cast or assets; its scenes are written animations.` | Ask to adjust or redo a scene's animation. |
| `A film of one scene shares nothing between scenes: adjust or redo the scene instead.` / `The first scene has nothing before it to continue.` | Adjust or redo the scene; pick a later scene. |
| `This project is an edit: its scenes are cut from photos, so it has no …` | Captions, title font, quality and whole-film changes aren't in that format. |
| `The web search is not available on this version of the service yet.` | Write the fact in your message. |
| `Captions are off in the project settings; …` | Ask it to turn captions on first. |
| `Global characters cannot be edited from the jamboard` | Edit a library character on the Characters page. |
| `This poster was imported by the user; it has no poster prompt to rewrite.` / `…it cannot be regenerated.` | Change the first frame or the animation, or import another picture. |
| `That reference is the user's own photo; it is not generated. Replace it from the asset panel instead.` | Replace it in the ad's assets. |
| `Animals cannot be cast on this version of the service yet.` | Not available yet. |
| `This is a silent ad: nobody speaks in it, …` / `The ad has no voice yet; …` | Use on-screen texts; or ask it to choose a voice first. |
| `Your session expired. Sign in again.` | Sign in again. |


## 23. Skills

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. Skills belong to your account; the iOS screens are under "AIFICIENT IOS APP: Skills".

A **skill** is a standing instruction the AI follows in every chat where you switch it on: your tone, your structure, what to avoid. For example: "always open with a bold question, speak like a friend, keep sentences short, end with a call to action to my site".

Write it once and switch it on from the `Skills` pill in any composer (Shorts, brainstorms, Poster, UGC, Faceless, Character) and in a project's `Edit with AI`. Skills belong to your account, so they follow you to every device, the iOS app included.

**Where:** `Settings > Skills` (puzzle icon).

### Managing Skills

The page lists your skills under a `Skills` heading with an `n/50` count, a `New section` button, and a `New skill` button.

Its explanation reads `Standing instructions the AI follows in every chat — your tone, your structure, what to avoid. Switch them on from the Skills pill in the composer and in a project's assistant; they apply to stories, posters, UGC ads and characters alike.`

With no skills yet, two tiles offer `Create your first skill` and `New section`.

#### Creating a Skill

The form reads `Describe it in your own words; the AI writes the instructions and a name.`

1. Click `New skill`.
2. Optionally type a `Name` (the field reads `Name — optional, the AI suggests one`) and pick a section.
3. Describe the skill in your own words.
4. Click `Create skill` or press `Ctrl+Enter`. The page shows `Writing your skill…` while the AI writes it, and the skill is saved at once.

> **Cost:** Writing a skill costs a small amount of credits. Without enough, you see `Not enough credits to write the skill.`

#### Editing and Deleting a Skill

1. Open the skill with **Edit**. It shows the skill's `Name` and its instructions (`The instructions the AI follows.`) for you to edit by hand.
2. Click `Save` or press `Ctrl+Enter`. It saves exactly what you typed.

`Delete` asks once more (`Delete?`) before removing the skill.

#### Sections

Sections group skills under a name and an icon (`UGC`, `Brand`, `Kids`…). They only organise the list; the AI never sees them. Skills without a section are listed under `No section`.

1. Click `New section`.
2. Type a name and pick one of 48 icons.

Hover a section heading for its actions:

- `New skill in this section`
- `Rename or change the icon`
- `Delete the section (its skills stay)`

#### Limits

| Limit | Value |
| --- | --- |
| Skills per account | 50. At the limit: `You have reached the number of skills your account can keep.`, and the `Create your first skill` tile reads `Up to 50 skills — delete one to add another` |
| Sections per account | 20. At the limit: `You have reached the number of sections your account can keep.` |
| Skill name | Up to 60 characters |
| Section name | Up to 40 characters |
| Description when creating (`What the skill should do`) | Up to 2000 characters |
| Instructions | Up to 4000 characters |
| Skills on at once | 10 |

### Switching Skills On

1. Open the `Skills` pill in a composer or in a project's `Edit with AI`. A checklist opens.
2. Find a skill with `Search skills` (it searches names, instructions, and section names) or with the section filter.
3. Tick up to 10 skills.

The picker's strings:

| Element | What it shows |
| --- | --- |
| Tick limit | `Up to 10 skills at once` |
| Footer | `None on`, `N on`, or `N on · up to 10` |
| Link to Settings | `Manage skills ↗` |
| Section filter | `Filter by section`, with `All sections`, `No section`, and your sections |
| No match | `No skill matches “<search>”` (with ` in this section` when filtered), or `No skills in this section` |
| Empty state | `No skills yet`, `A skill is a short note the AI follows in every generation: your tone, your structure, what to avoid. Write one once, switch it on here.` and a `Create a skill` button |

#### How the Selection Behaves

- The selection is one per device, shared by every mode, and remembered until you switch it off.
- You can change it mid-chat; corrections carry the current selection.
- A sent message shows a puzzle glyph with the number of skills it used (hover for their names).
- A project remembers the skills its chat used, and its `Edit with AI` starts with those switched on.

### What Skills Shape

A skill reaches the part of each chat where the AI writes, and it never overrides the app's own rules, the shape of what the AI must return, or the facts.

| Where it is on | What the skills shape |
| --- | --- |
| Shorts | The story and its narration, and your corrections. Not the image and video prompts: write visual wishes in the brief or ask `Edit with AI`. |
| Brainstorm | The five directions and their rewrites. |
| Poster | The plan and its corrections. |
| UGC | The ad's plan. |
| Faceless | The outline and its corrections, and the script: every chapter's writing and the final review. Not the research, which only looks facts up. |
| Character | The character's name and description, not its image. |
| `Edit with AI` | Every step of the assistant, with its own selection (see "Skills in the Assistant"). |

A skill deleted after a chat used it is skipped; a sent message shows it as `Deleted skill`.

### AIFICIENT IOS APP: Skills

Skills work as in "Skills" above: they belong to your account, so the same skills are in the iOS app and in AIFICIENT DESKTOP. Which ones are **switched on** is kept per device.

#### Switching skills on

1. Tap the **puzzle-piece button** in the message box: in Create's box (Shorts, Poster, UGC, Character), or at the bottom-left of a project's `Edit with AI` box. A small number on its corner says how many are on.
2. The `Skills` sheet opens. Its header shows `None on` or the names of those on, and `Clear` at the right once any are on. In Create its subtitle reads `Standing instructions the AI follows in every chat.`, or `On for every message, in every mode.`
3. Search with `Search skills`. With skills in two or more groups, a section button beside it (`All`, or the section's name) lists `All sections`, your sections with their counts, and `No section`, with its own search `Find a section`.
4. Tap a skill to switch it on or off; a white check marks those on. A row shows the name and the start of its instructions (`No instructions yet` if empty). **Long-press** a skill to read it all, with `Switch on` / `Switch off`.
5. Up to **10** can be on. At 10 the others grey out and the footer reads `10 on · up to 10` (otherwise `None on` or `N on`).
6. `Manage skills` opens the manager inside the same sheet. Swipe the sheet down to close it.

Messages you send in Create show a small puzzle glyph. Tap it for `Sent with this skill` / `Sent with these skills` and their names (`Deleted skill` for one removed since). The project assistant has its own selection (see "Skills in the Assistant").

#### Managing skills

Open **Settings › Skills** (in `Creating`; the row reads `Standing instructions for every chat`), or `Manage skills` in the picker.

- The top shows an `N/50` chip. With no skills, two tiles: `Create your first skill` and `New section`.
- Once you have skills, `New section` (folder-plus) and `New skill` (plus) sit at the **top right**, greyed out at their limits.
- A **section heading** has a `+` (`New skill in <section>`) and a `…` menu with `Rename or change the icon` and `Delete section`. An empty section shows `No skills here yet — add one`.
- **Tap a skill** to open it. **Long-press** it for `Move to` (`No section` or a section) or `Delete`.
- Pull down to refresh.

#### Creating a skill

1. Tap `Create your first skill`, the plus at the top right, or a section's `+`.
2. Optionally type a `Name` (`Name — optional, the AI suggests one`), and pick a `Section` if you have any.
3. Describe it under `What it should do`.
4. Tap `Create skill` at the bottom (`Writing your skill…` / `Creating…`). It costs a few credits.

#### Editing or deleting a skill

- A skill's page shows its `Name`, `Section` and `Instructions` (`The instructions the AI follows.`). `Save` at the bottom turns on once you change something; a skill needs a name.
- The red bin at the bottom-left deletes it: `Delete “<name>”?` → `Delete skill` (`It stops applying wherever it is switched on.`).
- Near a limit a counter `N/2000` or `N/4000` appears, red when you are over.

#### Sections

- `New section` opens a sheet (`Group skills under a name and an icon — UGC, Brand, Kids…`): a `Name` (`Section name — e.g. UGC`), one of **47** icons in the `Icon` grid, then `Create section`.
- From a section's `…` menu: `Rename or change the icon` → `Save`, or `Delete section` → `Delete “<section>”?` → `Delete section` (`The section goes. Its skills stay, outside every section.`).

#### Limits

As in "Skills" above, except that the iOS app offers **47** section icons. At 20 sections the tile reads `Up to 20 sections — delete one to add another`.

#### Messages You May See (Skills)

The picker's empty and no-match states and the limit messages are as on the desktop. Also:

| Message | What to do |
| --- | --- |
| `Loading your skills` | Wait a moment. |
| `Your skills couldn't be loaded.` | `Try again`, or pull down in Settings › Skills. |
| `Try other words, or another section.` / `Pick another section.` / `No section matches “<search>”` (`Try another name.`) | Change the words or the section. |
| `This skill no longer exists.` / `That section no longer exists.` | It was deleted on another device. Pull down to refresh. |
| `Something went wrong. Try again.` | Try again. |


## 24. UGC Ads

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The board and sidebar described first are AIFICIENT DESKTOP; the iOS ad screen is under "AIFICIENT IOS APP: UGC Ads".

A UGC ad is a short, creator-style ad for something you sell: a product, a course, an event. The planner writes it as one to ten short scenes, each with a beat (`Hook`, `Problem`, `Reveal`, `Demo`, `Benefit`, `Proof`, `Twist`, `Call to action`) and each showing product b-roll, a creator talking to camera, or the creator with the product. You refine the plan in chat, then render it on Aificient Cloud.

**Where:** the `UGC` mode on the creation home screen.

Each scene is rendered by a reference-to-video model (Seedance) from your photos, the creator's portrait, and the voice's own reading of the scene's line, so the creator lip-syncs to exactly those words. The clips are then captioned (if you want), given any on-screen texts you add, and stitched into the final ad.

| Compared with… | Difference |
| --- | --- |
| A story (History) | No visual-style preset, no scene images, and no narrator or narration mix: each spoken line is read first and the clip is rendered to it. Rendering happens on Aificient Cloud only. The planner never writes on-screen text; you add texts per scene in the project. |
| A poster | A poster is one 5–15 second clip. A UGC ad has several scenes, dialogue, a creator, and a voice, and is stitched like a story. |

**Crazy hook** is a switch inside UGC mode, not a separate mode: the ad opens on something impossible, an absurd event filmed like real footage, that reveals what you sell. A crazy hook is still a UGC ad, with the same project list (`UGC ads`), the same board, and the same sidebar. Only its name (`Crazy Hook`), its planning controls, and its lengths change. A crazy hook is silent unless you ask for a voice (see "Silent Ads").

UGC mode is available on the desktop, on the web, and in a phone browser, where the composer's knobs move into the `Options` sheet. If the server does not offer it yet, the chat says `UGC ads aren't available on this server yet.` If rendering is not available, it says `UGC rendering isn't available right now. Try again later.`

### Creating a UGC Ad

1. Pick `UGC` in the mode picker on the creation home screen.
2. Describe what you sell, who it is for, and the offer. Or paste the product's page in the `Assets` panel and let the app read it.
3. Attach up to 6 photos with the `Assets` pill, and mark the real places to film in as locations.
4. Pick an `Angle` (or `Silent`), or switch on `Crazy hook` and pick a `Hook idea`.
5. Set the length, language, and camera feel in the settings pill. For a crazy hook, set the length, language, and `Speech`.
6. Pin up to 2 `Characters` (people or animals) and pick a `Voice`. There is no `Voice` for a silent ad.
7. Send the brief. The plan card appears in the chat (see "The Ad Plan").

You pick the aspect ratio later, on the `Video settings` screen (see "Video Settings for a UGC Ad").

#### The Home Screen

The hero reads `Turn what you sell into a creator-style ad.`, with the subtitle `Tell me what you sell and add a photo or two; pick a creator and a voice, or let the script cast one. You get an ad that looks filmed by a real creator, with a storyboard to check before each scene is filmed. Want more punch? Turn on Crazy hook.` The placeholder is `Describe what you sell — a product, a course, an event — who it's for, and the offer…`.

With `Crazy hook` on, the eyebrow adds ` · Crazy hook`. The title reads `Open your ad on something impossible.`, the subtitle reads `Tell me what you sell and add a photo or two. The ad opens on something impossible, filmed like real footage, and lands on what you sell. You refine the hook in chat before anything renders.`, and the placeholder reads `What you sell and who it's for — we'll invent the chaos…`. With `Silent` picked in `Angle`, the eyebrow adds ` · Silent`.

The `Crazy hook` switch sits at the right end of the strip above the text box. In a phone browser it is the first row of the `Options` sheet.

The pill row, left to right: `Assets`, `Angle` (or `Hook idea` with Crazy hook on), the settings pill, `Characters`, `Voice` (hidden while the ad is silent), and `Skills`. There is no `Find inspiration` showcase and no credit chip in this mode. The aspect ratio is not picked here; you pick it on the `Video settings` screen.

#### Photos and Locations

The `Assets` pill (`n/6` badge) holds the photos the ad is built from. Its tooltip spells out the rule: `Up to 6 photos, no people: clear shots of what you sell (a product keeps its label, colours and packaging) and of the real places to film in — mark those as locations. Creators come from your characters.`

- Up to **6 photos**: of what you sell and of the real places to film in.
- **No people.** Everyone on camera comes from your characters.
- PNG or JPG only, up to 20 MB each.
- Product photos and locations share the 6 slots; marking one as a location costs nothing extra.
- When the plan turns out to sell a service, the hint changes to `Optional — up to 6 photos, no people: the venue or the classroom (mark those as locations) and the materials, like a workbook or the course on a laptop. The teacher or host comes from your characters.`

The panel (`Assets (2/6 · 1 location)`) has an `Add` button, a drop target (`Drop PNG / JPG anywhere, or click to browse`, `N more · up to 20MB each`), and the staged photos. Each photo shows a thumbnail, its name, a `Location` toggle (map-pin icon), and a remove `×`.

The `Location` toggle marks a photo as a place:

- `Use as a location: a place the ad is filmed in, not a product.` marks it.
- `A location: a place the ad is filmed in. Click to use it as a product photo again.` undoes it.
- In the tray above the prompt a marked photo carries a `Location` strip, and the sent message labels it `<name> · location`.

You can also drop photos anywhere on the home screen (`Add photos` / `Up to 6 photos of the product and its places, no people · N more fit.`).

#### Photo Messages

| Message | What it means |
| --- | --- |
| `Only PNG or JPG images are accepted.` | The file is another format. |
| `Image exceeds the 20MB limit.` | The file is larger than 20 MB. |
| `At most 6 photos can be attached.` | The 6 slots are full. |
| `Only N more photos fit — the extras were skipped.` | N of the dropped photos were added; the rest were skipped. |

#### Importing a Product Page

1. Under the photo list, paste the product's own page into `Product URL` (for example `https://shop.com/product`). The hint reads `Paste the product's page: its name, details and photos are read for the ad.`
2. Click `Import`. It reads `Reading…` while it works.
3. The page's name, brand, price, description, key points, offer, and photos are read. The AI picks the photos that clearly show the product, and they fill whatever room is left of the 6.

After an import the product shows twice: as a card in the `Assets` panel, and as a chip above the prompt with a fanned photo deck. The card shows the main photo, the name, `brand · price · site`, the description, the key points, the offer, and the other photos, with a `×` (`Remove the product and its photos`). Click either to open the product.

- While a product is staged, photos cannot be marked as locations.
- With a product staged and no plan yet, you can send without typing anything; the chat shows `An ad for <product name>`.

#### Import Notices

| Message | What to do |
| --- | --- |
| `No usable photos on the page — upload some, or the ad generates them.` | Upload photos, or let the ad generate them. |
| `None of the page's photos clearly shows the product — open the product to pick the ones to use.` | Open the product and pick the photos to use. |
| `The page's photos didn't fit — remove a staged photo to make room.` | Remove a staged photo to make room. |
| `Only N of the page's M photos fit.` | The rest were left out. Open the product to change which photos are used. |
| `The page contained hidden text aimed at AI; it was ignored.` | Nothing; the hidden text was not used. |

#### Import Errors

Imports are limited to 20 per hour per account; past that, wait a little and try again.

| Message | What to do |
| --- | --- |
| `That doesn't look like a web address. Paste the product page's link (https://…).` | Paste the full link, starting with https://. |
| `That address can't be read: only public web pages on standard ports are allowed.` | Use a public page on a standard port. |
| `The shop didn't answer. Some large shops don't let apps read their pages — try the same product on the brand's site or another shop, or upload the photos instead.` | Try the brand's site or another shop, or upload the photos. |
| `The page wasn't found (404). Check the link.` | Check the link. |
| `This shop blocks apps from reading its pages. Try the same product on the brand's site or another shop, or upload the photos and describe it instead.` | Try the brand's site or another shop, or upload the photos and describe the product. |
| `That link isn't a web page.` | Paste a link to a web page. |
| `The page is too large to read.` | Upload the photos and describe the product instead. |
| `The page has no readable content.` | Upload the photos and describe the product instead. |
| `This looks like a list of products, not one product. Open the product you want and paste its own page.` | Open the product and paste its own page. |
| `The page could not be read.` | Try again, or upload the photos and describe the product. |

#### The Product Modal

Clicking the imported product opens `Product`, with the site as subtitle.

| Section | Fields | Limits |
| --- | --- | --- |
| `Photos · X of Y` | Every photo found on the page; click one to add it or take it out. The first selected photo carries a `Main` badge. | A photo that cannot fit says `No room left for photos — take one out first` |
| `Product` | `Name`, `Brand`, `Price`, and `Offer` (for example `-20% this week, free shipping…`) | `Name` is required, up to 80 characters (`Give the product a name.`); `Offer` up to 160 characters |
| `Description` | One text field | Up to 400 characters |
| `Key points · n/5` | One line per point, with `+ Add` and a remove `×` per point | Up to 5, 120 characters each |

Each section carries a hint:

- `Photos · X of Y` — `Every photo found on the page. The AI picked the ones marked; click a photo to add it to the ad or take it out. The first one is the main shot.`
- `Product` — `What the ad calls it, and what it costs.`
- `Description` — `One or two plain sentences: what it is, who it's for, the problem it solves.`
- `Key points · n/5` — `The facts the ad leans on. Short phrases sell best.`

A footnote reads `Read from <site>. The ad is written from these facts only: no price or offer that isn't here, and no links.` The footer has `Remove product`, `Cancel`, and `Save`.

#### Angle

The `Angle` pill (ads only) chooses the approach. Its tooltip reads `Angle: <angle> — <hint>.`. Once a plan has an angle the pill shows it (`… From the plan.`), and you can change it with any correction.

| Choice | Hint |
| --- | --- |
| `Auto` | The planner picks the angle (`Angle: the planner picks the approach.`) |
| `Problem → solution` | Name the pain, then the product fixes it |
| `Testimonial` | An honest review after real use |
| `Unboxing` | First look: open it, react, show the details |
| `Before / after` | The difference it makes, then and now |
| `3 reasons` | Three quick reasons to buy, one per beat |
| `Day in the life` | The product woven into an ordinary day |
| `POV` | A first-person moment the viewer steps into |
| `Demo` | Show exactly how it works, step by step |
| `Silent` | Nobody speaks: the product in action, with its real sounds (see "Silent Ads") |

#### Crazy Hook and Hook Idea

The `Crazy hook` switch (comic-burst glyph) sits at the right end of the strip above the text box (the first row of the `Options` sheet in a phone browser). Its tooltip reads `Open on something impossible: an absurd event, filmed like real footage, that reveals what you sell`. Switching it on:

- hides `Angle` and `Camera feel`, and shows `Hook idea`;
- adds `Speech` to the settings pill, set to `Silent`, so the `Voice` pill hides until you pick `Spoken` (see "Silent Ads");
- switches the lengths to 10, 15, 20, 25, or 30 seconds;
- changes the photo hint to `Up to 6 photos, no people: clear shots of what you sell and of the real places the reveal happens in — mark those as locations. Anyone on camera comes from your characters.`

Switched on, the burst flashes and stays lit in the UGC colour; switched off, it goes grey. (The flash does not play when your system asks for reduced motion.)

Flipping the switch on a correction switches the existing plan's format.

`Hook idea` offers the following. The pill's tooltip reads `Hook idea: <idea> — <hint>.` (with ` From the plan.` once a plan has one).

| Choice | Hint |
| --- | --- |
| `Surprise me` | The planner invents the event (the default) |
| `Delivery chaos` | A truck, a van, a conveyor belt gone wrong |
| `Falls from the sky` | Off a plane, a drone, a parachute, even orbit |
| `Giant product` | A gigantic one in a real place, or a tiny one ants carry off |
| `Force of nature` | A wave, a gust of wind, a volcano brings it |
| `Animal heist` | A seagull, a dog, a squirrel steals it |
| `Explosive reveal` | Something bursts open with it inside |
| `Impossible physics` | It floats, morphs, multiplies or comes alive |
| `Trick shot` | Off a wall, a pole and a bin lid, straight into place |
| `Chain reaction` | A domino run of everyday objects ends on it |
| `Hidden-camera prank` | A mannequin, a statue or a vending machine springs it |
| `Time warp` | It turns up in the wrong era, then cuts to today |
| `Prototype vs final` | A cheap taped-together prototype first, then the real thing |

**The event.** The hook's first scene is one quick, continuous take of 4 to 5 seconds, never longer: the build-up, the impact, and the product landing clearly in view. The take then ends on a **kicker**: one more, smaller surprise in its last second. The kicker can be the product doing its own thing, the chaos going one notch further, a deadpan witness, or someone stepping into the frame. The take never ends on the product lying still, and the reveal opens on its last image. Your characters appear in the event only when that truly adds to it. The kicker shows in the last panel of the storyboard, so you can check it before paying for the clip. Plans made before this change keep their event until a correction rewrites it.

**Prototype vs final.** The ad opens on a hilariously cheap, homemade version of what you sell, put to work and failing, then cuts to the real thing doing the same job properly. `Surprise me` never picks it, so choose it yourself. Its prototype take is short too, 4 to 5 seconds. The prototype is drawn as an image of its own (one generated asset), and its funny failure is the kicker. The two scenes get on-screen labels in the ad's language, for example `PROTOTYPE` and `FINAL PRODUCT` (`FINAL VERSION` for a service). They are ordinary texts: edit or delete them in the scene's `Texts` tab.

#### Silent Ads

A silent ad works with the sound off. Nobody talks, the pictures tell it, each clip carries only the real sounds of what happens (a zip, a pour, the room), and the words are written on screen.

**How to ask for one:**

- **An ad** — pick `Silent`, the last entry of the `Angle` list. A silent ad has no angle: it is a showcase, scenes that show what you sell at its best, opening and ending on it. The home screen's eyebrow adds ` · Silent`.
- **A crazy hook** — it is silent by default. Its `Speech` setting in the settings pill reads `Silent`; pick `Spoken` to have the twist and the call to action said out loud.

While the ad is silent, the `Voice` pill is hidden.

**What changes:**

- **The plan.** The plan card says `Silent` where the voice would be and shows no angle. Each scene shows the words it writes on screen, what happens, and its sound cue.
- **The texts.** The words on each scene arrive as an ordinary on-screen text (usually at the top). They are yours from then on: move, restyle, retime, or delete them in the scene's `Texts` tab. In a crazy hook they are written as funny reactions, not ad slogans: the event's text reads like the stunned post of whoever filmed it, and the twist's is a deadpan wink.
- **The project.** No card carries a voice. The scene editor shows `What it says` in place of `What they say`. The sidebar's `Settings` tab has no captions and no speech pace, because captions follow spoken lines. The texts are burned in when the video is finished.
- **Switching.** In the chat, an ad can be switched between silent and spoken by picking another entry in `Angle` with a correction. A crazy hook's `Speech` is fixed by its first plan. Once the project exists, it stays as it is.

> **Note:** A text can only use a script that one of the text fonts draws. In a language no font can write, the planner leaves the texts out.

#### Length, Language, Camera Feel, and Speech

The settings pill (for example `30s · Auto`, with the language's flag once you pick one) holds these settings. They all lock once the first plan exists.

- `Target duration` — 15 seconds to 1 minute in 5-second steps (30 by default). A crazy hook offers 10, 15, 20, 25, or 30 (15 by default).
- `Narration language` — the language the lines are spoken in, or for a silent ad the language its texts are written in. `Auto` reads it from your brief.
- `Camera feel` (ads only) — four icons. The line under them names the chosen one and what it does. See the table.
- `Speech` (crazy hooks only) — `Silent` (the default: `Nobody speaks: only the real sounds of what happens, with the twist written on screen.`) or `Spoken` (`The twist and the call to action are said out loud, in a voice.`). While Crazy hook is on, the settings pill always shows a muted speaker or a microphone for it. In a phone browser it is a row of the `Options` sheet.

> **Note:** The aspect ratio is no longer set in the composer. You pick `9:16`, `1:1`, or `16:9` on the `Video settings` screen after `Generate` (see "Video Settings for a UGC Ad").

| Choice | Hint |
| --- | --- |
| `Auto` | Picks the camera for each scene (default) |
| `Handheld` | Selfie and handheld shots |
| `Mixed` | Handheld people, steady product |
| `Static` | Tripod and top-down, no shake |

#### Creators and Voice

- `Characters` — `Pin up to 2 characters from your library, people or animals. The first person leads and speaks on camera.` The first person's chip carries a `Lead` tag. An animal never leads (see "Animals in the Cast"). Pinning is optional: with nobody pinned, the planner invents a creator (shown on the plan as `New creator`). More than two: `At most 2 characters can appear in one ad — the first one leads.` When the photos fill every slot: `No reference slots left — remove a photo to pin a character.`
- `Voice` — the voice every line is spoken in, picked from the usual voice picker. By default it is the lead's voice, then the plan's. Its tooltip says where the current one comes from: `Voice: <name>. Every line is spoken in it.` (your pick), `Voice: <name>, from <lead name>.`, `Voice: <name>, from the plan.`, or `Voice: none picked — the lead's voice, or your default voice.` The pill is hidden while the ad is silent.

#### Animals in the Cast

An animal that appears in more than one scene can be a cast member, like a person. It gets its own picture, and every scene it appears in sends that picture, so every clip shows the same animal.

- **How it gets there.** The planner casts an animal itself when one appears in several scenes, inventing at most one. You can also pin an animal from your library with `Characters`, or add one in the project with `Add character` > `Generate` > `Who` > `Animal` (see "Adding").
- **What it looks like.** An animal's picture shows the whole animal, side-on, on plain white. Its description gives the species and breed, size, coat colour and markings, and collar.
- **It never speaks.** An animal has no voice and never leads. The lead is always the first person in the cast. When the cast is only animals, the ad's voice is a voice-over, shown on the first card as `Voice-over`.
- **It counts.** An animal takes one of the 2 cast places.
- **On the board.** Its card carries a paw. Its asset modal is tagged `Animal`, offers `Change animal` for a library animal, and attaches it to scenes from its Scenes cards.

> **Tip:** In an ad made before animals could be cast, the animal is described in words in each scene. To keep it the same everywhere, ask in the chat ("cast the dog as a character in every scene"), or use `Add character` > `Animal` and attach it to its scenes.

#### Sending the Brief

Send is enabled once you describe what you sell, or a product page is staged. While the planner works, the chat shows `Writing the ad` (`Inventing the hook` for a crazy hook), and the send button becomes a stop button.

If something blocks sending, the button's tooltip says what:

| Message | What to do |
| --- | --- |
| `Describe what you sell, who it's for, and the offer.` | Type the brief. |
| `At most 6 photos can be attached — remove N.` | Remove N photos. |
| `At most 2 characters can appear in one ad — the first one leads.` | Unpin a character. |
| `At most 10 references can be attached and each character counts as one — remove a photo or a character.` | Remove a photo or a character. |

### The Ad Plan

The reply opens with two sentences on why the ad is told that way, in the language you wrote in (after a correction, what changed and why). When they cannot be written it reads `Here's the ad plan. Refine it in chat, or generate the video when it looks right.` (`Here's the crazy hook. …`). The plan card follows. It is read-only and shows:

- An `Ad` or `Crazy Hook` eyebrow (with ` · Silent` on a silent plan) and the title. Chips show the angle (none on a silent plan), the total length, the format, and the language (flag and code; its tooltip reads `Text language` on a silent plan).
- For a crazy hook, a `Hook` block: the hook idea, the event, `Reveal …`, and `Twist …`.
- The product: up to four photos (a sparkle marks one that will be generated), the name (`Untitled product` / `Untitled service` if none), the offer and call to action, and a `Details` toggle. `Details` shows the description, the key points, and `Real size: <size>`: the product's real dimensions, which the planner writes so every clip shows it at the same size.
- Who and where: the creators (an animal carries a paw and `Animal`; `No one on camera` when there is nobody), the voice with a preview button (or `No dialogue`), and the locations with thumbnails. On a silent plan, `Silent` with a muted speaker (`Nobody speaks: only the real sounds of what happens`) takes the voice's place.
- `Scenes · N` with the total length. Each row shows its number, beat, location, the spoken line in quotes (or what happens), and its seconds. On a silent plan, a row shows the words written on screen (`Written on screen`). Crazy hooks and silent plans also show a sound cue. `N images are generated when the project is prepared.` notes images that do not exist yet.
- A footer with `Video ≈ X cr` (`Estimated from the scene lengths at the default quality. You choose quality, resolution and captions next.`) and the `Generate` button (`Creating…` while it works). Older cards in the chat have `Generate` disabled.

Keep typing to refine the plan; the placeholder reads `Refine the ad: punchier hook, add a demo shot, shorter lines, a different offer…` (`Refine the hook: a bigger event, a faster reveal, a different twist, a louder reaction…`). A correction can bring new photos or locations, a new cast or voice, a new angle or hook idea, the Crazy hook switch, or a newly imported product page, always with some typed text. The reply reads `Updated. The ad plan reflects your latest direction.`

> **Warning:** If new photos would push past 6, the composer warns first: `The ad keeps at most 6 photos — sending these drops one from the plan (location photos first, the oldest first).`

`Generate` checks the plan first and refuses when something is off:

| Message | What to do |
| --- | --- |
| `This plan has no product yet. Send a correction naming it.` (for a service, `This plan doesn't name the service yet. …`) | Send a correction that names the product or service. |
| `This plan has no scenes yet.` | Send a correction. |
| `This plan has N scenes and the limit is 10. Send a correction to shorten it.` | Send a correction to shorten it. |
| `This plan has N references and the limit is 10. Send any correction to trim it.` | Send any correction. |
| `This plan has N photos and the limit is 6. Send any correction to trim it.` | Send any correction. |
| `This plan happens in N places and the limit is 6. Send a correction to merge some of them.` | Send a correction to merge some places. |

### Video Settings for a UGC Ad

`Generate` slides in `Video settings`, with the plan beside it on large screens under `The plan`. The back arrow, `Back to chat`, returns to the chat.

| Setting | Options | Notes |
| --- | --- | --- |
| `Aspect ratio` | `9:16`, `1:1`, or `16:9` | Picked here; it starts on the plan's own. The line under it reads `Vertical — TikTok, Reels and Shorts.`, `Square — feeds.`, or `Landscape — YouTube and the web.`, followed by the length (`30s, set by the plan.`). It is fixed once the project is created. |
| `Quality` | `Lite`, `Pro` or `Max` | A UGC ad **always starts on Lite**, on every plan. `Lite renders fastest, at 720p.`, `Pro moves more naturally, up to 1080p.` and `Max gives the best motion and detail.`, each followed by the video estimate. |
| `Resolution` | `720p` or `1080p` | `1080p` is for Pro and Max (`Pro or Max. Lite renders at 720p.`) and is delivered as HEVC, with larger files. |
| `Captions` | On or off | `Burned in with your usual caption style.` Starts from your global captions setting. |
| `Generate storyboard only` | Off by default | `Sketches only, no video. ≈ X cr.` Every scene is sketched in four panels; check them, then render from the project. |
| `Voice` | Any voice | Who reads every line of the ad, with the flag of what the voice speaks and its gender. It starts on the plan's voice, or on the one picked in the composer. Not shown when a character from your library leads the ad with a voice of their own, or when the ad is silent. |

The button reads `Start generation` (or `Create storyboards` with `Generate storyboard only` on), with a summary such as `9:16 · 30s · Lite · 720p · Captions · ≈ X cr`. There is no runtime choice: UGC ads render on Aificient Cloud.

> **Cost:** The estimate covers the video plus one storyboard per scene (or only the storyboards). Generated reference images and the reading of the lines are charged separately.

Starting creates the project (it appears under `UGC ads` in the sidebar and opens on its board) and starts its first run at once. See "Generating and Resuming a UGC Ad".

### AIFICIENT DESKTOP: The UGC Board

The board runs left to right: the project card, the characters, the `Assets` card, the scene cards, their storyboards, their clips, the finished cuts (only for scenes that burn in captions or texts), the transitions (with two or more scenes), the `Stitch` node, the `Music` node, and the `Output`. The canvas selects; a modal edits. Click a scene card to open the scene editor, or a character or asset tile to open the asset modal. The `Edit with AI` bar sits in the bottom-right corner.

#### Project Card

`Project`, the ad's title, `<N>s · <N> scenes`, and under a `Style` heading the kind and product (`UGC ad · <product>` or `Crazy Hook · <product>`).

#### Character Cards

One per person or animal on camera (at most 2), people first. An animal's card carries a paw. Each card shows the portrait (click for full screen), the name with a source chip, the scenes they are in (and `N photos` beside them when the person has two pictures), and a description. The lead's card (the first person's) also shows the ad's voice: a preview button, the voice's name, and its gender and accent. When the cast is only animals, the first card shows the voice as `Voice-over`, because an animal never speaks. A silent ad shows no voice on any card. The voice is changed from that card's `Edit` modal (see "Voice and Spoken Lines").

| Element | States |
| --- | --- |
| Portrait | `Not generated yet` with an atom icon until it is drawn; `Generating…` while it is |
| Source chip | `Library`, `Invented`, or `Your photo` |
| Scenes | `Scenes 1, 3`, or `In no scene yet` |

**Actions**

- `Edit` — opens the asset modal on that person.
- `Add character` — a dashed button under the last card (`Add a character, a person or an animal: from your gallery, from a photo, or invented`).

With nobody on camera, a `Narrator` card takes their place: `Anonymous narrator` / `Nobody is on camera; the lines are spoken off screen.`, with the voice, an `Edit voice` button that opens the voice modal, and the same `Add character` button.

#### Assets Card

`Assets` with a count of the images that are not people (click the word to open the sidebar's Assets tab). The tiles run product photos, then other assets, then locations. Empty, the card reads `Product photos, assets, places…` / `Upload a photo or create one with AI.`; while the run draws images it glows and reads `Generating references · <done> of <total>`.

| Tile | Meaning |
| --- | --- |
| `AI` corner badge | A generated image |
| Pin | A place |
| Dashed tile, `<name> — not generated yet; click to generate it` | An image not generated yet |
| Dashed tile, `<name> — a place described in words; click to add a photo` | A place described only in words |

**Actions**

- Upload button — `Upload a product photo`, or `Upload a photo of the service`.
- Atom button — `Create an asset with AI`.
- Click a tile to open the asset modal (see "Assets, Characters, and Locations").

#### Scene Cards

The cover is the scene's location photo (or the place in words, `No specific place`, or `The place's photo is not generated yet`). On top: the scene number, the beat, and the length. Along the bottom edge: round avatars of the images the scene sends (`@Image2 · <name>`).

Below the cover:

- The title and the place.
- For a speaking scene: the speech label (`On camera`, `Voice-over`, `Filmer reacts`), the line in quotes, and its voice-line row (see "Voice and Spoken Lines").
- What happens on screen, or `Ambient shot`.

The footer shows the camera and the sound cue, plus:

| Footer item | Meaning |
| --- | --- |
| `No dialogue` | A silent scene |
| The transition | Shown when it is not a cut |
| `Custom` | The prompt was hand-edited (`The scene renders from a hand-written prompt`) |
| `1 text` / `N texts` | On-screen texts (`Burned into the scene's finished cut`) |

A scene that needs review has a red border and a `Needs review · <reason>` strip (see "Needs Review").

**Actions**

- Click the card (or press `Enter`) to edit it (see "Editing a Scene").

#### Storyboard Nodes

`Scene N · storyboard`: four quick sketches of the shot (opening frame, two key moments, final frame) so you can check it before paying for its video. Click the sheet to see it full screen.

| State | Meaning |
| --- | --- |
| `Four quick sketches of the shot, to check it before its video` | Empty; nothing drawn yet |
| `Waiting to be sketched` | A run will draw it; it is waiting its turn |
| `Sketching the storyboard…` | Drawing |
| `Redrawing…` | Drawing over an old sheet |
| `The storyboard could not be drawn` | Failed |

**Actions**

- `Storyboard` / `Redraw` — shows its price (`· 0.6 cr`, for example) and draws only that scene: references first if needed, no voice, no video. Hidden while a run is active.

#### Clip Nodes

`Scene N · clip` shows the rendered take at its own proportions, with play and seek, full screen (`Download`, `Share`, `Close`), and thumbs up/down once ready.

| State | Meaning |
| --- | --- |
| `Preparing the render` | The scene is being prepared |
| `Submitting to Aificient Cloud` | The scene is being sent to the cloud |
| `Queued on Aificient Cloud` | Waiting in the cloud queue (with a `Queued` chip) |
| `Rendering on Aificient Cloud` | Rendering |
| `Rendering a new take` | A new take is rendering; the old take stays dimmed underneath |
| `Rendering failed`, `Cloud rendering failed`, or `Cancelled` | The render did not finish |

A small badge in the top-left corner of the preview (a history glyph and a number) appears when the scene has earlier takes. Hover it to read `<n> previous takes`, and click it to open `Earlier takes` (see "Earlier Takes"). It shows even when the scene has no take right now.

Under the preview, these can appear once a take exists:

- A `Trimmed` chip with the saved trim (`−0.4s start · −0.6s end`). Its tooltip reads `Plays trimmed here and in the final video; the clip file stays whole. Click to change or remove it.`, and clicking it reopens the trim modal.
- A grey strip, `The read slipped: montaña → montañaña · +la · −siempre`, when the delivered clip did not say the line word for word (see "The Read Check"). It holds a `Fix pronunciation` button.
- A `Fixed: <words> · Cut: <words>` chip after a word fix, with `Undo` (`Undo the fix: put the clip back as it was delivered (free)`). See "Fixing a Word".

**Actions** (all hidden during a run)

- `Render` / `Regenerate` — see "Rendering a Scene".
- Sound-wave button — `Fix a word the clip says wrong, or cut one it adds to the line: only those words change (≈ X credits)`. Shown only when the scene has a spoken line (see "Fixing a Word").
- Scissors — `Trim the start or the end for the final video; the clip stays whole` (see "Trimming a Clip").
- Bin — `Deletes this clip, its finished cut and the final video. Resume Generation renders it again.` It asks first. The deleted take is kept under `Earlier takes`.

#### Trimming a Clip

A trim cuts the start or the end of a scene's clip **in the final video**, and the clip's preview on the board plays only the kept part. The clip file itself stays whole, nothing renders, and you can undo it at any time.

1. On the clip node, click the scissors (`Trim the clip of scene N`). The `Trim clip` modal opens, subtitled `Scene N`.
2. Drag the handle at either end of the filmstrip (`Trim the start`, `Trim the end`); the cut parts dim. The preview loops only the kept part (`Play the kept part` / `Pause`, with a `1.2 / 4.2 s` counter), and a click on the strip moves the playhead.
3. Read `Keeps 4.20 s of 5.00 s` and the chips `−0.40 s start` / `−0.60 s end`; `Reset` clears both.
4. Click `Save trim` (`Only the final video is cut again; nothing renders`). Once a trim is saved, resetting it and saving reads `Remove trim`.

| Rule | Value |
| --- | --- |
| Trim per side | Up to 10 seconds |
| Kept | At least 1 second of every scene (both sides shrink if needed) |
| What it changes | The final video is deleted; clips, finished cuts, and storyboards stay |
| What runs next | `Resume Generation` becomes `Stitch Final Video` |

The note in the modal sums it up: `The clip stays whole — only the final video is cut, and you can undo it any time.` Transitions, edge fades, and captions apply to the trimmed span, and a trim survives later edits by the planner or `Edit with AI`. During a run the button is locked (`Wait for the generation to finish`); a failed save reads `The trim could not be saved.`

#### The Read Check

When a clip lands, the service transcribes it word for word and compares it with the line. If a word differs, the clip node shows a grey strip under the preview: `The read slipped: <heard as> → <line> · +<extra word> · −<missing word>` (the first three mismatches, then `(+N)`). An extra word includes a word said twice. Its tooltip reads `The clip was transcribed and compared with the line. <all mismatches>. Fix the words, or regenerate to get another read.`

The check ignores differences that are not slips:

- Case, punctuation, and accents on vowels.
- A one-letter spelling difference in a longer word.
- Numbers, which the transcriber may write as digits.
- A word written another way but sounding the same. A word only counts as said differently when its number of syllables changed, for example a doubled syllable or a word cut short.

Clips checked before these rules are judged again with them.

It is a warning only: nothing re-renders and nothing is charged. You can:

- Click `Fix pronunciation` to say only the wrong words again, or to cut an extra one, without a new render (see "Fixing a Word").
- `Regenerate` the scene for another take.
- Keep it, if the slip does not matter.

The transcriber can still raise a false alarm, so listen before you spend. `Edit with AI` sees the slip too (`READ SLIPPED in the clip`) and can offer to render the scene again. The strip is hidden while a new render runs.

#### Fixing a Word

`Fix pronunciation` fixes a clip's spoken words in place, without a new render. Each word you pick is said again in the scene's own voice and patched into the clip. An extra or repeated word is cut out of the clip, sound and picture, so the clip plays a moment shorter. Nothing else in the clip changes.

1. On the clip node, click `Fix pronunciation` in the read-slip strip, or the sound-wave button (`Fix a word the clip says wrong, or cut one it adds to the line: only those words change (≈ X credits)`). The `Fix pronunciation` dialog opens, subtitled `Scene N`, with the clip beside the words.
2. Play the clip and follow the line, or hover a word and click its speaker (`Listen to this word`) to hear it alone. The heading reads `Which words sound wrong?` (or `Which words sound wrong, or shouldn’t be there?` when the clip has extra words).
3. Pick the words:
   - Words the read check flagged are red and already picked. Their tooltip reads `Heard as “…”`.
   - Extra words are dashed and already picked. Their tooltip reads `Not in the line: cut out of the clip`, or for a repeat `Said twice: the first “<word>” is cut out of the clip` (marked `×2`). Tap one to keep it (`Keep it: tap to cut it out`).
   - Tap any other word to add it.
4. Read the footer: `To fix: … · heard as “…”` and `To cut: …`, with the price (`<X> credits · undo is free`).
5. Click the main button: `Fix N word(s)`, `Cut N word(s)`, or `Fix N · cut M`. The dialog closes and the clip node shows `Fixing the words…` or `Cutting the extra words…`.

When it is done, the clip node shows `Fixed: <words> · Cut: <words>`. Hover it for the details, or click `Undo` to put the clip back as it was delivered (free). Undoing shows `Restoring the original clip…`. A fix keeps going if you reload the app.

**Recheck.** An older check can miss a word said twice. When the dialog offers `Recheck` (`Listen to the clip again for a word said twice or not in the line (free)`), click it to read the clip again. It reads `Rechecking…`, then `Nothing extra found`, or `Recheck failed · retry`.

| Rule | Value |
| --- | --- |
| Words per fix | Up to 6, fixed and cut together (`Up to 6 words at a time. A line with more slips needs a new take.`) |
| Price | A flat price per fix, shown before you confirm |
| Undo and Recheck | Free |
| When | Only on a clip whose scene has a spoken line, and not while a run is active |
| Where it runs | On the service, so desktop and web work the same |

##### Messages You May See

| Message | What it means |
| --- | --- |
| `Wait for the current generation to finish first.` | A run is active. Wait for it to end. |
| `This clip is already being fixed. Wait for it to finish.` | A fix is already running on this clip. |
| `Pick at most six words. A line with more slips needs a new take of the scene.` | Too many words picked. Fix fewer, or regenerate. |
| `Those words run too long to patch. Pick fewer words, or regenerate the scene.` | The patch would be too long. Pick fewer words. |
| `The clip says this word too differently from the line to patch it cleanly. Regenerate the scene instead.` | The word cannot be patched. Regenerate the scene. |
| `The clip never says this word, so there is nothing to fix. Regenerate the scene instead.` | The word is missing from the clip. Regenerate the scene. |
| `The fixed audio did not match the clip. Try again.` | The patch failed. Try again. |
| `The line changed. Open the fix again.` | The scene's line was edited. Reopen the dialog. |
| `This clip was made before the scene changed. Render the scene again to fix its words.` | The clip is out of date. Render the scene first. |
| `The clip changed while it was being fixed. Try again.` | A new take arrived meanwhile. Try again. |
| `This scene is rendering. Wait for it to finish.` | Wait for the render. |
| `This scene's voice line is missing. Read the lines again.` | Read the scene's line again, then retry. |
| `This scene has no spoken line.` or `This clip has no sound to fix.` | There is nothing to fix in this scene. |
| `This clip has no fixed words to undo.` | There is nothing to undo. |
| `Fixing a word is not available right now.` | The service does not offer it right now. Try later. |
| `Could not fix the words.` or `Could not undo the fix.` | Something failed. Try again. |
| `Your storage quota is full — free up space and try again.` | Free up storage first. |
| `It took too long. Try again in a moment.` or `Could not listen to the clip again.` | `Recheck` failed. Try again. |

#### Earlier Takes

Each scene keeps its last 10 takes. A take is kept when the scene renders again, when a clip is deleted, and when an edit makes the clip out of date. So a better earlier take is never lost by trying another.

1. On the clip node, click the badge in the top-left corner of the preview (`<n> previous takes`). The `Earlier takes` dialog opens, subtitled `Scene N · <beat · title>`.
2. Read the note: `Using an earlier take swaps it with the current one, which stays in this list. The last 10 are kept.` The current take comes first, marked `Current`. Each other take reads `Take N` (1 is the oldest kept) with its age (`just now`, `N min ago`, `N h ago`, `yesterday`, `N days ago`, or a date). Play any of them; one plays at a time, with sound.
3. Click `Use this one` (`Put this version on show; what is on show now is kept in this list`). The take becomes the scene's clip, and the one it replaces joins the list.
4. The final video is made again with the restored take. If it does not start by itself, use `Stitch Final Video`.

To remove a take, click its bin (`Delete this version`), then `Delete for good` (`Deletes this version for good`) or `Keep`.

- While the scene renders or a run is active: `This scene is busy right now. Its earlier takes can be used again once it is done.`
- The read check and any word fix follow the take you restore.
- Finished cuts, the final video, and storyboards are not kept; they are rebuilt from the clips.
- Earlier takes use your storage. When storage is full, a replaced take is not kept.
- Removing a scene from the plan removes its earlier takes too.

| Message | What it means |
| --- | --- |
| `Could not restore that version.` | Try again. |
| `Could not delete that version.` | Try again. |
| `No earlier versions left.` | Every earlier take was deleted. |

#### Finished Cuts

`Scene N · finished` is the clip with its captions and texts burned in. Only a scene that burns something in has one; any other scene's clip goes straight into the final video.

| State | Meaning |
| --- | --- |
| `With captions and texts`, `With captions`, or `With texts` | What was burned in |
| `Captions failed` or `The texts could not be burned in` | The burn failed |

#### Transitions, Stitch, and Output

As in a story (see "Scene Transitions" and "Transition Node"): a join node between each pair of scenes (`Scene N-1 → N`; click its row to change how the next scene comes in), then `Stitch` (`Waiting…`, `Stitching…`, `Stitched`, `Failed`), then `Music`, where you lay songs over the stitched ad (see "Music Node"), and `Output` with the final video and `Download` (full screen `Final Video`).

### Voice and Spoken Lines

Every spoken line is **read first** by the ad's voice, as its own take. The take is sent with the scene's render, so the clip lip-syncs to it word for word, and the scene lasts as long as its line: the take's length plus a short tail, rounded up to whole seconds, between 4 and 15. A take is dropped when its line, the voice, or the language changes.

> **Note:** A take can be at most about 14.5 seconds (`A spoken line runs longer than one clip can carry. Shorten it.`).

#### The Voice Row

The voice row on the lead's card (or on the `Narrator` card) is read-only: a preview button, the voice's name (or `No voice yet`), and its gender and accent. An `Auto` tag marks a voice the app picked for the language, gender, and accent.

#### Changing the Ad's Voice

1. Click `Edit` on the lead's card (or `Edit voice` on the `Narrator` card). The modal's `Voice` section reads `Every line this character says is read in this voice.` (the voice modal: `The voice every spoken line is read in`).
2. Click `Change voice` (or `Pick a voice`; tooltip `Changing the voice reads every line again and re-renders every speaking scene`) and pick a voice.
3. Read the amber confirmation: `<new> replaces <old> for every spoken line.`, what it removes (every speaking scene's clip and the final video, or `No clip uses the voice yet.`), and `Every spoken line is read again in the new voice; each scene shows its line while it is read.`
4. Click `Change and read the lines` (or `Cancel`). The lines of every speaking scene that has no clip yet are read again.

The voice modal also has a `Spoken lines` section with `Read` / `Read again` (`Read the lines again. Clips already rendered keep the read they were rendered from.`), and a `Done` button. A voice change keeps the speech pace.

#### Speech Pace

How fast every line is read is set in the sidebar's `Settings` tab, under `Voice`: `Speech pace` with `Slow`, `Med−`, `Med`, `Med+` (the default), and `Fast` (`How fast every line is read. Changing it reads them again.`). It is not staged with `Apply changes`: picking a pace opens `Change speech pace` (for example `Read at a slow pace`) right away.

- The dialog says what happens: `Every spoken line is read again at a slow pace. This deletes the clips of scenes 1, 3 and the final video. …` — or `… No clip uses the voice yet.`
- Confirm with `Change and read the lines` (`Change pace` when nothing speaks), or `Cancel`.
- The control is disabled with `The ad has no voice yet` or `Wait for the generation to finish`; a failure reads `The pace could not be changed.`

#### The Line Row

The line row on each speaking scene card plays the take (play/pause, seek, time), or reads `Not read yet`, `Reading the line…` (the card is outlined in blue), or the error in red. Its ↻ button (`Read the line` / `Read the line again`) always reads the line again.

> **Warning:** If the scene already has a clip, reading again warns `The clip was rendered from the old read, so it is removed and has to be rendered again.`

#### Messages You May See

Only a missing voice blocks the video; lines that are not read yet are read by the run itself.

| Message | What to do |
| --- | --- |
| `This ad has spoken lines but no voice. Pick a voice before rendering.` | Pick a voice. |
| `A spoken line runs longer than one clip can carry. Shorten it.` | Shorten the line. |
| `Could not read the line.` | Read the line again. |
| `The voice could not read the lines. Try again.` | Try again. |
| `A spoken line came back unreadable. Read the lines again.` | Read the lines again. |
| `A scene's read line is missing. Read the lines again.` | Read the lines again. |
| `The pace could not be changed.` | Try the speech pace again. |

### Editing a Scene

Clicking a scene card on the board opens the scene editor: `Scene N`, subtitled with the scene's length, speech, and beat (`5 s · On camera · Hook`), with `Previous scene` / `Next scene` arrows and an `N / total` counter. (A row in the sidebar's `Scenes` tab only centres the board on the card.)

> **Warning:** There is no unsaved-changes guard. Closing the editor or stepping to another scene drops the draft; switching tabs keeps it.

| Tab | What you edit |
| --- | --- |
| `Scene` | The brief, the spoken line, the shot, and the action |
| `Location` | Which of the ad's places the scene happens in, and where in it |
| `References` | Which images the scene sends |
| `Prompt` | The prompt the clip renders from |
| `Texts` | Up to 3 on-screen texts |

#### The Scene tab

- The title is edited in place at the top (placeholder `Scene N`); on a crazy hook there is also a `Beat`.
- `What they say` — a `Who speaks` control (`On camera`, `Voice-over`, `Off camera`, or `None`) and the line box, with the take's player and a hint such as `4.2 s read · needs 5 s`, `12 words · needs ~6 s`, or `Not read yet`. A silent scene reads `Nobody speaks: the scene plays with its own sound.`
- In a silent ad, `What it says` takes its place: the words written on the scene (or `Nobody speaks: the scene plays with its own sound.`), with `Edit text` / `Add text`, which opens the `Texts` tab.
- `Shows` (`Creator` / `Product` / `Both`; `Experience` for a service) and `Camera` (see the table), side by side.
- `What happens` — the action, with a sound strip: `Add a sound cue` opens a field (`A sound, in English — e.g. ice clinking in a glass`; `Replaces the room tone`), and an `×` removes it (`Remove the sound cue`).
- The bottom bar — `Duration`, a −/+ stepper (`Between N and 15 seconds`; the minimum is what the line needs, at least 4 seconds); `Before the line`, 0–3 seconds of action before the line starts (`Seconds of action before the line starts`), for example a sip before the words; and, from scene 2 on, `Comes in`, a thumbnail of the transition that previews on hover and opens the transition picker.

> **Note:** `Before the line` is part of the prompt and the duration, so changing it re-renders the clip, and the minimum duration grows by it.

| Camera group | Choices |
| --- | --- |
| `Footage` | `Bystander phone`, `Security camera`, `Dashcam`, `Doorbell camera`, `Drone` |
| `Everyday` | `Selfie handheld` (default), `Handheld follow`, `Static tripod`, `Slow push-in`, `Orbit`, `Top-down`, `Pan`, `Tracking`, `Crash zoom` |

#### The Location tab

Pick one of the ad's places, `No specific place`, or `New location…` (a name and a description; `Its photo is generated from this description when you save.`). `New location…` is disabled with `No room for its photo` when the photo room is full. Below it sits `Where in the place, and how (stance first)` (for example `Sitting on the chair at the table, legs under it; close to the lens`).

For a product (not a service), `Where the product is, and on what` says where the product sits in this shot and what holds it up, for example `The round base sits flat on the clear top of the nightstand (empty when it is in a hand)`. The planner fills it so the product stands on something real instead of floating or turning up in the wrong spot. Changing it removes the scene's clip, like any change to what the clip shows.

#### The References tab

The images the scene sends (`n of 5`), as chips with their `@1`, `@2` tags; click one to send it or leave it out.

An image you add that the scene's text does not mention yet shows a `New in this scene` card: `Not in the prompt yet — say where it appears, or let the AI decide. Needed before saving.` (required for an asset), with `Write in` (the AI places it) and `Write it myself`. Until then, saving is blocked with `Say how <name> appears in the scene first (References)`.

#### The Prompt tab

The prompt the clip renders from, with an `Automatic` / `Edited` pill (the tab badge reads `custom`), `Edit` / `Done`, and `Rewrite with AI`. `@Image` tags show as picture chips and `@Audio1` as the voice; tags for images the scene no longer sends are red (`Removed image`).

- `Rewrite with AI` asks `What should change?` (`Every @Image and the voice are kept`); the sentences you did not ask to change are kept as they are. On success: `Rewritten. Save the scene to render from it.`
- If a paid AI rewrite (`Rewrite with AI`, or writing a new asset into the scene with AI) is refused because you are out of credits, the out-of-credits card opens, as it does for a render.
- An edited prompt says `Edited, so changes in the other tabs won't update it.`, with `Undo edits`.

#### The Texts tab

Up to 3 on-screen texts per scene, each up to 120 characters and 3 lines, with a live preview in the ad's format over the clip. The header reads `Texts` with `<n> of 3`, and `Add text` (`Add a text to this scene`) adds one (placeholder `What the text says`; `Remove this text` takes it out). At the cap: `A scene holds at most 3 texts. Remove one to add another.` Empty, the tab reads `No text on this scene. Texts are burned into the finished video by the app, so changing them never re-renders the clip.`

| Control | Options |
| --- | --- |
| `Position` | `Top` / `Center` / `Bottom` |
| `Style` | `Outline` / `Dark box` / `Light box` |
| `Size` | `S` / `M` / `L` |
| `Font` | Any of 94 fonts (see below) |
| `Timing` | `Whole scene`, or a `Time window` with `From` / `To` |

**Choosing a font.** The `Font` field shows the current font's name, set in that font. Click it to open the list:

- A search box (`Search fonts`; `Clear the search` empties it) and the fonts in groups: `Social apps`, `Sans`, `Condensed and impact`, `Serif`, `Rounded and fun`, `Handwriting`, `Script`, `Typewriter and pixel`, `Display`, `Japanese`, `Korean`, `Arabic`, and `Hindi`.
- Each name is shown in its own font, some with a note. A dot marks the one in use.
- The search matches names, groups and notes, so `tiktok`, `instagram`, `iphone` or `hindi` find what you expect. With no result: `No font matches that search.`
- Arrow keys and `Enter` pick a font; `Escape` closes the list. In a phone browser the list opens as a sheet from the bottom.

`Social apps` holds `TikTok Sans` (`TikTok's own font`) and fonts that look like the ones the apps use, for example `Instrument Sans` (`Like Instagram Classic`), `Inter` (`Like the iPhone font`), and `Roboto` (`Android and YouTube`). The groups for Japanese, Korean, Arabic, and Hindi let you write texts in those scripts.

Emoji are left out (`Emoji can't be burned into the video, so they're left out.`). The editor also warns about:

- Characters the font cannot draw: `<characters> isn't in this font and may show as empty boxes in the video. Try A, B or C, or leave it out.` Click a suggested font to use it (`Set this text in <font>`). If no font draws them: `No font here draws all of this text, so leave it out.`
- A word too wide for the frame: `A word is wider than the video, so its ends get cut off. Add a space or pick a smaller size.`

#### Footer Buttons

- `Render clip` / `Regenerate clip` — with its price; reads `Rendering n%` or `Queued` while it renders (see "Rendering a Scene").
- `Edit with AI` — `Describe a change and the AI rewrites the whole scene`. It docks a one-line composer (`Tell the AI what to change — the whole scene follows`; `Enter` sends, `Esc` closes) that changes the draft only, keeping line, shot, place, and length in sync, and reports what changed (`Changed line, location, length`, with `Undo`).
- `Discard` — `Back to the saved scene`; shown only once there are unsaved changes.
- `Save scene` — saves and says what it did (see the table below).

#### Save Notices

| Message | What it means |
| --- | --- |
| `Saved. No clip needed to change.` | The change does not touch the clip. |
| `Saved. Scene N's clip was removed, with the final video.` | The clip and the final video are removed; render the scene again. |
| `Text saved. It is burned in when you finish the video.` | Texts never re-render the clip; the finish burns them in. |
| `Saved. No clip needed to change; finish the video to see the new transition.` | Only the finish is owed. |

A notice is sometimes followed by ` The lines will be read again in the new voice.` or ` Its storyboard no longer matched and was removed — redraw it to check the new shot.`, and by an action: `Render it now` or `Finish the video`.

> **Warning:** Saving a scene that is rendering asks first: `Scene N is rendering. If this change affects its clip, that take is discarded when it lands — its credits are still spent.` Choose `Keep editing` or `Save anyway`.

### Assets, Characters, and Locations

Clicking a tile, a character's `Edit`, or a row of the sidebar's `Assets` tab opens the asset modal. Its top shows the picture (`View full screen`), tags, `Used in`, and the actions; its footer has `Delete …` and `Done`.

Edits that do not touch a rendered clip save at once (`Saved.`). Edits that would remove rendered clips, or waste a take still rendering, ask first in an amber box with `Keep it` and the confirm button, spelling out the cost, for example:

- `This deletes the clips of scenes 1, 3 and the final video. Those clips render again on the next generation.`
- `The take rendering now for scene 2 is discarded when it lands — its credits are still spent.`

#### A Picture

A person, an animal, a product photo, an asset, or a loose place photo. The subtitle says what it is (`A character from your library`, `A person invented for this ad`, `An animal for this ad: every scene shows this one`, `A photo of the product`, `An asset the ad shows — not the product`, `A location photo`). The tags give its kind (`Person`, `Animal`, `Product` / `Service photo`, `Asset`, `Location photo`) and origin (`Your photo`, `Library`, `Generated`, `Edited photo`, `Not generated`). A person made from your photo is tagged `Edited photo`: the portrait is drawn by AI from it.

**Actions**

- `Generate image` / `Regenerate image` — generated images only (`Draw this image (one image generation)`). Regenerating one that clips use asks `Generate a new image?`. **Your own photos are never regenerated.**
- `Replace photo` — your uploads of the product, an asset, or a place (`Use another photo of yours (PNG or JPG); every scene that sends this one renders again`); confirm with `Replace the photo?`. A person is never a photo as it is, so a person has no `Replace photo`.
- `Change person` (`Change animal` for an animal) — a library character (`Pick another character from your library; every scene with this person renders again`). Opens `Replace <name>` with your gallery.
- `Details` — the `Name`; for an asset, `What it is — the video reads this`, written by AI from the picture and written again whenever the picture changes (a new image or a replaced photo; a name you set is kept); for a generated image, its `Prompt`. Saving details redraws nothing (`The image still shows the previous prompt — regenerate it to match.`).
- Scenes — a card per scene: click to send the image with that scene or leave it out (`A scene sends at most 5 images; changing what a rendered scene sends renders it again.`). Adding an **asset** to a scene opens that scene's editor so you can say how it appears.
- `Delete asset` — `Delete this asset?`. The image leaves the assets and every scene that sent it; those scenes turn red until you check their prompt (see "Needs Review"). A person whose last picture this was leaves the cast.

#### A Location

`A place the ad happens in`, tagged `Location` and `No photo`, `Your photo`, `Generated photo`, or `Edited photo`. A location needs a description or a photo. A place always keeps one photo; there is no "remove photo".

**Actions**

- `Generate photo` / `Regenerate photo` (or `Generate instead` over your photo) — draws it from its description.
- `Use my photo` — uses yours.
- `Details` — the `Name`, the `Description` (`What every scene here says about the place. Re-describing re-renders their clips.`), and for a product (not a service) `Where the product stands` (`The top of the nightstand, the kitchen counter by the sink… (empty: nowhere here)`). The place's generated photo is drawn with that spot clear, so the product has room to stand there. Saving a new spot says `In <place> the product stands on <spot>.` and, for a generated photo, `Regenerate the photo so it is drawn with that spot clear.`
- `Photos the ad already holds` — use a loose place photo for this place (`Use for <place>`).
- `Scenes here` — move scenes in or out (`Move scene N here?`).
- `Delete location` — `Delete this place; its scenes wait for review`.

#### Adding

`Add to the assets` (`Something the ad shows, or a place it happens in`) has `Assets` and `Locations` tabs; under them, the ways are cards: `Generate` (`Drawn from your words` for an asset, `Drawn from a description` for a place) or `Upload` (`Your photo, as is or edited` / `Your photo of the place`). Assets open on `Generate`; the way you pick is kept when you switch tabs. An asset is named and described by the AI. An upload can carry an optional `Change it with AI (optional)` instruction, which produces an `Edited photo`.

- Buttons: `Add & generate`, `Add & edit`, or `Add photo`.
- While a generated asset is being made, its modal reads `Drawing the image — AI names and describes it next.`, then `AI is naming and describing it from the picture…`; its `Name` and description fields wait with `Named by AI once the image is ready…` / `Written by AI once the image is ready…`.
- `Add a character` (`A person or an animal on camera — from your gallery, or drawn by AI`) offers two ways:
  - `Gallery` (`One of your characters`, the default). A library animal is marked `Animal` in the list.
  - `Generate` (`Drawn by AI from words or a photo`). Choose `Who`, `Person` or `Animal`. Then describe them (`Who they are` for a person, `What animal` for an animal: species and breed, size, coat colour and markings, collar), and optionally add a `Photo (optional)`. With a photo, the description is optional and says what to keep or change. The fields also include `Name (optional)` and, for a person, `Gender` (`Any` / `Female` / `Male`). The button reads `Add & generate`.
- A person is never used as a photo as it is: the video provider only takes AI portraits. A photo of someone is the guide an AI portrait is drawn from, keeping their look. A generated person is drawn full-body on a plain white background, and an animal is drawn whole, side-on, on plain white. If the provider refuses a portrait, the service registers it with the provider and submits the scene again by itself; only when that fails do you see a message (see "Render Messages").
- The lead's modal also has the `Voice` section where the ad's voice is changed (see "Changing the Ad's Voice").
- From the gallery, confirm `Add this person?` — `<name> joins the cast. Add them to a scene from the Scenes tab — no clip changes until then.`

> **Note:** Nothing you add joins a scene by itself.

### Needs Review

When you delete an asset or a location that scenes use, those scenes are flagged instead of silently changed. A scene is also flagged when its hand-edited prompt still names an image it no longer sends.

- The scene card gets a red border and `Needs review · <reason>`.
- The sidebar row gets a red number and `Needs review`.
- The editor shows a red box with the reason and `Fix the prompt and save the scene — no video renders until then.`

The reasons read like `<Name> was deleted from the assets — make sure the prompt no longer counts on it`, `The location "<place>" was deleted — pick another place and check the prompt`, or `The prompt still names an image this scene no longer sends — remove it or reword that part`.

To clear the flag, do one of these:

- Click `Open prompt`, fix the prompt, and save the scene. Saving clears the flag.
- Click `Looks right` (`The scene is right as it is — clears the flag, keeps its clip`).

> **Warning:** While any scene needs review, no video renders: `Scene 3 needs review (an asset it used was deleted).`

### Rendering a Scene

The clip node's `Render` (`Render this scene on Aificient Cloud`) and `Regenerate` (`Render a new take of this scene on Aificient Cloud; the final video is rebuilt when it lands`), and the editor's `Render clip` / `Regenerate clip`, render that one scene.

1. Click `Render` or `Regenerate`.
2. On an ad saved on `Lite` or `Pro`, even a first render asks (`Render this video?` — `Choose the quality for this scene.`). Pick a quality for **just this scene**: the ad's own (`Like the rest of the ad`) or a higher one — `Pro` (`Smoother motion` — `Steadier, more natural movement than Lite. Just this scene, a bit pricier.`) or `Max` (`For a complex scene` — `More natural movement when there's a lot going on. Just this scene, the priciest.`), each with its estimate. With a higher tier the button becomes `Render with Pro` / `Regenerate with Max`, and so on. On an ad saved on `Max`, a first render starts without asking.
3. Confirm. A `Pro` or `Max` take renders at the ad's own resolution (720p on a Lite ad) and leaves the ad's saved settings alone.

> **Warning:** Regenerating always asks `Regenerate this video?` — `The current video is replaced by a new render. The old take is kept in its earlier versions, so you can bring it back.` The replaced take is kept as long as there is storage room (see "Earlier Takes").

> **Cost:** The dialog shows the cost before you confirm (`The new render costs ≈ X credits.`).

A render is blocked while something it needs is missing; the button's tooltip says what, ending in `No video until then.`

When the clip lands, the read check compares it with the line and warns if a word slipped (see "The Read Check"); trimming the start or the end for the final video lives on the clip node too (see "Trimming a Clip").

### AIFICIENT DESKTOP: The UGC Sidebar

The header shows the title, a line such as `UGC ad · 5 scenes · 32s · 9:16`, and a reload button (`Clear app media caches and reload previews`). Its tabs are `Scenes`, `Assets`, and `Settings`.

#### Scenes

The outline of the ad:

- `Project` (with the product); on a crazy hook, the hook concept with `Twist · …`.
- `Assets` (`6 images · 2 locations · voice`).
- One row per scene: its number, title, status, and place. Click it to centre the board on the scene card; the number badge's border carries the status (green when done, a blue glow while rendering, dashed and pulsing while queued, red when failed).
- `Final video` — `Stitching…`, `Ready`, `<done> of <n> clips`, or `Not stitched`.

| Scene status | Meaning |
| --- | --- |
| `7s` | Done |
| `Rendering 45%` | Rendering |
| `Queued` | Waiting in the cloud queue |
| `Failed` | The render failed |
| `Not rendered · 7s` | No clip yet |

#### Assets

Four categories; every row has a download button.

- `Visual` — `Characters` (`+` opens `Add a character`), `Product` / `Service` (`+` uploads a photo right away), `Assets` (`+` opens `Add an asset`), `Locations` (`+` opens `Add a location`), and `Storyboards` once there are any. A footer line reads `<n> of 6 photos — the product, the assets and the locations share them.`
- Rows carry origin chips (`Your photo`, `Library character`, `Generated`, `Not generated yet`) and scene chips (`S1`, `S2`, `+N`, or `No scene`). Empty groups explain themselves, for example `No product photo — the model invents the product. Upload one to show yours.`
- `Audio` — `Spoken lines`: one row per speaking scene with its length, `Reading…`, or `Not read yet`, an inline player, and a download (`scene_01_line.wav`).
- `Video` — `Scene clips`, `Finished cuts`, and `Final video`.
- `Data` — the plan file, `Ad plan`.

#### Settings

The ad's render settings. Defaults: Lite, 720p, captions off.

- `Render` — `Quality` `Lite` (`Seedance 2.0 fast · 720p`), `Pro` (`Seedance 2.0 · 720p or 1080p`) or `Max` (`Seedance 2.5 · 720p or 1080p`), each with its price per 10 seconds. On a crazy hook: `Max renders the chaos with more believable physics`.
- `Format` — `Aspect ratio` (read-only, `Set by the plan`) and `Resolution` `720p` / `1080p` (not on Lite: `1080p is available on Pro and Max`; HEVC, larger files). Switching to Lite drops back to 720p.
- `Captions` — the same caption controls as a story, with the note `Captions follow each spoken line. Texts you add to a scene are burned in whether captions are on or off.`, plus a `Style` row of caption templates (see "Caption Templates"). Turning captions on or off, or changing their style or template, deletes the finished cuts and the final video; the finish rebuilds them without re-rendering any clip. A silent ad has no caption controls: `Nobody speaks in a silent ad, so it has no captions. The texts on each scene are burned in.`
- `Voice` — `Speech pace` (`Slow` to `Fast`). Unlike the rest of the tab it applies at once, after a confirmation, and re-reads every line (see "Speech Pace"). A silent ad has no `Voice` section.

The render and caption changes are staged until `Apply changes`. While they are unsaved the footer reads `Unsaved render settings` and rendering is blocked (`Save the render settings first`). Apply is disabled during a run (`The video is being generated. Apply these changes once it finishes.`).

#### Caption Templates

A UGC ad's captions can be drawn as a **template**: whole phrases in mixed fonts, sizes and weights, built around one key word, the way creators caption their reels. Templates are offered in a UGC ad's `Settings` tab only, not in Shorts, Faceless films or `Settings > Video Config`.

With `Burn-in captions` on, the `Captions` section shows `Style`, a row of tiles, each drawn in its own fonts:

| Tile | What it looks like |
| --- | --- |
| `Classic` | `Classic — one font, the spoken word highlighted`. The usual captions, with your font, size and colours. |
| `Editorial` | `Creator style: bold and light words mixed with a big handwritten key word, all in one warm tone.` |
| `Bold stack` | `Heavy capitals around one huge key word in your accent colour.` |
| `Pop chaos` | `Cartoon capitals at playful tilts, the key word in a new colour every time.` |
| `Signature` | `Clean capitals and serif words, the key word signed across them in script.` |

Under the tiles, the chosen template's line repeats its description and adds `The opening seconds hit harder.`: in the clips that open the ad, the words said in the first three seconds are drawn bigger and the key word comes in with a stronger entrance.

**What a template changes.** A template brings its own fonts and sizes, so the `Font`, `Font size`, `Outline` and `Background` fields disappear. You keep:

- `Position`: the band the captions sit in (top, middle or bottom). Every line is centred in that band.
- Two colours: `Text` and `Key word`. Picking a template sets both to its own defaults; change them afterwards if you like.

The preview above the controls shows a sample in the template's fonts. It is a sketch: the real captions are drawn when the ad is finished.

**How the words are shown.** A template shows a whole phrase at a time and keeps it on screen until the next one starts. A phrase ends at the end of a sentence or a pause; a long one is split into even parts. The longest or most important word (a number or a price first) becomes the key word. Each word comes in as it is spoken.

**Languages.** The templates write English, Spanish, Dutch, French, German, Indonesian, Italian, Polish, Portuguese and Turkish. In a language a template's fonts can't write, its tile is greyed out (`<Template> can't write <Language>`). A template already chosen for such an ad is drawn as the classic captions instead, and the line under the tiles says so: `<Template> can't write <Language>: these captions are drawn as Classic.` The classic fields come back.

**Keeping some scenes classic.** Once two or more scenes speak, a `Template on` row appears under `Style`: one small round button per scene, numbered. A lit button draws that scene with the template; a plain one keeps the scene's captions classic. Click a button to switch it:

- `Scene <n>: drawn with <Template>. Click to keep it classic.`
- `Scene <n>: classic captions in <font>. Click to draw it with <Template>.`
- A scene with no spoken line is greyed out: `Scene <n> has no spoken line, so it has no captions`.

A scene kept classic shows one line at a time in the template's main font (for example `Classic scenes show one line at a time in Montserrat capitals, the spoken word in the key word color.`), in your two colours. While at least one scene is kept classic, a `Classic scenes size` field (16–120 px) comes back for them. Your choice is kept if you switch the template off and on again.

Like the rest of the tab, a template change waits for `Apply changes`, then deletes the finished cuts and the final video; the finish rebuilds them from the clips you already have, without rendering any clip again.

> **Note:** `Edit with AI` can switch the template for you ("use the Pop chaos captions").

#### Footer

- During a run: `Stop Generation`.
- While another device (the web app, another computer, or the iOS app) runs this ad: the sky-blue chip `Generating on <place> N%`, as in a story (see "Generating on Another Device"). `Resume Generation` and `Stitch Final Video` are hidden until that run ends, and the device running it makes the finished cuts and the final video. When its clips are already in the Aificient Cloud queue, the cloud chip shows instead, and its tooltip starts with `Started on <place>.`
- While clips are in the cloud: a sky chip, `Aificient Cloud: rendering 2/4` or `Aificient Cloud: 3 in queue`, opens the render queue (`Captions, texts and the final cut run automatically once every clip is delivered.`). In a phone browser it is a floating pill beside `Details`.
- Otherwise: `Resume Generation`, amber when something is missing. It becomes `Stitch Final Video` when every clip exists and only the finish is owed (after a text, transition, or caption change, or a deleted final video) and then runs directly.
- Once the ad is complete: `Download` (`Download the ad`) saves the final video. Beside it, `Publish` (`Publish this ad to TikTok, Instagram Reels, or YouTube Shorts`) opens the publish dialog (see "Publishing the Final Video"). In a phone browser, `Publish` is in the `Details` sheet's footer.

The `Resume Generation` menu, `Generate video on`, has a single runtime, `Aificient Cloud (Seedance)`, with the tier, resolution, and estimate, and two actions:

| Action | What it does |
| --- | --- |
| `Generate video` (with `≈ X cr` after it) | `Sketches the storyboards still missing, then renders N scenes on Seedance, then captions, texts and the final cut`. It reads `Finish the video` when every clip is rendered and only captions, texts, or the stitch remain. |
| `Generate storyboard only` | `Assets, voice and a sketch of each scene · ≈ X cr`: generates the missing images, reads the lines, and draws a storyboard of every scene, without rendering video. Check them, then render. |

When something is missing the primary action explains it: `… Generate the assets first (Generate storyboard only).` or `… Open the scene, check its prompt and save it.` While scenes are already in the cloud queue, the button can still render the others: `Renders the N scenes nothing renders yet; the ones in the cloud queue keep rendering there`.

### Generating and Resuming a UGC Ad

A run goes through these steps and **keeps everything that already exists**; only the gaps are filled.

1. **Place photos** — every place with a description but no photo gets one (`Adding the missing place photos`).
2. **References** — every image not generated yet (portraits, product shots, assets, places), three at a time (`Generating references · x of y`).
3. **Lines** — the voice reads the lines of the scenes this run renders that have no take yet (`Reading the lines`).
4. **Storyboards** — a full run (`Start generation`, `Generate video`) sketches every scene that has neither a sheet nor a clip, three at a time; a failed sheet is reported and the run goes on. `Generate storyboard only` stops here.
5. **Check** — nothing renders while an image is missing, a scene needs review, or a prompt names an image it does not send: `No video until every asset is ready. <what is missing>`.
6. **Render** — each scene is submitted to Aificient Cloud and charged when it is accepted; its old clip, finished cut, and the final video are removed at that moment. The run ends at submission; the clips keep rendering in the cloud, even if you close the app.
7. **Finish** — once every clip is delivered, automatically: the finished cuts (captions are timed from the clip itself; texts are burned in, locally and free on the desktop, on the server on the web), then the stitch (local and free on the desktop; on the web on Aificient Cloud for 0.1 credits). Hard cuts are the default, with each scene's own transition where you set one, and any trims you saved cut the clips at this point. At a hard cut the sound of both clips is faded over a few hundredths of a second, so there are no clicks; across a transition the two soundtracks crossfade for its length. A failed burn falls back to the plain clip (`Scene N: <error> — its texts are not in the final video`). If the ad has music, it is then laid over the stitched video on the server, in seconds (`Mixing the music` on the desktop).

Reopening a project whose clips all arrived while the app was closed runs the owed finish once by itself; it never renders a scene on its own. `Stop Generation` stops the local steps; scenes already in the cloud keep rendering and are paid. A queued one can still be cancelled (and refunded) from the render queue.

Desktop notifications: `UGC ad prepared` (`<name>: the storyboards are ready to review.`) and `UGC ad ready` (`<name>: the final video is ready.`), or `Crazy Hook …`.

> **Cost:** The plan card, the settings screen, the menu, and every render button show the estimate before you spend anything. Running out of credits opens the out-of-credits card.

- Clips — per second at the saved tier: Lite is the cheapest, then Pro, then Max; 1080p costs more.
- Storyboards — per sheet.
- Generated images and line readings — each charged separately.
- The stitch — free on the desktop; 0.1 credits on Aificient Cloud on the web.
- Music — laying and mixing it is free; a song composed with AI costs 0.7 credits (see "Music Node").

#### Render Messages

| Message | What it means |
| --- | --- |
| `Too many scenes are rendering at once: …` | The cloud is rendering too many scenes at once; the message says more. |
| `Seedance could not render this scene: …` | The model failed on this scene; the reason follows. |
| `Seedance is busy right now` | The model is busy. |
| `Already rendering on Aificient Cloud` | Shown on a scene's row: this scene was already in the cloud (sent from another device, or by an earlier send). It is not sent or charged again; it is followed until its clip arrives. |
| `Waiting for another render of this ad to be sent` | Another render of this ad (from another device, or one of this device's whose answer was lost) is still being sent. The run waits for it, up to about six minutes, then sends what is still missing. |
| `Another render of this ad is still being sent. Wait a moment, then try again.` | The other send was still going after the wait. Nothing was charged. Try again in a minute. |
| `The scene changed while it was being drawn — draw it again.` | The storyboard no longer matches the scene; draw it again. |
| `The plan changed while the render was being prepared. Try again.` | Try again. |
| `Wait for the current generation to finish before editing the ad.` | The ad is locked while a run is active. |
| `The video provider refused a reference image: real human faces and sensitive content are not accepted. Use a generated or illustrated creator, or a product-only photo, and render the scene again.` | A photo other than a creator's portrait shows a real face or sensitive content. Replace it. |
| `The video provider would not approve this creator's portrait. Use another creator image and render the scene again.` | The provider refused the creator's face even after registration. Use another image for that creator. |
| `The video provider refused this creator's face, and creator registration is not set up. Use a generated or illustrated creator.` | Registration is not available on this server; use a generated creator. |
| `Couldn't register this creator with the video provider. Try again in a minute.` or `Too many creators were registered with the video provider in the last few minutes. Try again shortly.` | Wait a minute, then render again. |
| `The ad's creators changed while it was being submitted. Render it again.` | Render the scene again. |
| `This person is a real photo, and the video provider only takes AI portraits. Add them again from the photo with AI, then render the scene again.` | An older ad uses a person's photo as it is. Use `Add character` > `Generate` with that photo, put the new character in the scenes, and delete the old one. |

### What UGC Ads Do Not Have

- **Your own GPUs.** Clips render on Aificient Cloud only; there is no local or rented runtime choice.
- **A visual-style preset, scene images, or a narrator mix.** The look comes from your photos and the creators; the voice is read per line and lip-synced.

### UGC Limits

| What | Limit |
| --- | --- |
| Scenes | 1–10, each 4–15 seconds (a silent scene defaults to 5) |
| Photos (product, assets, and places together) | 6 |
| Characters on camera (people or animals) | 2 (the first person leads; an animal never speaks) |
| Reference images in total, people included | 10 |
| Places | 6 |
| Images sent per scene | 5 |
| On-screen texts per scene | 3, up to 120 characters each |
| Action before the line (`Before the line`) | 0–3 seconds |
| Trim per side (final video only) | Up to 10 seconds; at least 1 second of every scene is kept |
| Upload | PNG or JPG, up to 20 MB |
| Formats | `9:16`, `1:1`, `16:9` |
| Ad length | 15–60 seconds; crazy hook 10, 15, 20, 25, or 30 |
| Spoken line | about 25 words (30 at most); one take at most about 14.5 seconds |
| Words per fix (`Fix pronunciation`) | 6 (fixed and cut together) |
| Earlier takes kept per scene | The last 10 |

### AIFICIENT IOS APP: UGC Ads

What a UGC ad is, what each step makes and costs, and its limits are as in AIFICIENT DESKTOP (see "UGC Ads").

#### The UGC Project Screen

Open an ad from the menu's `UGC ads` list. Top to bottom:

1. **The top bar** — back, `Share` (once the final video exists), your inbox, and `Edit with AI` (see "AIFICIENT IOS APP: Edit with AI").
2. **The heading** — `UGC ad` or `Crazy Hook`, the title with the product's name, then the language, the shape, the resolution, and `N scenes`.
3. **The picture** — the final video, with `Publish` under it (`Straight to your accounts`). Before it exists, a strip of the scenes' frames (a tick marks a clip that is in) and `N of M clips ready` · `Final video not joined yet`.
4. **The run card** — while the ad generates (see "Generating an Ad on iPhone").
5. **The `Aificient Cloud` card** — while clips render: a percentage and `N rendering` · `N waiting`. Tap it for the `Render queue`.
6. **The next-step button** — the one next thing to do, with its price.
7. **The tabs** — `Scenes`, `Cast`, `Assets`, `Music`, and `Settings`.

Pull down to refresh.

#### The Next Step

One glass button names the next step, what it does and its price:

| Button | Detail |
| --- | --- |
| `Generate the video` | `Renders N scenes, then the final cut` (or `Sketches N storyboards, renders N scenes`); `Renders the N scenes not already in the cloud` when some are queued |
| `Finish the video` | `Captions and texts for N scenes, then the final cut` (every clip is in) |
| `Join the final video` | `Every clip is in — this builds the final cut` (only the join is left) |

Under it, `Generate storyboard only` (`Assets, voice and a sketch of each scene · ≈ N cr`) shows while anything it makes is missing.

When the button is blocked, a line under it says why:

- `The portrait of Leo and a photo of Kitchen are missing. Generate the assets first (Generate storyboard only).`
- `Scene 3 needs review (an asset it used was deleted). Open the scene, check its prompt and save it.`
- `Render settings changes pending to be saved! Save the render settings first.`, with a `Settings` link.
- `A reference image is being generated — wait for it to finish.` or `Wait for the save to finish, then try again.`

> **Note:** When every clip is in and the final video is missing or older than a clip, opening the ad joins it by itself. It never renders a scene on its own.

#### The Scenes Tab

On a crazy hook, `The hook` card comes first (the concept and `Twist · <twist>`); tap it to open scene 1. Each scene card shows:

- a red `Needs review · <reason>` strip when flagged (see "Needs Review");
- the title, `Unsaved` when you left a draft, and a line such as `Hook · 6s · Kitchen · Trimmed`;
- the line in quotes (a silent ad: its text), what happens, or `Ambient shot`, and the read line's player (`Reading the line…`, `Not read yet`);
- step marks: `Voice` / `Silent`, `Storyboard`, `Clip` (a percentage, or `In line · N` while it waits), `Captions` / `Texts`;
- under the clip, when it applies: `Fixing the pronunciation…`, `Read slipped · <words>`, `Pronunciation fixed · <words>`, or `Cut · <words>`;
- the faces of the images the scene sends.

Between two cards, a transition row (`Hard cut`, or e.g. `Crossfade · 0.4s`) opens the `Transition` sheet: a tile, its `Length` and side (`Comes in`), then `Apply` (see "AIFICIENT IOS APP: Transitions"). During a run: `Wait for the generation to finish to change the transition.`

**Adding, moving, and deleting scenes.** Long-press a card for `Move up`, `Move down`, `Add a scene after` (`An ad holds at most 10 scenes` when full), or `Delete scene` (`An ad needs at least one scene` on the last one). `Delete scene N?` warns that its clip, storyboard and read line go, with the final video; it can't be undone.

The dashed `Add scene` at the end opens `New scene`: write `What happens`, choose `Adapt the scenes around it` (a neighbour the AI rewrites loses its clip), then tap `Write the scene`.

While clips render: `Wait for the clips rendering now to finish — scenes can't be added, moved or deleted meanwhile.`

#### A Scene's Page

Tap a scene card. The page is titled `Scene N`, with `Previous scene` / `Next scene` arrows.

**The picture** switches between `Clip`, `Finished` (captions and texts burned in), and `Storyboard` (`No storyboard yet` — `Four quick sketches of the shot, to check before paying for the video.`). An empty clip reads `Not rendered yet` (`≈ N cr at <quality> · Ns`) or `Rendering on Aificient Cloud`. Its top-left badge opens the previous takes. Its top-right pill holds a round arrow (`Render the clip` / `Regenerate the clip`; on `Storyboard`, `Draw the storyboard` / `Redraw the storyboard`), a waveform (`Fix pronunciation`), scissors (`Trim the clip`), and corners (`Full screen`, with share). Long-press the pill for `Fix pronunciation` or `Delete the clip`.

**Under the picture:** `Fixing the pronunciation`; `The read slipped` (`Fix pronunciation`, `Regenerate`, `Undo fix`; see "The Read Check"); `Pronunciation fixed` or `Words cut` (`Undo`, free, and `Fix more`).

**Summary.** The scene's steps, each with its state and button:

| Step | States | Button |
| --- | --- | --- |
| `Voice` | `Not read yet · ≈ N cr`, `Reading the line…`, `Read · 3.4s`, `Silent scene — nothing to say` | `Read` / `Redo` (`Read the line again?` → `Read again`) |
| `Storyboard` | `Optional · ≈ N cr`, `Sketching…`, `Four sketches` | `Draw` / `Redo` |
| `Clip` | `Not rendered yet · ≈ N cr`, `Needs the pictures first`, `In line · N`, `Starting in the cloud`, `Rendering in the cloud`, `Getting it ready…`, `Fixing the pronunciation…`, `Ready · 6s`, `Ready · the read slipped`, `Ready · fixed <words> · cut <words>`, `Trimmed · −0.4s start · −0.6s end`, `Render failed · refunded` | `Render` / `Redo` |
| `Captions` / `Texts` | `Burned in when the video is finished`, `Burned into the clip` | — |

A silent ad has no `Voice` step. A flagged scene shows `Needs review` with `Open prompt` and `Looks right`.

**Settings.** Folds, one open at a time, hold what the desktop editor's tabs hold (see "Editing a Scene"):

- `Title` — on a crazy hook, `Beat` chips.
- `Line` — `Speech` (`On camera`, `Voice-over`, `Off camera` on a crazy hook only, `No line`) and the `Line` (`read in 3.4s · needs 5s`; over 30 words: `N words — a line holds at most 30. …`). A silent ad has `What it says`, with `Add text` / `Edit text`.
- `Shot` — `Shows`, `Camera`, `Comes in with` (`Hold to preview · tap to change`). Hiding the creator in a speaking scene warns `Speaking on camera needs the creator in the shot — …`
- `Action` — `What happens on screen`, `Sound`, `Duration` (`At least Ns, for its line`), `Before the line` (`The line starts on the first frame` / `2s of action, then the line`).
- `Location` — a place (`No other scene here` / `Also scene 2`), `No specific place`, or `New location…` (off with `No room for its photo` or `An ad happens in at most 6 locations`).
- `Images` — the `@N` chips (`N of 5`), with `Write in` / `Write it myself` for a new one.
- `Texts` — see "Texts on iPhone".
- `Prompt` — as on the desktop, plus a `Needs review` badge and `Rewrite` to confirm `Rewrite with AI`.

**Saving.** A bar at the foot shows `Discard` and `Save scene`, with a note (`Saving replaces this scene's clip when the change affects it`…) or what blocks the save (`Say how <name> appears in the scene first (Images)`). Unlike the desktop, a draft stays when you leave the page, until the app is closed (`Unsaved` on the card). A rendering scene asks `Save while it renders?` (`Save anyway`). Save notices are the desktop's (see "Save Notices").

**The render dialog** (`Render this video?`, `Regenerate this video?`, `Delete this video?`) picks this scene's quality as on the desktop (see "Rendering a Scene"). It says the old take `can't be brought back`, but the old clip is kept under the previous takes while you have storage room. Render a deleted clip again with `Generate the video` or `Render`.

#### Fixing a Word on iPhone

Tap the waveform on the scene's picture, or `Fix pronunciation` in `The read slipped`. The `Fix pronunciation` sheet works as on the desktop (see "Fixing a Word"): play the clip or tap a word's speaker, pick words under `Which words sound wrong?`, tap `Recheck` if offered, then `Fix N words`, `Cut N words`, or `Fix N · cut N` (`N credits · undo is free`). The scene shows `Fixing the pronunciation…`.

#### Previous Takes

Tap the history badge in the picture's top-left corner (`N previous takes`). The `Previous takes` sheet (`Using one swaps it with the current take.`) shows the current take (`Take N · Current · <age>`) and `Earlier takes N`. `Use this one` puts a take back, and the final video is made again; a take's bin offers `Delete` or `Keep`. During a run: `The ad is generating. Wait for it to finish to change takes.`

#### Trimming a Clip on iPhone

On the `Clip` view, tap the scissors. `Trim clip` (`Only the final video is cut again — the clip stays whole and nothing renders.`) has a filmstrip, `Start`, `Kept` and `End` readouts, a player for the kept part, and `Reset`. Tap `Save trim` (or `Remove trim`), or `Cancel`. The limits are the desktop's (see "Trimming a Clip"), in 0.05-second steps. During a run: `Wait for the current generation to finish before trimming.` With no clip: `No clip to trim yet`.

#### Texts on iPhone

Open the scene's `Texts` fold. Each text (up to 3) is a row with a frame of the clip, its words (or `No words yet`), and a line such as `Top · Outline · <font>` with its timing; an amber mark means it needs a look. `Add text` in the fold's header adds one; tap a row to edit it.

The text's sheet (`Scene N` / `Text N`, a bin to remove it) shows the frame with a dashed `Captions` band and a scrubber, then `Type your text` (`n/120` near the limit) and the desktop's controls, with sizes `Small` / `Medium` / `Large` and `Font` opening the `Text font` sheet (see "AIFICIENT IOS APP: Captions and Fonts"). Close it with the round ✓. Its warnings are the desktop's, plus `Couldn't load this font, so the preview uses another. Tap to try again.`

#### The Cast Tab

**`Voice` card** (not in a silent ad): who speaks (`Spoken by <lead>`, `Off screen`, or `Voice-over` for an animals-only cast), the voice (or `No voice yet`), and `Pick a voice` / `Change voice` (confirm with `Change and read the lines`). A `Read the lines` row (`N lines not read yet · hear every line before paying for video`) reads them without rendering video.

**People.** A row per person or animal, tagged `Lead`, `Animal`, `Library` or `Your photo`, with where they appear (`Scenes 1, 3 · 2 photos`, `In no scene yet`). Tap a row for their sheet. Empty: `No characters yet — the lines are spoken off screen. …`

**`Add character`** opens `Add a character`: `Generate` (the desktop's fields, then `Add & generate`) or `Gallery` (confirm `Add this person?` / `Add this animal?` › `Save change`).

#### The Assets Tab

Three groups, each with a count and an `Add` pill: `Product` (or `Service`; `Add` picks a photo at once), `Assets` (`Add an asset`) and `Locations` (`Add a location`). Tiles show the name and its scenes (`Scenes 1, 3`, `Unused`); `No photo` / `Not drawn` mark a missing picture. The footer reads `N of 6 photos — the product, the assets and the locations share them.`

`Add` opens `Add to the assets`, and a tile its sheet, as on the desktop (see "Assets, Characters, and Locations").

#### The Music Tab

The ad's music, as in any project's `Music` tab (see "AIFICIENT IOS APP: The Music Tab"). Before the final video exists it reads `Stitch the video first`.

#### The Settings Tab

- `Video` — `Quality` (`Lite` / `Pro` / `Max`, with the engine and `≈ N cr / 10 s`), `Resolution` (`1080p is available on Pro and Max.`), and `Aspect ratio` (`Set by the plan.`).
- `Captions` — `Burn-in captions` (`My style` resets them to your own style from `Settings`) and a `Style`: `Classic` (the fields of a Short's `Captions` card, with `Box colour`) or `Dynamic` (a `Template`: `Editorial`, `Bold stack`, `Pop chaos`, `Signature`, with `Position` and the `Text` and `Key word` colours). With two or more speaking scenes, `Template on` shows a disc per scene: tap one to keep that scene classic (`Classic scenes size` then sizes those). Templates work as on the desktop (see "Caption Templates"); in a language they can't write: `The templates can't write <language>, so this ad's captions are Classic.` A silent ad has none (`Nobody speaks in a silent ad, so it has no captions. …`).
- `Voice` (not in a silent ad) — `Speech pace`: `Fast`, `Medium fast` (the default), `Medium`, `Medium slow`, `Slow`. It applies at once, after `Change speech pace?` (`Change and read the lines`, or `Change pace` when nothing speaks). Disabled with `The ad has no voice yet.` or `Wait for the generation to finish.`
- `Project` — `Rename` and `Delete project` (`Delete this project?` — `… Queued renders are refunded. This can't be undone.`).

`Video` and `Captions` changes wait in a bar at the foot: `Discard` / `Apply changes` (`Applying…`). Until then the tab shows an amber flag and `Generate the video` is held back. During a run: `The video is being generated. Apply these changes once it finishes.`

#### Generating an Ad on iPhone

The phone leads the run; the clips render on Aificient Cloud. The run card shows the steps and what is happening, signed with your phone's chip:

| Step | Card reads |
| --- | --- |
| `Assets` | `Preparing the assets`, `Adding the missing place photos`, `Generating references · N of M` |
| `Lines` | `Reading the lines` |
| `Sketches` | `Sketching the storyboards · N of M` |
| `Clips` | `Sending to Aificient Cloud`, `Queued in Aificient Cloud · N clips`, `Rendering in Aificient Cloud · n/N` |
| `Final` | `Preparing the finish`, `Generating word timings`, `Burning captions and texts on Aificient Cloud`, `Stitching on Aificient Cloud` |

It ends on `Your ad is ready`, `Your clips are ready`, `The storyboards are ready`, `The assets and the voice are ready`, or `Finished with problems`. `Stop` asks `Stop generating?` (`Nothing more will be made. What was made so far is kept.`).

- **Leaving the app.** Clips already sent keep rendering on Aificient Cloud, but the cloud can't finish an ad on its own: the finished cuts and the final video wait for the app. When every clip is in while you are away, the phone gets `The clips are ready. Open Aificient to finish the video.`, and opening the ad finishes it by itself. If nothing is rendering and the app stays away for about 20 minutes, the run is closed (`Paused. Open the project to carry on` under the bell); open the ad to carry on, and only the gaps are filled. If the app was closed mid-run, the next launch picks the run up and skips what is already made.
- **Another device.** The desktop and the web show `Generating on <place>` for an ad the phone is generating, and the phone shows theirs (`Generating from <device>`). A second run waits: `Generating on another device` — `<place> is generating this project. It can be changed again once that's done.`
- **While a run is on**, edits are refused: `Wait for the current generation to finish before editing the ad.`

> **Cost:** On the iPhone the finish runs on Aificient Cloud: the join costs 0.1 credits, included in the button's price.

##### Messages You May See

Seedance, queue and storage messages are the desktop's (see "Render Messages", "Fixing a Word").

| Message | What to do |
| --- | --- |
| `This ad has spoken lines but no voice. …` / `The speaking scenes need a voice. …` | `Cast` › `Voice` › `Pick a voice`. |
| `No video was rendered: the lines need to be read first.` | `Cast` › `Read the lines`, then generate. |
| `Out of credits — the clips weren't rendered.` | Top up or change plan, then generate again. |
| `<scene>: <error>. The reserved credits were automatically refunded.` / `Scenes 2, 4 came back without a clip, …` / `The line changed since the clip was rendered. …` | Render those scenes again. |
| `The renders couldn't be followed from here. They carry on in Aificient Cloud — see Generations.` | Reopen the ad later. |
| `Those scenes are already rendering. …` / `A fix is already running on this clip. …` | Wait. |
| `This scene is already rendering and can no longer be cancelled.` | It finishes and is charged. |
| `Lite renders at 720p only. Choose Pro or Max for 1080p.` | Pick `Pro` or `Max`, or 720p. |
| `The prompt still names an image this scene no longer sends — remove it first (Prompt)` / `A character's portrait changed since it joined the ad. …` | Fix the prompt, or save the scene, then render. |
| `Fixing pronunciation isn't available on this server yet.` / `The clip doesn't say one of the picked words at all, …` / `Too much of the line was picked for one fix. …` | Regenerate the clip, or pick fewer words. |
| `The photo exceeds the 20 MB limit.` / `The photo couldn't be read. Try another one.` | Use a smaller PNG or JPG. |
| `The ad changed meanwhile — this edit no longer applies.` | Redo the edit. |
| `This ad's plan couldn't be read. Pull to refresh and try again.` | Pull down to refresh. |

> **Note:** Older `hook` projects open as UGC ads.

#### Same Thing, Different Words (UGC Ads)

| On the desktop | On the iPhone |
| --- | --- |
| `Resume Generation` / `Generate video` / `Stitch Final Video` | `Generate the video` / `Finish the video` / `Join the final video` |
| Editor tabs `Scene`, `Location`, `References`, `Prompt`, `Texts` | Folds `Title`, `Line`, `Shot`, `Action`, `Location`, `Images`, `Texts`, `Prompt` |
| `Earlier takes`, `Delete for good` | `Previous takes`, `Delete` |
| `Speech pace`: `Slow`, `Med−`, `Med`, `Med+`, `Fast` | `Fast`, `Medium fast`, `Medium`, `Medium slow`, `Slow` |


## 25. Faceless Films

> **Platform:** Made and edited in AIFICIENT DESKTOP only. The AIFICIENT IOS APP plays, shares and publishes Faceless films (see "AIFICIENT IOS APP: Faceless Films" at the end of this section).

A Faceless film is a long narrated film with no presenter on screen: a narrator's voice over photos, footage, AI pictures and animations, in chapters. It runs 10 to 45 minutes, in 16:9.

There are two kinds:

- **Documentary**: `A longer, calmer telling. Every chapter is researched on the web and shown with real photos and footage.` Every figure in the script points at the page it came from.
- **Story**: `Narrated with more pace. It researches only what it must get right, and uses stock media only if the story needs it.`

You plan the film in a chat, the outline. Everything after that is a step you start from the project, and each step runs in the cloud. You can close the app while a step works, and you can follow it from any device.

### At a Glance

| Step | What happens | Where you start it | What it costs |
| --- | --- | --- | --- |
| 1. Outline | You describe the subject. A documentary is researched on the web first. You get an outline of chapters and a style guide, and you refine them in chat. | The creation chat, `Faceless` mode | Credits for the research and writing it takes; no fixed price is shown |
| 2. Film settings | You pick the narrator, the look, the mix of real and AI media, the animations, the pacing and the speed. | `Continue` on the outline card | Free |
| 3. Script | Each chapter is researched and written, then the whole script is read against the research. | `Write the script` on `Film settings` (it starts at once) | `≈ <n> cr`, shown before you start |
| 4. Voice | Every paragraph is narrated in the narrator's voice. | The project's `Voice` step | `≈ <n> cr`, shown on the button |
| 5. Visuals | Each shot is planned, then the photos, footage, pictures, video and animations are made. | The project's `Visuals` step (see "The Visual Plan") | Shown in a summary before anything runs |
| 6. Film | The film is exported, with music and a thumbnail, and can be published. | The project's `Film` step (see "Exporting") | See "Exporting" |

Limits:

| Limit | Value |
| --- | --- |
| Length | 10, 15, 20, 25, 30, 40 or 45 minutes (20 by default) |
| Chapters | 3 to 14, each at least a minute |
| Pinned characters | Up to 4 from your library |
| Aspect ratio | 16:9 only |
| Narration language | `Auto` or one of the 15 languages (see "Language") |
| Narrator | A library voice. Cloned voices can't narrate a Faceless film yet. |

> **Note:** Faceless works on the desktop and on the web. In a phone browser you can read and listen to the script and watch the film, but editing works on a computer (see "Faceless Films in a Phone Browser").

#### Faceless Projects in the Sidebar

- Faceless projects have their own `Faceless` section in the left sidebar. The project search dialog has a `Faceless` filter chip.
- A project's dot blinks while one of its steps works in the cloud, even when the project isn't open. It stops when the step ends.
- Click a project to open it on its script (see "The Script Document").
- With desktop notifications on (`Settings > Notifications > Project finished`), each finished step tells you, with the film's title: `Script ready`, `Narration ready`, `Visuals planned`, `Pictures ready`, `Film ready`.

### Starting a Faceless Film

Click `New project` and pick `Faceless` in the composer's mode picker. Its accent is orange. The hero reads `Turn a subject into a narrated film.` The prompt box asks `What is it about, and what makes it worth watching?`

| Control | What it does |
| --- | --- |
| `Kind of film` pill (shows `Documentary` or `Story`) | Chooses the kind of film. `Documentary` is the default. Once the outline exists the pill locks (`Documentary or story. Fixed by the outline.`). |
| Settings pill (for example `20m · Auto`) | `Target duration` from 10 to 45 minutes, and `Narration language` (`Auto` first, then the 15 languages). It locks once the outline exists. |
| `Characters` | Pins up to 4 library characters for the outline to feature. It locks once the outline exists (`Characters: fixed by the outline.`). |
| `Skills` | Switches your standing instructions on for the outline and the script (see "Skills"). |
| Send button | Sends the brief. It becomes a stop button while the outline is written (see "Stopping an In-Progress Chat Request"). |

The composer has no style, voice, asset or aspect-ratio pill. You pick the look and the narrator on `Film settings`, after the outline. It shows no credit chip either, because the outline is charged for the research and writing it takes.

The empty Faceless home plays example clips from a documentary, or from a story when `Story` is picked. Click an example's prompt to put it, with its kind, into the composer. `See how Faceless works` opens the mode's page on aificient.io.

> **Tip:** Say what makes the subject worth watching: the question it answers, the angle, the moment it should open on. The outline builds its angle and chapters from that.

### The Outline

While the outline is written, the chat shows `Outlining the film` and the stage it is at:

| Stage | What it shows |
| --- | --- |
| A story is checked first | `Checking what needs research` |
| Research (every documentary, and a story that states real facts) | `Searching the web`, `Reading the sources`, `Checking dates and figures`, `Gathering the sources` |
| Writing | `Choosing the angle`, `Laying out the chapters`, `Writing the style guide`, `Checking the outline` |
| A correction | `Reading your notes`, `Reworking the outline`, `Checking the outline` |

Then it answers with two sentences on why the film is told that way (`Here's the outline. Refine it in chat, or write the script when it looks right.` when they cannot be written) and the outline card:

| Part | What it shows |
| --- | --- |
| Title and logline | The film's title and one-sentence pitch. `Featuring <names>` lists your pinned characters. |
| Chips | `Documentary` or `Story`, `<n> min`, `<n> chapters`, and `<n> sources` when the outline was researched |
| `Angle` | The point of view the film takes |
| Chapter list | Each chapter's number, title, goal and length (`<n> min`). In a story, a globe marks a chapter that states real facts and will be researched (`Researched: this chapter states real facts`). |
| `How it will be told` | The style guide, folded. Closed, it shows the voice's gist and the language. Open, it shows `Voice`, `Structure`, `It follows` (the cast), `Pictures` and `Real media`. `Show the whole guide` adds `Animations` and `It avoids`; `Show less` folds them back. |
| `Other ways to tell it` | Other angles the film could take. Hover one and click `Use this` to have the outline rewritten around it. |
| Footer | `Next, pick the narrator, the look and how much of the film is video.` and the `Continue` button |

The card shows no prices.

#### Refining the Outline

Every later message in the chat is a correction, for example "a darker angle", "merge two chapters", or "start with the accident". The answer says what changed and why (`Updated. The outline reflects your latest direction.` when it cannot be written). A correction reuses the research already done instead of searching again.

- **Length and language:** the settings pill is locked now, so ask in words ("make it 30 minutes", "write it in Spanish").
- **Kind and characters:** these are fixed by the first message. To change them, start a new chat.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Describe what the documentary is about.` | You sent an empty brief. |
| `The outline failed. The API returned an error.` | The outline couldn't be written. Send the brief again. |
| `This outline has no chapters yet.` / `This outline has no style guide yet.` | The outline is incomplete, so `Continue` can't go on. Ask in chat for the missing part. |
| `Generation canceled.` | You stopped the outline with the stop button. |

### Film Settings

`Continue` opens `Film settings` in place of the chat, under the film's title. `Back to chat` returns to the outline. On a wide screen `The outline` stays beside the form; on a narrower one it sits below it.

| Setting | What it does | Default |
| --- | --- | --- |
| `Pictures` | `Real + AI`: real photos and footage first (a documentary) or where the story needs them (a story), and the AI draws or animates the rest. `Only AI`: every picture is drawn for the film, and real people appear through places and objects of their time. `Only real`: only real photos and footage plus the animations, with no AI pictures and no AI video. | `Real + AI` |
| `Animations` | Titles, labels, counters, charts, timelines and maps. `Templates only` uses the kit's templates, which are free. `Some`, `Normal` and `Lots` add pieces written for their moment, and the line shows about how many and `≈ <n> cr`. | `Normal` |
| `Style` | The look of the AI pictures, picked in the `Visual style` picker (see "Visual Style"). With `Only AI` every picture is drawn in it. With `Only real` only the animations follow it. Otherwise real photos and footage keep their own look. | The outline's style, or `Cinematic Realistic` |
| `Narrator` | The voice that reads the film. The button opens the voice picker, which lists library voices only. `Automatic` (female or male) lets the app pick the default voice for the film's language. The button shows the flag of what the voice speaks and its gender; each voice is played in the picker. | `Automatic` |

`Advanced options` is folded. Its summary line reads, for example, `50% video · Normal pacing · Medium effort · Economy`.

| Setting | What it does | Default |
| --- | --- | --- |
| `Video and pictures rate` | How many of the AI pictures and b-roll photos are animated into video. The rest stay still with a slow camera move. Drag left for more video, right for more pictures. The readout says `Pictures only`, `<n>% video` or `Video only`. Real footage and photos of the subject itself are never animated. The line shows `≈ <n> cr per 10 s of AI video, charged when it is made.` | 50% |
| `Lite` / `Pro`, `720p` / `1080p` | The quality and resolution of the AI video. Dimmed at 0% video. | `Lite`, `720p` |
| `Pacing` | `Dynamic`, `Normal` or `Slow`: how often the picture changes. The line shows `A new picture about every <s> s on average, around <n> shots.` and what drawing them would cost. | `Normal` |
| `Animation effort` | `Low`: simpler animations, checked once, the cheapest. `Medium`: checked against their frames and fixed once. `Max`: more reasoning and a second round of fixes, the most polished. The line shows the price up to 10 s and up to 30 s. Dimmed with `Templates only`. | `Medium` |
| `Generation speed` | `Economy`: `Research and review wait in line at half price: up to about 20 minutes longer.` `Express`: `Research and review start at once, at full price.` Each shows `≈ <n> cr`. | `Economy` |

With `Only real` the video block is dimmed and reads `This film has no AI pictures and no AI video.`

The start line sums up your choices, for example `Documentary · 20 min · Cinematic · 50% video · Normal · Economy · ≈ <n> cr`. Then click `Write the script`.

- The button shows `Creating the project` while the project is created. The project is named after the outline's title, keeps the chat's skills, opens, and starts writing the script at once.
- The `≈ <n> cr` on the start line is the script's price at the speed you picked. The other figures on the form estimate later steps. Those are charged only when you run them, and each shows its price again first.
- If you don't have enough credits, the chat says so and offers an upgrade instead of creating the project.

> **Note:** You can change the narrator later in the timeline (see "Production and the Timeline"). Changing it re-records every take.

### Writing the Script

The script is written in the cloud, in this order:

1. **Research.** Every chapter of a documentary is researched on the web. In a story, only the chapters that state real facts are; the rest are written from the outline alone. All of it happens before any chapter is written.
2. **Writing.** The chapters are written one at a time, in order. Every figure in a documentary cites the fact it comes from.
3. **Review.** The whole script is read against what the research found, and notes are added where something needs a look.

At the top of the script, the `Script` step shows the progress with a counter: `Researching <n> chapters`, then `Writing “<title>”`, then `Reading the whole script`. It also has a `Stop` button.

> **Tip:** `Economy` can add up to about 20 minutes, because research and review wait in line. Close the app if you like: the script keeps being written, and the project's dot in the sidebar blinks until it is done.

#### The Research View

While the script is written, a `Research` panel shows the work as it happens (headed `Writing` for a story that searched nothing).

- A count reads `<n> pages · <n> sites · <n> facts`.
- A map puts the film at the centre and the chapters around it, numbered clockwise from the top. Each page read is a dot hanging from its chapter, and the dot is bigger when more facts rest on it. Pages the outline used sit near the centre. Click a dot to open its page.
- A chapter's circle shows where it stands: waiting, being researched (a pulsing ring), researched (grey), being written (pulsing white), or written (filled white).
- One line follows the work, for example `Looking into “…”`, `Writing from “…”` or `Writing “…”`.
- A card turns through the sources: the site, the chapters that use it, the page title and the passage quoted. Click it to open the page.

A chapter's pages arrive together when its research ends (`A chapter's pages land together, when its research ends.`).

#### Stopping, Pausing and Failures

- **Stop:** click `Stop`. What's written stays (`Stopped. What's written is safe.`). Then `Write the rest` writes only the missing chapters and shows their price.
- **Out of credits:** the script pauses: `Paused: the account ran out of credits. Add credits and continue.` Add credits and click `Continue`. It carries on at the speed it started with.
- **A failed step** is tried again up to 3 times, a minute and then five minutes apart. Meanwhile the step reads, for example, `A step failed. Trying again (2 of 3).` If it still fails, the script stops and keeps what's written.

| Message | What it means |
| --- | --- |
| `<n> chapters to write.` + `Write the rest` `≈ <n> cr` | Some chapters have no script yet. Only those are written and charged. |
| `Writing stopped after several tries. What's written is safe.` | A step failed three times. Click `Write the rest` to try again. |
| `Writing stopped: the account's storage is full. What's written is safe. Free some space, then try again.` | Your storage is full. |
| `Every chapter is written. Open one below and click a paragraph to edit it.` | The script is done. |
| `Another job is running on this project. Wait for it to finish.` | One step runs at a time on a project. |

### The Script Document

A Faceless project opens on its script. At the top:

- A line with `Documentary` or `Story` · `<n> chapters` · the length · `<n> words`, then the title and the logline.
- A `Script` / `Timeline` switch. `Timeline` stays greyed out (`The timeline opens once the script is written.`) until a chapter is written and the script isn't being written.
- A guide card with four steps: `Script` (`<w> of <n> chapters`), `Voice` (`Not yet`, `<a> of <b> paragraphs`, `All narrated`), `Visuals` and `Film`. It opens on the step that is running, or on the first one still to do.

The app remembers which chapters you opened and which view you were on, per project, on each device.

#### Things to Check

When the script states something its sources don't back, a card reads `<n> things to check before this goes out` and `Figures and facts the sources don't back yet. Each one leads to its paragraph.` Each row shows the chapter, the problem and the paragraph. Click a row to open the paragraph and light it up.

| Flag | What it means |
| --- | --- |
| `<figure> isn't in any source` | A number in the paragraph appears in none of the pages read. |
| `<figure> is in the research, but this paragraph doesn't cite it` | The figure is right, but the paragraph doesn't point at it. |
| `A citation pointed at nothing and was removed` | A citation had no fact behind it. |

The same flags show under the paragraph itself, and as a count on the chapter's row (`<n> things to check`).

#### Chapters

The `Chapters` list has `Expand all` / `Collapse all`. Each row shows:

- The number and title.
- Its flags, if any.
- How much is narrated (`<a> of <b> paragraphs narrated`). While the script is being written, the row shows where the chapter stands instead: `Researching`, `Writing`, `<n> facts found`, `Waiting` or `Not written`.
- Its length: the narration's length, or `≈ m:ss` read at the narrator's pace, or the outline's `<n> min`.
- A play button: `Listen to the chapter · <time>`.

Open a chapter to see its `Goal` and paragraphs. A chapter not written yet says so (`This chapter is being researched.`, `This chapter is being written.`, `This chapter is waiting for its turn to be written.`, `This chapter isn't written yet.`). Once its research is in, it shows `What the research found · <n> pages` with up to eight facts and their sites.

#### Editing the Text

- Click a paragraph (`Click to edit`) and type. The edit is saved when you click away (`Saved when you click away. Esc leaves it as it was.`). Press `Esc` to undo it.
- Clearing a paragraph's text removes the paragraph.
- Citations show as `[n]` and link to the page in the `Sources` tab, numbered the same way. A paragraph keeps its citations when you edit it, and its figures are checked against them again, so new flags can appear.
- An edited paragraph that was already narrated shows `Changed since it was narrated` and a `Narrate` button.
- `Review notes` at the end of a chapter list what the review found in it.
- Editing is locked while the script is being written, the visuals are planned or the pictures are drawn. The message says which, for example `The script is being written. Stop it or wait for it to finish to edit.` Narration and export don't lock the text.

#### Rewriting a Chapter

There is no rewrite button on the script. Ask `Edit with AI` (see "Edit with AI") in your own words:

- "Rewrite chapter 3 with more on the ramps." This rewrites the chapters you name and replaces their script. An instruction researches them on the web again, which is the only way to bring in new facts. It costs credits, like writing the script.
- "Change chapter 2's title" or "make chapter 5 four minutes". Editing the outline's title, logline, angle, or a chapter's title, goal or length is free and rewrites nothing. A chapter already written keeps its text until you ask for a rewrite.
- "Fix the second paragraph of chapter 4." Editing a paragraph is free. The assistant only states what the chapter's facts hold.
- "Stop it." This stops whatever step is running. What it finished stays.

#### The Project Sidebar

The right sidebar shows the film's title and `<n> words · m:ss`. In a phone browser it opens from the `Details` pill. You can drag its edge to resize it. It has three tabs:

| Tab | What it shows |
| --- | --- |
| `Outline` | The numbered chapters with their reading length. Click one to open it in the script. |
| `Sources` | Every page the script cites, numbered as the `[n]` marks, with its title and site. `No sources yet.` until the research is in. |
| `Style` | The style guide: `Angle`, `Audience`, `Voice`, `Structure`, `Cast` (each with their role), `Avoid`, `Look`, `Graphics`. |

### Narrating the Film

One voice reads the whole film: the project's narrator. It reads paragraph by paragraph, and each recording is a **take**. You can narrate before or after the pictures. Until a paragraph has a take, the timeline times it at reading speed, so you can already plan, cut and fill shots.

On the `Script` view, the guide card has four steps: `Script`, `Voice`, `Visuals`, and `Film`. Each step has a progress bar and a short status line. The card opens on the step that is running, or else on the first one left to do. The `Voice` step reads `Not yet`, `<n> of <m> paragraphs`, or `All narrated`.

| What the Voice step shows | What it means |
| --- | --- |
| `The voice comes once the script is written.` | Nothing can be narrated yet. |
| `<n> paragraphs to narrate, in the project's voice.` with `Narrate` and `≈ <n> cr` | Records every paragraph that has no take in the narrator's voice, at the price shown. |
| A progress bar and `Stop` | Narration is running. `Stop` stops it. |
| `Paused: the account ran out of credits. Add credits and continue.` with `Continue` | Add credits, then `Continue` picks up where it stopped. |
| `Every paragraph is narrated. Listen to it and fit the shots to the voice on the timeline.` with `Open the timeline` | Done. |

#### Listening in the Script

- **Each narrated paragraph:**
  - It has a round play button (`Listen to this paragraph` / `Pause the narration`), a seek bar, and the time as `m:ss / m:ss`.
  - The word being said lights up. Click any word to jump to it.
  - A paragraph without a usable take says `Not narrated` or `Changed since it was narrated`, with a small `Narrate` link.
- **Each chapter row:**
  - A microphone count `<narrated>/<paragraphs>` (`<n> of <m> paragraphs narrated`).
  - The chapter's length. It is the real length once every paragraph is narrated, otherwise an estimate `≈ <min>` (`About how long it runs, read at the narrator's pace`).
  - A play button, `Listen to the chapter · <time>`, which plays the narrated paragraphs in order.

#### Takes on the Timeline

Click a paragraph on the `Narration` lane of the timeline. The sidebar's `Edit` tab then shows it:

| Control | What it does |
| --- | --- |
| `Narration text` | The paragraph's words. Change them and click `Save text`. Cuts and items stay on the words that remain. A changed paragraph needs narrating again. |
| `Pause after` … `ms` | The silence after the paragraph, 0 to 10,000 ms, in steps of 100. |
| `Narrate` / `Again` (`≈ <n> cr`) | Records a take. While the text is unsaved it is disabled, with `Save the text first.` |
| `Earlier takes` > `Use this one` | Brings back an earlier take. No new recording is made. ` · other text` marks a take of an older wording. |

The `Voice` line reads `Narrated · <time>`, `The text changed since it was narrated`, or `Not narrated yet`.

With nothing selected, the chapter overview's `Narration` box shows `<n> of <m> paragraphs narrated` and the word count. It also has `Narrate the chapter` (or `Narrate what's missing`), with its price. Its note reads: `Until then, paragraphs are timed at reading speed, so you can cut before there is a voice.`

#### Changing the Narrator

The narrator is in the timeline sidebar: `Project` tab > `Narrator`. The note says `Changing it re-records every take. Library voices only: cloned ones can't narrate yet.` After a change, every paragraph counts as not narrated in the new voice. Click `Narrate` to record them again, at the price shown.

> **Note:** Cloned voices can't narrate a Faceless film. Pick a library voice.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `The audio didn't play. It's being fetched again: try once more.` | The take's link ran out. Click play again. |
| `The voice service isn't available right now. Nothing was narrated; try again in a while.` | The voice service is down. Nothing was charged. |
| `The voice service refused this paragraph's text. Change its wording and try again.` | Rephrase the paragraph, save it, and narrate again. |
| `The narrator's voice no longer exists. Pick another narrator.` | Choose a new voice in `Project` > `Narrator`. |
| `Cloned voices can't narrate a Faceless film yet. Pick a voice from the library.` | Pick a library voice. |
| `The account's storage is full. Free some space and try again.` | Free storage, then retry. |
| `Narration stopped: the voice service isn't available right now. What's narrated is safe. Try again in a while.` | A narration job stopped because the voice service is down. Try again later. |
| `Narration stopped: the voice service refused a paragraph's text. What's narrated is safe. Change its wording and narrate again.` | Reword the paragraph it stopped on, then narrate again. |
| `Narration stopped: the narrator's voice no longer exists. What's narrated is safe. Pick another narrator.` | Pick a new narrator in the timeline (`Project` > `Narrator`). |
| `Everything is already narrated in this voice.` | Nothing is left to narrate. |

### The Visual Plan

The app cuts each chapter into **shots**. A shot is the stretch of narration that one picture covers. The visual plan decides what each shot shows.

| A shot can show | Where it comes from |
| --- | --- |
| A real photo or real video | Public archives (Wikimedia Commons, NASA, DVIDS), stock libraries (Pexels, Pixabay), and the pages the script cites. See "Real Photos and Footage". |
| A moment of an archive film | A long archive film, read once for the moment that fits the shot. |
| A stock clip | A short clip, taken whole. |
| An AI picture | Drawn for the shot. |
| An AI video | An AI picture animated into video. |
| An animation | A title, label, figure or map, either over the picture or full screen. See "Animations". |
| Your own photo or video | Files you add. |

The film settings decide the mix: `Pictures` (`Real + AI`, `Only AI`, `Only real`) and `Animations`. You pick them on `Film settings` after the outline (see "Film Settings"). With `Only AI`, planning doesn't look for real media. With `Only real`, it doesn't describe pictures to draw.

The pictures arrive in two steps. Each step first shows a summary of what it will do and what it costs, and **nothing runs until you start it**:

1. **Plan** decides what each shot shows. It finds licensed media and places it, and it describes the pictures that still need drawing.
2. **Produce** reads the archive films you agree to, draws the pictures, makes the AI videos, and writes the animations.

Both steps start from the `Visuals` step of the guide card on the `Script` view. The step reads `Not yet`, `<n> of <m> shots`, `<n> archive films to read`, or `Every shot`. Its line says what is left:

| Line | Button |
| --- | --- |
| `<n> shots are empty. Planning finds licensed photos and footage, and describes the pictures to draw.` | `Plan the visuals` (`≈ <n> cr`) |
| `Producing reads <n> archive films once each and gives their moments to the shots they fit, draws <n> pictures, makes <n> AI videos and writes <n> animations.` | `Produce the visuals` (with its price) |
| `<n> planned pictures wait to be drawn.` / `<n> AI shots wait to be animated into AI video.` | `Produce the visuals` |
| `<n> shots still need a picture: pick one on the timeline.` | None. Fill them on the timeline. |
| `Every shot has a picture. Change any of them on the timeline.` | `Plan the animations`, if no animations are planned yet (`Titles, labels, figures, maps and the pieces worth writing for their moment`) |

#### Planning

Click `Plan the visuals`. The summary opens with `This is what planning does. Nothing runs until you start it.` and lists:

| Row | What it means |
| --- | --- |
| `Plan <n> empty shots` | `<n> chapters · <n> min of film`. Each shot gets what it shows: a real photo, footage, a picture to draw, or an animation. This row carries the price. |
| `Look for licensed photos and footage` | Searches the archives, the stock libraries and the pages the script cites. What fits goes into its shot. (Not with `Only AI`.) |
| `Watch each clip a shot takes` | Each clip is checked frame by frame, and an archive clip's sound is listened to, before it is used. |
| `Propose long archive films, without reading them` | A film over two minutes is only proposed. The next step lists it, and it is read only when you agree. Until then its shot shows its next choice. |
| `Describe the pictures to draw` | Nothing is drawn yet. Drawing is the next step, with its own price. (Not with `Only real`.) |
| `Plan the animations` | Titles, labels, figures and maps for their moments. |

The footer shows `Total ≈ <n> cr`, `Cancel`, and `Start planning`.

#### Producing

Click `Produce the visuals`. The summary opens with `This is what production does. Nothing runs until you start it.` Each row has a tick box. Untick a row to leave it for later (`Left for later: it stays to do.`).

| Row | What it does |
| --- | --- |
| `Read <n> archive films` | Each film is searched for the moment that shows its shot, and only that moment is kept. Each film has its own tick box (see below). |
| `Add <n> stock clips` | Short clips taken whole. Free. |
| `Draw <n> pictures` | Draws the planned AI pictures. When characters have reference sheets, those are drawn first (`<n> reference sheets of the cast are drawn first, so each person looks the same in every picture.`). When films are read first, the price reads `Up to ≈`, because a film that fits saves its drawing. |
| `Make <n> AI videos` | Animates the pictures of the shots that found no real footage, at the film's resolution. |
| `Write <n> animations` | Writes the pieces made for their moment. Template animations need nothing. |

Each archive film row shows:

- the film's title, which links to its library page
- its source and length (` · read already, free` if this project read it before)
- the shots it is for (`chapter N, shot M`)
- `For: <what it must show>`
- what the shot shows until the film is read. For example: `Until then it shows a short clip; it keeps it if nothing fits.`, `If nothing fits, a stand-in is drawn.`, or `If nothing fits, the shot joins the one before.`

Untick a film and its row reads `Left for later: the shot keeps what it shows.` The note explains that each film is downloaded and watched whole, about a minute each. A film is read once per project and then serves every shot. A film where nothing fits is still charged, because it was read.

The footer shows `No cost`, `Up to ≈ <n> cr` or `≈ <n> cr`, and `Start · ≈ <n> cr`. The start button is disabled with `Tick something to make.` when nothing is ticked, or `The prices are still loading.` while prices load.

On the desktop, the archive films' sound is heard on your computer before production starts (see "Archive Films"). The row shows progress, `<n> films left to the cloud` when needed, and `Stop`.

#### Where the AI Videos Are Made

On the desktop, the `Make <n> AI videos` row has a `Generate on` picker:

| Target | What it means |
| --- | --- |
| `Aificient Cloud` (with its price) | The clips render in the cloud. Cloud is picked on its own. |
| A GPU of yours (`Free · <detail>`) | Free. One GPU makes the clips one after another (`On <GPU>, one after another`). Several split them (`Split between <GPUs>, one at a time on each`). Keep the app open until they finish. |

If no GPU is running, the row says `To make them free on your own GPU, start it, or rent one, in Generation assets.` (see "GPU and Runtime Manager").

> **Warning:** On a GPU with 24 GB, shots longer than 6 s fail at 1080p. The picker warns about this. Set the AI videos to 720p for those.

On the web there is no GPU list: AI videos always render on Aificient Cloud.

About AI video clips:

- Their rate is set in the film settings (`Advanced options` > `Video and pictures rate`), as `Lite` or `Pro` and `720p` or `1080p`. The default is `Lite` 720p. The line there gives the price per 10 s of AI video, `charged when it is made`.
- A clip lasts 4 to 15 whole seconds. A longer shot holds the clip's last frame.
- If you untick the pictures, only shots that already have their picture are animated (`Only the shots that already have their picture; the others wait for it.`).

#### Producing From the Timeline

The top bar of the timeline has a compact version of the same step. When more than one kind of work is waiting, a `Produce visuals` menu (with a count badge) lists:

- `Read <n> archive films`
- `Draw <n> pictures`
- `Make <n> AI videos`
- `Write <n> animations`
- `Review all and start`, which opens the full summary

Each item shows its price.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `The prices didn't load, so it can't start.` (with `Try again`) | The app needs the current prices before it can start. Click `Try again`. |
| `It can't start yet: the server has no price for it.` | This step isn't priced on the service yet. Try later. |
| `<what is running>. This can start when it finishes.` | Another step is running on the project. Wait for it. |
| `The visuals are being prepared. The film can be exported when they finish.` | Exporting waits for planning or production. |
| `The film is exporting. The visuals can change when it finishes.` | Planning and production wait for the export. |
| `Another job is running on this project. Wait for it to finish.` | Only one job runs per project. |
| `Every shot already has a plan.` | Nothing is left to plan. To redo a chapter, use `Replan the media` (see "Replanning a Chapter or the Opening"). |
| `Every planned picture is already drawn.` | Nothing is left to produce. |
| `Paused: the account ran out of credits. Add credits and continue.` | Add credits, then click `Continue`. |
| `Planning the visuals isn't available on this server yet.` / `Real media search isn't available on this server.` | The service doesn't offer this right now. |
| `This project holds as many files as it can. Remove some first.` | Remove unused files in the `Media` tab. |

### Archive Films

The visual plan can propose long films from free archives (Wikimedia Commons, NASA, DVIDS, Pexels, Pixabay) for shots that real footage should show. A film over two minutes is only proposed at that point: `A film over two minutes is only proposed. The next step lists each one, and reads it only when you agree. Until then its shot shows its next choice.`

When you click `Produce the visuals`, the summary lists those films first, under `Read <n> archive films`:

- Each film shows its title (a link to it in its library), the library and the length, the shots it is for (`Chapter 2, shot 5…`) and what each shot must show.
- It also says what the shot shows meanwhile, and what happens if nothing in the film fits (for example `If nothing fits, a picture is drawn.`).
- Untick a film to leave it for later (`Left for later: the shot keeps what it shows.`).
- The films row shows their price, which is flat per film. A film this project read before is marked `read already, free`.

`Each film is downloaded and watched whole on the server, once, about a minute each, and what every stretch of it shows is logged.` Its moments then go to the shots of its chapter they fit. A film read once serves the whole project. A film that nothing fits is still charged, because it was read.

> **Note:** On the desktop, the app first listens to what each film says **on your computer, at no cost**. The progress shows `Getting the archive films' sound · <i> of <n>`, then `Downloading the listening model, once` (the first time only), then `Listening to the archive films on this computer · <i> of <n>`. A film your computer can't hear is heard in the cloud (`<n> films left to the cloud`). That never holds up the production. `Stop` ends the listening and starts nothing. Pick the listening model in `Settings > Audio Config > Archive films`. The web always hears them in the cloud.

### Production and the Timeline

The timeline is where you watch the film, check each shot, and change anything. Open it with the `Script` / `Timeline` switch in the project's top bar. The switch is disabled until a chapter is written and no script job is running (`The timeline opens once the script is written.`). In a phone browser there is no switch (see "Faceless Films in a Phone Browser").

| Part | What it is |
| --- | --- |
| Chapter switcher | `Previous chapter`, a chapter menu, and `Next chapter`. Each entry shows its length, the narrated paragraphs (`n/m`), and `<n> shots`, or `Not written yet`. The first entry, `Whole film` (`to watch`), plays the whole film. You edit one chapter at a time (`The whole film is for watching. Pick a chapter to edit it.`). |
| Compact visuals strip | The `Visuals` step in short form, with the `Produce visuals` menu. |
| Player | The current chapter or the whole film, as the export will look, with transitions, subtitles, animations and music. |
| Shot card | Under the player, when there is room: the shot at the playhead, its words, and warnings. Its open button is `Open the shot in the sidebar`. |
| Sidebar | Tabs `Edit`, `Media`, `Music`, `Project`, and `AI`. Drag its edge to resize it. When narrow it shows labels only. |
| Tracks | The lanes along the bottom (see below). |

#### Player Controls

| Control | What it does |
| --- | --- |
| Film strip | Shows a tick at each cut. Click it to move. |
| Time | `m:ss.t / m:ss.t`, with `· Shot <n> of <m>` (or `· Chapter <n> of <m>` in the whole film). |
| `Previous shot (,)` / `Next shot (.)` | Jumps between shots. In the whole film these become `Previous chapter (,)` / `Next chapter (.)`. |
| `Back 5 seconds (Shift+←)` / `Forward 5 seconds (Shift+→)` | Skips 5 seconds. |
| `Play (Space)` / `Pause (Space)` | Plays or pauses. |
| `Playback speed` | 0.5×, 0.75×, `Normal`, 1.25×, 1.5×, or 2×. |
| `Mute` / `Unmute`, `Volume` | Controls the sound. |
| `Full screen` / `Exit full screen (Esc)` | Plays full screen. |

A shot with nothing yet shows `Nothing here yet`. A shot whose file is gone shows `Missing file`.

#### The Tracks

From top to bottom:

| Lane | What it holds |
| --- | --- |
| Overlay layers (`Banners`, `Inserts`, and any you add) | Animations and pictures over the base. |
| `Base` | The shots, one block each, in order. |
| `Narration` | One clip per paragraph, as a waveform. A dashed clip is not narrated yet (`Not narrated yet, timed at reading speed: <text>`). |
| `Music` | One block per chapter: `Add music`, the track's name, or `· off`. Click it to open the music menu. Drop an audio file on it to use that file. |

The `Subtitles` and `Credits` layers have no lane. They fill themselves (see "Transitions, Subtitles, and Layers").

The toolbar has:

- `Undo (Ctrl+Z)` and `Redo (Ctrl+Shift+Z)`
- `Cut the base at the playhead (S)`
- `Remove the selected item (Delete)`
- `Zoom out`, `Zoom in`, and `Fit the chapter`

You can drag the ruler (`Drag to move the playhead`) and the playhead (`Drag to scrub`). Drag the tracks to pan. Use the mouse wheel to scroll, and Ctrl + wheel to zoom.

Editing the base and the overlays:

- **Move a cut.** Drag the left edge of a shot. It snaps to the narration's words; hold Alt to drag freely.
- **Swap pictures.** Drag a shot onto another to swap what they show.
- **Split a shot.** Press S or use the toolbar. Both halves need at least 1.5 s.
- **Add an overlay item.** Double-click an empty spot on an overlay lane. Drag the item to move it; drag its edges to resize it. An item needs at least half a second, and two items on one layer can't overlap.
- **Transitions.** Each cut has a small button, `Add a transition` (or `Comes in: <name>`). See "Transitions, Subtitles, and Layers".

A block's tooltip names what it shows and how long it runs. `To draw: <description>` is a planned AI picture, `To write: <animation>` is an animation not written yet, and `Empty` is an empty shot. Badges mark AI videos:

| Badge | What it means |
| --- | --- |
| `Pending to animate` | The picture becomes an AI video when you produce the visuals. Its X (`Keep the still picture instead`) asks `Keep the still picture?`, with `Keep the AI video` / `Keep it still`. You can switch back later from the shot's `Edit` tab. |
| `Animating` | It is being made. It takes the picture's place when it arrives. |

A small dot on a block warns about:

- `Shorter than 1.5 s`
- `A photo held over 12 s`
- `The video runs out <t> early`
- `What it was attached to was removed`

#### Keyboard

| Key | What it does |
| --- | --- |
| Space | Play or pause. |
| ← / → | One second back or forward (with Shift, 5 seconds). |
| Home / End | Start or end of the chapter. |
| `,` / `.` | Previous or next shot (chapter, in the whole film). |
| Esc | Deselects. |
| Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y | Undo / redo. |
| S | Cuts the base at the playhead. |
| Delete / Backspace | Removes the selected item. |
| Ctrl/⌘+K | Opens the `AI` tab. |

#### The Chapter at a Glance

With nothing selected, the `Edit` tab shows the chapter:

- **Header.** `Chapter <n> of <m>`, its title and goal, and `Length`, `Shots` and `Per shot`.
- **`Narration`.** See "Narrating the Film".
- **`Pictures`.** A bar split into `Real media`, `AI pictures`, `Your files` and `Empty`, and the line `<n>% of the time is video, the film asks for <n>%.` It also has `Replan the media`, plus `Redo the opening` on chapter 1 (see "Replanning a Chapter or the Opening").
- **`To check`.** What to look at before exporting:
  - `Shots with no picture`
  - `Stand-ins for a real subject`
  - `Shots to check after an edit`
  - `Shots under 1.5 s`
  - `Photos held over 12 s`
  - `Videos that run out early`
  - `Animations that couldn't be written`
  - `Figures to check against the sources`

  Or `Nothing to check in this chapter.`

#### Messages You May See

| Message | What it means |
| --- | --- |
| `That doesn't fit: items need room and cannot overlap.` | Move or shorten the neighbouring item first. |
| `Both halves need at least 1.5 s.` | Cut further from the shot's ends. |
| `These segments are too short to move the cut.` | The shots on both sides of the cut are at their shortest. |
| `The base needs at least one segment.` | The last shot of a chapter can't be removed. |
| `The first shot has nothing to come in from.` | The first shot can't have a transition. |
| `An item needs at least half a second.` | Make the item longer. |
| `Two items on one layer cannot overlap.` | Put one on another layer. |
| `Full screen isn't available here.` | Your browser or window refused full screen. |

### Editing a Shot

Click a shot on the `Base` lane. The `Edit` tab shows:

- **A preview with its kind.** The kind is one of `Your photo`, `Your video`, `Real photo`, `Real video`, `AI picture`, `AI video`, `Animation`, `Full-screen animation`, `Archive film`, `Stock clip`, `Empty`, or `Missing file`.
- **A note on what is planned.** For example `to draw`, `pending to animate`, `archive film to read`, or `stock clip to add`.
- **The shot's place.** `Shot <n> of <m> · start → end · <s> s`.
- **Actions:**
  - `Swap what this and the next shot show (the cuts stay)`
  - `Empty it`
  - `Delete the shot (its neighbour takes its time)`
- **A notice when something needs you.** For example:
  - `A stand-in: no licensed photo of this real subject was found. Keep it, or find or upload one.`
  - `A real subject: show it with a licensed photo or your own.`
  - `No licensed photo or video of this was found. Search with other words, upload your own, or draw a stand-in.`
  - `What this was attached to was removed. Check it still fits.`
  - `Empty. Plan the visuals to fill it, or give it a picture below.`

The sections below that, in order:

| Section | What it holds |
| --- | --- |
| `Narration` | The words said over the shot. |
| `Source` | Where the picture comes from (`From`, `Licence`, `By`, `Credit`, `Notice`, `Limits`), or `Drawn` for an AI picture, or `File` for yours. Also `View page`, and for a video, where it starts. |
| `Still or moving` | `Still picture` or `AI video` (see below). |
| `Camera` | The move over a still picture (see below). |
| `Comes in` | The transition from the shot before. |
| `Add a picture` / `Change the picture` | Tabs `Find`, `Draw with AI`, and `Files`. |
| `Animate` | Adds an animation to the shot (see "Animations"). |

#### Still Picture or AI Video

`Still or moving` switches a picture between a still with a camera move and an AI video.

- If you pick `AI video`, the note says `The picture will move: it's turned into an AI video when you produce the visuals, ≈ <n> cr.`
- Once an AI video exists, going back to the still picture is free and keeps the video. You can switch again at no cost (`The picture moves: this is its AI video. Back to the still picture is free.`).

#### Camera

| Control | What it does |
| --- | --- |
| Move | `Still`, `Zoom in`, `Zoom out`, `Pan left`, `Pan right`, `Pan up`, `Pan down`. |
| Strength | `Subtle`, `Medium`, `Strong`. |
| Ease | `Steady` (`The same speed all the way`) or `Smooth` (`Starts and ends gently`). |
| Focus (zooms) | Click the picture where the zoom should close in. |
| `Use this move on every picture in the chapter` | Applies the move to the whole chapter. |

A photo that is shown whole, as a card, can't pan sideways. This applies to vertical, square and very wide photos (`This photo is shown whole, as a card` / `A vertical photo is shown whole`). A sideways pan on one plays as a slow push in. Pick a zoom or a move up or down instead.

#### Find

Search the archives and stock libraries in English (`What to look for, in English`). Switch between `Photos` and `Videos`. Each result shows its licence tier (see "Real Photos and Footage"), `View page`, and `Use in this shot`. Every result can be used, whatever its licence: the film keeps its licence and credits it. When nothing is found, the tab says `Nothing licensed for that. Try other words.`

#### Draw with AI

Describe the picture (`Describe the picture: subject, setting, framing, light`). Pick the `Characters in it` to keep people looking the same. Then click `Draw the picture with AI` (`≈ <n> cr`).

For a real subject, the button becomes `Draw a stand-in with AI`: `A real subject isn't drawn. The stand-in shows a place or an object of its time, never the subject.`

#### Files and the Media Tab

The `Files` tab and the sidebar's `Media` tab show the project's media. You can:

- Filter by `All`, `Photos` or `Videos`.
- Filter by source:
  - `AI` (`Drawn or animated by AI`)
  - `Archive` (`Licensed from archives and stock libraries`)
  - `Web` (`Taken from the pages the script cites`)
  - `Yours` (`Uploaded by you`)
- Click a file to show it in the selected shot or item.
- Upload with the last tile (`Add photos or videos`). You can add JPG, PNG, WebP, MP4, WebM and MOV files up to 90 MB.
- Remove a file with `Remove from the project`.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `The search didn't work. Try again.` | Search again. |
| `It couldn't be added. Try again.` / `The library no longer has this item.` | The item couldn't be taken from the library. Pick another. |
| `The picture couldn't be drawn. Try again.` | Try again, or change the description. |
| `Only JPG, PNG, WebP, MP4, WebM and MOV files can be added.` / `Files over 90 MB can't be added from here yet.` | Convert or shorten the file. |

### Real Photos and Footage

Real media comes with its licence, and the film credits it for you. Media of every licence can go into a film, found by the visual plan or picked by you; nothing asks for your agreement first. Check the licence of anything you publish (the `Source` section of a shot shows it).

| Tier | What it means |
| --- | --- |
| `Free` | No credit is needed. |
| `Credit` | The licence asks for a credit. The film adds it. |
| `Share-alike` | The licence asks that a work using it is shared under the same licence. The film credits it. |
| `Other licence` | Another licence; its terms are in the shot's `Source` section (`Licence`, `Notice`, `Limits`). The film credits it. |
| `From the web` | Taken from a page the script cites, and credited to that site. |

- **On-screen credits.** A small credit (`Source: <site>`, or the author and licence) shows in a corner for the first seconds of a credited photo or video. The same applies to an animation with figures from a source. The `Credits` layer places these by itself.
- **Credits in the description.** All credits also go in the film's description (see "Exporting").
- **Web media.** Photos and videos from the web come only from the pages the script cites, and only where the site allows it.
- **Odd shapes.** Vertical, square and very wide photos are shown whole, as a card, never cropped. Small videos also play on a card.
- **No repeats.** The same photo or footage isn't placed twice in a film, even from another source or at another size.

> **Warning:** If you hide the `Credits` layer, the exported film has no on-screen credits. The description still lists them. Some licences require the credit, so keep the layer on unless you credit the media another way.

### Animations

Animations are titles, labels, figures, maps and other pieces that move with the narration. There are two kinds:

| Kind | What it does |
| --- | --- |
| `Over the picture` | `Sits over the picture and moves with its camera.` |
| `Full screen` | `Fills the screen instead of the shot, on its own ground.` The ground is the film's animation background. |

An animation is either a ready-made **template**, which is free, or a piece **written for its moment**, which is priced when written.

Planning adds animations to the film. You can also add one to a shot from its `Edit` tab: open `Animate`, pick `Over the picture` or `Full screen`, then pick from `Add an animation…`. `Written animation` is `Priced when written`.

#### Templates

| Template | What it shows |
| --- | --- |
| `Label` | Names who or what is on screen (over the picture only). |
| `Chapter title` | Opens a chapter with its title. |
| `Counter` | A number that counts up to its value. |
| `Chart` | A few values as bars or a line. |
| `Pictogram` | How many, and how many of them. |
| `Timeline` | Dated events along a line. |
| `Comparison` | Sizes side by side, to scale. |
| `Quotation` | What somebody said, word by word. |
| `Key phrase` | The narrator's own words, as they are said. |
| `Source` | A cited page with its own sentence marked. |
| `Struck list` | Words or icons struck through, one by one. |
| `Route map` | A route drawn across a map. |
| `Places` | Places that light up on a map. |
| `Annotations` | Points out parts of the photo (over the picture only). |

Select an animation to edit it in the `Edit` tab:

- `Kind` switches between over the picture and full screen.
- `Template` changes the template. The text under it describes the template and ends with `Free.`
- The template's own fields are marked `Required` or `Optional`, and lists have `Add` and `Remove`.
- `Lands on` ties each moment of the piece to a word of the narration, or leaves it `On its own`.

The `Source` piece shows a cited page as a clipping. The sentence on it is the page's own, never one the app wrote. It is offered only where a figure comes from a cited page. `Figures from` lists the facts an animation shows (`Their source is credited on screen with it.`).

If the picture under an animation changes, the animation says `The picture under it changed. Check that it still points at the right things.` Click `It's fine` once you've checked.

#### Maps of a Date

`Places` and `Route map` can show the borders of a given day. Fill in `Borders of the day`, for example `1961`, `1961-08-13`, or `218 BC`. Name each country in English as it was called then.

| Message | What it means |
| --- | --- |
| `Drawing the borders of that day…` | The map is being made. |
| `That isn't a day it can read: …` | Write a year, a full date, or a year before year 1. Today's borders show until then. |
| `It needs a place to know which part of the world to draw. It shows today's borders until then.` | Add at least one place. |
| `There is no land around those places to draw a map of that day, so it shows today's.` | That area has no map for that day. |
| `The borders of that day couldn't be drawn just now, so it shows today's.` (with `Try again`) | Try again in a moment. |
| `The borders of that day aren't drawn yet, so it shows today's.` (with `Draw them`) | Click `Draw them`. |

#### Written Animations

A written animation is made from a brief, under `Written for this moment`. The brief describes what is drawn, where, and what lands on which word.

| Control | What it does |
| --- | --- |
| Brief | `What it shows: what is drawn, where, and what lands on which word` (up to 600 characters). |
| `Drawn in detail (for a mechanism; the stronger model)` | Draws it in more detail, at a higher price. |
| `Write it` / `Write again` (`<n> cr`) | Writes the piece at the price shown. Over 30 s it is disabled: `It runs over 30 s. Split it in two before writing it.` |
| `Or use a template instead (free)` | Turns it into a template piece. |

A piece that fails its checks after a repair is not charged. If production couldn't write a piece, it says `The last production couldn't write it: <reason>`. Change the brief or the moment and write it again from the `Edit` tab.

#### Improve with AI

`Improve with AI` changes an animation in words, for example `a bigger number, and let the label come in word by word` (up to 600 characters).

- Click `Improve` (`<n> cr`), or press Ctrl+Enter.
- A template piece becomes a piece made for that moment (`It becomes an animation made for this moment; undo brings the template back.`).
- If the change fails its checks, nothing is charged.
- Some pieces, such as a route map, can't be improved this way. Change their values instead.

#### The Film's Animations

`Project` tab > `Animations`:

| Control | What it does |
| --- | --- |
| `In the film` / `Made for it` / `Ready-made` | How many animations the film has, and how many were written for it or are templates. |
| `How many to make` | `Templates only` (`Only ready-made titles, labels and credits. Free.`), `Some` (about one written piece every two minutes), `Normal` (about one a minute), or `Lots` (about two a minute). It shows `about <n> · <n> credits`. It is the same setting as `Animations` on `Film settings`, with the same levels. It applies only to chapters not yet planned. Once every chapter is planned it reads `All planned. Change them on the timeline, or ask the assistant.` |
| `Color` | The accent of titles, labels and charts: `Amber` (default), `Coral`, `Orange`, `Green`, `Sky`, `Violet`, or `Pick a color…`. It recolours every animation without writing any again. |
| `Background` | The ground of full-screen animations: `Midnight`, `Ocean`, `Forest`, `Ember`, `Oxblood`, `Plum`, `Graphite`, or `Paper`. A new film gets one at random. |

A preview below plays two pieces from your film in the chosen colour and background.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `The animation didn't pass its checks after a repair, so nothing was charged. Change the brief and try again, or use a template.` | Nothing was charged. Rephrase the brief, or use a template. |
| `That change didn't pass its checks, even after a repair, so nothing was charged. Try asking for it another way.` | The `Improve with AI` request failed. Nothing was charged. |
| `The price of this animation changed. Look at it again before writing it.` | Check the new price and click again. |
| `This animation can't be improved with AI. Change its values instead.` | Edit its fields. |
| `Animations written for their moment aren't available on this server yet. Use a template.` | Use a template for now. |
| `<Template> has no <kind> variant.` / `This template has no such variant` | That template exists only over the picture (or only full screen). |

### Replanning a Chapter or the Opening

Planning skips shots that already have a plan. To plan a chapter again, open its overview (`Edit` tab, nothing selected) and click `Replan the media`.

| Option | What it does |
| --- | --- |
| Request box (`What should change in this chapter's pictures?`, up to 1000 characters) | Only the shots your request is about are planned again. Leave it empty to cut and plan the whole chapter again. |
| Idea chips | `More real footage, fewer still photos`, `Fewer portraits of the same person`, `Faster cuts`, `Slower, calmer cuts`, `More animations with figures and maps`. |
| `Replan` (`≈ <n> cr` or `Up to ≈ <n> cr`) | Starts it. Pictures already in the chapter stay in your media. New ones are drawn afterwards, with Produce. |

On chapter 1, `Redo the opening` (`Cut, plan and animate the film's first seconds again`) redoes only the film's first seconds.

- You choose the scope: `The opening · first <n> s` or `The whole chapter`.
- The opening gets fast cuts, real footage first, graphics that build as the narrator speaks, and the film's title right after. The rest of the chapter stays as it is.
- Its request box (`Anything else for the opening? (optional)`) has its own chips: `More real footage of the event`, `Start on the most striking image`, `More animations with figures and maps`, `No portraits in the first seconds`.
- Its price depends on the opening's length.

Both buttons are disabled while another task runs on the project (`Another task is running on this project.`). If it doesn't start, the modal says `That didn't start. Try again.`

### Transitions, Subtitles, and Layers

**Transitions.** Each cut on the `Base` lane has a button, `Add a transition` (or `Comes in: <name>`). It opens the same picker as stories (see "Scene Transitions"), counted in shots. The cut and the narration stay where they are. `Use on every cut` applies the choice to the whole chapter. The shot's `Edit` tab shows it under `Comes in`. The first shot can't have one.

**Subtitles.** `Project` tab > `Subtitles`:

- The `In the film` switch burns subtitles into the exported film. It is off by default.
- The look uses the same controls as captions in other projects (see "Captions"). The default is Montserrat, white, with a yellow highlight. `Back to the default look` resets it.
- Every export comes with a subtitles file for YouTube, whether the switch is on or off.

**Layers.** `Project` tab > `Layers`:

| Control | What it does |
| --- | --- |
| `Add a layer` | Adds an overlay layer, named `New layer`. A film holds six at most. |
| Eye (`Hide` / `Show`) | Hides a layer in the player and the export. `The base is always shown`. |
| Name | Double-click to rename it. |
| `Auto` | Marks the `Subtitles` and `Credits` layers, which are `Filled automatically`. |
| Opacity, `Lock` / `Unlock` | For overlay layers. |
| `Remove the layer (it must be empty)` | Removes an empty overlay layer. |

### Music

Each chapter can have its own music. It plays under the narration and gets quieter while the voice speaks. A track shorter than its chapter loops.

You can open the music menu three ways:

- the `Music` lane on the timeline
- `Choose music` (`Open the music menu` once a chapter has music) in the sidebar's `Music` tab
- a chapter's row

The `Music` tab opens with `Choose music` (`Open the music menu` once a chapter has music) and a line: `No chapter has music yet. The library is free; AI music is an option.`, `<n> of <m> chapters have no music yet.`, or `Every chapter has music.` Then `In the film` with the `Music in the film` switch (`Under the narration, quieter while it speaks`, or `Exported without music; the tracks stay`) and the film's volume, and `Chapters`: one row per written chapter with its number, title and track (`No music`, or `Adding music…` while one is being added). Click a row to open the menu on that chapter.

Clicking a chapter's block on the `Music` lane opens the menu too, and the `Edit` tab shows the chapter's card, `Music · Chapter <n>`: `Listen` / `Stop`, the track's name, a line with where it came from and its length (`<artist> · <licence>` for a library track, `Your file`, `AI, from your description`, or `AI, from the chapter`), its `Volume`, `Change music` (or `Choose music`) and `Remove`. While the film's music is off, the card says `The film is exported without music: turn it back on in the Music tab.`

The menu (`Music`, `for chapter <n>` or `for the whole film (<n> chapters)`) has three parts.

**What the music goes to.** On the left, pick `Whole film` or one chapter. Under that:

- `Music in the film`. When off, the film is exported without music, and the tracks stay.
- `How loud, under the voice`, a slider from `Quieter` to `Louder`.

**Where it comes from.**

| Source | How it works |
| --- | --- |
| `Library` | `Creative Commons music anyone may use in a monetised video. Free; each track's credit goes in the description.` Search (`Search music: piano, tension, hopeful…`) or click a mood: `Cinematic`, `Calm`, `Piano`, `Ambient`, `Tension`, `Dark`, `Hopeful`, `Epic`, `Upbeat`, `Acoustic`, `Orchestral`, `Electronic`. Each track has `Listen`, its artist, length and licence, and `Use` (or `In use`). |
| `Your file` | `Drop a file here, or choose one`: MP3, M4A, WAV, FLAC or Ogg, up to 15 minutes. Use music you have the rights to. You can also drop a file on the `Music` lane. |
| `Compose with AI` | Describe it, or leave it empty to compose from the chapter (`Leave it empty to compose from the chapter, or describe it: low strings, a slow pulse, a little hope at the end.`). Ideas: `Low strings and a slow pulse, a little hope at the end`, `Warm solo piano, reflective`, `Dark ambient drone, rising tension`, `Epic orchestral build with drums`, `Light acoustic guitar, curious and upbeat`. Click `Compose` (or `Compose for <n> chapters`), priced `≈ <n> cr`: 0.7 credits a chapter. It makes an instrumental track as long as the chapter, at least 30 seconds and up to 3 minutes, looped under a longer chapter. It is charged when composed. Describe the sound, not an artist or a song. |

When you click `Use`, choose or drop a file, or click `Compose`, the menu closes at once and the work goes on: the chapter's block on the `Music` lane and its row in the `Music` tab read `Adding music…`, and its card in the `Edit` tab reads `Adding music…` (or `Changing the music…`). If it fails, the reason appears where you opened the menu from.

**A chapter's own track.** Each chapter has a `Volume` slider, on top of the film's level, and `Remove`.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Nothing for "<search>". Try one word, or a mood above.` | Search with fewer words. |
| `The library didn't answer. Try again in a moment.` | Try again later. |
| `The file couldn't be used.` / `The file couldn't be used as music.` | Use one of the listed formats, up to 15 minutes. |
| `The music couldn't be composed. Try again.` | Try again. |
| `That description can't be used. Describe the sound instead of naming an artist or a song.` | Describe the genre, mood, tempo and instruments instead. |
| `The music couldn't be composed. Nothing was charged for it. Try again.` | Composing failed and was not charged. Try again. |
| `Composing music isn't available on this server yet.` | Use the library or your own file for now. |
| `The track couldn't be added.` / `The music couldn't be removed.` / `The volume couldn't be saved.` | Try again. |
| `You choose the music once a chapter is written.` | Write a chapter first. |

### Thumbnails

A film can have a YouTube thumbnail made for it. Each option is a picture drawn with **no words on it**, plus a design the app lays on top: the words, the typeface and the graphics. You can change all of these. The thumbnail needs only the script, so you can make it before exporting.

The thumbnail row is in the guide card's `Film` step and in the sidebar's `Project` tab. It shows:

- `No thumbnail yet` or `Thumbnail`
- one of these lines:
  - `Without one, YouTube picks a frame of the film.`
  - `<n> options made. Pick the one the film uses.`
  - `This goes out with the film when it is posted to YouTube.`
- `Make thumbnail` or `Edit thumbnail`

#### The Thumbnail Editor

- **First time.** It shows examples and `Make 3 options` (priced). Each option is a different idea with its own picture, and each appears on the left as it is drawn.
- **`New options`.** Set how many (`One fewer` / `One more`, up to 4 at a time) and the look. Add `Anything it must show or say? (optional)`, then click `Make <n> options`. A film keeps twelve options at most (`No room for more`).
- **Look.** `Any look` (`Each idea takes the look that fits it`) or one of fifteen:

| Look | Suits |
| --- | --- |
| `Cinematic` | Any documentary |
| `Epic banner` | History, wars, empires |
| `Portrait and epithet` | Biographies |
| `Map callout` | Geopolitics, borders, routes |
| `Explainer label` | Engineering, technology |
| `Dark statement` | Science, one surprising claim |
| `Neon flat` | Animated science, big ideas |
| `Cosmic minimal` | Space, oceans, landscapes |
| `Scale and arrow` | Disasters, exploration, what-if |
| `Market headline` | Business, money, collapses |
| `Split` | Rivals, or then and now |
| `Case file` | True crime, unsolved cases |
| `Noir column` | Horror, the paranormal |
| `Story scene` | Narrated stories |
| `Storybook` | Bedtime stories, fables |

Select an option to edit it:

| Group | What you can change |
| --- | --- |
| `Look` | The option's look. |
| `Words` | The text (`Two to four words work best. A new line starts a new row.`), `Highlight`, `Typeface`, `Size`, `Stack the rows to one width`, `Capitals`, `Align`, `Outline`, `Shadow` (`Soft` / `Hard`), `Glow`, `Lean`, `Letter spacing`, `Row spacing`, `Tilt`, and `Block behind each row`. |
| `Graphics` | Add an `Arrow`, `Circle` or `Label`, up to eight. Drag them where they go. |
| `Picture` | `Darken behind the words`, `Dark corners`, `Brightness`, `Contrast`, `Colour`, `Blur`, `Zoom`, `Border`. |
| `Change the picture` | Say what to change (`Make the sky stormier, move the ship further away…`) and click `Change it` (priced). It keeps the picture and the words. `Draw it again from scratch` draws a new picture of the same idea. |

The top bar has `Undo` / `Redo`, and the view switches between `Edit` and `On YouTube`. `On YouTube` shows the thumbnail at the sizes YouTube uses, in `Dark` or `Light`. If the words don't read there, use fewer or make them larger.

The footer has:

- `Remove`, which asks `Remove it?`
- `Download`, which saves it as an image
- `Choose` / `Chosen`. The chosen option is the cover when the film is posted to YouTube. Click it again to stop using it.

A picture that can't be drawn isn't charged (`One picture couldn't be drawn and was not charged.`).

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This film has as many thumbnail options as it can keep. Remove some to make more.` | Remove options first. |
| `This option's picture is gone, so it can't be changed. Draw it again instead.` | Use `Draw it again from scratch`. |
| `The thumbnail came out over YouTube's 2 MB limit.` | The image is too large for YouTube. Try a simpler picture or design, then choose it again. |
| `The thumbnails couldn't be made.` / `The picture couldn't be drawn.` | Try again. |
| `Thumbnails aren't available on this server yet.` | The service doesn't offer thumbnails right now. |

### Exporting

The guide card's `Film` step makes the video file. Its status reads `Not exported`, `Exporting`, `Draft, <time>`, or `<time>`.

| | Desktop app | Web app |
| --- | --- | --- |
| Where it is encoded | On your computer. | In the cloud. |
| Price | Free. | Priced (`≈ <n> cr`). |
| First export | `Export film`: `Encodes the film on this computer, at no cost, and saves it to the project. Later exports only encode what changed.` | `Export film`: `Encodes the whole film on the server. Later exports only pay for what changed.` |
| Later exports | `Export again`: `Encodes on this computer only what changed since the last export.` | `Export again`: `Only what changed since the last export is encoded and paid.` |

While it runs, the step shows its progress, `<time> to encode`, and `Stop`. The finished film is saved to the project, so it plays and downloads on every device.

> **Note:** A film exported on the desktop must be under 4 GB.

**Drafts.** If the film isn't finished, the export lists what is missing and asks `<what is missing> Export a draft anyway?` Answer `Export draft` or `Not now`. For example: `The film has 3 empty shots and 2 paragraphs not narrated.` A draft shows the missing shots dark, and its card reads `Draft film`. The step says so beforehand: `<n> shots have no picture yet: exporting now makes a draft, with those shots dark.`

#### What an Export Gives You

The film card (`Film` or `Draft film`, `<time> · <size>`) has:

| Button | What it does |
| --- | --- |
| `Download film` | Saves the video (`<project>_film.mp4`, or `<project>_film_draft.mp4`). |
| `Publish` | `Post the film to YouTube` (see "Publishing a Film"). |
| `Subtitles` | `The narration as subtitles, for YouTube or any player`: saves a `.srt` file. |
| `Description` | Opens the description, with `Copy description`, `Copy chapter marks` (with more than one chapter), and the AI disclosure. |

The description is written in the film's language. It holds:

- the logline
- the chapter marks (with more than one chapter)
- the sources the script cites, up to twelve
- the credits the media and music require
- a line saying some scenes were made with AI, when they were

It fits YouTube's 5,000-character limit: sources are cut first, credits never.

The AI disclosure reads `Altered or synthetic content: Yes` as soon as the film shows an AI picture or AI video (`The film shows <n> AI pictures and <n> AI videos.`). Otherwise it reads `No` (`Every shot is real footage, your own media or an animation.`).

#### Messages You May See

| Message | What it means |
| --- | --- |
| `There is nothing to export yet.` | Write and narrate a chapter first. |
| `The export didn't finish: <reason>` | Try the export again. |
| `The film has <n> animations the web can't film yet.` (in the draft question) | Those written animations can't be filmed by the web export now. Export from the desktop, or use templates there. |
| `Paused: the account ran out of credits. Add credits and continue.` | Add credits and click `Continue`. |
| `The film can't be downloaded right now. Try again in a moment.` / `The download didn't start.` | Try again. |
| `The subtitles couldn't be saved.` / `Copying didn't work here.` | Try again. Copy by hand from the description if needed. |
| `Exporting films isn't available on this server yet.` | The service doesn't export films right now. |

### Publishing a Film

An exported film is posted to YouTube from its film card: `Publish` (`Post the film to YouTube`). The card is in the guide card's `Film` step, in the timeline's `Project` tab, and in a phone browser.

The Publish dialog then opens with:

- **Only the YouTube tab**, posting a regular video, not a Short.
- **Title and description filled in.** The title is the film's, up to 100 characters. The description is the film's (`Filled in from your film: its chapters, sources and credits.`). You can edit both before posting.
- **`Altered or synthetic content`** set from the film's AI disclosure (see "Exporting").
- **The cover** set to the chosen thumbnail, if there is one (`The film's thumbnail, or another 16:9 image of yours. YouTube only shows custom thumbnails from verified channels.`). Without one, YouTube picks a frame of the film.

Everything else, such as accounts, visibility, scheduling and review, works as in "Publishing the Final Video".

### Faceless Films in a Phone Browser

In a phone browser (narrower than 768 px), a Faceless project is for reading, listening and watching:

- You can read the script and listen to its narration, chapter by chapter or paragraph by paragraph.
- You can play the film, if one was exported, and download it, post it, save its subtitles or copy its description from the film card.
- You can watch a running step's progress.
- There is no timeline, no guide card and no `Edit with AI`, and you can't edit text or start steps. The page says `Editing works on a computer: here you can read and listen to the script.` (with `No film yet.` before it when nothing has been exported).

You can still outline a film in a phone browser: the Faceless composer and the outline chat work there, with the length and language in the `Options` sheet. Edit the film itself on a computer, in the desktop or the web app.

### Edit with AI in a Faceless Film

The timeline's `AI` tab (Ctrl/⌘+K) is `Edit with AI` for the film, with `Start over` at its top once there is a conversation (in the script view, the same assistant is the `Edit with AI` window, labelled `Documentary · <name>`). The conversation is saved with the film and is the same in both views. You can ask for any of the work above, for example:

- planning or producing the visuals
- finding a real photo
- drawing a picture
- setting a camera move
- adding or writing an animation
- choosing or composing music
- making thumbnails
- editing the timeline
- narrating
- exporting

See "Edit with AI". It isn't available in a phone browser.

### AIFICIENT IOS APP: Faceless Films

Faceless films are made and edited in AIFICIENT DESKTOP (the desktop and web apps; the app calls it "the Aificient Studio"). The iOS app shows them so you can watch, share and publish them.

- **Finding them.**
  - Side menu: the `Faceless` section.
  - Search: the `Faceless` chip, which appears once you have a Faceless project. Rows read `Faceless · Final video · <when>`.
  - Long-press a film in the menu for `Pin to top`, `Rename` or `Delete`.
- **The page** shows:
  - the heading (`Faceless`, the language and the shape)
  - a card while a step runs on another device
  - the film: the latest export, otherwise the final video
  - `Publish` (`Straight to your accounts`), which posts the film like any other video
  - the note `This film is made and edited in the Aificient Studio.`
  - With nothing exported yet: `This film has no final video yet.`
- **Sharing.** The toolbar's share button saves or shares the film (`<project>_film.mp4`, or `<project>_film_draft.mp4` for a draft).
- **What you can't do on iPhone:** read or edit the script, listen to the narration, see chapters, use the timeline or `Edit with AI`, add music, export, or start a Faceless chat. There is no Faceless mode in the iPhone composer, and Faceless chats don't appear in the composer's history. To change the film, open it in the desktop or web app.

#### Messages You May See

| Message | When | What to do |
|---|---|---|
| `This film is made and edited in the Aificient Studio.` | Always on the page, and when you try to generate or continue a Faceless film from the phone | Open the project in the desktop or web app. |
| `This film has no final video yet.` | Nothing has been exported yet | Export the film in the desktop or web app. |


## 26. Global Settings

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The tabs described first are AIFICIENT DESKTOP; the iOS Settings pages are under "AIFICIENT IOS APP: Settings".

Settings holds your account and billing, the defaults new projects start from, and the services the desktop app connects to. Open it from the user/profile area in the left sidebar.

The Settings navigation lists these tabs, in this order:

| Tab | What it holds |
| --- | --- |
| General | Version, updates, the tour, your subscription, account and help. |
| Usage | Credits, billing, plan actions and the cloud render history. |
| Storage | Cloud storage used against your plan limit. |
| Notifications | Desktop or browser alerts for finished videos and projects, empty GPU queues and ready GPUs, with a test button, and the chime the app plays when a notification comes in. Emails are not set here. |
| Social Accounts | The accounts the Publish dialog posts to. |
| Video Config | Voice delays, transition and caption defaults for new projects. |
| Model Config | Caption instructions, runtime download folder, default render quality. |
| Audio Config | Speech pace, SFX volume, default narrator voices, automatic accents, and (desktop) the model that listens to Faceless archive films. |
| Voices | Your cloned voices and saved library voices. |
| Skills | The standing instructions the AI follows in chats. |
| API Keys | Keys for external services such as Vast.ai. |
| GPU Config | Limits for the rented GPU search. |

When the list is taller than the window it scrolls, with a fade and a chevron (`More settings`) at the bottom.

### General

| Control | What it does |
| --- | --- |
| Version chip | A `v<version>` chip on the app card shows the installed version. |
| `Updates` | A status line — `You are on the latest version`, `Latest <version> available`, `Update to <version> is required`, or `Manual update check` — and a `Check` button (`Checking` while it runs) that becomes `Update to latest` when a newer version exists (`Starting` once clicked). |
| `Introduction tour` | Described as `A short walk through the workspace.`; its `Replay` button closes Settings and restarts the guided tour on the home screen (see "Introduction Tour"). |
| Subscription | Your current subscription and an upgrade action. A violet `Free trial · bills <date>` badge shows while you are on a free trial. |
| Account | Your name and email. |
| Help | `Need help?` with the support address, info@aificient.io. |

### Usage

Usage (`Track the credits included with your plan and how they're being spent this period.`) shows `<used> of <total> credits` with the share used, then `Total`, `Used`, and `Remaining`. While generations are running, a fourth figure, `Locked`, shows the credits they are holding, so Total = Used + Locked + Remaining. When a generation ends it is charged what it used, and the rest goes back to `Remaining`. If you are spending fast, an amber `Don't run out — Upgrade` replaces the `This billing period` tag. Locked credits are returned if the work fails or is cancelled.

If your plan's renewal is being charged or was refused, a one-line notice tops the page (see "Renewals and Failed Payments"), with `Retry` and the card button (`Update card`) for a card-billed plan, or `Fix in App Store` for a plan bought in the iOS app.

It also shows renewal (`Renews`) or end (`Expires`) dates, `Client since`, any gift credits (`Gift credits — used once your plan credits run out, expire <date>.`), and usage over time. Depending on where the subscription is billed, it also offers plan-management, upgrade, or pending-change actions.

Under the plan name a line says where the plan is billed:

| Billing line | Meaning | Action |
| --- | --- | --- |
| `Billed through Stripe` | A Stripe plan | `Manage billing` |
| `Billed through the App Store` | A plan bought in the iOS app | `Manage in App Store`, which opens your Apple subscriptions page (see "Plan Cards and App Store Billing") |
| `Complimentary access` | Welcome credits: a `Gift Trial` plan card with its expiry and `Client since` | None |

Free daily credits and the free trial are described under "Credits, Plans, Free Trial, and Daily Credits".

#### Generation Job History

At the bottom, click `Load latest generation jobs` to open your account-wide Aificient Cloud video render history. It includes jobs from all projects and lists the newest first. Each job can show:

- Content and scene name.
- Status: `Queued`, `Running`, `Completed`, `Failed`, `Cancelled`, or `Unknown`.
- Quality tier and resolution.
- Requested and finished times.
- Progress percentage plus the current stage or message while the job is queued or running.
- The settled credit price of a completed job, shown with the credit icon (for example `3.4 credits`).

> **Note:** A price appears only once billing has successfully settled a completed render. Queued, running, failed, cancelled and unknown jobs do not show one, and a completed job may omit it while billing is not settled.

Use `Previous` and `Next` to move through longer histories. The page refreshes automatically while it contains queued or running jobs and stops when no active jobs remain. Use the refresh control to check manually, or `Hide` to collapse the history.

### Storage

`Settings > Storage` (`Track how much of your plan's storage allowance your projects and assets are using.`) shows `Storage usage`: what is used out of your plan's limit as a meter and a percentage, a status badge (`Within limit`, `Over limit`, `Grace period`, or `Cleanup due`), and the figures `Used`, `Plan limit`, and `Available`. `Need more space? Upgrade your plan.` opens the plans.

When the account holds more than its plan allows, a warning card explains it:

| Card | What it means |
| --- | --- |
| `You're over your storage allowance` (`<used> of <limit> used`) | `Your account is over its current allowance. All existing content stays readable and downloadable — but to add more, delete content, renew, or upgrade your plan.` When a cleanup date is set, it adds when the oldest standalone assets and whole projects will be deleted. |
| `Storage cleanup is due` | The grace period has ended: the oldest standalone assets and whole projects are being permanently deleted. Delete content, renew, or upgrade now to keep the rest. |

The same card floats at the top of the app, with `Manage projects & assets` (opens this tab) and `View plans`; `×` hides it until the state changes.

When something you start needs more room than you have, a notice at the top of the app reads `That action needs more storage than your plan allows. Free up space or upgrade to keep creating.`, with the same two buttons. A cloud clip render (a UGC ad's scenes, or a poster animated on `Pro` or `Max`) checks for room **before** anything is charged: if the finished clips would not fit, it is refused and nothing is spent. A clip that has already been rendered is always saved, even if it takes you past your limit; the grace period and the cleanup then apply as for any account over its limit.

### Notifications

`Choose which desktop alerts Aificient Studio sends.` (on the web: `Choose which browser alerts Aificient Studio sends.`) Each alert has its own switch, and the choice is kept on this device:

| Setting | What it does | Default |
| --- | --- | --- |
| `Video ready` | `A scene video finished rendering.` | Off |
| `Project finished` | `The final stitched project video is ready.` Also sent when a poster's animation or a UGC ad is finished, and for each finished step of a Faceless film (`Script ready`, `Narration ready`, `Visuals planned`, `Pictures ready`, `Film ready`). It also turns on the alert for anything that reaches the notifications bell while the app is in the background: a generation that finished or went wrong on another device, a clip that would not render, a payment, or a storage warning (see "The Notifications Bell"). | On |
| `GPU queue finished` | `A GPU render queue has no remaining jobs.` | On |
| `GPU ready` | `A Vast.ai or local runtime finished setup.` | On |

`Send test notification` shows a `Notifications are working.` alert and reports `Sent — check your notifications.`, `Blocked by the browser — allow notifications for this site.`, `Notifications aren't supported here.`, or `Couldn't send the notification.`

Under `While the Studio is open`:

| Setting | What it does | Default |
| --- | --- | --- |
| `Sound` | `A soft chime when a notification comes in.` It plays only while the app is in front: a rising note for something made, a lower, softer one when something went wrong. Several in a row chime once. | On |

`Sound` asks the browser for nothing: it is the app's own sound. A browser may keep it quiet until you have clicked somewhere in the page once.

On the web, turning a switch on asks the browser for permission. If the browser cannot show notifications, the tab says `This browser does not support notifications.`; if you blocked them, `Notifications are blocked for this site — allow them in your browser's site settings to receive alerts.`

> **Note:** These switches only control alerts on your screen. Emails are separate (see "Emails From Aificient").

### Emails From Aificient

Aificient emails the address on your account. `Settings > Notifications` does not change emails; offer emails carry their own unsubscribe link.

| Email | When it comes |
| --- | --- |
| `Aificient sign-in code: <code>` | Each time you sign in with your email (see "Signing In"). |
| `Welcome to Aificient 👋`, `Welcome to Aificient — <n> free credits inside 🎁`, or `Welcome to Aificient — your first <n> days are on us` | Once, after you create your account. With welcome credits it says how many you got and until when they are good; without them it presents the free trial. |
| `You've received a gift on Aificient 🎁` | When the Aificient team gifts you a plan: its name, its credits, and the date it is active until. |
| `Your video "<name>" is ready 🎬`, `Your <n> videos are ready 🎬`, `Your video "<name>" is almost finished! 🎬`, or `Your videos are almost finished! 🎬` | Only for accounts on welcome credits with no plan. It comes about ten minutes after a project's last cloud render or stitch ends while you are away. "Almost finished" means some scenes or the final cut are still missing, and the card says how far it got (`2 of 4 scenes ready`, or `All 4 scenes ready — just the final cut to go`). Projects that finish close together share one email. Its buttons (`Watch your video`, `Check it out`) open the project in the web app, after you sign in. It is not sent once you have watched a video of that project in any app, or after you take a plan. If the iOS app is signed in, it gets the same news as a notification. |
| `Your free trial is waiting — <n> days on us 🎁` | Once ever, about a day after you first start generating a video, if you have neither a plan nor a trial and can still start one. It names your project and shows the trial's credits and price. `Start your free trial` opens the web app on the trial card (see "The Trial Link in Emails"). It waits a few hours if a videos-ready email was just sent. |
| `Your Aificient storage is full`, then `3 days left to free up Aificient storage` and `Last day to free up Aificient storage` | When your account holds more than its plan's storage after a plan ends, is cancelled or downgraded, or a gift ends. You have 14 days from the first email; after that the oldest uploads and whole projects are deleted until the account fits. Freeing space, renewing, or upgrading calls it off (see "Storage"). |
| `Your Aificient account is scheduled for deletion` | When deleting your account was asked for in the iOS app or through support. It gives the date and how to keep the account. |

Inside the app, the notifications bell lists the same kind of news for every account, whatever its plan: finished and failed generations, payments, and the storage warnings (see "The Notifications Bell").

#### Stopping Offer Emails

The free-trial email is an offer. Its last line, `Unsubscribe from offers`, opens a page that asks first (`Unsubscribe from offers?`, with an `Unsubscribe` button) and then confirms `You're unsubscribed`. Your mail app's own Unsubscribe button works too. Emails about your account, your videos, and your purchases still come.

### Social Accounts

This tab connects the social accounts you publish to — the accounts the Publish dialog uses (see "Publishing the Final Video"). The tab reads: "Connect the accounts you publish to. You sign in on TikTok, Google or Instagram itself and authorize Aificient there — we never see your password." Each platform (TikTok, Instagram, YouTube) has its own row with a `Connect` button; a platform whose publishing API has not approved Aificient yet shows `Waiting for TikTok` (or `Waiting for Meta`, `Waiting for YouTube`) instead.

`Connect` opens the platform's own sign-in: a popup in the web app, your system browser in the desktop app. Sign in on TikTok, Google, or Instagram and authorize Aificient. The account then appears in the list (the desktop app picks it up when you switch back to it).

- **Instagram** needs a professional (Business or Creator) account.
- **YouTube** needs a Google account that has a YouTube channel.

| Control | What it does |
| --- | --- |
| `Connect` or `Add` | Opens the platform's sign-in (`Add` once you already have an account there). You can connect **multiple accounts** per platform. |
| Status dot | Next to each account's avatar and display name. Green for `Connected` (or the `@username`); amber for `Access expired — reconnect` when the platform no longer honours Aificient's access. |
| Amber refresh/reconnect icon | On an account marked `Access expired — reconnect`: sign in again to give Aificient access. |
| Trash icon (on hover) | Disconnects the account: revokes Aificient's access and deletes its tokens. |

> **Note:** Access tokens are kept encrypted on Aificient's servers so scheduled posts go out with the app closed. Disconnecting deletes them and cancels that account's scheduled posts that have not started.

- **YouTube** accounts are re-read about once a week to keep the channel name and picture current. An account whose channel cannot be read for 30 days (access removed in your Google account, or the channel deleted) disappears from the list; connect it again to post to it.
- **Instagram** gives apps no way to end their own access: disconnecting deletes Aificient's tokens, and you can also remove Aificient in Instagram's own settings.

### Video Config

Video Config holds the defaults used when creating new projects:

- Start voice delay.
- End voice delay.
- Transition duration — the default crossfade between scenes of new stories.
- Captions — the switch, a live preview, `Position`, `Font` (every caption font, see "Caption Fonts"), `Font Size`, and the text, highlight, outline and background colors. Turning captions on with no font set selects `Bangers`.

> **Note:** Changing these global defaults does not alter an existing project. To change captions, timing or other video settings for the selected project, use the right scene sidebar's `Settings` tab and apply the changes there (see "Captions").

### Model Config

Model Config (`How captions are written and which render quality new projects start with.`) holds:

- `Social Media Caption Instructions`.
- `Runtime Download Dir` — the local runtime's download folder, with `Default` and `Choose`.
- `Advanced` (folded) — `Quality`, `Lite` or `Pro` (`Lite renders faster and runs on smaller GPUs.` / `Pro takes longer but gives the best quality.`), and `Reset to defaults`.

**Social Media Caption Instructions** is optional free-form guidance the AI follows when it drafts a publish caption (the **Generate** button in the Publish dialog). Use it to set a tone, style, call-to-action, emoji use, or other constraints — for example, "casual and punchy, end with a question, no more than two emojis." It applies to every project, and you can leave it blank.

The runtime download folder can only be changed while the local runtime is stopped and is not downloading, setting up, or booting (`Stop the local runtime before changing this folder.`). Use `Default` to return to the app's standard data folder.

### Audio Config

- Speech pace.
- SFX volume — the default level of the video model's own soundtrack under the narration, a 0–100% slider (default 20%). New projects start from this value; each project can override it in its own `Settings` tab.
- Default narrator voices.
- Automatic voice accent — the Spanish and the English accent an `Automatic` narrator speaks with.
- `Archive films` (desktop app only) — the listening model Faceless uses to hear what archive films say, on your computer, at no cost, before it uses them. `Small · 190 MB` (default, `About a minute a film.`) or `Turbo · 570 MB` (`Better with names; a few minutes a film.`). The line ends `Downloaded.` or `It downloads the first time it is needed.` On the web the films are heard in the cloud and this row is not shown.

#### Default Narrator Voices

The `Default narrator voices` box (`For narrators with no voice of their own, by gender. Automatic picks the library voice for the script's language and accent.`) has a `Female` and a `Male` row.

| Control | What it does |
| --- | --- |
| `Female` and `Male` rows | Each shows a preview button, the voice's name, trait pills, and description. |
| `Change` | Opens the voice picker locked to that gender (there is no `Clear`). |
| `Automatic` (a row in the picker) | Leave a default on it and the service chooses the library narrator for the script's language and accent. |

How the defaults apply:

- A narrator with no voice of its own is sent with the default for its gender.
- If that voice does not speak the script's language, the service uses its automatic voice instead and says so in a notice on the `Narrator` card.
- A voice assigned to the narrator itself (on the `Narrator` card, or in the character editor) always wins over these defaults.

#### Automatic Voice Accent

The `Automatic voice accent` box (`A narrator on Automatic speaks with a voice of this accent. A voice you choose keeps its own.`) has a `Spanish` and an `English` row, each with its flag and a dropdown:

| Language | Accents |
| --- | --- |
| `Spanish` | `Castellano (España)`, `Andaluz`, `Canario`, `Latino neutro`, `Mexicano`, `Colombiano`, `Argentino (rioplatense)`, `Chileno`, `Caribeño`, `Peruano`. |
| `English` | `No preference` (default), `American`, `British`, `Australian`, `Canadian`, `Irish`, `Scottish`, `Indian`, `South African`, `New Zealand`, `US Southern`. |

### Voices

`Settings > Voices` holds the narrator voices you cloned yourself: `Your own narrator voices, cloned from your recordings. Pick them from any voice field; every scene that names one is narrated with it.` The heading carries an `N/M` badge — how many you keep against the number your plan allows.

| Plan | Cloned voices allowed |
| --- | --- |
| Standard | 5 |
| Pro | 10 |
| Max | 20 |

Each voice is a row with a preview button, its name, trait pills (the gender, and the language with its flag), and a detail line: `Cloned from your recordings`, plus `No preview` or `Rebuilt on next use` when they apply. `Rebuilt on next use` means the service has to rebuild the voice; nothing is required from you.

| Control | What it does |
| --- | --- |
| Pencil | Renames the voice. |
| Bin | Deletes the voice. It asks once first: the button becomes `Delete?` and gives up after a few seconds. |
| Create tile | `Clone your first voice` while you have none, `New voice` afterwards. At the cap it turns into `Upgrade to keep more voices` and opens the plans modal instead; on the top plan it tells you to delete one to add another. |

> **Note:** While the server narrates with a different service, the section notes that your voices are not available on it right now.

#### Saved Library Voices

While narration runs on the voice library, a second block, `Saved library voices` (with its own `N/M` badge), lists the narrators you bookmarked in the `Voice library`: `Narrators you picked from the voice library. They show up in every voice picker and speak every language.`

- `Explore` opens the `Voice library`.
- Each row has a preview button, the name, trait pills, a `<use case> · <tagline>` line, and a remove button (`Remove from saved voices (scripts that use it keep it)`).
- While the list is empty it reads `Nothing saved yet — bookmark voices while exploring.`

#### Cloning a Voice

1. Click `New voice`. The modal opens with `Clone your own voice from a short recording. It joins your voice library with a preview.` (or, on servers that clone from several files, `...from a few recordings...`).
2. Enter a `Name`.
3. Set `Language` and `Gender`. A clone always has a gender, because that is what the voice picker filters on.
4. Add the `Recording (10–30 seconds of clean speech)`: one audio file in mp3, wav, m4a, aac, ogg, webm, or flac. Use `Upload audio` for a file, or `Record` to record with your microphone (desktop and web): pick the `Microphone`, read the text shown, and stop.
   - Then the `Consent` block: Google asks the owner of the voice to read the sentence shown word for word, in the voice's language. Click `Record consent` right after your recording, in the same place; Google checks that both are the same voice.
   - On servers that clone with the other voice service, the field reads `Recordings (1–2 minutes of clean speech)` instead: up to 5 files, 20 MB in total, and no consent sentence.
5. Click `Create voice`; the price in credits is shown beside the words. When it finishes, the modal says `"<name>" is ready` and the voice can be picked from any voice field.

If the microphone sends nothing, the recorder says so: `No sound is coming from this microphone. Check that it is connected and not muted, or pick another microphone.`, or that it is muted in your system. If your system blocks the microphone, the desktop app offers `Open System Settings`.

The modal's guidance for the recordings:

- One speaker, no music or echo.
- A natural narrating pace.
- Read in the language you will narrate in — the clone keeps your accent.
- Only clone a voice you have the right to use.

> **Cost:** Cloning is a one-off charge. The confirm button shows the price, so you see it before you commit your recordings.

### Skills

`Settings > Skills` is where you create, edit, organise into sections, and delete your skills — the standing instructions the AI follows in every chat where you switch them on. It is described in full under "Skills".

### API Keys

API Keys holds the keys for external services such as Vast.ai GPU rental. For a key you can:

- Add or change it.
- Show or hide it.
- Check the balance.
- Open the service page.

### GPU Config

GPU Config (`Limits and preferences used when searching for Vast.ai instances.`) controls the rented GPU search. The GPU family itself is chosen in the `Available Instances` modal (`Create instance`); the `Search Filters` summary here lists the selectable families — `3090 / 4090 / 5090 / L40S / A100 / RTX 6000 / H100 / H200`, with `RTX 5090` as the default — and the limits below:

| Control | Range | Default |
| --- | --- | --- |
| `Disk Space` | 32–500 GB | 140 |
| `Max Price` | $0.5–10 per hour | $5 |
| `Min Reliability` | 50–100% | 76% |

The search also applies floors you cannot lower: 23 GB of GPU memory, an Ampere or newer card, 100 GB of disk, and 32 GB of host RAM.

> **Tip:** If offers are too expensive or none appear, adjust these settings. The gear in the rental modal's header (`Search settings`) and the `Change settings` button on its empty state open this section directly.

### Captions

Global `Settings > Video Config` supplies the caption defaults for newly created projects only. To change captions for an existing project:

1. Open the right scene sidebar's `Settings` tab.
2. Find `Captions` and set `Burn-in captions` to `On` or `Off`.
3. Apply the changes before continuing generation.

When captions are enabled, you can adjust:

- Position.
- Font.
- Size.
- Text color.
- Highlight color.
- Outline color.
- Optional background color.

In a UGC ad, the project's `Settings` tab also offers caption **templates** (`Editorial`, `Bold stack`, `Pop chaos`, `Signature`), which draw their own fonts and sizes. See "Caption Templates". The global settings and Shorts use the classic captions only.

#### Caption Fonts

Every place in the app that picks a font uses the same **font picker** and the same catalogue of **94 fonts**:

- Caption fonts in every mode: `Settings > Video Config`, a project's right-sidebar `Settings` tab, a UGC ad's settings, and a Faceless film's subtitles.
- The texts on a UGC ad's scenes.
- The title font of an animated Short (see "Choosing a Format: Video, 3D Animation or Edit").

A font sits in the same group, in the same place, wherever you choose it.

##### Using the Font Picker

| Control | What it does |
| --- | --- |
| Font button | Shows the font in use, written in that font. Click it to open the list. In a phone browser the list opens as a sheet from the bottom; swipe it down, press `Esc`, or tap `Close`. |
| `Search fonts` | Filters as you type. It matches a font's name, its group, or its note — for example `tiktok`, `instagram`, `iphone`, `serif`, or `hindi`. Capitals, accents, spaces, and punctuation are ignored, so `tik tok` finds TikTok Sans and `rock n roll` finds RocknRoll One. `No font matches that search.` means nothing fits; the `×` (`Clear the search`) empties the box. |
| Font list | Fonts sit under group headings, each name drawn in its own face, some with a short note in small print. A small dot marks the font in use. Click a row, or use the arrow keys and `Enter`, to pick it. |

The faces load from the internet as their rows come into view. Offline, the list falls back to the app's own font and nothing else changes.

##### The Groups

| Group | Fonts |
| --- | --- |
| `Social apps` (11) | TikTok Sans (`TikTok's own font`), TikTok Sans Medium (`TikTok's own font, lighter`), Instrument Sans (`Like Instagram Classic`), Gabarito (`Like Instagram Modern`), Courier Prime (`Like Instagram Typewriter`), Racing Sans One (`Like Instagram Strong`), Inter (`Like the iPhone font`), Inter Medium (`Like the iPhone font, lighter`), Nunito (`Like the iPhone rounded font`), Source Serif 4 (`Like Apple's serif`), Roboto (`Android and YouTube`). |
| `Sans` (11) | Poppins, Montserrat, Space Grotesk, Rubik, Figtree, Unbounded, Kanit, Play, Archivo Black, Paytone One, Russo One. |
| `Condensed and impact` (9) | Anton, Bebas Neue, Oswald, Barlow Condensed, League Gothic, Staatliches, Passion One, Alfa Slab One, Bowlby One. |
| `Serif` (6) | Crimson Text, DM Serif Display, Abril Fatface, Arvo, Bodoni Moda, Cinzel. |
| `Rounded and fun` (11) | Luckiest Guy, Bangers, Fredoka, Comic Neue, Lilita One, Titan One, Chewy, Bungee, Sigmar One, Carter One, Londrina Solid. |
| `Handwriting` (7) | Caveat, Patrick Hand, Indie Flower, Shadows Into Light, Rock Salt, Permanent Marker, Amatic SC. |
| `Script` (7) | Pacifico, Sacramento, Great Vibes, Satisfy, Yellowtail, Kaushan Script, Lobster. |
| `Typewriter and pixel` (4) | Special Elite, IBM Plex Mono, VT323, Press Start 2P. |
| `Display` (7) | Monoton, Audiowide, Creepster, Black Ops One, Righteous, Rubik Mono One, Seymour One. |
| `Japanese` (6) | M PLUS Rounded 1c, Zen Maru Gothic, Dela Gothic One, RocknRoll One, Reggae One, DotGothic16. |
| `Korean` (5) | Do Hyeon, Black Han Sans, Jua, Bagel Fat One, Gasoek One. |
| `Arabic` (4) | Tajawal, Almarai, Lalezar, Rakkas. |
| `Hindi` (6) | Mukta, Hind, Khand, Rozha One, Yatra One, Kalam. |

TikTok Sans is TikTok's own font. The fonts noted `Like Instagram …`, `Like the iPhone …`, or `Like Apple's serif` are close free lookalikes, not those apps' own fonts.

Russian can be written by Montserrat, Russo One, Rubik Mono One, Seymour One, Play, Amatic SC, Lobster, Press Start 2P, TikTok Sans, TikTok Sans Medium, Inter, Inter Medium, Nunito, Source Serif 4, Roboto, Rubik, Unbounded, Oswald, Caveat, Pacifico, Great Vibes, and IBM Plex Mono.

##### Which Fonts a Project Offers

The default caption font is `Bangers`. When the chosen font cannot write a project's language, that language's own default is used instead — both in the project picker (which says so under the field) and at burn time, instead of drawing empty boxes:

| Language | Fallback font |
| --- | --- |
| Japanese | `Dela Gothic One` |
| Korean | `Black Han Sans` |
| Arabic | `Tajawal` |
| Hindi | `Mukta` |
| Russian | `Montserrat` |

The caption pickers differ:

- The `Font` picker in `Settings > Video Config` lists all 94, because the default serves projects in any language. Under it: `A project in a language this font cannot write uses that language's own default instead.`
- The per-project caption picker (the right sidebar's `Settings` tab, a UGC ad's settings, a Faceless film's subtitles) lists only the fonts that can write the project's language. For Japanese, Korean, Arabic, or Hindi, that language's own group comes first, followed by the few other fonts that also write it (Rubik for Arabic, Poppins for Hindi). When the stored font cannot write the language, the field says `<Font> has no <Language> characters, so captions use <Font>.`
- The UGC scene-text picker lists all 94.

Other caption rules:

- Caption size is independent of the resolution: the same font size takes the same share of the frame at 720p and 1080p.
- Japanese speech is split into one-line cues at phrase ends rather than by word count.
- Right-to-left languages highlight the current word on the correct side.
- Sentence ends recognise CJK, Arabic, and Devanagari punctuation.

#### How Captions Are Made

Captions are added after a scene's video is rendered, not during it. Each scene gets a second box on the board — **raw clip → captioned clip** — and the captioned one is produced like this:

1. Aificient transcribes the scene's **narration audio** to get word-by-word timings aligned to where the voice sits in the final video. This is a small paid step, billed like other generations.
2. Before every burn, the app self-checks the stored timings. Timings that do not match the narration, or that predate a timing change, are corrected or re-transcribed automatically.
3. The captions are burned into a copy of the clip. In the desktop app your own machine does it, for free; this local render shares the same queue as the final stitch, so it never competes with video generation on the GPU. In the web app Aificient Cloud burns them (`Captioning on Aificient Cloud · <elapsed>`) for a small charge.
4. Both versions of the scene are saved to your project — the plain clip and the captioned one — so you can open the project on another computer and still see and use the captioned cuts.
5. When captions are on, the final video is stitched from the captioned clips, so the captions are baked into the video you publish.

> **Cost:** The word timings are saved too, so re-burning a scene's captions later — to try a different font or color, say — is free. You are charged again only when something changes the narration itself (a new script, new audio, or a different voice), because that makes the old timings wrong.

### Turning Captions On or Off Later

Captions can be switched at any time from the selected project's right-sidebar `Settings` tab. The raw scene videos do not have to be regenerated.

| Change | What is removed | What to do next |
| --- | --- | --- |
| Turning captions on | The old final video, because it does not match the project's caption setting. The captioned-clip column is added to the board. | Select `Resume Generation` to create all missing captioned clips locally and stitch a new captioned final video. |
| Changing caption style while captions remain on | The old captioned clips, because their burned style is stale. The saved word timings are retained. | Select `Resume Generation` to re-burn the clips locally at no additional transcription charge and rebuild the final video. Until that finishes, an older final video may still be available. |
| Turning captions off | The old captioned cuts, the saved word timings, and the final video. The captioned-clip column is hidden. The plain clips are kept. | Select `Stitch Final Video` to rebuild the final video from the plain clips. |

Because turning captions off deletes the word timings, turning them back on later re-transcribes each scene (the same small per-scene charge). That also makes an off-and-on round trip a clean reset if captions ever look wrong.

In some restored or older projects, the Stitch node can instead show a `Re-stitch with captions` or `Re-stitch without captions` shortcut when the existing final video's recorded caption mode does not match the current setting.

> **Note:** Re-rendering a scene's video replaces its plain cut, and its captioned cut is removed at the same time — the old captions were burned onto the take you just replaced. The scene's captioned box goes back to empty, ready to be generated again through `Resume Generation`.

### AIFICIENT IOS APP: Settings

Open the side menu (the three-bar button at the top-left, or swipe in from the left edge) and tap the disc with your initials at the bottom. A notification under the bell or a "What's new" card can open `General`, `Usage`, `Storage` or `Notifications` directly; asking for daily credits when none wait opens `Usage`. The top bar holds the menu button, the atom (`Ask AI`, the Support Assistant) and the bell. Pull down to refresh your plan and credits.

#### The Top of Settings

- **Who you are:** your initials on a disc ringed in your plan's colours, your name (or `Your account`) and email.
- **Plan badge** beside your name: the plan (`Pro`), `<Plan> · Trial`, `Gift trial` (welcome credits only) or `No plan`. Tap it for `Choose your plan`.
- **Credits card:** `Credits` you can spend now (plan plus gift credits). With a plan: a meter, `N of M used`, `Renews <date>`; otherwise `Available to spend`. Tap it for `Usage`.
- **`Need more credits?`**, its last row, ends in `Start free trial`, `See plans` or `Upgrade plan` (all open the plans). Hidden on Max, on a custom plan, and while a web plan renews.
- **`Today's free credits`**, while today's daily credits wait: `N credits are waiting for you.` with `Claim`, then a green `Done` — `Credits added to your balance.` After a red failure banner, pull down and tap `Claim` again.

#### Groups and Rows

Rows sit under headings in capitals; each opens its own page.

| Group | Rows (right side) |
| --- | --- |
| `Account` | `General`, `Usage`, `Storage` (`N%` used) |
| `Creating` | `Audio`, `Voices` (`N/M`), `Skills` (how many), `Video` (`Pro` or `Lite`) |
| `Sharing` | `Social accounts` (accounts connected), `Notifications` |
| `Desktop app` | `API keys`, `GPU config`, badged `Desktop`: `These run on your own computer, so they live in the Aificient Studio desktop app.` |
| `About` | `Contact support` (Mail to info@aificient.io), `Terms of service`, `Privacy policy`, `Font licences`, `Sign out` in red (`Sign out?` — `Your projects stay on your account.`) |

> **Note:** `Audio`, `Video` (render quality, timing, captions) and `Notifications` are kept **on this iPhone**, not on your account; the desktop app keeps its own per computer, the web app per browser. Another phone starts from the defaults. Everything else (plan, credits, storage, voices, skills, social accounts) is your account's, the same everywhere.

Desktop tabs on iPhone: Video Config → `Video`; Model Config → `Render quality` in `Video`; Audio Config → `Audio` (no `Archive films`). `General` has no update check: the App Store updates the app. Only on iPhone: `AI data sharing`, `Font licences`, `Delete account`.

#### General

The head shows the app icon, `Video generation, on your iPhone` (`iPad` on an iPad) and `Version <x> · Build <n>`. A test build adds an amber `Test build`: `Purchases here are not charged. This build has its own accounts and projects, apart from the App Store version's.`

**The plan card:** the plan, where it is billed, sometimes a chip, `Renews` or `Expires` (`Renews · in 3 weeks`), `Client since`, one button, sometimes a note. `Restore` at its top-right (`Restoring`) asks the App Store for a subscription on your Apple Account (see "Restoring Purchases").

| You have | Line under the name (chip) | Button, note |
| --- | --- | --- |
| iPhone plan | `Billed through the App Store` | `Manage subscription` (Apple's sheet) |
| …in its trial | `Trial until <date>.` (`Trial`) | `Manage subscription` |
| …cancelled, still running | `Ends <date>. You keep everything until then.` (`Ending`) | `Reactivate plan` — `It renews again as before. Nothing is charged before <date>.` |
| …renewal Apple can't charge | (`Payment failed`) | Red `<Plan> renewal payment failed` with `Fix` (Apple Account payment details); `Manage subscription` |
| Web plan | `Billed on the web`, or `Ends <date>. …` (`Ending`) | `See plans` — `Bought outside the app. Manage it where you started it.` |
| …renewing | `Billed on the web` (`Renewing`) | `<Plan> is renewing` (wait, pull to refresh) |
| …renewal failed | `Billed on the web` (`Payment failed`) | Red `<Plan> renewal payment failed`, no button: fix it on the web; the iPhone app can't retry it |
| Gifted plan | `Complimentary access` (`Gift`) | `See plans` — `Bought outside the app. …` |
| Welcome credits (`Gift Trial`) | `Complimentary access` (`Gift`) | `See plans` |
| No plan | `Pick a plan to get monthly credits and more storage.` | `See plans` |

Below it: **`Account`** — `Name`, `Email` (not editable) and `Delete account` in red (see "Deleting Your Account"); **`Privacy`** — `AI data sharing` (see "AI Data Sharing"); **`Help`** — `Need help?` (Mail to info@aificient.io), `Ask the support assistant`, and `Replay the introduction`, which replays the tour on Create.

#### Usage

The plan card again, then:

- **Credits card:** tagged `This billing period` (a plan) or `Welcome gift`; `<used> of <total> credits`, a meter, `Total`, `Used`, `Remaining`. Gift credits on top of a plan add a green `Gift credits — used once your plan credits run out, expire <date>.` (`+N`). Past 80 % used, the tag becomes an amber `Don't run out — Upgrade` (opens the plans).
- **Notices:** `Plan change scheduled` — `Your plan changes on <date>.`; `Your plan is ending` — `It ends <date>. Everything stays usable until then.`
- **Join card**, with no plan and no credits: `Start creating` (`N days free` chip with a trial on offer), `Fresh credits every month for Shorts, UGC ads and posters.`, and `Start free trial` (starts the App Store trial at once; `Then <price> / month`) or `See plans` (`Plans from <price> / month`).
- **`Usage over time`:** pills `Day`, `Week`, `All plan` (the default), a chart of credits per day, and `Breakdown` by kind (`Image generation`, `Script generation`, `Audio generation`, `Sound effects`, `AI help`…) with `N req`, `N cr`. `No credits spent in this window.`: pick a longer range. `Usage is unavailable right now.`: pull down, or try later.
- **`Render history`** (`Every video the cloud rendered`) opens `Generations`, your cloud render queue and history.

#### Storage

`Storage usage`: a chip (`Within limit`, `Over limit`, `Grace period`, `Cleanup due`), `<used> of <limit>`, a meter, `Used`, `Plan limit`, `Available`, and `Need more space? Upgrade your plan`. Over the allowance, `You're over your storage allowance` or `Storage cleanup is due` comes first, with `See plans`; both mean what they do in AIFICIENT DESKTOP (see "Storage" under Global Settings). `Storage is unavailable`: pull down, or try later.

#### Audio

`Narration pace, sound effects, default narrator voices and the Spanish accent.` Changes save at once.

- **`Narration`:** `Speech pace`, five stops (`Fast`, the default, `Medium fast`, `Medium`, `Medium slow`, `Slow`); `SFX volume`, 0–100 % in 5 % steps, 20 % by default.
- **`Default narrator voices`:** a male and a female row, each with `Change`, which opens `Default male voice` or `Default female voice` (that gender only, no `Clear`). Both start on `Automatic`.
- **`Automatic voice accent`:** `Spanish` (starts on `Castellano (España)`) and `English` (`No preference`) menus.

Voices and accents work as in AIFICIENT DESKTOP (see "Default Narrator Voices" and "Automatic Voice Accent"). Pace and SFX volume go into every new story made on this iPhone; the pace also into narration the phone records for a project with no pace of its own. Existing projects keep theirs (the project's `Settings` tab).

#### Voices

`Your own narrator voices, cloned from your recordings.` The `N/M` chip counts them against your plan's cap (see "Voices" under Global Settings).

A row has a play button, the name and gender mark, a line such as `Clone · ES` (plus `· No preview`, or `Rebuilt on next use`: nothing to do), and `⋯` (or a long-press) with `Rename` (`Rename voice`) and `Delete` (`Delete <name>?` — `Scenes that name it will need another voice.` — `Delete voice`).

The last tile is `Clone your first voice` or `New voice` (`A short recording and a consent sentence` or `A couple of minutes of clean recordings`, by voice service). At your cap it is `Upgrade to keep more voices`, opening the plans (`Your plan keeps N voices. Pro keeps 10 and Max 20, or delete one to add another.`); on Max, a greyed `New voice` (`Up to N voices — delete one to add another.`). Under the list: `Only clone a voice you have the right to use.`

**`Saved library voices`** works as in AIFICIENT DESKTOP (see "Saved Library Voices"), with `Explore` for the `Voice library`; tap a row's filled bookmark to remove it. Empty: `Nothing saved yet. Bookmark voices while exploring.`

##### Cloning a Voice on iPhone

1. Tap `Clone your first voice` or `New voice` to open the `New voice` sheet.
2. Type a `Name`; pick the `Language` (one of the fifteen narration languages) and the `Gender` (`Female` or `Male`).
3. In `Your voice` (`Your recordings` when the service takes several files), tap the red record button (`Tap to record`), read the suggested text, then `Tap to stop`. A timer runs; an amber `Keep going — at least N s` shows until the minimum, and a take stops itself at the maximum. Or use `or import from Files`. Takes can be played or removed; `Record another` adds one when allowed.
4. If asked, the `Consent` card (`Read Google's sentence word for word`): tap `Record consent` right after your voice, in the same place, or import it.
5. Tap `Create voice · N credits` (`Cloning…`). It stays dimmed until there is a name, a recording, the consent if asked, and at most 20 MB in all. The sheet can't be swiped away while recording or cloning.
6. At `“<name>” is ready`, tap `Done`. Pick the voice in any voice field.

Guidance and the one-off price are as in AIFICIENT DESKTOP (see "Cloning a Voice").

**Messages You May See**

- `Voice cloning isn't available yet` or `Voice creation is not available right now.`: use library voices, or try later.
- `Aificient can't use the microphone. Allow it in iOS Settings → Aificient.` or `Recording couldn't start.`: allow the microphone, close other apps using it, or import a file.
- `That take was N s — record at least N seconds.`, `<file>: over 20 MB`, `Recordings must total under 20 MB.` and other file errors: record again, or use fewer, smaller audio files.
- `Google could not match the consent sentence. Read it exactly as written, then try again.` or `The consent recording could not be verified. …`: read it word for word, same voice and microphone. `Google heard a different voice in the consent than in your recording. …`: record both again, back to back, in the same place.
- `You have reached the number of voices your plan allows. …`: delete a voice or upgrade. `The voice service is unavailable right now. Please try again shortly.`: try later.

#### Skills

The `Skills` row opens the `Skills` page. See "AIFICIENT IOS APP: Skills".

#### Video

`Render quality, timing between voice and picture, transitions, and the default caption style for new shorts.` Changes save at once.

- **`Render quality`:** `Pro` (tagged `Default`) and `Lite` cards (see "Model Config"). A new story's `Render settings` start on it with an active plan, on `Lite` without one; you can change it there. Under them: `Social caption instructions and the runtime download folder are set in the desktop app.`
- **`Timing`:** `Start voice delay` and `End voice delay`, 0–5 s, 0.25 s by default; `Transition duration`, 0–2 s, 0.20 s. A transition longer than the end delay shows an amber `Transition longer than the end delay` — `This may trim or overlap the ending delay during stitching.`
- **`Captions`:** the switch (`Burn word-by-word captions into new shorts.`), off by default. On, a live portrait preview and:
  - `Position`: tap one of seven spots (`Top Left`, `Top`, `Top Right`, `Center`, `Bottom Left`, `Bottom`, `Bottom Right`); `Bottom` by default.
  - `Font`: `Bangers` to start; tap for the `Caption font` sheet (`Search fonts`, group chips, a grid of every caption font; see "Which Fonts a Project Offers"). `Font size`: 8–240 px, 84 by default.
  - `Colours`: `Font` (`#FFFFFF`), `Highlight` (`#FFFF00`), `Outline` (`#111111`), each with a colour well.
  - `Background box`; on, `Box colour` (black, no transparency).
  - A changed setting shows `Default` to reset it.

All of it goes into every new story made on this iPhone. The `Captions` switch also sets whether a new UGC ad's `Video settings` start with captions, in this style. Existing projects keep theirs (the project's `Settings` tab).

#### Notifications

`Choose which alerts Aificient sends to this iPhone.`

- `Video ready` (`A scene video finished rendering.`), off by default: `<scene> · <project> finished rendering.`
- `Project finished` (`The final stitched project video is ready.`; also a poster animation or UGC ad), on by default: `The final video of <name> is ready.`
- `GPU queue finished` and `GPU ready`, greyed out under `Desktop app`: `Alerts about renders on your own GPUs come from the desktop app, which runs them.`

These switches cover only the alerts the app posts when it sees a render finish: banners even with the app open, except for the project on screen; a tap opens the project. Notifications from Aificient's service depend only on iOS's permission. The bell is different: your account's notifications, shared by every device.

- **Permission:** a switch, or your first generation, asks iOS. If notifications are off: `Notifications are off for Aificient` — `Turn them on in iOS Settings to receive these alerts.` with `Open iOS Settings`.
- **`Send test notification`** posts `Notifications are working.` and reports `Sent — check your notifications.`, `Blocked — allow notifications for Aificient in iOS Settings.` (tap `Open iOS Settings`), or `Couldn't send the notification.`

#### Social Accounts

`Connect the accounts you publish to. …` One group each: `TikTok Video`, `Instagram Reels`, `YouTube Shorts`. What each network needs, and what disconnecting does, are as in AIFICIENT DESKTOP (see "Social Accounts").

- An account shows its picture, name and handle (`@username`, `YouTube channel` or `<network> account`), with `⋯` › `Disconnect` (`Disconnect <account>?`). Expired access reads `Access expired — reconnect to post` in amber, with `Reconnect`.
- `Connect <network>` (or `Add another account`), the group's last row, opens the network's sign-in in a secure Safari sheet that can use your Safari sign-ins, then returns by itself (`Waiting for <network>…`). Several accounts per network are fine.
- A network that isn't on reads `Not switched on yet` — `Publishing to <network> isn't available here yet.` Under Instagram: `Instagram posts Reels to professional (Business or Creator) accounts.`
- The page ends with `What Aificient can do`: it posts only the videos you send, and disconnecting cancels that account's scheduled posts.

Messages: `We couldn't connect the account. Please try again.` (or the network's reason), `That sign-in took too long. Try again.`, `The sign-in didn't complete.`: check the account type and your connection, and start again. `This account needs to be connected again (its access was revoked or expired).`: tap `Reconnect`. `Couldn't load your social accounts.`: pull down.

#### Desktop-Only Pages: API Keys and GPU Config

Both open a read-only page summing up the desktop tab (see "API Keys" and "GPU Config"), ending with `Why not on iPhone` — `GPU rentals run from the desktop app. On iPhone, videos render through Aificient Cloud — no keys or GPUs to manage.`

#### Font Licences

`Settings › About › Font licences` lists every font the app and your videos use, in its own face, with its licence (`SIL Open Font License 1.1` or `Apache License 2.0`): first `The app's type` (`Geist`, `Geist Mono`), then each caption-font group (see "The Groups"). Tap a font to read, select and copy its full licence.

#### AI Data Sharing

On iPhone the app asks before anything an AI service would read leaves the phone. The desktop and web apps don't ask.

**When:** the first time you open the app with your account on this iPhone (the tour and welcome cards wait); whenever you try something that needs AI without having allowed it (a chat message, generating, `Edit with AI`, cloning a voice, the Support Assistant, an AI-written skill); and for everyone when the services or what they receive change. The answer is kept per account on each iPhone.

**The card, `How your videos are made`:** what the AI partners receive, `Who receives it` (`Google Gemini, Anthropic Claude, OpenAI, BytePlus, ElevenLabs, Fish Audio and TypeSafe.`, `Details` / `Hide`) and `Only for your videos` (`Never sold, never used to train AI.`). Buttons: `Allow`, `Not now`, `Privacy Policy`. It can't be swiped away.

**`Not now`:** nothing is sent, so you can't generate, chat, clone voices or use the Support Assistant. You can still watch, rename, delete and move projects, use your plan and Settings, and publish finished videos. The card returns when you need AI (`Allow Aificient to send your content to its AI services to continue.`).

**`Settings › General › AI data sharing`:** a green `Allowed` — `Since <date>. …` — with `Stop sharing with AI services` in red, or `Not allowed` with `Allow`. A change applies from the next request. `Details` lists `What is sent` (what you type, photos and files including photos of people, voice recordings you clone, your scenes, images and audio) and `Who receives it`: `Google (Gemini)` (scripts, images, music, reading photos, voices, help chat), `Anthropic (Claude)` (ad scripts, project assistant), `OpenAI` (posters, storyboards, caption timing), `BytePlus (ByteDance)` (video clips), `ElevenLabs and Fish Audio` (narration, cloned voices), `TypeSafe` (quick settings choices, from your text only). It is used only to make what you ask for, never to train AI models, sold or used for ads. `Read the Privacy Policy` opens the policy.

#### Deleting Your Account

`Settings › General › Delete account` deletes an account made in the iPhone app and used only there.

**When the phone can't**, an amber `Not from the iPhone` gives the reason, with `Write to info@aificient.io` (Mail, "Delete my account"): the account is also used on a computer, has a plan bought on the web, is in the affiliate program with a balance to settle, or `This account can't be deleted from this app.` It can appear after you tap delete, if the account was used on a computer meanwhile. `Couldn't load this` has `Try again`.

**When it can:**

1. Read `What happens`: you are signed out everywhere; for 30 days you can sign in and keep the account; then projects, videos, characters, voices, conversations and sign-in details are deleted for good. Receipts are kept, without name or email.
2. If an App Store subscription still renews, a red `Cancel your subscription first`: deleting doesn't cancel it; Apple charges until you cancel. Tap `Cancel subscription` (Apple's sheet); the page checks again when you return. If it won't renew, `Your subscription` says nothing more will be charged.
3. Under `To go ahead, type DELETE`, type `DELETE` and tap `Delete my account`.
4. Confirm `Delete your account?` (`Deleting…`).

The app signs out; the email `Your Aificient account is scheduled for deletion` gives the date.

**Keeping it:** sign in to the iPhone app before the date (the desktop and web apps refuse an account set to be deleted). It opens on `This account is set to be deleted`, usually with `Keep my account` and `Sign out`. If `Our support team closed this account at its owner's request.`, it offers `Write to support` (Mail, "Keep my account"). If it asks you to write to info@aificient.io, or says `The account is being deleted: … It can no longer be kept.`, it offers only `Sign out`.


## 27. Credits, Plans, Free Trial, and Daily Credits

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. Credits and plans are the same account in both apps; buying differs. The iOS app's App Store plans are under "AIFICIENT IOS APP: Plans, Credits and Billing".

Generation and cloud rendering run on **credits**. Your balance, plan, and renewal date live in `Settings > Usage`. The plan line under your name in the left sidebar shows the plan at a glance (for example `Pro · Free trial`, `Gift Trial` while you are on welcome credits, or `No active plan`). The ring round your avatar takes your plan's colours; a trial rings as its plan, and welcome credits or no plan leave it plain. Credit amounts are shown with up to one decimal (for example `2.5 credits`).

### Plan Cards and App Store Billing

Each card in the plans modal shows the plan's credits, `+N credits every day` where the plan has daily credits, its storage, and a feature list.

The first feature is `Up to N videos` — the plan's credits divided by the price of one 4-second Lite 720p clip, computed from the live price table (the line is omitted while prices have not loaded). The rest of the list:

| Plan | Includes |
| --- | --- |
| `Standard` (`What's included`) | `AI script, image & audio generation`, `Cloud video rendering`, `5 cloned voices of your own`, `Reusable character & style library`, `Publish straight to TikTok, Reels & Shorts`. |
| `Pro` (`Everything in Standard, plus`, tagged `Most popular`) | `More monthly credits for bigger projects`, `Priority GPU rendering queue`, `10 cloned voices of your own`, `Priority support`. |
| `Max` (`Everything in Pro, plus`) | `Our highest monthly credit allotment`, `Top-priority rendering at peak times`, `20 cloned voices of your own`, `Early access to new features`, `Dedicated priority support`. |

#### App Store Billing

A plan bought in the Aificient iOS app is **billed through the App Store**, and the web and desktop apps say so wherever billing is managed. The plan cards then show the credits the App Store plan grants, which can differ from the web plan; a pending change is managed in the App Store too.

| Message | Where you see it |
| --- | --- |
| `Your plan is billed through the App Store. To change or cancel it, open your subscriptions in your Apple Account — from the Aificient app on your iPhone, or on the web.` | A banner at the top of the plans modal, with a `Manage in App Store` button. |
| `Manage in App Store` | The current plan's card, and `Settings > Usage` next to `Billed through the App Store`. |
| `Change in App Store` | The other plan cards, with `Your plan is billed through the App Store, so it changes there.` |
| `Not in the App Store` | A plan Apple does not sell, with `This plan isn't sold in the App Store, where your subscription is billed.` |
| `Your subscription is set to cancel <when>. You'll keep full access until then. To keep it, turn renewal back on in the App Store.` | `Settings > Usage` after a cancellation. |
| `Your plan is billed through the App Store. Manage it in your Apple Account's subscriptions.` | Any Stripe-side action on such an account is refused with this message. |

### Welcome Credits

A new account usually starts with a small welcome gift of credits (`Gift Trial`). It is sized for one or two Lite 720p cloud clips, not a whole video — enough to try the app. Gift credits expire on the date shown on the `Gift Trial` card in `Settings > Usage` (`Expires`) and in the welcome email.

Not every new account receives the gift. An account without one starts with no credits (`This account doesn't have any credits yet. …` in the chat) and can start the free trial instead; its welcome email presents the trial.

> **Note:** While you are on welcome credits with no plan, new stories and posters default to the `Lite` tier, and renders made on gift credits carry a small visible Aificient watermark.

### Free Trial

When a free trial is on offer for your account, it applies to **one plan** (normally the cheapest). You save a card and receive the trial's credits immediately; nothing is charged for the trial's days, and the plan starts billing when the trial ends unless you cancel.

`Start free trial` buttons carry a **gift-box glyph**; the sidebar trial card shows the Aificient logo, and the `Free trial` badges a small flag.

Where you meet it:

1. The **closing step of the introduction tour** — `Try <Plan> free for N days`, with `Start free trial` and `See all plans`.
2. The **sidebar card** above your profile row — `Try <Plan> free` / `N days free · N credits`; one click opens the checkout. It shows only while the account has no subscription and disappears the moment a plan or trial starts.
3. The **chat**, when a story, poster, or character turn is refused for lack of credits (see "Running Out of Credits").
4. The **out-of-credits card** inside a project — `Keep creating — N days on us`.
5. The **plans modal** (`Compare plans` / `See plans` anywhere, or `Settings > Usage`) — the trial plan's card shows `0 / N days`, `then <price> / <interval>`, the trial credits, and a gold `Start free trial` button. Clicking it shows `Opening secure checkout in your browser. Your trial credits are granted as soon as your card is saved — nothing is charged today.`
6. The **`Complete your project` card**, after you watch an unfinished project (see "Complete Your Project").
7. The **free-trial email**. Its `Start your free trial` button opens the web app on a trial card (see "The Trial Link in Emails").

Checkout always opens **outside the app**: your default browser on the desktop, a new tab on the web. When you return, a result card tells you how it went:

| Result card | What it means |
| --- | --- |
| `Your free trial has started` | The card adds `N credits are ready to use.` and the date the plan bills. |
| `That card can't start a trial` | The card gives the reason and a `Try another card` button. Prepaid and disposable cards cannot start a trial; a card that already started a free trial on another account cannot start a second one. |

#### Complete Your Project

If your account has no plan and can still take the free trial, watching a video of an **unfinished** story, UGC ad, or Faceless film can bring up a `Complete your project` card. Unfinished means some scenes still have no clip, or the final video is missing. A Faceless film is counted by chapters: a chapter is ready once it is written, narrated in full, and every shot shows something, and a film exported in full (not a draft) counts as finished. Posters never trigger it.

The card waits for a calm moment: nothing of the project playing, the full-screen viewer closed, and no other dialog open. It does not appear while the project is generating or a Faceless step is running, or after the out-of-credits card has already offered the trial. It shows at most once per project, and at most once a day on a device.

- It reads `<ready> of <total> scenes are ready. Start your free trial to render the other <missing> and get your finished video — the next <days> days are on us.`, or, when only the final video is missing, `Every scene is ready — your final video is one step away. …` For a Faceless film: `<ready> of <total> chapters are ready. Start your free trial to make the other <missing> and get your finished film — …` or `Every chapter is ready — your final film is one step away. …`
- Below, the trial offer: the plan, its price after the trial, the credits you get now, and `Plus <n> credits to claim free every day of the trial.`
- `Start free trial` opens the checkout (`Card required. Then <price> / <interval>. Cancel anytime.`). When it succeeds, the result card's `Finish my project` takes you back to the project.
- `See all plans` opens the plans modal; `Not now`, `×`, `Esc`, or the backdrop close it.

#### The Trial Link in Emails

The free-trial email's `Start your free trial` button opens the web app. After you sign in (and after the introduction tour, if it is running), a card shows `Try <Plan> free for <days> days` with `Start free trial` and `See all plans`. If your account can no longer take the trial, the app simply opens on the home screen.

#### During the Trial

The plans modal shows `You're on a free trial of <Plan> until <date>, when it becomes a paid plan. You can switch plans after that, or start the plan now to get its full credits today.` Other plans read `Available after trial`.

`Start plan now` opens a confirmation — `Ends your <Plan> trial today. Your card is billed right away and the plan's full credits unlock immediately.` — with `Due now`, `Credits unlocked`, and `Then` rows. If you use up the trial's credits early, the out-of-credits card says `You've used your trial credits` and offers `Start my plan now`.

> **Note:** Once a subscription is active — including a free trial — new Shorts default to the `Pro` tier (or the quality set in `Settings > Model Config > Advanced`). Posters and UGC ads always start on `Lite`, on every plan.

### Daily Credits

Accounts on an active plan or free trial can claim a free top-up of credits **once per calendar day**. The amount comes with your plan: plan cards in the plans modal show `+N credits every day`, and the trial offer says `Plus N credits to claim free every day of the trial.` Accounts with no subscription have nothing to claim.

> **Note:** The day resets at **midnight in Europe/Madrid** (`00:00 CET` or `00:00 CEST`), the same moment for everyone — not 24 hours after your last claim.

Claiming always takes a click; nothing is credited automatically. Three places offer it:

1. **A popup, once per day.** It opens the first time the app sees an open claim that day on that device, and stays out of the way while the plans modal, an out-of-credits card, a billing result, or the tour is open. Closing it with `×`, `Esc`, or the backdrop leaves the claim on the sidebar card.
2. **The sidebar card** above your profile row, marked with a small flame. One tap claims. This card takes priority over the free-trial card and the desktop-app link, and it reappears on its own after the next reset, even in a session left open overnight.
3. **The out-of-credits card** inside a project, when you hit zero on a plan or trial.

| Where | Before you claim | After you claim |
| --- | --- | --- |
| Popup | `Your daily credits are ready` / `A fresh top-up lands on <Plan> every single day — today's is waiting.` with a `Claim N credits` button. | `+N credits added` / `They're in your balance now — N credits to spend.` with a `Claimed` check pill in place of the button and a small confetti payoff; it closes by itself after about two seconds. |
| Sidebar card | `Daily credits ready` / `Claim N credits`; its tooltip reads `Claim today's N credits — free with your plan, every day at 00:00 CET.` | `+N credits added` / `Back tomorrow at 00:00 CET`, then it fades out. |
| Out-of-credits card | `Today's free credits are still unclaimed.`, and the primary button becomes `Claim N credits free`. | The gauge climbs back and the card closes by itself so you can retry the generation. |

From the second consecutive day the card and popup show a streak (`3-day streak · keep it going`). Once today's credits are claimed the controls disappear; the out-of-credits card instead shows a countdown chip such as `Free credits in 6 hours` (tooltip `Resets at 00:00 CEST (Europe/Madrid)`).

There is no separate toast — the card or popup state is the confirmation. If a claim is refused because it was already made on another device, the app re-syncs your balance; any other failure shows `Unable to claim your daily credits.`

### Running Out of Credits

**In the creation chat**, a refused turn gets a plain reply instead of an error bar, followed by a card. The reply is one of:

- `You've used up all the credits on your current plan. Upgrade to keep generating — you'll get more credits instantly.`
- `You've used up your welcome credits. Start your free trial to keep generating — you'll get N credits right away.`
- `This account doesn't have any credits yet. …`

The card is `Try <Plan> free for N days` with `Start free trial` and `See all plans` when a trial is on offer; otherwise `Out of credits` / `Upgrade plan` or `No credits yet` / `See plans`.

**When `Edit with AI` asks before doing something that costs more than you have**, the question is replaced by a card titled `Not enough credits`: `<action> needs ≈ <n> credits; you have <n>.`, followed by `A bigger plan brings more, instantly.` (`Upgrade plan`) or, with no plan, `Choose a plan to get credits instantly.` (`See plans`). When a trial is on offer, the card is the trial card instead (`Try <Plan> free for N days`). See "Questions With Buttons".

**Inside a project** (a generation run or a cloud render submission), an out-of-credits card takes over with an animated gauge counting down to `0 credits left` and one of:

| Card title | Button |
| --- | --- |
| `Keep creating — N days on us` | `Start free trial` |
| `You've used your trial credits` | `Start my plan now` |
| `You're out of credits` (on a paid plan) | `Upgrade plan` |
| `You're out of credits` | `Choose a plan` |

With `Upgrade plan` the card explains `Move up a tier and the extra credits land instantly — you only pay the difference for the days left.`, or for an App Store plan `Your plan is billed through the App Store: move up a tier there and the extra credits land as soon as Apple confirms it.`

On a plan or trial the daily-claim lifeline described under "Daily Credits" appears here too. `Not now` closes the card.

**Cloud renders** that cannot be fully paid for are sent scene by scene until the balance runs out. The rest are listed in the generation report: `Not enough credits to render this scene. Render it from the scene panel once you have more credits.`

### Renewals and Failed Payments

A card-billed plan renews at the end of each period, and Aificient charges the renewal straight away. Until that payment goes through, the plan is not active, and the app says so in one line wherever your plan shows.

**In the plans modal**, the lapsed plan's own card carries it under its price:

| Card line | Button | What to do |
| --- | --- | --- |
| `Renewing, back in a moment` (spinner) | `Renewing your plan` (greyed out) | The renewal is being charged; the app checks again every few seconds. Wait a moment. |
| `Renewal payment failed` (amber) | `Retry payment`, with a card button (`Update card`) beside it | The card was refused. `Retry payment` charges the card on file again (its tooltip says how many tries are left today: `Charges the card on file. <n> tries left today.`). The card button opens the secure billing page to change the card. The plan comes back once a payment succeeds. |
| `Renewal payment failed` | `Retry in <n> min`, `Retry at <time>`, or `Retry tomorrow` (greyed out), with the card button beside it | It is too soon to try again (`Declined. Update your card, or try again later.`), or today's tries are used up (`No tries left today. Update your card to get your plan back.`). Update the card, or wait. |
| `Renewal payment failed` | `Update card` | No retry is on offer: change the card on the secure billing page. |

**In `Settings > Usage`**, the same news tops the page as a single line: `<Plan> is renewing` (or `Your plan is renewing`), or, in red, `<Plan> renewal payment failed` with a small `Retry` button (it reads `Retrying`, `In <n> min`, `At <time>`, or `Tomorrow` while it waits) and the card button (`Update card`). When no retry is on offer, the button reads `Update card` in words. If the plan has no card in the plans modal any more (a retired plan), the plans modal shows this line above the cards instead.

You can retry up to 3 times a day, at least 10 minutes apart, from any device. A retry only charges the refused renewal, never a new one. For a few seconds after a retry, the line says how it went:

| Message | What it means |
| --- | --- |
| `Card declined again` | The card was refused again. Update the card, or retry later. |
| `Couldn't confirm the payment` | The answer was lost on the way. The app checks your account again by itself; do not pay twice — wait a moment for your plan to show. |

When a retry goes through, the line turns to `Renewing, back in a moment` and the plan returns shortly after. The notifications bell also says `Your payment didn't go through`, and later `Payment received` (see "The Notifications Bell").

**A plan bought in the iOS app** is charged by Apple alone, which keeps trying by itself while your plan stays on. The current plan's card and `Settings > Usage` then read `<Plan> renewal payment failed` with `Fix in App Store`, which opens the payment details of your Apple Account (`Apple keeps trying the charge. Update your payment method in your Apple Account.`). There is no retry for it in the app.

Starting another checkout meanwhile is refused: `Your <Plan> plan's renewal payment didn't go through. Update your card to get it back.`, `Your <Plan> plan is renewing: the payment is going through and the plan comes back in a moment.`, or `Your payment is being confirmed. Your plan appears in a moment.`

### Custom Plans

Aificient can agree a custom plan with a company, with its own monthly price and credits. You receive a payment link from Aificient. Once paid, the plan appears under its own name in the sidebar and in `Settings > Usage`, billed through Stripe, and it renews and cancels like any plan (`Manage billing`). If you already have a card-billed plan, the custom plan can replace it on the same subscription.

A custom plan is not one of the plan cards. On a custom plan the plans modal shows `You're on <Plan>, a plan made for your account. Manage your card and invoices here; to change the plan, write to info@aificient.io.` with a `Manage plan` button, and every plan card reads `Not with a custom plan`. To change or end a custom plan, use `Manage billing` or write to info@aificient.io.

### AIFICIENT IOS APP: Plans, Credits and Billing

On iPhone, plans are sold and billed by **Apple through the App Store**, at App Store prices in your currency, through Apple's payment sheet; their credits can differ from web plans. A plan belongs to your **Aificient account**: one bought on iPhone works on the web and desktop (`Billed through the App Store`), and a web plan works on iPhone. The iPhone app never charges, changes or retries a web (card) plan.

#### Where to find your plan on the phone

- **Side menu, bottom row:** your initials (ringed in your plan's colours) and the main button: `New project`, `Claim N free credits` or `Try N days free`.
- **Top of `Settings`:** the plan badge and the `Credits` card (see "The Top of Settings").
- **`Settings > General` and `Settings > Usage`:** the plan card (see "The Plan Card in Settings").
- **Out of credits:** see "Running Out of Credits on iPhone".

#### The Plans Screen

A tall sheet titled `Choose your plan` (from `See plans`, `Upgrade plan`, `Compare plans`, `See all plans`, the plan badge, `Need more credits?`, `Don't run out — Upgrade`), `You're out of credits` (from the out-of-credits card) or `Start creating` (an account that never had credits, or the tour's closing card).

- **Top bar:** × at the top-left, `Restore` at the top-right.
- **A card per plan** (`Standard`, `Pro`, `Max`); tap one to open it. Closed: name, badge, `N credits / month`, App Store price. Open: the plan's line, `Credits per month`, `Free daily credits` (`+N`), `Storage`, and features (`What's included`, `Everything in Standard, plus`, `Everything in Pro, plus`), short forms of the list in "Plan Cards and App Store Billing", from `Up to N videos`.
- **Badges:** `Current`, `Cancelled` (App Store plan cancelling at period end), `N days free` (your trial), `Most popular` (Pro), `+N% value` (Max).
- **Under the cards:** `Cancel anytime`, `Web & desktop too`, small print (subscriptions renew unless cancelled at least 24 hours before the period ends), `Terms`, `Privacy`.
- **The button**, pinned at the bottom, acts on the open card.

It opens on the trial plan if any; else one step above yours; your own plan if Apple can't charge it; else `Pro`.

| You have, open card | Button — line under it |
| --- | --- |
| No plan, trial plan | `Start N-day free trial` — `Free for N days, then <price> / <period>. Cancel anytime.` (Apple's payment sheet; trial days free) |
| No plan or a gift | `Continue with <Plan>` — `<price> / <period>. Cancel anytime in Settings.` |
| App Store plan, higher | `Upgrade to <Plan>` — `… Your extra credits arrive right away.` (Apple settles the difference) |
| App Store plan, lower | `Switch to <Plan>` — `… Starts at your next renewal.` |
| App Store plan, yours | `Manage subscription` — `This is your current plan.` (Apple's subscription sheet) |
| …set to cancel | `Reactivate <Plan>` — `Cancelled. It ends on <date> unless you turn it back on.` |
| …Apple can't charge | `Fix payment in App Store` — `Apple keeps trying. Update your payment method.` |
| …awaiting first payment | `Manage subscription` — `Starts on <date>, with the first payment.` |
| Web plan | `Change it on the web` (greyed) — `Your plan is billed on the web.` (on your own plan, `Manage subscription`); use the web app |
| Web plan renewing | `Renewing your plan` (greyed) — `Plans can be changed once it is through.` |
| Web renewal refused | `Waiting for a new card` (greyed) — `Update your card where you bought the plan.` |

Notices under the title: `<Plan> is billed on the web` (change or cancel it in the web app); `<Plan> starts on <date>` (your account already had its free trial, so the App Store's free days don't open the plan: it starts, with its credits, on the first payment; you can cancel before then in your App Store subscriptions).

A purchase that goes through closes the screen and updates your plan and credits; cancelling Apple's sheet does nothing.

#### The Free Trial on iPhone

An App Store free trial, confirmed in Apple's payment sheet. It is offered only when your account has no plan and no pending renewal, Aificient still offers it one (one per account), and the App Store still offers one to your Apple Account.

Its panel: the plan, `<0 in your currency> / N days`, `then <price> / <period>`, `N credits now`, `then N / month`, `Plus N credits to claim free every day of the trial.` `Start free trial` buttons carry a gift-box glyph. It appears on:

1. The tour's closing card (`Try <Plan> free for N days`).
2. The free-trial card, once a day on the first open (unless another card opens), or from the menu's `Try N days free`: `Try <Plan> free for N days` — `Every mode and every tool, from your first idea to the final cut.` with `Start free trial`, `See all plans`, `Not now`. Once started, you land on Create.
3. The plans screen, the out-of-credits card, the chat's and `Edit with AI`'s credits cards, `Complete your project`, and `Settings > Usage`'s `Start creating` card.

#### Restoring Purchases

Tap `Restore` (top-right of the plans screen or of the plan card) when a plan bought with this Apple Account doesn't show, for example on a new phone. The plan card reads `Restoring`, then `Your subscription is active again.` or `Nothing to restore on this Apple Account.`; the plans screen closes, or says `We didn't find a subscription to restore on this Apple Account.` Restore recovers App Store purchases only; a web plan just needs the same Aificient account.

#### Changing or Cancelling a Plan

- **App Store plan:** `Manage subscription` opens Apple's subscription sheet; change or cancel there. A cancelled plan runs to the period's end; `Reactivate plan` (or `Reactivate <Plan>`) undoes it. To move up, tap `Upgrade to <Plan>` in the plans screen.
- **Web or desktop (card) plan:** change, cancel or fix it in the web or desktop app (`Manage billing`). The phone can't change it and never charges it.
- **Gift credits or complimentary access:** nothing to manage; pick any plan.

#### The Plan Card in Settings

The first card of `Settings > General` and `Settings > Usage`: plan, chip (`Trial`, `Ending`, `Payment failed`, `Renewing`, `Gift`), billing line, dates, `Restore` and one button. Every state is listed under "General" in Settings.

#### Renewals and Failed Payments on iPhone

- **App Store plan refused:** red `<Plan> renewal payment failed` with `Fix` over the plan card, a `Payment failed` chip, `Fix payment in App Store` in the plans screen. Apple keeps retrying and the plan stays on. `Fix` opens your Apple Account's payment details.
- **Web plan renewing:** `<Plan> is renewing`, `Renewing`, `Renewing your plan`. The plan is off until the payment goes through; wait.
- **Web plan refused:** red `<Plan> renewal payment failed` with no button, `Payment failed`, `Waiting for a new card`. Update the card in the web or desktop app (`Update card`): the iPhone app never retries a web payment.

While a web plan renews or is refused, the phone offers no purchase and no trial, so no months are billed twice.

#### The Welcome Card

Once per phone, on a new account's first open (under two weeks old, no plan); the tour's closing card replaces it if the tour runs. × closes it.

- Welcome credits: `You have N free credits` — `Your first short is on us. Bring any idea to life in minutes.` with `Start creating`, `Compare plans`.
- Trial available: the free-trial card.
- Neither: `Welcome to Aificient` — `Pick a plan and start turning ideas into videos.` with `See plans`, `Not now`.

#### Daily Credits on iPhone

Who can claim, and the reset, are as in AIFICIENT DESKTOP (see "Daily Credits"). On the phone:

- **The daily card** opens on the day's first open while today's credits wait (once a day per phone): `Your daily credits are ready` — `A fresh top-up lands on <Plan> every day. Today's is waiting.` — `Claim N credits`, with `N-day streak · keep it going` from the second day. Then `+N credits added`, `Claimed`, confetti, and it closes itself. × closes it unclaimed.
- **The menu's main button**, `Claim N free credits`: one tap claims.
- **The out-of-credits, chat and `Edit with AI` cards** (below).

If claimed on another device, the daily card closes; the others say `Today's credits were already claimed.`

#### Running Out of Credits on iPhone

**Inside a project**, or wherever the server refuses for lack of credits, the out-of-credits card slides up (a fuel gauge drops to E as `N credits left` counts to 0), with `Not now` and one of:

- `Keep creating, free for N days` (trial panel): `Start free trial`, `See all plans`.
- `You've used your trial credits` — `<Plan> unlocks N credits on <date>. Need more now? Move up a tier.`: `Upgrade plan`.
- `You're out of credits` — `You've used all N credits on <Plan> this period. Upgrade and keep creating right away.` (web plan: `… Upgrade on the web …`): `Upgrade plan`. With complimentary access, or no plan and no trial: `Choose a plan`.
- `No credits yet`: `See plans`.

With today's credits unclaimed, the button becomes `Claim N credits free` (the card's action moves to a link); after the claim, `+N credits added` and the card closes. Already claimed: a chip such as `Free credits in 6 hours`.

**In the Create chat**, a refused message gets a credits card where the reply would be, and is sent again once credits arrive: `Free credits available` (`Claim N credits`), `Try <Plan> free` (`Start free trial`), `Out of credits` (`Upgrade plan`, or `See plans` when `Your welcome credits have been used.`), `No credits yet` (`See plans`), then `+N credits added` — `Sending your message now.`, or `You're all set` with `Send again`.

**In `Edit with AI`**, an action you can't afford becomes `Not enough credits` (`<balance> / <price> cr`, `<Action> needs about N more credits.`) with `Claim N credits` (only when today's credits cover the gap), `Start free trial`, `Upgrade plan` or `See plans`.

**In `Settings > Usage`**: the `Start creating` card (see "Usage" in Settings).

#### Complete Your Project on iPhone

As in AIFICIENT DESKTOP (see "Complete Your Project"), but only for **stories and UGC ads** whose final video isn't joined yet. It waits until the video has played, then nothing of the project has played for five seconds, nothing is open over it (menu, history, support, a sheet, the keyboard, the tour) and nothing is generating, here, on another device or in the cloud. With no such moment within ten minutes, it doesn't show. At most once per project and once every 24 hours per phone. A clapperboard shows the next scene to render (or `END`). Starting the trial returns you to the project.

#### Family Sharing, Ask to Buy, and Test Builds

- **Family Sharing** subscriptions can't be used: `Purchases shared through Family Sharing can't be used here — subscribe on your own Apple ID.` Restore skips them.
- **Ask to Buy** shows `Waiting for approval` (`Your purchase needs approval before it can complete. …` or `Your purchase is waiting for approval. …`), with `OK`, `Start creating`, `Back to creating` or `Back to my project`. It applies by itself once approved.
- In a **test build** purchases are not charged (see "Test Builds" (section 31)).

#### Messages You May See (Billing)

| Message | What to do |
| --- | --- |
| `Couldn't link this purchase to your account. Try again.` | Try again; nothing was charged. |
| `Couldn't prepare this purchase with the App Store. Try again in a moment.` | Try again shortly. |
| `That purchase couldn't be verified with the App Store.` / `Could not confirm the purchase.` | Try again or tap `Restore`; an unconfirmed purchase applies on the next launch. |
| `No plans available` / `Some plans aren't available on the App Store right now.` | Check your connection; tap `Try again`, or try later. |
| `Purchases aren't available` — `In-app purchases aren't set up for this build yet. …` | Use your credits, or subscribe on the web. |


## 28. Publishing the Final Video

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS Publish sheet is under "AIFICIENT IOS APP: Publishing".

Once a project has a finished video, you can post it straight to social media from inside the app: a story's final video, a poster's animation, or a UGC ad's final cut. An exported Faceless film posts to YouTube from its film card (see "Publishing a Film"). Publishing works the same in the desktop app and the web app. The AIFICIENT IOS APP publishes too, Faceless films included, from its own sheet with the same connected accounts (see "AIFICIENT IOS APP: Publishing").

Open the **Publish** dialog from:

- **The right sidebar** of a story, poster, or UGC ad. Once the video exists, its bottom row shows `Download` and `Publish` side by side (`Publish this video to TikTok, Instagram Reels, or YouTube Shorts`, or `Publish this ad to …` on a UGC ad). Before that there is no `Publish` button. In a phone browser, `Publish` is at the bottom of the project's details sheet.
- **A poster's animation box** on the board. A finished animation ends in `Download` and `Publish`.

Posts go through each network's **official API**, run by Aificient's servers — nothing is automated on your machine. TikTok, Instagram Reels, and YouTube Shorts are all supported. If publishing to a network is ever switched off, its tab shows a `Pending` tag (`Waiting for <TikTok / Meta / YouTube> to approve Aificient`) and the tab explains it: `Waiting for <TikTok / Meta / YouTube>'s approval` — `Publishing to <network> is temporarily off`, with `Meanwhile, download the final video and post it from the <network> app.` Publishing to that network comes back on by itself.

Before you can post, connect at least one account, either in `Settings > Social Accounts` (see "Social Accounts") or from the dialog itself with `Connect <network>` (or `Add another account` once you have one). Either way you sign in on the network's own page and authorize Aificient. While you sign in, the dialog shows `Waiting for <network>…` with a **Cancel** link. Disconnecting an account is done in `Settings > Social Accounts`.

> **Note:** Until a network finishes reviewing Aificient, it may restrict what can be posted. While that applies to TikTok, posts can only be private (`Only me`), and the review step says so.

### Choosing a Platform

The top of the dialog has a tab per platform (TikTok, Instagram, YouTube). Each platform has its **own composer**, because every platform posts under different rules. Pick a platform, then fill in that platform's post.

### Step 1 — Compose

1. Under **Post to <network>** (`Choose the account to post to.`), pick the connected account to post to. The selected platform's accounts are listed one per row (avatar, name, `@username`); click a row to select it, and the round marker on the right fills in. `Add another account` at the bottom of the list connects one more. An account whose access expired reads `Access expired` and shows a **Reconnect** button instead. Instagram accepts professional (Business or Creator) accounts only (`Professional (Business or Creator) accounts only.`).
2. Under **Caption** (`Write the text that goes with your post.`), write your caption in the single text box and put your `#hashtags` right inside it (hashtags are highlighted as you type). YouTube shows **Title & description**: a `Title (required)` field of up to 100 characters, then the description.
3. Or click **Generate** — the atom button next to the section title — to have the AI draft a caption from your project (`Generating…` while it works). On YouTube it fills the title too. The draft is in Spanish when the project's script is Spanish, otherwise in English. It follows the optional **Social Media Caption Instructions** you set in `Settings > Model Config`. A film's dialog has no `Generate` button, because its description is already filled in.
4. Set the network's settings (see the table below).
5. Check the live **Preview** on the right (hidden in a phone browser). It mirrors how the post will look in the feed — the video, caption, and account handle. `Unmute` plays the sound.
6. Click **Continue** to slide to the review step. While something is missing, the button stays disabled and the footer names it (for example `Choose who can see this video.` or `Write a caption.`).

The network settings:

| Network | Settings |
| --- | --- |
| TikTok (`Post to TikTok`) | Built from TikTok's own options for that account (`Loading your TikTok posting options…` first), under `Posting as <name>`. **Who can see this video** — `Everyone`, `Friends`, `Followers`, or `Only me`, whichever TikTok allows that account; there is no default, so you must pick one. **Allow users to** — `Comment`, `Duet`, `Stitch`, all off until you turn them on (`Greyed-out options are turned off in your TikTok settings.`). **Disclosure** — `AI-generated content` (on by default; `Adds TikTok's AI-generated label to the post.`) and `Disclose video content`, which reveals `Your brand` (`You are promoting yourself or your own business.`, labeled "Promotional content") and `Branded content` (`You are promoting another brand or a third party.`, labeled "Paid partnership"; `Only me` is then not allowed: `Branded content visibility cannot be set to private.`). |
| YouTube | `Public` (globe, the default), `Unlisted` (link — only people with the link see it), or `Private` (lock); `Altered or synthetic content` (on by default; `YouTube asks you to label realistic AI-generated content.`); `Made for kids` (off by default). A Faceless film is posted as a regular YouTube video, not a Short. |
| Instagram | `Also share to your feed` (on by default) — shows the Reel in your profile grid too. |

A video longer than TikTok allows for the account is refused: `This video is Ns; TikTok lets this account post up to Ns.`

TikTok posts go straight to your profile; there is no option to send a video to your TikTok drafts.

### Step 2 — Review

The review step is a read-only recap plus the last two choices:

1. Check **Posting to** and **Caption** (or **Title & description**) — a summary of what you set in compose.
2. Choose the **Cover** (YouTube calls it **Thumbnail**). Every network offers the same two buttons:
   - **From the video** — pick the exact frame. Drag the film-strip timeline to scrub anywhere in the video, or use the left/right peeks to nudge three frames at a time.
   - **Upload image** — click the empty 9:16 frame (`Choose an image`) and pick a JPG or PNG; it shows as the cover, with **Replace** and **Remove**. Large images are resized for you. Not available on TikTok (the button is greyed out): TikTok only lets apps pick a frame of the video.

   On Instagram an uploaded image becomes the Reel's cover. On YouTube the frame or image becomes the video's thumbnail; YouTube only shows custom thumbnails from **verified channels**, so on an unverified channel the video still goes out and YouTube keeps its own thumbnail (see "After You Confirm"). Without a cover image, Instagram uses a frame of the video and YouTube picks the thumbnail itself.
3. Choose **When to publish**: **Now** or **Schedule**. Scheduling reveals a date/time picker; the time must be at least ~5 minutes ahead and no more than 60 days out. Aificient posts it at that time, even with the app closed.
4. Click **Publish now** / **Schedule** to confirm, or **Back** to return to compose.

The review step also shows the network's terms: "By posting, you agree to TikTok's Music Usage Confirmation" (plus the Branded Content Policy for branded content), or "By publishing, you agree to the YouTube Terms of Service".

### After You Confirm

The form is replaced by the post's live progress, with the preview still on the right. **Posting to** shows the account; **Progress** is a list of steps that tick off as the network reports back:

| Network | Steps |
| --- | --- |
| TikTok | `Uploading to TikTok` → `TikTok is processing the video` → `Published` |
| Instagram | `Uploading to Instagram` → `Instagram is processing the Reel` → `Published` |
| YouTube | `Uploading to YouTube` → `Published` |

The dialog only says it is done once the network confirms it: the footer then reads `Done — it's live on <network>.` and offers **Post somewhere else** and **View post**. Until then it reads `You can close this window — it keeps going on Aificient's servers.` — the upload runs on Aificient's servers, so you can close the dialog or the app and follow the post in **Posts**.

- A transient refusal shows `<network> didn't take it on the first try — retrying in a moment.` and is retried automatically.
- If the post fails, the step it stopped on turns red with the reason, and **Edit and try again** takes you back to the review step with everything as you left it.
- A scheduled post shows **Scheduled** with the date and time instead of the steps; you can cancel it from **Posts** until then.
- An amber note appears when the post went out but a side step did not, for example `YouTube kept its own thumbnail: custom thumbnails need a verified channel (youtube.com/verify)`.

On YouTube with **From the video**, the app reads the video once when you confirm to capture the frame, so confirming can take a few seconds. If the frame cannot be read, the post still goes out and the progress says `Couldn't read that frame, so YouTube picks the thumbnail. Upload an image to choose it yourself.`

> **Tip:** YouTube itself only accepts videos longer than 15 minutes from verified channels, and it only shows custom thumbnails from verified channels. Verify your channel at youtube.com/verify before posting a long Faceless film.

### Posts

The **Posts** button (top-right of the dialog) lists this project's posts. It refreshes on its own while a post is in flight.

| Status | Meaning |
| --- | --- |
| `Scheduled` | Waiting for its time (`for <date>`). **Cancel** stops it while it has not started. Disconnecting its account also cancels it. |
| `Uploading` / `Processing` | Aificient is sending the video, or the network is still processing it. |
| `Published` | Live; **View** opens the post. An amber line under it notes a side step that did not go through (such as a YouTube thumbnail). A YouTube post drops its link 30 days after it was published, so **View** goes away; the video stays on YouTube, and the post keeps its title in the list. |
| `Failed` | The error text is shown under the post. Transient errors are retried automatically (`Retrying soon`). |
| `Canceled` | You cancelled it before it started. |

#### Messages You May See

| Message | What it means |
| --- | --- |
| `This project has no final video yet. Finish generation first.` | The dialog was opened before the video exists. |
| `Connect a <network> account first.` / `Reconnect this account first.` | Pick or reconnect an account under **Post to <network>**. |
| `Your browser blocked the sign-in window. Allow pop-ups for this site and try again.` | On the web, `Connect` opens a pop-up; allow pop-ups for the app's site. |
| `The account was not connected.` | The sign-in was closed or refused before it finished. Try `Connect` again. |
| `This account needs to be connected again (its access was revoked or expired).` | Click **Reconnect**. |
| `TikTok posting options unavailable.` / `Couldn't load your TikTok posting options.` | TikTok did not answer. Close and reopen the dialog, or try later. |
| `This video is <n>s; TikTok lets this account post up to <n>s.` | The video is longer than TikTok allows this account. |
| `You need to indicate if your content promotes yourself, a third party, or both.` | `Disclose video content` is on: pick `Your brand`, `Branded content`, or both. |
| `Branded content can't be posted privately. Pick another privacy setting.` | `Branded content` is not allowed with `Only me`. |
| `The title is too long or contains < or >.` | YouTube titles allow up to 100 characters and no `<` or `>`. |
| `The caption is too long for this network.` / `Instagram allows at most 30 hashtags.` | Shorten the caption or remove hashtags. |
| `That image is too large — try a smaller one.` / `That file isn't an image we can read. Use a JPG or PNG.` | Pick another cover image. |
| `The thumbnail is over YouTube's 2 MB limit.` / `Couldn't save the thumbnail. Try again.` | Pick a smaller image, or try again. |
| `Pick a valid date and time.` / `You can schedule up to 60 days ahead.` | Fix the scheduled time. |
| `This post is already being published.` | A scheduled post that has started cannot be cancelled. |
| `Couldn't generate a caption.` | The AI draft failed; write the caption yourself or click `Generate` again. |
| `the account reached Instagram's daily publishing limit` | Instagram caps posts per account per day. Try again tomorrow. |
| `this channel reached YouTube's upload limit for today` | YouTube caps uploads per channel per day. Try again tomorrow. |
| `YouTube's upload quota for today is used up; it will be retried` | Aificient's own daily allowance at YouTube is used up. The post is retried automatically. |
| `this Google account has no YouTube channel` | Create a channel for that Google account, then reconnect it. |
| `the network did not finish processing the video in time` | TikTok or Instagram took too long to process the video. Post it again. |

### AIFICIENT IOS APP: Publishing

You can post a finished video to **TikTok**, **Instagram Reels** and **YouTube Shorts** from the phone, with the same accounts as on the desktop. Posting works as described in "Publishing the Final Video": it runs on Aificient's servers, so closing the sheet or the app doesn't stop it.

#### Where the Publish Button Is

The `Publish` pill (`Straight to your accounts`, with the networks' marks) appears **only once the video exists**:
- **Story or UGC ad:** right under the final video at the top of the project (iPad or open iPhone Duo: top of the right-hand column).
- **Poster:** under the animation, below `How is this animation?`.
- **Faceless film:** under the film.

#### The Publish Sheet

The header shows `Publish`, the project's title and the step (`<Network> <Video|Reels|Shorts> · write the post`, `Review before it goes out`, `Aificient is posting it`). At the top-right, `Posts` switches to this project's posts (`Post` switches back). There is no close button: swipe the sheet down (not while a post is being sent). Each step's buttons sit at the bottom. Going back keeps what you wrote.

#### Step 1 — Write the Post

1. **Network tiles:** `TikTok` (`Video`), `Instagram` (`Reels`), `YouTube` (`Shorts`); the chosen one lights up. A network not switched on shows an `Off` tag and `Publishing to <Network> isn't switched on yet` (meanwhile, save the video with Share and post it from that network's app).
2. **`Post to <Network>`:** your accounts, one per row; tap one to select it (the first is selected for you). Hints: `Choose the account to post to.`, `Professional (Business or Creator) accounts only.`, `The channel the Short goes to.` An expired account reads `Reconnect to post` in amber, with `Reconnect`. Below: `Connect <Network>` or `Add another account`. **Long-press** an account for `Disconnect`.
3. **`Caption`** (YouTube: **`Title & description`**, with `Title (required)`, up to 100 characters), hint `Write the text that goes with your post, #hashtags included.`
   - **`Write it with AI`** (atom, bottom-left of the box) writes it from your project (`Writing…`, then `Rewrite with AI`). It replaces the box (and the YouTube title); language as on the desktop. Without AI data sharing allowed, it asks first. Failure: `Couldn't write a caption.`
   - A keyboard button at the box's bottom-right hides the keyboard.
   - Under the box: the `#` count and `N/limit` characters (2,200; YouTube description 5,000) on a ring, amber near the limit, red past it.
4. **The network's settings:** as in "Step 1 — Compose" (AIFICIENT DESKTOP). On iOS, TikTok's `Who can see this video` is a menu reading `Select…` until you pick; once you disclose, the label is named (`Your video will be labeled as "Promotional content".` or `… "Paid partnership".`). YouTube's `Made for kids`: `Required by COPPA when the video is directed at children.`
5. **`Continue`** (bottom).

#### Why Continue Is Disabled

The line above `Continue`, beside the network's logo, names what is missing, in the desktop's words (for example `Choose who can see this video.`, `Write a caption.`) or these: `<Network> publishing isn't switched on yet.`, `Loading your accounts…`, `Reconnect your <Network> account to post.`, `The caption is over <Network>'s N characters.`, `TikTok lets this account post videos up to Ns.`, `Add a title.` (YouTube). Fix what it names; if TikTok's options don't load, close and reopen the sheet.

#### Step 2 — Review

1. **`Posting to`:** the account with `Visible to: <choice>` (or `Instagram Reels`). During TikTok's review: `Until TikTok finishes reviewing Aificient, posts can only be private (Only me), and your TikTok account must be set to private.`
2. **`Caption`** / **`Title & description`** as it will read, with `N characters` (or `No text added.`).
3. **`Cover`** (YouTube: **`Thumbnail`**). TikTok: a frame only. YouTube and Instagram: `From the video` or `Choose image`.
   - **From the video:** the chosen frame large, a frame either side (tap to move three frames), and a strip with a white handle: `Drag to choose the frame` (time shown, e.g. `2.4s`).
   - **Choose image:** `Choose from Photos`; an × removes it; the row then reads `Choose another`. Without one: `Without an image, YouTube picks the thumbnail.` / `Without an image, Instagram uses a frame of the video.`
4. **`When to publish`:** `Now` or `Schedule`, which adds a `Goes out` picker (starting at the next whole hour, at least an hour away). Allowed: `Pick a time from 5 minutes to 60 days from now.`
5. **Terms**, as on the desktop, plus `It can take a few minutes for the video to appear on your profile.` (TikTok) or `Instagram can take a minute to process the Reel before it appears.` Links open in the app.
6. **Buttons:** `Back` and `Publish now` (or `Schedule`).

#### Step 3 — Progress

`Posting to` and **`Progress`**, with the same steps as on the desktop (see "After You Confirm"), after `Handing it to Aificient…`. Step hints: `Starting…`, `This usually takes under a minute.` A scheduled post shows **`Scheduled`** with its time. Amber notes on iOS include `Couldn't read that frame, so YouTube picks the thumbnail. Choose an image to pick it yourself.` and `That image couldn't be used, so <Network> picks the cover.`

Footer: while sending, `You can close this — it keeps going on Aificient's servers.` with `Done`; scheduled, `Scheduled.` with `Post elsewhere` and `Done`; published, `Done — it's live on <Network>.` with `Post elsewhere` and `View post`; failed or canceled, `Edit and try again` and `Done`.

`Post elsewhere` goes back to step 1 keeping your words (settings, cover and schedule start over). `View post` opens inside the app.

#### Posts

`Posts` (top-right) lists this project's posts, newest first; pull down to refresh. Statuses are the desktop's (see "Posts" under "Publishing the Final Video"). On iOS, `Cancel` on a `Scheduled` or `Retrying soon` post asks `Cancel this post?` — `It won't go out to <Network>.` → `Cancel post`. Empty: `Nothing posted yet`.

#### Connecting Social Accounts on iPhone

Connect from the sheet (`Connect <Network>` / `Add another account`) or `Settings > Social accounts` (group `Sharing`; see "Social Accounts"). The sign-in opens in a secure browser sheet that uses your Safari sign-ins. The sheet shows `Finish signing in to <Network> in the window that opened.` with `Cancel`. Then `<@handle> is connected.` and the account is selected.

Disconnecting from the sheet asks `Disconnect <account>?` — `Aificient stops posting to it, and posts scheduled for it are cancelled. …` → `Disconnect`; then `<account> is disconnected.`

#### Messages You May See (Publishing)

Besides the desktop's messages (see "Publishing the Final Video"), you may see:

| Message | What to do |
| --- | --- |
| `Couldn't load your social accounts.` / `We couldn't connect the account. Please try again.` / `That sign-in took too long. Try again.` / `Couldn't start connecting <Network>.` / `Couldn't open the sign-in page.` / `The sign-in didn't complete.` / `That account is no longer connected.` | Pull down to refresh, or connect again. |
| `This Google account has no YouTube channel. Create one on YouTube, then connect again.` | Do so. |
| `Publishing to this network isn't available yet.` | Save the video and post it from the network's app. |
| `This project's final video isn't available. Finish it first.` / `This video can't be posted.` | Join the final video (again), then retry. |
| `Choose who can see the post.` / `The description is too long or contains < or >.` | Pick an audience; shorten the text, without `<` or `>`. |
| `The cover must be a JPG or PNG image.` / `The cover is over the 2 MB limit.` / `Couldn't save the cover. Try again.` / `TikTok doesn't take a cover image.` | Pick another image, or use a frame. |
| `That post no longer exists.` | Refresh `Posts`. |
| `Until TikTok approves Aificient, it can only post to private TikTok accounts. Turn on Private account in TikTok (Settings and privacy > Privacy) and try again.` | Make the TikTok account private, then retry. |
| `TikTok's daily post limit for this account was reached. Try again later.` / `TikTok doesn't let this account post right now. Try again later.` | Try later. |
| `The network didn't answer. Try again in a moment.` / `Couldn't publish. Try again.` / `Couldn't cancel the post.` / `Couldn't disconnect the account.` / `Something went wrong.` | Try again. |


## 29. Updates

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS app updates through the App Store: see "AIFICIENT IOS APP: Updates".

### App Updates

The desktop app checks for a newer version at startup, every 15 minutes, and immediately whenever the server says the build is too old. The check runs in the sign-in window too, signed in or not. An update is either optional or required:

| Kind | What you see | What you can do |
| --- | --- | --- |
| Optional | Offered only once you are signed in. A modal titled `Aificient Studio <version> is ready` — `You are running <x>. A newer desktop build is available for your system.` — with a `Current v…` → `Latest v…` row. | `Update` or `Cancel`; the `×` is `Dismiss update`. |
| Required | An amber `Required update` pill and `You are running <x>. This update is required to keep using Aificient Studio — install it to continue.` It also appears over the sign-in screen (the window can still be moved and closed). | `Update now` only — there is no `×`, no `Cancel`, and clicking outside does nothing. It disappears by itself if the server lowers the required version. |

A dedicated update window then goes through these states:

- `Preparing update`, then `Downloading version <x>` with progress.
- `Opening installer` — `The installer is ready. This client will close now.`
- The app closes so the installer can continue.
- If it fails: `Update failed` / `Unable to install the update.` in the update window, or `Unable to start update` in the modal.

On the **web** a banner does the same job, on the sign-in page too:

- Optional: `Aificient Studio <x> is available` / `Refresh the page whenever you are ready to pick up the latest version.` with `Refresh` and a dismiss `×`.
- Required: `An update is required to keep using Aificient Studio` / `Version <x> has been released. Refresh the page to continue — finish anything in progress first.` with `Refresh` and no way to dismiss it.

Updating does not sign you out: the stored session is reissued for the new version on the desktop and on the web.

### What's New Cards

New features announce themselves with a **What's new** card. It opens by itself shortly after sign-in, last of the startup surfaces: after any desktop update prompt has been answered, after the introduction tour has decided whether it runs, and after the daily-credit popup has had its turn. It never opens on top of another dialog; if something else is open, it waits for a quiet moment.

The card shows a picture or a short silent clip playing on a loop (held on its first frame if your system asks for reduced motion), a small line with the day the feature came out (`New · <date>`, for example `New · Dec 15`; just `What's new` when it has no date), a title, a short description, and a few highlights with ticks.

It has one button. Without a destination it is `Got it`. When the announcement points somewhere, the button takes you there, and you leave the card with the corner `×`, `Esc`, or a click outside. A button can:

- Open a Settings section.
- Open a mode on the home screen, sometimes with a brief already written in the composer for you to try (nothing is sent until you press send).
- Open a mode's examples on its home screen (Shorts, Poster, UGC, or Character).
- Open one of the app's screens: the plans, the free trial (or the plans, if your account can no longer take it), today's daily credits (or `Settings > Usage` once claimed), the character list, the voice library, your projects in the sidebar, the introduction tour, or the Support Assistant.
- Open a link in your browser.

> **Note:** Each card is shown once per account. It is marked as seen the moment it appears, so it does not come back — on this device or any other — and there is no way to reopen one you have dismissed.

### AIFICIENT IOS APP: Updates

The iOS app updates through the **App Store**; there is no update button in the app. `Settings > General` shows the version at the top (`Version <x> · Build <n>`).

If your version is too old for your account, the app opens on `Time to update` (`This version of Aificient no longer works with your account. Update to version X to pick up right where you left off.`) with `Update on the App Store`. This screen can't be closed: update, and you come back to where you were.

News arrives as a "What's new" card when you open the app (see "AIFICIENT IOS APP: What Greets You When the App Opens", section 2). A TestFlight build updates through TestFlight (see "Test Builds", section 31).


## 30. Downloads and Sharing

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS app shares files from the project's top bar: see "AIFICIENT IOS APP: Saving and Sharing".

You can download final videos and many generated assets.

**The finished video.** Once a project has its final video and nothing is left to make, the call to action at the bottom of the right sidebar becomes `Download`, beside `Publish` (tooltips `Download the final video` for a story, `Download the ad` for a UGC ad, `Download the animation` for a poster). In a phone browser the floating pill beside `Details` carries `Download`, and `Publish` sits in the `Details` sheet's footer. You can also download it from the Output node or the fullscreen viewer.

When downloading:

- **Desktop app:** choose where to save the file; the app writes only to the selected location.
- **Web app:** the file goes straight to your browser's downloads, without opening a player tab.
- Downloads may take time for large videos.

Every file is named after its project and what it is, the same wherever you download it from: for example `amalfi_sunset_story_final.mp4` (a story's final video), `amalfi_sunset_poster_final.mp4` (a poster's animation), `amalfi_sunset_scene_03_image.png` (a scene image), or `amalfi_sunset_scene_02_finished_cut.mp4` (a UGC scene's finished cut).

The fullscreen viewer also includes a share action when your system supports it.

### AIFICIENT IOS APP: Saving and Sharing

- **The final video.** Once it exists, the share button sits in the project's top bar, at the right. It downloads the video and opens the iPhone share sheet, where you can `Save Video` to Photos, save it to Files, or send it. The file is named after the project, for example `amalfi_sunset_story_final.mp4`, `<project>_poster_final.mp4` for a poster's animation, or `<project>_film.mp4` (`<project>_film_draft.mp4` for a draft) for a Faceless film.
- **A scene's picture or clip.** Open the scene, tap the full-screen button on its stage, and use the share button at the top right of the viewer.
- **Posting it.** To post straight to TikTok, Instagram or YouTube, use `Publish` (see "AIFICIENT IOS APP: Publishing", section 28).

The phone has no list of every generated file, no `View script`, and no downloads of a UGC ad's spoken lines, finished cuts or `Ad plan` file. Use AIFICIENT DESKTOP for those (see "What Stays on AIFICIENT DESKTOP", section 31).

| Message | When | What to do |
| --- | --- | --- |
| `This file's link has expired. Pull down to refresh, then try again.` | The page was left open too long. | Pull down, then share again. |
| `The file couldn't be downloaded. Check your connection and try again.` | You are offline. | Check the connection. |


## 31. The AIFICIENT IOS APP at a Glance

> **Platform:** AIFICIENT IOS APP only. Each numbered section of this guide also has its own `AIFICIENT IOS APP:` part where the iOS app works differently; this section gathers what is true of the iOS app as a whole.

**The AIFICIENT IOS APP** is the native Aificient app for **iPhone and iPad** (iOS 17 or later), installed from the App Store. It uses the **same account** as AIFICIENT DESKTOP (the desktop app and the web app): the same projects, character library, voices, skills, credits, plan, connected social accounts, notifications and `Edit with AI` conversations. You can start a Short on your computer and check on it from your phone, or make a whole UGC ad on the phone and polish it on the desktop. Updates arrive through the App Store.

It makes Shorts (`Video`, `3D Animation`, and `Edit` where the service offers it), posters, UGC ads and characters; it renders everything on Aificient Cloud; and it adds music, edits with AI, publishes to TikTok, Instagram and YouTube, and sells plans through the App Store. Faceless films are made on AIFICIENT DESKTOP; the iOS app shows them to watch, share and publish. What it leaves to the desktop and web is listed under "What Stays on AIFICIENT DESKTOP" below.

> **Not the iOS app:** the web app opened in a phone's browser (app.aificient.io in Safari or Chrome) is AIFICIENT DESKTOP in its narrow "phone browser" layout, not this app. See "Two Apps, One Account".

### Where Each Part of the iOS App Is in This Guide

| Topic | Section |
| --- | --- |
| Signing in, the first screens, the introduction tour | "AIFICIENT IOS APP: Signing In", "AIFICIENT IOS APP: What Greets You When the App Opens", "AIFICIENT IOS APP: Introduction Tour" (section 2) |
| The side menu, search, the bell, iPhone / iPad / iPhone Duo layouts | "AIFICIENT IOS APP: Getting Around" (section 3) |
| Quality, resolution and shape | "AIFICIENT IOS APP: Render Settings" (section 7) |
| The run card, `Generations`, Live Activities, notifications, runs on other devices | "AIFICIENT IOS APP: Following a Render" (section 8) |
| Create: the four modes, formats, the plan card | "AIFICIENT IOS APP: Creating a Project" (section 11) |
| The character library | "AIFICIENT IOS APP: Characters" (section 13) |
| A Short's project page, a scene's page, 3D animated Shorts and Edits | "AIFICIENT IOS APP: Video Shorts", "AIFICIENT IOS APP: A Video Short's Scene Page", "AIFICIENT IOS APP: 3D Animated Shorts and Edits" (section 18) |
| Captions and fonts | "AIFICIENT IOS APP: Captions and Fonts" (section 19) |
| Transitions | "AIFICIENT IOS APP: Transitions" (section 20) |
| Posters | "AIFICIENT IOS APP: Poster Projects" (section 21) |
| Edit with AI | "AIFICIENT IOS APP: Edit with AI" (section 22) |
| Skills | "AIFICIENT IOS APP: Skills" (section 23) |
| UGC ads | "AIFICIENT IOS APP: UGC Ads" (section 24) |
| Faceless films | "AIFICIENT IOS APP: Faceless Films" (section 25) |
| Music | "AIFICIENT IOS APP: The Music Tab" (section 15, after "Music Node") |
| Settings, voices, AI data sharing, deleting your account | "AIFICIENT IOS APP: Settings" (section 26) |
| Plans, the free trial, daily credits, restoring purchases | "AIFICIENT IOS APP: Plans, Credits and Billing" (section 27) |
| Publishing | "AIFICIENT IOS APP: Publishing" (section 28) |
| Updates | "AIFICIENT IOS APP: Updates" (section 29) |
| Saving and sharing files | "AIFICIENT IOS APP: Saving and Sharing" (section 30) |
| Where every control is | "AIFICIENT IOS APP: Where Things Are" (section 32) |
| The help chat | "AIFICIENT IOS APP: Support Assistant" (section 33) |

### Test Builds

A TestFlight or other test build connects to a separate test environment with its own accounts, projects and credits. `Settings > General` says so (`Test build` — `Purchases here are not charged. This build has its own accounts and projects, apart from the App Store version's.`). An account that is not approved there yet sees `Test build` / `No devnet access` at sign-in, with `Request access`, `Check again` and `Sign out`.

### What Stays on AIFICIENT DESKTOP

The iOS app can create, generate and finish Shorts (video, 3D animation and Edit), posters and UGC ads, add music, and publish. These are what it still leaves to AIFICIENT DESKTOP (the desktop and web apps):

**Rendering**
- **Your own GPUs.** Everything the phone makes renders on Aificient Cloud. `API keys` and `GPU config` are information pages on the phone, and the GPU alerts in `Settings > Notifications` are greyed out.
- **Free finishing on your computer.** The desktop joins the final video and burns in captions and texts on your computer for free. On the phone they run on Aificient Cloud, and the final join costs about 0.1 credits (it is included in the price on the button).
- **Rendering beside another device's run.** While another device generates a project, the phone treats the project as busy: it can't start a run or render a scene there, and it can't stop the other device's run.
- **Finishing an ad while you are away.** Aificient Cloud finishes a Short or a poster on its own when you leave the app, but not a UGC ad. Clips already sent keep rendering. The ad's finished cuts and final video wait until you open the app again.
- **A long render history.** `Generations` shows your latest 50 cloud renders. It has no paging, and no quality, resolution or times.

**Shorts**
- **Changing a Short's shape** after it is made. `Aspect ratio` is read-only on the phone.
- **`Max` quality for a video Short.** The phone offers `Lite` and `Pro`. Posters and UGC ads do have `Max` on the phone, and an animated Short has its own `Low` / `Medium` / `Max`.
- **Deleting a scene's image, narration or clip on its own.** The phone only offers `Redo`, which deletes and makes it again in one paid step.
- **Muting the narration** to hear a clip's own sound; **rating the final video** (the phone rates scene clips only); **resetting captions to your style** (`Reset`).
- **The file list.** The desktop lists every generated file with a download for each, and has `View script`. On the phone you share the final video from the top bar, and a picture or clip from the full-screen viewer.
- **Adding, moving or deleting scenes, or changing the narrator, in a 3D animated Short.** The phone refuses these (`Scenes of an animated Short can't be added, moved or deleted yet.`).

**Posters**
- **Deleting only the animation** while keeping both stills. On the phone the animation goes when you draw a still again or render the animation again.

**UGC ads**
- **The scene editor's whole-scene `Edit with AI`.** On the phone, ask `Edit with AI` in the project's top bar to rewrite a scene.
- **Downloading the parts**: each spoken line, each finished cut, and the `Ad plan` file.

**Faceless films**
- **Everything except watching, sharing and publishing.** On the phone there is no outline or Faceless chat, script, narration, chapters, timeline, music, export, thumbnails or `Edit with AI`. A phone's web browser can read and listen to a film's script; the iOS app can't.

**Music**
- **Playhead tools.** The phone has no `Add at the playhead` and no `Split at the playhead`. It has no fade handles on the lane (you set fades in steps in the song's sheet) and no keyboard shortcuts.

**Edit with AI**
- **Faceless films** have no assistant on the phone.
- The assistant is on the **project's own page** only, not on scene pages. It has no keyboard shortcut and no separate window.

**Settings**
- **Settings that follow you.** Audio, Video (render quality, timing and captions) and Notifications choices are kept on this iPhone. The desktop keeps its own per computer and the web per browser, and they never sync.
- **`Social Media Caption Instructions` and the runtime download folder** (desktop `Model Config`). `Write it with AI` in the Publish sheet doesn't use caption instructions.
- **Checking for updates.** The App Store updates the app.
- **`Locked` credits** in `Usage`, and the job history inside Settings (`Render history` opens `Generations` instead).
- **`Archive films`** (Faceless) in `Audio`, and a **microphone picker** when cloning a voice.

**Plans and billing**
- **A plan bought on the web**: buying it, changing it, cancelling it, reactivating it, or updating its card after a failed renewal. The phone shows its state but never charges or retries a web payment.
- **`Start plan now`** (ending a trial early), custom plans, and the checkout result cards (`Your free trial has started`, `Try another card`, `Finish my project`). On the phone Apple's payment sheet handles payment.

**Publishing**
- **The live post preview** (`Unmute`).
- **A cover image from Files.** The phone takes cover images from Photos only. TikTok takes a frame only, on both apps.

**Notifications**
- **Chimes.** The desktop and web play a short sound when a notice arrives. The phone uses the standard iOS sound, with no choice.
- **Live Activities for other devices' runs need iOS 17.2 or later.** On iOS 17.0–17.1 those runs show only in the app.

**Other**
- **Landscape on iPhone.** The iPhone app is portrait only. Landscape layouts are for iPad and the iPhone Duo.
- **A separate music page.** `My music` and `Library` live inside a project's `Music` tab, once the video is joined.
- **Options the service has not switched on.** `3D Animation`, `Edit`, `Web search`, `Animation quality`, `Title font`, and `Auto` sex for a new character appear only where the service offers them.

### What Only the AIFICIENT IOS APP Has
- Adding a scene from a brief, and moving or deleting scenes, straight from a video Short's `Scenes` tab and a scene's `…` menu. The desktop does this through `Edit with AI`.
- `AI data sharing` (the consent), `Font licences`, and `Delete account` in Settings.
- Publishing a Faceless film to TikTok and Instagram as well as YouTube.
- A UGC scene's unsaved draft survives leaving the scene's page, until the app is closed.
- Disconnecting a social account by long-pressing it in the Publish sheet.

## 32. Where To Find UI Options

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. Two parts: "AIFICIENT DESKTOP: Where Things Are" and "AIFICIENT IOS APP: Where Things Are".

Use this section to answer questions such as "Where is X?", "How do I open X?", "Where can I change X?" or "I cannot find X": give the shortest path from a stable place of the app the person is using, such as `left sidebar > Settings > GPU Config` in AIFICIENT DESKTOP or `side menu > your initials > Voices` in the AIFICIENT IOS APP. If an option only appears after opening a project, a sheet or a modal, generating an asset, or reaching the render settings, say that first.

The section has two parts with the same groups of questions: **AIFICIENT DESKTOP** (the desktop app and the web app, including the web app in a phone browser) and **AIFICIENT IOS APP**. Use the part of the app the person is using (see "Which App Is the Person Using?"). When you cannot tell and the two paths differ, give both, labelled. When a row of one part says the option is not in that app, say so and name the app where it is.

### AIFICIENT DESKTOP: Where Things Are

#### Main Navigation Locations

| User asks for | Where to find it |
| --- | --- |
| `Ask AI`, help chat, or Support Assistant | The `Ask AI` button at the top-right of the window, just left of the notifications bell (and of the minimize/maximize/close controls in the desktop app); an icon-only button in a phone browser. |
| Window minimize, maximize, restore, or close | Top-right window controls. |
| Notifications / what finished or failed on another device / the bell | The bell at the top-right of the window, right of `Ask AI` (a round icon in a phone browser). See "The Notifications Bell". |
| Mark notifications read or clear them | Open the bell: `Mark all as read`, `Clear all`, or the `×` on a row (not in a phone browser). |
| Menu in a phone browser / where did the sidebar go | The menu button at the top-left opens the sidebar as a drawer (phones only). |
| Projects | Left sidebar, below the primary navigation, in sections: `Pinned`, `History`, `Posters`, `UGC ads`, `Faceless`. |
| Older projects that are not in the list | Unfold the section in the left sidebar and use `Load more` at its foot (8 at first, 16 more each time), or search for it with the magnifying glass. |
| Search projects | Magnifying-glass button in the left-sidebar header (`Search projects`); it searches every project on your account. |
| Filter projects by type (History / Posters / UGC / Faceless) | The `All` / `History` / `Posters` / `UGC` / `Faceless` filters inside the project search dialog. The sidebar list itself is split into sections (`Pinned`, `History`, `Posters`, `UGC ads`, `Faceless`) instead of filtered. |
| Rename, delete, or pin a project | Right-click the project in the left sidebar (or its `…` button), then choose `Pin to top` / `Unpin`, `Rename`, or `Delete`. |
| Create a project or start a new idea | `New project` in the left sidebar; the creation home screen replaces the canvas while the sidebar stays visible. |
| Reopen or delete a creation chat | Creation home screen, `History` at the top-right. |
| Open the reusable-character library | `Character list` in the left sidebar. |
| `Edit with AI` / the in-project assistant | The bar in the bottom-right corner of an open project's board, or `Ctrl+K` (`⌘K` on a Mac). In a Faceless film: the same bar in the script view, or the `AI` tab of the right sidebar in the timeline view. In a phone browser it is a pill above the `Details` pill (not in Faceless films). |
| Skills (standing instructions for the AI) | Create and edit them in `Settings > Skills`; switch them on with the `Skills` pill in any composer, or the `Skills` control under the message box of `Edit with AI`. |
| Sign out | User/profile area at the bottom of the left sidebar. |
| Global Settings | The same user/profile area, then `Settings`. |
| GPU/runtime manager or Generation Assets | `Generation assets` in the left sidebar; it opens a flyout beside the sidebar. |
| Local runtime or rented GPU instance controls | Left sidebar > `Generation assets`, then the local GPU or the rented instance. |
| Runtime logs, or copy them | The local GPU or rented-instance detail view opened from the `Generation assets` flyout; `Copy logs` sits on the `Instance logs` panel or the `Error` block. |
| Rent GPU or add cloud GPU | Left sidebar > `Generation assets` > `Create instance` (desktop only). If a Vast.ai key is missing, use `Add Vast.ai key` first. |
| The other GPU tiers (3090, L40S, A100, H200) | `Create instance`, then `More` in the modal's header (`Popular` goes back). |
| Download quality indicator / colored status dot on offers | GPU rental modal offers table, in the `Download` column next to each offer's speed and cost. |
| Aificient Cloud queue on the web | `Aificient Cloud` in the left sidebar (the web replaces `Generation assets` with it). |
| Introduction tour / guided tour / replay the tour | It runs by itself for a new account on the home screen. To replay: `Settings > General > Introduction tour > Replay`. |
| The `What's new` card | It opens by itself after sign-in when there is an unseen announcement, once per account. It cannot be reopened afterwards. |
| Claim daily credits / free daily credits | The `Daily credits ready` card above the profile row in the left sidebar, the once-a-day popup, or the `Claim N credits free` button on the out-of-credits card inside a project. Requires an active plan or trial; resets at 00:00 Europe/Madrid. |
| Start the free trial | The `Try <Plan> free` card above the profile row in the left sidebar, the tour's closing step, the out-of-credits card, the chat card after a refused turn, the plans modal, the `Complete your project` card, or `Start your free trial` in the free-trial email — the buttons carry a gift-box glyph. |
| Plans / compare plans / upgrade | `Settings > Usage`, the profile row in the left sidebar (opens Settings), or any `See plans` / `Compare plans` / `Upgrade plan` link. |
| How many videos a plan covers | The `Up to N videos` line at the top of each plan card's feature list (4-second Lite 720p clips). |
| Manage or cancel a plan bought in the iOS app | `Manage in App Store` in `Settings > Usage` or the plans modal; it opens your Apple subscriptions page. |
| Credit balance | `Settings > Usage`; the plan line under your name in the left sidebar shows the plan. |
| Hide or show the left sidebar | `Hide sidebar` in the sidebar's header; bring it back with the `Show sidebar` tab on the window's left edge. Not in a phone browser. |
| Hide or show the right panel | `Hide panel` on the right sidebar's title row; bring it back with the `Show panel` tab on the right edge. Not in a phone browser. |
| Pinned projects | The `Pinned` section at the top of the left sidebar's project list. |
| New project keyboard shortcut | `Ctrl+N` (`⌘N` on a Mac) in the desktop app. |
| GPU search settings from the rental modal | The gear (`Search settings`) in the `Available Instances` header. |
| Update my card after a failed renewal | The plans modal: the card button (`Update card`) beside `Retry payment` on the lapsed plan's card; or the notice at the top of `Settings > Usage`. For a plan bought in the iOS app: `Fix in App Store`. |
| Retry a refused renewal payment | `Retry payment` on the lapsed plan's card in the plans modal, or `Retry` on the notice at the top of `Settings > Usage` (3 tries a day, 10 minutes apart). |
| My custom company plan | `Settings > Usage` (`Manage billing`); it is not one of the plan cards. |
| Faceless projects | Left sidebar, `Faceless` section. In the project search dialog, the `Faceless` chip. |
| Is my Faceless film still working? | Its dot in the left sidebar blinks while a step runs in the cloud, even when the project isn't open. |

#### Creation Home Screen Locations

| User asks for | Where to find it |
| --- | --- |
| Shorts, Poster, UGC, Faceless, or Character mode | Left sidebar > `New project`, then choose the mode in the picker on the composer's top edge. |
| Brainstorm | Left sidebar > `New project`, choose `Shorts`, and ask for ideas (or send a topic) as the first message of a new chat; the assistant brainstorms five directions before writing. There is no switch. |
| Examples, demo videos, or guides for a mode | The empty home screen of that mode: the example brief and demo clips on the right (`Start from this example`), the `See how …` button, and `Learn the tricks ↗`. |
| Idea prompt or chat prompt | `Shorts` mode, in the bottom composer. |
| Visual style | Creation home screen, the style pill below the prompt (twelve tiles, including `Collage`, `Stickman` and `Rubber Hose`). In a `3D Animation` short the same pill opens `Animation style` (12 looks). In an `Edit` it opens `Edit look` (4 looks). |
| Duration | The settings pill below the prompt (`Target duration`). |
| Language | The same settings pill (`Narration language`). `Auto` by default — the app reads the language from your prompt — or pick one of the fifteen in the list. |
| Composer options in a phone browser (style, language, duration, poster pipeline, crazy hook) | The `Options` pill below the prompt opens a bottom sheet with those controls. |
| Skills pill / switch my skills on | The `Skills` (puzzle) pill in the pill row, in every mode, in a phone browser too. |
| Price of a chat generation | Shorts mode, the `N cr` chip next to the send button; corrections are included and creating the project is free. Other modes show no chip. |
| Stop or cancel a brainstorm, story, or character chat request | Creation home-screen chat — while a request is generating, the send button becomes a stop (filled square) button; click it to cancel. |
| Chat history / reopen a brainstorm, story, poster, UGC, Faceless, or character chat | `History` at the top-right of the creation home screen (`Recent chats`, filter `All` / `Shorts` / `Poster` / `UGC` / `Faceless` / `Character`; `Load more` at the foot). |
| Pinned characters | The `Characters` pill below the prompt in Shorts mode; the panel has its own search and pages the library ten rows at a time. |
| Warning that a pinned character "was made in a different style" | The amber outline on its chip and the line under the composer: the character was drawn in another visual style than the one selected. |
| Character library | `Character list` in the left sidebar, or the `Characters` picker in a Shorts composer. |
| Character search, filters, previews, rename, create, and delete | Left sidebar > `Character list`. |
| Attach a product, outfit, location, or prop image to a story | `Shorts` mode, the `Assets` pill below the prompt (up to 8 PNG/JPG, 20 MB each), or drag the images anywhere onto the home screen. |
| Assets attached to a story / what the script planned | The `Assets` block on the plan card in the chat (`AI planned` and `generated later` tags), and the asset chips on each scene row of the plan. |
| Generate button for a story | Creation home-screen chat, on the generated story script. |
| Render settings before first generation | Continue from a generated concept on the creation home screen; render settings slide into the main workspace. |
| Edit the generated concept (title, characters, scenes, scripts) or the script | Two ways: ask the AI in the creation home-screen `Shorts` chat (type the change you want and the assistant rewrites the script), or click `Edit` in the right-side `Script` preview panel on the render-settings screen (after continuing from the concept). The `Edit` button is not on the chat screen. |
| Edit a scene title, description, or script before generating | Render-settings `Script` preview panel in `Edit` mode, in the scene's card. |
| Change which characters appear in a scene | The same panel in `Edit` mode, under `Characters in scene`. |
| Edit the narrator voice profile | The same panel in `Edit` mode, in the `Narrator` section. |
| Character prompt | Creation home screen, `Character` mode, in the bottom composer. |
| Character gender | `Character` mode, the gender pill below the prompt (`Auto` / `Female` / `Male`). It is fixed by the voice while one is selected. |
| Reference image for a character | `Character` mode, the `Image`/`Reference` control below the prompt. |
| Character voice | `Character` mode, the `Voice` pill below the prompt (it shows the chosen voice's name; `Library` and `My voices` tabs, and `Browse thousands more voices` for the `Voice library`). |
| Animate a poster I already have | Poster mode, then the `I have a poster` toggle at the right end of the composer's top row (in a phone browser, `Options` > `Poster`), then the `Poster image` pill, or drag the image anywhere onto the home screen. |
| Design a poster from a description | Poster mode, then the `From zero` toggle at the right end of the composer's top row (in a phone browser, `Options` > `Poster`). |
| Poster reference images | Poster mode > `From zero`, then the `Assets` pill below the prompt (`Images` in a narrow phone browser), or drag the images anywhere onto the home screen. |
| Poster aspect ratio | The `Video settings` screen after `Create project` on a poster plan (`From zero` only). An imported poster keeps its image's shape, and the shape cannot change once the project exists. |
| Poster clip length | Poster mode, the settings pill below the prompt (5–15 seconds); then the `Video settings` screen (`Video duration`, 1–15 seconds), or later the project's right sidebar > `Settings` > `Video duration`. |
| UGC mode / make an ad for a product, course, or event | Left sidebar > `New project`, then choose `UGC` (megaphone) above the composer. |
| Crazy hook | UGC mode, the `Crazy hook` switch on the composer's top edge (first row of the `Options` sheet in a phone browser); then the `Hook idea` pill. |
| Import a product page into an ad | UGC mode > `Assets` pill > `Product URL` > `Import`. Click the product chip or card afterwards to edit it. |
| Mark an ad photo as a location | UGC mode > `Assets` pill, the `Location` (map-pin) toggle on the photo's row, or the pin on its thumbnail above the prompt. |
| Ad angle (testimonial, unboxing, before/after…) | UGC mode, the `Angle` pill below the prompt. |
| Ad length, language, camera feel, or a crazy hook's `Speech` | UGC mode, the settings pill (`30s · Auto`) below the prompt. The format (aspect ratio) is picked on `Video settings` after `Generate`. |
| Creators of an ad / the lead | UGC mode, the `Characters` pill (up to 2, people or animals; the first person is the `Lead`). |
| The voice of an ad | UGC mode, the `Voice` pill; later, `Edit` on the lead's card (or `Edit voice` on the `Narrator` card) > `Voice` > `Change voice`. |
| The speech pace of an ad | UGC ad > right sidebar > `Settings` > `Voice` > `Speech pace` (re-reads every line). |
| Generate a UGC ad / its video settings | The `Generate` button on the ad plan card in the chat, which opens `Video settings` (aspect ratio, quality, resolution, captions, `Generate storyboard only`). |
| Faceless mode / make a long narrated film | Left sidebar > `New project`, then `Faceless` in the mode picker; `Kind of film` picks `Documentary` or `Story`. |
| Open the app with a prompt from aificient.io | Click the prompt on aificient.io; the web app opens with the composer filled in (see "AIFICIENT DESKTOP: Links That Open the Web App"). |
| Make a Short as a 3D or 2D animation, or as an edit of real photos, instead of AI video | `Shorts` mode, the format button at the right end of the mode strip on the composer's top edge > `3D Animation` or `Edit`, before the first message. |
| Look the subject up on the web before the script is written | `Shorts` mode, the settings pill below the prompt > `Web search` (`Auto`, `Always`, `Off`), before the first message. |
| The pages a Short's script was researched on | The `N sources` chip on the plan card in the chat. |
| Attach a logo or a product to an animated Short, or your own photos to an Edit | `Shorts` mode with `3D Animation`, the `Assets` pill (up to 3 pictures); with `Edit`, the `Photos` pill (up to 3). On the first message. |
| Poster design style / poster look (Auto, Neo Brutalism, Splash, Art Deco…) | Poster mode > `From zero`, the style pill (palette icon) first below the prompt; in a phone browser, `Options` > `Visual style`. |
| Silent ad (nobody speaks) | UGC mode > `Angle` pill > `Silent`. For a crazy hook: the settings pill > `Speech` > `Silent` (the default) or `Spoken`. |
| Aspect ratio of a UGC ad | The plan card's `Generate` > `Video settings` > `Aspect ratio`. |
| Add an animal to a UGC ad | UGC mode > `Characters` pill (a library animal); in the project, `Add character` > `Generate` > `Who` > `Animal`. |
| Documentary or story | Faceless composer > `Kind of film` pill. Locked once the outline exists. |
| Length of a Faceless film (10–45 min) or its language | Faceless composer > settings pill (`Target duration`, `Narration language`). After the outline, ask in the chat. |
| Characters in a Faceless film | Faceless composer > `Characters` (up to 4). Locked once the outline exists. |
| Faceless chats | Top-right `History` > `Faceless` filter. |
| Other angles for a Faceless film | Outline card > `Other ways to tell it` > `Use this`. |
| The Faceless style guide before writing | Outline card > `How it will be told` > `Show the whole guide`. |
| Narrator, look, real or AI pictures, animations | Outline card > `Continue` > `Film settings`. |
| Video and pictures rate, AI video quality, pacing, animation effort, Economy or Express | `Film settings` > `Advanced options`. |

#### Render And Generation Locations

| User asks for | Where to find it |
| --- | --- |
| Aspect ratio or resolution | Initial render-settings screen, or selected project > right sidebar > `Settings` tab. |
| Quality (Lite or Pro) | Initial render-settings screen, selected project > right sidebar > `Settings`, or global `Settings > Model Config`. |
| Prefetch count | Global `Settings > Model Config`. |
| Speech pace, or SFX volume (video-model soundtrack level under the narration) | Selected project > right sidebar > `Settings`, or global `Settings > Audio Config`. |
| Default narrator voices (male/female fallback) | Global `Settings > Audio Config`, the `Default narrator voices` box — `Change` per gender, or leave it on `Automatic`. |
| Narration accent for an automatic voice (Spanish / English) | Global `Settings > Audio Config`, the `Automatic voice accent` box. |
| Start voice delay, end voice delay, or transition duration (the default crossfade) | Selected project > right sidebar > `Settings`, or global `Settings > Video Config`. |
| Transition between two scenes (crossfade, wipe, zoom, dip to black…) | The join node between those scenes on the canvas (`Scene N-1 → N`) > click its transition row; in a UGC ad also the scene editor's `Comes in with` box. Then `Stitch Final Video`. |
| Resume Generation | Right scene sidebar for the selected project, shown when assets are missing or invalidated. |
| Resume Generation in a phone browser | The floating `Resume` / `Stitch` pill (`Download` once the video is done) beside `Details` at the bottom of the screen. |
| GPU choice for rendering | Initial render-settings screen, or `Resume Generation` menu on the right sidebar. |
| Aificient Cloud rendering | Choose `Aificient Cloud` on the initial render-settings screen when available, or select a project with ready images/audio and use right sidebar > `Resume Generation` > `Aificient Cloud`. |
| Aificient Cloud queue and current-session history | Left sidebar > `Generation assets` > `Aificient Cloud`; the row appears after cloud jobs have been submitted. |
| Aificient Cloud queue/render progress | The status pill at the top centre of the canvas and the status at the bottom of the right scene sidebar. Cancel queued clips from `Generation assets > Aificient Cloud`. |
| Render the scenes that are missing while the cloud queue is still running | Right sidebar > `Resume Generation` — it stays available when a scene has no clip and is not in the queue (`render them while the queue runs`). |
| Remove one scene from a GPU or cloud render queue | The `Remove from queue` button on that scene's video node while it is still queued. |
| Generate images and audio only | Initial render-settings screen, or `Resume Generation` menu when available. |
| Render the reference image of a new character that is not in any scene | Right sidebar > `Resume Generation` > `Images + Audio only` (the button stays active for an uncast character with no image, even when the final video exists), or `Regenerate images + audio` right after adding the character. |
| Generate the images of pending project assets | They render automatically at the start of the next run; use `Resume Generation` > `Images + Audio only`, or `Generate image` in the asset's detail modal. |
| Assets per scene / assets per character limits | Fixed by the service (5 per scene, 3 per character); there is no setting for them. The scene and outfit pickers stop at those numbers. |
| Build a missing final video when all required clips are ready | Bottom of the right sidebar > `Stitch Final Video`. Some restored projects may instead offer `Re-stitch with captions` / `Re-stitch without captions` on the Stitch node. |
| Stop or cancel video/asset generation | During active generation, in the visible generation/progress controls or right sidebar stop action. To cancel a brainstorm/story/character chat request instead, use the stop button in the creation home-screen chat. Cloud queue cancellation is under `Generation assets > Aificient Cloud`. |
| Why the project says `Generating on …` / generation on another device | The sky-blue chip at the bottom of the right sidebar; stop it from the device that is running it. |
| The 1080p slow-card warning / `Don't ask again` | It opens by itself when you queue 1080p onto a GPU under 40 GB; `Don't ask again` silences it for this computer and cannot be undone from Settings. |
| Generation error summary, error box, or list of failed tasks | Top-right corner of the center canvas, shown after a generation finishes with one or more errors. |
| Enable or disable captions for an existing project | Select the project > right sidebar > `Settings` > `Captions` > `Burn-in captions`, then apply the changes. |
| Change caption position, font, size, colors, outline, or background for an existing project | The same `Captions` section in the project's right-sidebar `Settings`, then apply the changes. The `Font` list shows only fonts that can write the project's language. |
| Caption fonts for Japanese, Korean, Arabic, Hindi, or Russian | Any caption `Font` picker — the catalogue has 94 fonts in 13 groups, with `Japanese`, `Korean`, `Arabic`, and `Hindi` groups of their own (type the language in `Search fonts`); a font that cannot write the language is replaced by that language's default automatically. See "Caption Fonts". |
| Set caption defaults for new projects | Global `Settings > Video Config`; caption styling appears after captions are enabled. |
| Generate all missing captioned clips, or re-burn captions after changing their style | Right sidebar > `Resume Generation` (after applying the project caption-style change). When the raw clips are ready, the caption work runs locally without a GPU picker, and saved word timings are reused. |
| Render a UGC ad / its storyboards | UGC ad > right sidebar > `Resume Generation` > `Generate video` or `Generate storyboard only`; or `Render` on one scene's clip node. |
| Trim the start or end of a UGC clip | The scissors on the scene's clip node > `Trim clip` > `Save trim`; then `Stitch Final Video`. |
| Add action before the line starts | Scene editor > `Scene` tab > `Before the line` (0–3 s); the clip re-renders. |
| "The read slipped" on a clip | The grey strip under the clip; hover it for every mismatch, then `Regenerate` if it matters. |
| Render one UGC scene on a higher tier | The scene's clip node > `Render` / `Regenerate` on an ad saved on Lite or Pro: the dialog offers `Pro` and/or `Max` for just that scene. |
| A UGC ad's quality, resolution, or captions | UGC ad > right sidebar > `Settings` tab, then `Apply changes`. |
| Where a poster animation renders, or render it later | Poster `Video settings` screen > `Runtime` (one GPU or Aificient Cloud; `Pro` and `Max` render on Aificient Cloud only); later, the poster project's right sidebar > `Resume Generation` > pick a runtime > `Add to render queue`. |
| Generate the poster images without the animation | Poster render-settings screen > `Images only`, or right sidebar > `Resume Generation` > `Images only`. |
| Publish | Bottom of the right scene sidebar, beside `Resume Generation` or `Download`, in the desktop and web apps (in a phone browser, in the footer of the `Details` sheet). Opens the Publish dialog to post the final video to TikTok, Instagram Reels, or YouTube Shorts. Shown once the project has a final video. |
| Connect an account while publishing | Publish dialog, compose step, `Connect <network>` or `Add another account` under the account section. |
| Generate an AI caption | Publish dialog, compose step, the `Generate` (atom) button next to the caption section. |
| Choose the cover | Publish dialog, review step (after `Continue`), the `Cover` section (`Thumbnail` on YouTube): a frame of the video, or an uploaded image on Instagram and YouTube. |
| Schedule a post for later | Publish dialog, review step, `When to publish` > `Schedule`. |
| Cancel a scheduled post | Publish dialog, `Posts`, `Cancel` on a scheduled post that has not started. |
| Posts (past, scheduled, and failed posts) | Publish dialog, `Posts` button at the top-right. |
| Download the finished video from the sidebar | Bottom of the right sidebar: once nothing is left to make, `Resume Generation` becomes `Download`. Also on the `Output` node. |
| Animation quality of an animated Short (Low, Medium, Max) | `Render settings` > `Animation quality`, or later the project's right sidebar > `Settings` > `Animation` > `Quality`; for one scene, `Redo` on its clip. |
| Title font of an animated Short | `Render settings` > `Title font`, or the project's right sidebar > `Settings` > `Animation` > `Title font`. |
| Hear an animated Short's voices before paying for the animations | `Render settings` > `Voices only`. |
| Change something in every scene of an animated Short at once | The project's right sidebar > `Settings` > `Animation` > `Change the whole film`, or the link at the bottom of the `Adjust` / `Redo` dialogs. |
| Poster render settings (aspect ratio, resolution, mode Lite/Pro/Max, clip duration, runtime) | The `Video settings` screen after `Create project` on a poster plan; later the poster project's right sidebar > `Settings` tab (resolution, mode, duration), then `Apply changes`. |
| Download a poster's animation | `Download` beside `Publish` at the bottom of the poster's right sidebar (once everything is generated), the download icon on the `Final video` node, or the fullscreen viewer. |
| Publish a poster | `Publish` on the `Final video` node, or beside `Resume Generation` / `Download` at the bottom of the poster's right sidebar. |
| Download or publish a finished UGC ad | UGC ad > right sidebar footer > `Download` or `Publish` (in a phone browser, `Publish` is in the `Details` sheet). |
| Publish a poster or UGC ad | Right sidebar of the poster or ad > `Publish` (beside `Download`, once the video exists); for a poster also the `Publish` button on its finished animation box. |
| Search fonts / find the TikTok, Instagram, or iPhone font | Any font picker > `Search fonts`; type `tiktok`, `instagram`, or `iphone`. The `Social apps` group is at the top. |
| Why YouTube shows no View link on an old post | Publish dialog > `Posts`: YouTube posts drop their link 30 days after going live. |
| Write a Faceless script | `Film settings` > `Write the script` (it starts at once). In the project: guide card > `Script` > `Write the script` or `Write the rest`. |
| Stop or continue a Faceless script | Guide card > `Script` > `Stop`; when paused for credits, `Continue`. |
| Archive films to read | `Produce the visuals` summary > `Read <n> archive films`. |
| Make a Faceless film's AI videos on my own GPU | `Produce the visuals` summary > `Make <n> AI videos` > `Generate on` (desktop only). |
| AI video quality and resolution for a Faceless film | Faceless film settings > `Advanced options` > `Video and pictures rate`. |
| Export a Faceless film | `Script` view > guide card > `Film` step > `Export film` / `Export again`; or timeline sidebar > `Project` tab > `Film`. |

#### Project Review And Editing Locations

| User asks for | Where to find it |
| --- | --- |
| Project outline or scene list (for a poster, the plan outline and generation status) | Select a project, then open the right scene sidebar > `Schema` tab (`Plan` tab for a poster, `Scenes` tab for a UGC ad). |
| Asset browser | The same right scene sidebar > `Assets` tab. |
| Project-specific settings | The same right scene sidebar > `Settings` tab. |
| Focus a scene or node | Click an item in right scene sidebar > `Schema`, or use a focus action in `Assets`. |
| The script text / script details | `View script` on the `Project` card on the center canvas (read-only). |
| Scene description, character reference, or script text | Center canvas, in the scene's text/detail nodes. |
| Rewrite scene text | Click the scene text node on the center canvas, then choose manual edit or AI rewrite. |
| Delete a scene image or a scene video | The scene image node or the video node on the center canvas. |
| Regenerate audio | Audio node on the center canvas. |
| Mute the narration while previewing a clip | The narration toggle on the video node. |
| Like, dislike, or clear feedback on a video | Scene Video node or final Output node on the center canvas; use the thumbs controls on the video. |
| Fullscreen media viewer | Click an image or video preview in the canvas or asset views. |
| Download an asset | Right scene sidebar > `Assets`, a canvas media node, the Output node, or the fullscreen media viewer. |
| Download final video | Output node on the center canvas, right scene sidebar > `Assets` > final video, or fullscreen media viewer. |
| Share media | Fullscreen media viewer, when sharing is supported by the system. |
| Which voice the narrator uses, or why it changed | The `Narrator` card on the center canvas — name, description, trait chips, and a notice when the service switched to the automatic voice. |
| Change the narrator's voice | Right sidebar > `Settings` > `Narrator` > `Change`, or the `Narrator` card on the center canvas > `Change voice`, then `Change and re-record` (or the narrator's character card > `Edit` > `Voice`; locked for library characters — change those in the library). |
| Edit a project character | Click the character node on the center canvas when the character is editable. |
| Regenerate character visuals or a character's reference image | Character node (card) on the center canvas — `Edit` > `Regenerate image`; or right after adding the character, `Regenerate images + audio`. |
| Keep a character recognizable while rewriting it with AI | Character editor > `AI` tab > `Keep the current look as reference`. |
| Give a character an outfit / wardrobe | The `Outfit` strip on the character card (`Add outfit` / `Edit outfit`), or the `Look` section of the character editor. |
| Add a character to an existing story | `Add character` under the last cast card on the center canvas (or the `Add character` card when there is no cast); tabs `Manual`, `AI`, `Library`. |
| Save a project character to the library | The `Library` button on the character card (needs a generated image). |
| Edit a library (global) character inside a project | Not possible directly: click `Project variant` on its card to get an editable project copy, or edit it in `Character list`. |
| Delete or remove a character from a project | `Delete` on the character card (project characters only), then `Remove character` in the confirmation. The character leaves the script and its scenes; those scenes' visuals are deleted, and the app offers to rewrite their text without them. The narrator cannot be removed. |
| Put a character into a scene / change a scene's cast | The `Cast` strip on the scene card (`Add cast` / `Edit cast`), then `Save cast` — or `Save and write in` to have the AI write the newcomer into the scene text. |
| Assign assets to a scene | The `Assets` strip on the scene card (`Add assets` / `Edit assets`). |
| Write a new character or asset into the scene text | The `New in this scene` card inside the scene's cast or asset picker: keep `Write them into the scene` on, optionally say how they appear, then `Save and write in`. |
| Take a character or asset out of the scene text | Untick it in the scene's cast or asset picker, keep `Take them out of the scene` on, then `Save and rewrite`. After deleting a character or asset, use `Rewrite N scenes` in the `Rewrite without <name>` offer. |
| Project assets / asset base | The `Assets` card right after the project card on the center canvas; also listed as `Project asset` in right sidebar > `Assets`. |
| Upload an image as a project asset | `Upload an image` on the `Assets` card (PNG/JPG, up to 20 MB, 20 assets per project); the service names and describes it from the picture. |
| Create a project asset with AI | `Create from a prompt` (atom icon) on the `Assets` card. |
| Edit, regenerate, place, or delete a project asset | Click its tile on the `Assets` card: `Details`, `Generate` / `Regenerate image`, `Place with AI`, `Delete from project`. |
| Poster prompt, first-frame prompt, or video prompt | Center canvas of the poster project; click the prompt node to open its rewrite modal. |
| Delete a poster image, first frame, or animation | The matching media node on the poster canvas; the button states what the delete takes with it. What it deletes is kept as an earlier version. |
| Edit a UGC scene (line, shot, camera, place, prompt, texts) | Click the scene card on the board (a row in the sidebar's `Scenes` tab only centres the board on it). |
| On-screen texts on a UGC scene, and their font | Scene editor > `Texts` tab (up to 3); the `Font` field opens the font list with search. They are burned in when the video is finished. |
| Hear or re-read a UGC scene's spoken line | The line row on the scene card: play it, or ↻ to read it again. |
| A UGC scene marked `Needs review` | Open the scene, check the `Prompt` tab and save, or click `Looks right`. |
| Add a person, animal, asset, or place to a UGC ad | `Add character` under the characters on the board (`Who` > `Person` or `Animal`); the upload or atom button on the `Assets` card; or the `+` on a group in the sidebar's `Assets` tab. |
| Change one scene of an animated Short | `Adjust` (in words) or `Redo` (from scratch) under the scene's `animation` clip on the canvas. |
| Make two scenes of an animated Short play as one shot, or put a cut back | The join node between them on the canvas > `Seamless` or `Transition`, then `Redo` the later scene. |
| What an animated Short's scenes share (its film assets) | The `Film assets` card in the cast column of the canvas, or the `Film assets` row in the right sidebar's `Schema` tab. |
| See, add or change the photos of an Edit | The `Assets` box on the canvas, between the project and the script; `View all` for every picture. |
| Swap a person's photo in an Edit | Click the picture in the `Assets` box > `Regenerate` (or `Use my own`), then `Update scene N`. |
| A picture of an Edit marked `Not found` | Open it in the `Assets` box: `Get it`, `Made with AI` via `New`, or `Use my own`. |
| Bring back an earlier clip or animation of a scene | The small history pill in the top-left corner of the scene's raw clip > `Earlier versions` > `Use this one`. |
| Earlier versions of a poster / bring back a previous poster | The badge in the top-left corner of the `Poster` node (the `First frame` node for an imported poster) > `Earlier versions` > `Use this one`. |
| Fix a word a UGC clip says wrong, or cut an extra one | The scene's clip node > `Fix pronunciation` in the read-slip strip, or the sound-wave button beside `Regenerate`. |
| Earlier takes of a UGC scene | The badge in the top-left corner of the scene's clip preview > `Earlier takes` > `Use this one`. |
| Where the product stands in a UGC scene | Scene editor > `Location` tab > `Where the product is, and on what`; for a whole place, its asset modal > `Details` > `Where the product stands`. |
| The product's real size in a UGC ad | The plan card in the chat > `Details` (`Real size: …`); change it with a correction in the chat. |
| Start the assistant's conversation over | `Start over` (↺) in the `Edit with AI` window header, then `Delete the chat?` within a few seconds; or `Start over` at the top of a Faceless timeline's `AI` tab. It deletes the conversation on every device. |
| Answer the assistant's question | The buttons on the card under its answer (the action with its price, or `Decline`; an option, or `Something else` to write your own). |
| See the frames the assistant looked at | The small `Scene <n>` card under its answer > click it to see them large. |
| Stop what the assistant is doing | The square `Stop` button in the assistant's message box; it ends the turn, while clips already queued or a Faceless job keep running until you ask it to stop them. |
| The assistant in a Faceless film's timeline | The `AI` tab of the right sidebar, or `Ctrl+K` (`⌘K`). |
| Clear the help chat | `Clear conversation` (bin button) in the `Ask AI` chat header. |
| A Faceless film's script or timeline | Open the project; `Script` / `Timeline` switch at the top. |
| Edit a Faceless paragraph | Open the chapter, click the paragraph, type, click away. |
| Rewrite a Faceless chapter, or change its title, goal or length | `Edit with AI` in the project (desktop and web). |
| Facts a Faceless script doesn't back | The `<n> things to check before this goes out` card at the top of the script. |
| Sources of a Faceless film | Right sidebar > `Sources` tab; or click a `[n]` mark in a paragraph. |
| The Faceless style guide (angle, audience, voice, look) | Right sidebar > `Style` tab. |
| What the research found while the script is written | The `Research` panel at the top of the script; a chapter's own facts under `What the research found`. |
| Change a Faceless film's narrator | Timeline sidebar > `Project` tab > `Narrator`. |
| Faceless timeline / edit the film's shots | A Faceless project > `Script` / `Timeline` switch in the top bar > `Timeline` (computer only). |
| Narrate a Faceless film | Faceless project > `Script` view > guide card > `Voice` step > `Narrate`; or the timeline, with nothing selected > `Narrate the chapter`. |
| Re-record one paragraph, or go back to an earlier take | Timeline > click the paragraph on the `Narration` lane > `Edit` tab > `Again`, or `Earlier takes` > `Use this one`. |
| Plan or produce a Faceless film's pictures | `Script` view > guide card > `Visuals` step > `Plan the visuals` / `Produce the visuals`; or the timeline's top bar > `Produce visuals`. |
| Replace a shot's picture (search, draw, upload) | Timeline > click the shot > `Edit` tab > `Add a picture` / `Change the picture` > `Find`, `Draw with AI`, or `Files`. |
| Camera move on a still picture | Timeline > click the shot > `Edit` tab > `Camera`. |
| Turn a picture into an AI video, or back to still | Timeline > click the shot > `Edit` tab > `Still or moving`. |
| Add an animation to a shot | Timeline > click the shot > `Edit` tab > `Animate`. |
| Change an animation in words | Timeline > click the animation > `Edit` tab > `Improve with AI`. |
| Animation colour or background, or how many animations | Timeline sidebar > `Project` tab > `Animations`. |
| Replan a chapter's pictures, or redo the film's opening | Timeline, nothing selected > `Edit` tab > `Pictures` > `Replan the media` / `Redo the opening`. |
| Transition between two shots | Timeline > the small button on the cut (`Add a transition`), or the shot's `Edit` tab > `Comes in`. |
| Burned-in subtitles on a Faceless film | Timeline sidebar > `Project` tab > `Subtitles` > `In the film`. |
| Layers of a Faceless film (add, hide, lock) | Timeline sidebar > `Project` tab > `Layers`. |
| Music for a Faceless film | Timeline sidebar > `Music` tab > `Choose music` (or `Open the music menu`), or click the `Music` lane. |
| Music for a Short or a UGC ad | The `Music` node on the board, between `Stitch` and `Output` > `Add music` / `Edit music`. Or ask `Edit with AI`. |
| Compose a song with AI | Music editor > `My music` > `Create with AI`. |
| Use your own audio file as music | Music editor > `My music` > `Import`. |
| Rename or delete your songs | Music editor > `My music` > hover a song > `Rename` / `Delete`. |
| TikTok sounds | Music editor > `Library`. |
| A clip's volume, fades, or the part of the song it plays | Music editor > click the clip > the bar above the timeline. |
| A Faceless film's files, filtered by source | Timeline sidebar > `Media` tab. |
| Make or edit a Faceless film's YouTube thumbnail | `Script` view > guide card > `Film` step > `Make thumbnail` / `Edit thumbnail`; or timeline sidebar > `Project` tab > `Thumbnail`. |
| Faceless film's subtitles file, description or chapter marks | The film card > `Subtitles` / `Description`. |
| Publish a Faceless film | The film card > `Publish` (YouTube only). |

#### Global Settings Locations

| User asks for | Where to find it |
| --- | --- |
| App version, check for updates, or the help/contact link | `Settings > General`. |
| Account information | `Settings > General`, or the user/profile area in the left sidebar. |
| Replay the introduction tour | `Settings > General`, the `Introduction tour` row, `Replay`. |
| Free-trial status or billing date | `Settings > General` (the `Free trial · bills <date>` badge) or `Settings > Usage`. |
| Credit usage and usage timeline | `Settings > Usage`. |
| Cloud video generation history across all projects, or the settled price for a completed cloud render | `Settings > Usage`, then `Load latest generation jobs`; the price appears on the completed job when billing has settled. |
| Daily credits amount for a plan | The `+N credits every day` row on each plan card in the plans modal. |
| Storage used, limit, or available space | `Settings > Storage`. |
| Desktop or browser notification preferences, or a test notification | `Settings > Notifications` (`Send test notification`). Emails are not set there; see the emails row. |
| Turn the notification sound (chime) on or off | `Settings > Notifications`, `While the Studio is open` › `Sound`. |
| Desktop alerts for news from other devices | `Settings > Notifications > Project finished`. |
| Connect or disconnect a social account (TikTok, Instagram, YouTube) | `Settings > Social Accounts`. |
| Reconnect an account marked `Access expired — reconnect` | `Settings > Social Accounts`, then select the amber refresh/reconnect icon on that account, or `Reconnect` on the account in the Publish dialog. |
| Vast.ai key, API key, or Vast.ai balance | `Settings > API Keys`. |
| GPU rental disk space, max price, or reliability filters | `Settings > GPU Config` (or the gear in the rental modal's header). Default max price $5 an hour. |
| GPU family for a rental | Left sidebar > `Generation assets` > `Create instance`, then choose a GPU profile. |
| Default render quality (`Lite` / `Pro`) | `Settings > Model Config > Advanced`. |
| Social media caption instructions / guidance for AI publish captions | `Settings > Model Config`. |
| Local runtime download folder | `Settings > Model Config`; stop the local runtime before changing it. |
| Default speech pace, SFX volume, automatic voice accent (Spanish / English), or default narrator voices | `Settings > Audio Config`. |
| Default voice timing, transition duration, or captions | `Settings > Video Config`. |
| Clone my own voice / rename or delete my voices | `Settings > Voices`, or the `Clone` link on the `My voices` tab of any voice picker. |
| Browse the voice library / save (bookmark) a library voice | `Browse thousands more voices` at the foot of any voice picker, or `Settings > Voices > Saved library voices > Explore`; bookmark a row with `Save voice`. |
| Remove a saved library voice | `Settings > Voices > Saved library voices`, the remove button on its row, or `Remove from saved voices` in the `Voice library`. |
| How many voices my plan keeps | `Settings > Voices` — the `N/M` badge beside the heading (Standard 5, Pro 10, Max 20). |
| Create, edit, group, or delete skills | `Settings > Skills` (`New skill`, `New section`). |
| The model that listens to Faceless archive films | `Settings > Audio Config > Archive films` (desktop app only). |
| Test that notifications work | `Settings > Notifications > Send test notification`. |
| Credits held by running generations | `Settings > Usage`, the `Locked` figure under the credit meter (shown only while something is running). |
| Credits held by running generations (`Locked`) | `Settings > Usage`, beside `Used` and `Remaining`, while a generation runs. |
| Stop offer emails / unsubscribe | The `Unsubscribe from offers` link at the bottom of the free-trial email. There is no email switch in Settings. |
| Which emails Aificient sends | "Emails From Aificient" under Global Settings; `Settings > Notifications` covers on-screen alerts only. |
| Listening model for archive films (desktop) | `Settings > Audio Config > Archive films` (`Small · 190 MB` or `Turbo · 570 MB`). |
| Notices when a Faceless step finishes | `Settings > Notifications > Project finished`. |

### AIFICIENT IOS APP: Where Things Are

In the iOS app the stable places are the **side menu** (the three-bar button at the top-left, or a swipe in from the left edge; a sidebar that stays open on an iPad or an opened-out iPhone Duo), **Create** (where the app opens), the **project page** with its tabs, and **Settings** (your initials at the foot of the side menu).

#### Main Navigation Locations

| User asks for | Where to find it |
| --- | --- |
| The menu / how to move around | The three-bar button at the top-left of every main screen, or a swipe in from the left edge. On an iPad or an opened-out iPhone Duo the menu is a sidebar (`Hide menu` / `Show menu`). There is no tab bar. |
| Projects | Side menu, in sections: `Pinned` (when you pinned any), `Shorts`, `Posters`, `UGC ads`, `Faceless` (when you have Faceless films). Tap a section head to fold it; `Load more` at its foot. |
| Search projects | The round search button at the top of the side menu (`Projects`), with the chips `All`, `Shorts`, `Posters`, `UGC`, `Faceless`. |
| Rename, delete, or pin a project | Long-press it in the side menu: `Pin to top` / `Unpin`, `Rename`, `Delete`. Or the project's `Settings` tab > `Project` card (`Rename`, `Delete project`). |
| Create a project or start a new idea | Side menu > `New project`, which opens Create with a clean chat. On Create, the round `New chat` button beside the capsule at the top-right empties the chat (it does not ask first). |
| Reopen or delete a creation chat | Create, the clock in the capsule at the top-right (`History`); long-press a chat for `Delete`. |
| The reusable-character library | Side menu > `Characters`. |
| Cloud renders, queue and render history | Side menu > `Generations` (it shows `N rendering` or `N waiting` while something is in the cloud). |
| Notifications list | The bell at the top-right of `Generations`, `Characters`, Settings and every project; on Create, in the middle of the round capsule at the top-right. |
| `Edit with AI` / the in-project assistant | The glass capsule with the atom in a project's **top bar, at the right** (Shorts, posters and UGC ads; not Faceless films, not on scene pages). |
| `Ask AI`, help chat, or Support Assistant | Side menu > `Support`, or the atom at the top-right of `Generations` and Settings. |
| Skills | Switch them on with the puzzle-piece button in Create's text box or at the bottom-left of `Edit with AI`'s box; create and edit them in `Settings > Skills` (or `Manage skills` in the picker). |
| Global Settings | Your initials at the foot of the side menu. |
| Sign out | Settings > `About` > `Sign out` (in red). |
| GPU/runtime manager, rented GPUs, runtime logs | Not in the iOS app: everything renders on Aificient Cloud. `Settings > Desktop app` has information pages only. Use the AIFICIENT DESKTOP app on Windows or macOS. |

#### Creation Home Screen Locations

| User asks for | Where to find it |
| --- | --- |
| Choose Shorts, Poster, UGC or Character | The mode picker above the text box on Create. It locks once a chat has started; tap `New chat` to change mode. |
| Video, 3D Animation or Edit format | The format button in the Shorts text box (only where the service offers animated Shorts); it opens the `Format` sheet. |
| Visual style, animation look, or edit look | The bubble right of the mode picker: `Visual style` for a Video Short, `Animation style` for 3D Animation, `Edit look` for an Edit. |
| Attach images, a poster, or product photos | The `+` button in the text box (`Photo Library`, `Files`; in UGC also `Product URL…`). |
| Language or web search | The gear in the text box (`Settings`): `Narration` language and, where offered, `Web search`. |
| Video length | The length dial in the text box (`Target duration`). |
| Pin characters | The characters button in the text box (`Pin characters`; not in 3D Animation or Edit). |
| Poster from my own poster or from zero | The `My poster` / `From zero` switch right of the mode picker in Poster mode. |
| Poster style | The palette button in Poster mode's text box (`From zero` only). |
| Crazy hook | The `Crazy hook` switch right of the mode picker in UGC mode, or the gear's `Format` group. |
| An ad's angle, camera, hook idea, speech or language | The gear in UGC mode's text box (`Settings`). |
| An ad's voice | The voice button in UGC mode's text box (`Ad voice`). |
| A character's sex or voice | The `Sex` and voice buttons in Character mode's text box. |
| Ideas | Ask for ideas in a Shorts chat: five cards with `Write this story`. |
| Examples | `See examples` under the hero on an iPhone; always open on the right on an iPad or an opened-out iPhone Duo. |
| The mode's guide | The bulb in the capsule at the top-right of Create. |
| Render settings before the first render | The plan card's button (`Create short`, `Create poster`, or `Generate` for an ad) opens `Render settings` or `Video settings`. |

#### Render And Generation Locations

| User asks for | Where to find it |
| --- | --- |
| Start or continue generating | The next-step button on the project page (`Generate images & voices`, `Render the video`, `Animate N scenes`, `Generate the video`, `Finish the video`, `Join the final video`). There is no `Resume Generation`. |
| Make everything in one go | `Or make everything, up to the final video` under a Short's next-step button. |
| Storyboards only (UGC) | `Generate storyboard only` under an ad's next-step button, or the `Video settings` row before the first render. |
| Stop a generation | `Stop` on the project's run card (`Stop generating?`). |
| See progress | The run card on the project page; the Live Activity on the Lock Screen and in the Dynamic Island; the project's ring in the side menu. |
| The project's render queue | Tap the `Aificient Cloud` card (or the line under the run card's route) on the project page: `Render queue`, with `Remove` and `Remove queued`. |
| Every cloud render of the account | Side menu > `Generations` (`Up next`, with `×` to remove a waiting clip). |
| A clip's place in line | `In line · N` on the scene card and in the scene's `Clip` step. |
| Another device is generating | The run card reads `Generating from <device>` or `Rendering on <device>`; stop it on that device. |
| Quality, resolution, captions of a project | The project's `Settings` tab (`Video` / `Animation` / `Edit`, `Captions`), then `Apply changes` in the bar at the foot. |
| Default quality, timing and captions for new Shorts | `Settings > Video`. |
| Notification switches | `Settings > Notifications` (`Video ready`, `Project finished`, `Send test notification`). Other alerts are silenced in the iPhone's own Settings. |

#### Project Review And Editing Locations

| User asks for | Where to find it |
| --- | --- |
| Watch the final video | The top of the project page, once it is joined. |
| Save or share the final video | The share button in the project's top bar (once the video exists). |
| Publish to TikTok, Instagram or YouTube | The `Publish` pill under the finished video (a poster: under the animation). |
| A project's posts | `Posts` at the top-right of the Publish sheet. |
| A Short's scenes | The `Scenes` tab; tap a card to open the scene's page. |
| Add, move or delete a scene | Long-press a scene card (or the `…` menu on the scene's page); `Add scene` at the end of the list. Not in a 3D animated Short. |
| Redraw, re-record or re-render one scene | The scene's page > `Summary` > `Redo` on `Image`, `Voice` or `Clip`, or the redo button on the stage. |
| A scene's script, description, cast or assets | The scene's page > `Settings` folds > `Edit` / `Add`. |
| Earlier versions of a scene | The history badge at the top-left of the scene's stage (`Previous versions`; `Previous takes` in an ad). |
| Rate a clip | `How is this clip?` under the clip on the scene's page. |
| Change a transition | Tap the transition row between two scene cards (or `Change` in the scene's `Transition` fold); long-press it for `Use the project's crossfade`. |
| Narrator voice | The `Cast` tab > `Change voice` (Short); the `Settings` tab > `Narrator` > `Change voice` (3D or Edit Short); the `Cast` tab > `Voice` card (UGC ad). |
| Characters and assets of a project | The `Cast` and `Assets` tabs (an animated Short: `Kit` and `Assets`). |
| Adjust, redo or change a 3D animated scene | The scene's page > `Summary` > `Adjust` / `Redo`; `Settings` tab > `Animation` > `Change the whole film`. |
| Title font of an animated Short | `Settings` tab > `Animation` > `Title font`. |
| Captions and caption font | The project's `Settings` tab > `Captions` card > `Font`. |
| Music | The project's `Music` tab (Shorts and UGC ads, once the video is joined). |
| A poster's prompts, stills and video settings | The poster's `Stills` and `Settings` (`Prompts`, `Video settings`, `References`). |
| Fix a mispronounced word in an ad | The scene's picture > the waveform button (`Fix pronunciation`). |
| Trim an ad's clip | The scene's picture > the scissors (`Trim clip`). |
| An ad's on-screen texts | The scene's page > `Texts` fold. |
| Speech pace of an ad | `Settings` tab > `Voice` card > `Speech pace`. |
| Rename or delete the project | `Settings` tab > `Project` card, or long-press it in the side menu. |
| Change a Faceless film | Not in the iOS app: open it in AIFICIENT DESKTOP. The phone plays, shares and publishes it. |

#### Global Settings Locations

| User asks for | Where to find it |
| --- | --- |
| Plan, renewal date, `Manage subscription`, `Restore` | Settings > `General` (the plan card), or Settings > `Usage`. |
| See or change plans | The plan badge beside your name in Settings, `Need more credits?`, or any `See plans` button. |
| Cancel or change an App Store plan | `Manage subscription` on the plan card in Settings > `General` or `Usage`, or on your plan in the plans screen. |
| A plan bought on the web | Change, cancel or fix it in AIFICIENT DESKTOP (`Manage billing`); the phone shows it but never charges it. |
| Failed App Store renewal | `Fix` on the red notice over the plan card, or `Fix payment in App Store` in the plans screen. |
| Claim today's free credits | The main button at the foot of the side menu (`Claim N free credits`), `Today's free credits` > `Claim` at the top of Settings, or the daily card. |
| Credits used and history | Settings > `Usage` (`Usage over time`, `Breakdown`, `Render history`). |
| Storage | Settings > `Storage`. |
| Narration pace, SFX volume, default voices, accent | Settings > `Audio`. |
| Clone or manage your own voices | Settings > `Voices` (`New voice`). |
| Skills | Settings > `Skills`. |
| Default render quality, timing, captions | Settings > `Video`. |
| Social accounts | Settings > `Social accounts` (in `Sharing`). |
| Notifications | Settings > `Notifications` (in `Sharing`). |
| AI data sharing (the consent) | Settings > `General` > `AI data sharing`. |
| Replay the introduction tour | Settings > `General` > `Replay the introduction`. |
| Version of the app | Settings > `General`, at the top. |
| Font licences | Settings > `About` > `Font licences`. |
| Contact support, terms, privacy | Settings > `About`. |
| Delete your account | Settings > `General` > `Delete account`. |
| API keys, GPU config, Vast.ai | Information pages under Settings > `Desktop app`; the settings themselves are in the AIFICIENT DESKTOP app. |

## 33. Support Assistant (Ask AI)

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. The iOS sheet is under "AIFICIENT IOS APP: Support Assistant".

The Support Assistant is a help chat that answers questions about using Aificient Studio. Its answers are based on this user guide. It explains; it never changes anything.

**Where:** the `Ask AI` button (atom icon) at the top-right of the window. It sits just left of the notifications bell, and in the desktop app the minimize, maximize, and close controls follow; in a phone browser it is an icon-only button and the chat opens as a bottom sheet.

### Opening and Closing

- Open it with `Ask AI`. The chat is closed by default. Its header reads `Support Assistant` and `Ask about Aificient Studio`.
- Close it with the close button (`Close (Esc)`), by pressing `Esc`, or by clicking `Ask AI` again. In a phone browser, you can also tap outside the sheet.
- Closing keeps your conversation, and a question still being answered keeps going: the answer is waiting when you reopen. Quitting the app or reloading the web page clears it.
- `Clear conversation` (the bin button in the header, shown once there are messages) starts over.

### Asking a Question

1. Type your question in `Ask a question…`.
2. Press `Enter` to send, or `Shift+Enter` to add a new line (the hint reads `Enter to send · Shift+Enter for newline`).
3. Wait a few seconds while the assistant prepares an answer.
4. Read the answer, then ask follow-up questions if needed. It takes the last 10 messages of the conversation into account.

Limits and behaviour:

- A message can be up to 4000 characters. A counter (`<n>/4000`) shows as soon as you type; it turns amber near the limit and red over it.
- The send button is disabled while an answer is being generated.
- When the chat is empty it shows `How can we help?`, `Ask anything about using Aificient Studio — projects, scenes, characters, and rendering.`, and three suggested questions: `How do I rename a project?`, `How do I create a character?`, and `How do I render a final video?`. Click one to ask it right away.
- It answers in the language of each question, whatever language the conversation used before.

> **Cost:** Each answer uses a very small amount of your credits.

### What It Can Help With

- How features work, such as creating projects, characters, scenes, and videos.
- Where to find settings and controls.
- Steps for common workflows.
- Render settings, GPU options, credits and plans, and asset editing.
- What you could make with the app for your business, job, or audience: it suggests two to four concrete projects and where to start. It never promises results such as sales, views, or followers.

A question that is not about Aificient Studio gets a short reply saying it can help with Aificient Studio questions.

> **Note:** The assistant explains how to use the app. It does not change your project, start generation, or perform actions for you. To have the AI change the open project, use `Edit with AI` (see "Edit with AI").

### If the Assistant Cannot Answer

- When this guide does not cover your question, it replies `I don't have the answer in the guide. I've sent the conversation to the team to improve future answers.` (in your language), and the conversation goes to the team so the guide can be improved.
- If a request fails, the chat shows an inline message, with `Try again` when resending can help. Your question is kept so you can resend it.

#### Messages You May See

| Message | What it means |
| --- | --- |
| `Your session expired. Sign in again to continue.` | Sign in again and reopen the chat. |
| `That message is too long. Please shorten it and try again.` | The question is over 4000 characters. |
| `Please type a question first.` | The message was empty. |
| `Help chat is temporarily unavailable. Please try again in a little while.` | The help chat is down for a moment. Wait and try again. |
| `Couldn't reach support. Check your connection and try again.` | Your network connection is down. |
| `I couldn't answer that just now. Please try again.` | The answer failed. Use `Try again`. |
| `Something went wrong sending that. Please try again.` or `Something went wrong. Please try again.` | Any other failure. Use `Try again`. |

### On the Website

The FAQ on aificient.io has an `Ask anything` box (`Ask your own question`) answered by the same assistant from this guide, with no account needed. Its note reads `Answers come from our user guide and can be wrong.` Asking many questions in a short time there shows `You've asked a lot in a short time. Try again in a few minutes.`

### AIFICIENT IOS APP: Support Assistant

`Support` in the menu opens the Support Assistant as a sheet. So does the atom at the top-right of `Generations` and Settings.

- **Header:** eyebrow `Ask AI`, title `Support Assistant`, subtitle `Ask anything about Aificient` (`Looking it up…` while it answers), and `Clear` to empty the chat.
- **Empty chat:** `How can we help?` / `Ask anything about using Aificient — projects, scenes, characters and rendering.` and three suggestions: `How do I rename a project?`, `How do I create a character?`, `How do I render a final video?`
- **Box:** placeholder `Ask a question…`, the foot line `Grounded in the Aificient docs`, and a counter (`n/4000`) near the limit.

A failed answer shows one of these lines with `Try again`:

| Message | What to do |
| --- | --- |
| `Your session expired. Sign in again to continue.` | Sign in again. |
| `That message is too long. Please shorten it and try again.` | Up to 4000 characters. |
| `Please type a question first.` | The box was empty. |
| `Help chat is unavailable right now. Please try again in a little while.` | The service is down; try later. |
| `Couldn't reach support. Check your connection and try again.` | Check the connection. |
| `Something went wrong. Please try again.` / `Something went wrong sending that. Please try again.` / `I couldn't answer that just now. Please try again.` | Tap `Try again`. |


## 34. Frequently Asked Questions

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. An answer applies to both apps unless it names one.

The questions people ask most on aificient.io, answered. Prices and credit figures are those of December 2026: the pricing page (aificient.io/pricing) always has the current ones, and the app shows the exact cost before each step.

### About Aificient Studio

#### What is Aificient Studio?

An AI video studio that brings the creative sides of making content together in one place. You describe what you need and it turns it into finished content: a shorts video, a UGC ad, an animated poster or a long faceless video, with the script, pictures and voice it needs, and captions if you want them. It runs in your browser, as a desktop app for Windows and macOS, and on iPhone.

#### What can I make?

- **Shorts** (aificient.io/ai-shorts-generator): narrated videos from 15 seconds to 3 minutes, as AI video in 12 visual styles or as a 3D animation.
- **UGC ads** (aificient.io/ai-ugc-ad-generator): creator-style ads of 15 to 60 seconds for a product or a service, or 10 to 30 seconds with an impossible hook (`Crazy hook`).
- **Animated posters** (aificient.io/ai-poster-generator): 5 to 15 seconds of motion, from your own poster or from one designed from scratch.
- **Faceless films** (aificient.io/faceless-video-generator): documentaries and stories of 10 to 45 minutes for YouTube.

#### Who is behind Aificient Studio?

Concord Software SLU, an independent software company founded in 2022, self-funded and run by its founder, Sabino Quirós García.

#### Where are you based?

In Santander, on the Cantabrian coast of Spain. The address is Avenida Cantabria 15, 39012 Santander, Spain.

#### Who owns what I create?

You do. The scripts, scenes, characters, voices and videos you generate belong to you, and you are responsible for them, as the Terms (aificient.io/terms) state. If you use photos of people to create characters, they must be yours or of someone who has given you permission to use their likeness.

#### How can I try it?

Open app.aificient.io in your browser, or download the desktop app (aificient.io/download) for Windows or macOS. New accounts usually get free credits to try it (see "Can I try it for free?").

#### Which devices does it run on?

In your browser at app.aificient.io and as a desktop app for Windows and macOS (together, AIFICIENT DESKTOP), and in the AIFICIENT IOS APP for iPhone and iPad (iOS 17 or later, from the App Store), with the same account on all of them.

#### Can I use Aificient Studio on a phone or a tablet?

Yes, in two ways.

- **The iOS app** (iPhone and iPad, from the App Store) makes Shorts, posters, UGC ads and characters, adds music, edits with AI and publishes. Everything renders in Aificient Cloud. Faceless films are made on a computer; the app plays, shares and publishes them.
- **The web app in a phone's or tablet's browser** (the phone browser layout of AIFICIENT DESKTOP). There too everything renders in Aificient Cloud. You can read, listen to and watch a Faceless film, but you edit it on a computer.

Rendering on your own GPU and renting one are only in the desktop app for Windows or macOS.

#### Which languages can I create in?

Narration and captions come in 15 languages: English, Spanish, Portuguese, French, German, Italian, Dutch, Polish, Russian, Turkish, Arabic, Hindi, Indonesian, Japanese and Korean. If you don't choose, Aificient detects the language of your idea. The app's interface is in English.

#### What does a link to the web app look like when I share it?

Its preview reads `Aificient Studio - turn one idea into a finished video` with `Write one line and get a finished short video, with voice and captions, ready to post on social media.`, over a picture of the Aificient Studio logo above desert dunes at dusk.

#### I'm a journalist. Where can I find information?

The press kit (aificient.io/press) has facts, texts and logos for writing about Aificient Studio.

#### How can I contact you?

Write to info@aificient.io or use the contact page (aificient.io/contact).

#### How do I know when a video finished on another device?

The bell lists it, wherever it ran: your computer, the web app, the iOS app, or Aificient Cloud. In AIFICIENT DESKTOP the bell is at the top-right of the window; in the AIFICIENT IOS APP it is the last button at the top-right of each screen (see "The Bell (Notifications)"). With the app in the background you get a desktop or browser alert, and the iOS app gets a notification of its own.

### Plans, Credits, and Billing

#### What is a credit?

Credits are what the app spends to write, draw, voice and render your videos. Each plan comes with credits every month, plus a few you can claim each day (see "Daily Credits"), and the app shows what each step costs before you start it.

#### How much does it cost?

There are three plans, billed monthly: **Standard** at €14.99 with 90 credits, **Pro** at €39.99 with 270 credits, and **Max** at €89.99 with 675 credits, plus 1, 2 or 4 credits to claim each day. Each format uses a known number of credits, for example:

| What | About |
| --- | --- |
| A 30-second short, `Lite` 720p | 10 credits |
| A 15-second UGC ad, `Lite` 720p | 19 credits |
| An 8-second animated poster, `Lite` 720p | 3 credits (4 when the poster is designed from zero) |

These are estimates with the models the app uses today. The app shows the exact cost before each step, and the pricing page (aificient.io/pricing) has the current prices.

#### Can I try it for free?

Yes. New accounts usually get a few free credits when they sign up: enough to try the app, not to finish a whole video or ad. Not every account receives them (see "Welcome Credits"). Videos made only with those credits carry a small watermark. You can also start a free trial of Standard, with its own credits and no watermark.

#### Do the videos carry a watermark?

Not on any plan or during the free trial. Only videos made with nothing but the free sign-up credits carry a small one.

#### How does the free trial work?

It's one per account, for accounts that haven't had a paid plan before. On the web and in the desktop app it needs a regular payment card, not a prepaid one or one already used for another trial. Its credits arrive straight away, and Standard is charged when the trial ends unless you cancel before. On iPhone, Apple runs the trial.

#### Do unused credits carry over?

No. Your plan's credits, and the daily ones you claim, are valid for the current billing period and expire when it ends.

#### What if a render fails?

If a render fails or you cancel it, the credits reserved for it come back to you.

#### Can I cancel anytime?

Yes, from the app (`Manage billing`). Your plan stays active until the end of the period you've paid for and then doesn't renew. If you bought it on iPhone, cancel it in your Apple Account settings.

#### What happens if my card is declined at renewal?

Your plan pauses until the renewal is paid. The plans modal and `Settings > Usage` say `Renewal payment failed`, with `Retry payment` (up to 3 tries a day) and a button to update the card; the plan comes back as soon as a payment goes through. A plan bought on iPhone is retried by Apple; use `Fix in App Store`.

#### How do I pay?

On the web and in the desktop app, by card through Stripe, in euros, with taxes shown before you pay. On iPhone, plans are sold and billed by Apple at the App Store price for your country, and their monthly credits can differ.

#### Do you have plans for companies?

Yes. If your company needs more than Max, Aificient agrees a custom plan with you: a monthly price with the credits, storage and cloned voices you need. You pay for it on the web, through a link Aificient sends you, and it renews and cancels like any other plan (see "Custom Plans"). Write to info@aificient.io or use the contact page to set one up.

#### Can I get a refund?

The Terms don't take away the refund or withdrawal rights you have under your country's consumer law. Refunds for App Store purchases are decided by Apple.

#### Do I need a plan to render on my own GPU?

Rendering on your own GPU (a Windows PC with a 24 GB NVIDIA card and 24 GB of RAM) uses no credits for the clips; the script, pictures and voice still do. Once your free credits and trial are used up you still need an active plan, as for everything else.

### Shorts

#### What is an AI shorts generator?

A tool that turns a written idea into a short narrated video. Aificient Studio writes the script, makes every scene, narrates it, adds captions if you want them and cuts the video together.

#### How long can a short be?

Any length from 15 seconds to 3 minutes, in 5-second steps, vertical 9:16 for TikTok, Reels and Shorts or horizontal 16:9.

#### Does every scene really move?

Yes. As a video, every scene is an AI picture set in motion, in the style you pick. As a 3D animation, every scene is a 3D or 2D animation timed to the narration. As an edit, every scene is a fast cut of real photos and giant words, timed to the narration.

#### Video, 3D animation or edit: what is the difference?

As a video, every scene is an AI picture set in motion, in one of 12 art styles and with your characters. As a 3D animation, every scene is a 3D or 2D animation timed to the narration, with no characters from your library and always in 1080p. As an edit, every scene cuts together real photos of who and what the story is about, with giant words and captions that are part of the picture. You choose before the script is written, and you can't change it afterwards (see "Choosing a Format: Video, 3D Animation or Edit").

#### Can I keep the same character in every video?

Yes. Create it once, from a description and, if you like, a photo you have the right to use, and cast it in any video. It keeps its face from the first scene to the last, so you don't describe it again in every scene. A 3D animation is the exception: it has no characters from your library. An edit is the other exception: its people are real photos, found for each film.

#### Can an edit make up a photo of somebody?

No. Real people are never made or altered with AI. If no usable photo of a person is found, the edit goes without them, and you can bring your own photo from the `Assets` box. Only things and places nobody photographed can be made by the image model.

#### Do I need a long video to start?

No. A sentence with the idea is enough. You can also attach pictures of a product, an outfit, a place or a prop, and the script brings them into the scenes.

#### Who narrates the video?

A voice you pick from a library of thousands, by language, accent and gender, in any of 15 languages. Or clone your own voice and narrate your shorts yourself.

#### Can I add music to a short?

Yes. Once the video is stitched, open the `Music` node on the board and lay songs on the parts that should have music. Compose an instrumental song made for your video with AI (0.7 credits), import your own file, or save a sound from TikTok's catalogue. The music is mixed under the narration in seconds; you can change or remove it at any time.

#### Is the AI music sung?

No. Every song Aificient composes is instrumental, so it never competes with the voices.

#### Can I narrate it in my own voice?

Yes. Clone your voice from a short recording of clean speech (the app tells you how long, and may ask you to read a consent sentence) and pick it as the narrator. How many voices you can clone depends on your plan: 5 on Standard, 10 on Pro and 20 on Max. A cloned voice can narrate shorts and UGC ads, but not a faceless film.

#### Can it make a video about something from this week?

Yes. With web search on `Auto`, Aificient Studio looks the subject up when the video can't be right without it (the news, something recent, a figure that has to be today's), and the plan lists the pages it read (see "Web Search (Shorts)").

#### How much does a short cost?

A 30-second video in `Lite` at 720p uses about 10 credits. The pricing page (aificient.io/pricing) has the rest of the sums.

#### Do I need a powerful computer?

No. Everything can be made in the cloud. With a Windows PC and a 24 GB NVIDIA card you can also render the Video format on your own machine, with no per-clip cost. A 3D animation is always made in the cloud.

#### Can I post them to TikTok, Instagram and YouTube?

Yes. They are yours: publish and schedule them from the app, or download the MP4. Instagram asks for a professional account. If a video looks real, label it as AI-made where the network asks for it.

### UGC Ads

#### What is a UGC ad?

An ad with the look of the videos creators post: someone talking to camera, trying a product or showing a service. UGC stands for user-generated content.

#### Can I make ads for a service, not a product?

Yes. Describe the gym, the course, the salon or the event, and the ad is planned around the place and the experience instead of a product in someone's hand.

#### Can I start from my product's page?

Yes. Paste its link and its name, price, key points and photos come in from it, and you can correct any of them. If a shop doesn't let its page be read, describe the product and add up to 6 photos of it or of your shop.

#### Do I need product photos?

No, but they help. Paste the product's page and its photos are read, upload up to 6 of your own, or let Aificient Studio generate them.

#### Can I see the ad before paying for the video?

Yes. Each scene can be sketched first as a four-panel storyboard, and you can make only the storyboards: about 0.6 credits a scene, plus the pictures and voice lines the ad still needs. Change what you want in the scene, then render the scenes you approved. The app shows what the storyboards and each render cost before you start them.

#### Can the creator be me, or someone I choose?

Yes. A creator can come from your library, from a photo of yours or of someone who has given you permission to use their likeness, or be invented for the ad. Up to two in one ad. Characters come with every plan. A creator invented inside one ad stays in that ad: to reuse a creator, design it once in Character mode and pin it in every ad after.

#### Which languages do the creators speak?

15: English, Spanish, Portuguese, French, German, Italian, Dutch, Polish, Russian, Turkish, Arabic, Hindi, Indonesian, Japanese and Korean. Each ad is made in one language, chosen before its plan is written.

#### How long is an ad?

15 to 60 seconds, in 5-second steps, in 1 to 10 scenes. With `Crazy hook`, 10 to 30 seconds, also in 5-second steps.

#### How long is a crazy hook's opening?

Four to five seconds, never longer: the build-up, the impact, the product landing in view, and a last-second kicker. You can still set any scene length by hand in the scene editor.

#### Can I add music to my ad?

Yes. After the stitch, the `Music` node opens an editor where you lay songs on the ad: composed with AI from the ad itself (0.7 credits), your own file, or a TikTok sound. The music sits under the creators' voices, and in a silent ad it carries the video.

#### Can my ad's captions look like a creator's?

Yes. In the ad's `Settings` tab, under `Captions` › `Style`, pick a template: `Editorial`, `Bold stack`, `Pop chaos` or `Signature`. Each one mixes fonts and sizes around one key word of each phrase, and hits harder in the ad's first seconds. You can keep some scenes classic. Templates write English, Spanish, Dutch, French, German, Indonesian, Italian, Polish, Portuguese and Turkish.

#### How much does an ad cost?

A 15-second ad in `Lite` at 720p uses about 19 credits. The pricing page (aificient.io/pricing) has the rest of the sums.

#### Can I post my ads to TikTok, Instagram and YouTube?

Yes. Publish each ad from the app on your connected accounts, now or at the day and time you pick, or download the MP4 for your ad account. Instagram asks for a professional account.

#### Can I run the ads on Meta, TikTok and Google?

Yes. The ad is yours: download it and upload it to your ad account. Check each platform's rules on AI-made ads and label it as they ask. An AI creator can present your product, but should not pose as a real customer.

### Animated Posters

#### Can I animate a poster I already have?

Yes. Upload it as a JPG or PNG and Aificient Studio animates it. Its shape has to be close to one of the five formats: 9:16, 3:4, 1:1, 4:3 or 16:9.

#### And if I don't have a poster?

Describe what you need and Aificient Studio designs the poster first and animates it after. You can stop at the image if that is all you want.

#### How long is an animated poster?

You pick 5 to 15 seconds, in whole seconds; 8 by default. You can still shorten it in the video settings; on Aificient Cloud the shortest clip is 4 seconds.

#### Does it have sound?

Yes. The clip comes with its own sound. If you want music, ask for it in the chat.

#### Does my poster's text stay as it is?

The clip ends on your finished poster. With small type, ask for the background to move and the letters to stay still.

#### Can I put characters on the poster?

Yes, when you design from zero. You can add up to five reference images, and up to three of them can be characters from your library.

#### How much does a poster cost?

An 8-second poster at `Lite` 720p starts at about 3 credits. The pricing page (aificient.io/pricing) has the rest of the sums.

#### Can I use it on a screen in my shop?

Yes. The video is yours: download it and use it on social media, on your website or on screens.

### Faceless Films

#### What is a faceless video?

A video with nobody on camera: a narrator's voice over pictures, footage and animations. Many documentary and storytelling channels on YouTube are made this way.

#### How long can a film be?

From 10 to 45 minutes, horizontal 16:9 at 1080p, in 3 to 14 chapters.

#### Documentary or story: what is the difference?

A documentary is researched on the web chapter by chapter and shown with real photos and footage. A story is told with more pace, drawn in the art style you pick, and only looks up what it has to get right.

#### Where do the photos and footage come from?

From open archives such as Wikimedia Commons and NASA, stock libraries such as Pexels and Pixabay, and the pages the script cites. Each one keeps its source, its licence and its credit, which go into the film and its description. Media of every licence may be used, so check the licence of anything you publish.

#### Which languages and voices can narrate it?

15 languages and thousands of voices with their accents, one narrator per film. A cloned voice can't narrate a faceless film yet.

#### Can I use my own music?

Yes. Upload your own track, up to 15 minutes and 150 MB, pick one from the Creative Commons library, or compose one with AI for each chapter (0.7 credits a chapter, up to 3 minutes and looped under a longer chapter).

#### Can I change things once it is made?

Yes. Rewrite any paragraph of the script, change a picture, its camera move or the music in the timeline, or ask the assistant to do it. Editing works on a computer.

#### Can I earn money with these videos on YouTube?

What you make is yours to publish. Whether a channel earns money depends on YouTube's own rules, which reward original work and ask for realistic AI-made content to be labelled, so give each film your own angle and check the YouTube Partner Program policies.

### Edit with AI

#### Is my Edit with AI conversation saved?

Yes. Each project keeps its conversation in your account, saved each time the assistant answers. It is the same in the desktop app, the web app, and the iOS app, and it survives quitting the app. `Start over` deletes it on every device; deleting the project deletes it too.

#### Can Edit with AI see my video?

In a Short or a UGC ad, yes. When you say a scene looks wrong, or ask it to improve or fix one, it looks at up to 16 frames of the scene's clip (or its picture or storyboard if there is no clip yet) and tells you what it sees. Looking uses no media credits. In a poster it sees the poster and the first frame. It cannot read pictures you paste into its message box.

#### Does the assistant still ask before spending credits?

Yes. Before rendering video, regenerating media for more than three scenes, deleting finished clips, or spending more than about 5 credits at once, it shows a card with the price on its button. Nothing runs until you click it.

#### Can the assistant use any photo in a Faceless film?

Yes. Results from the photo and video libraries can be placed in a shot whatever their licence, for free, and each item is credited in the film.

### The Desktop App and Your Own GPU

#### Is the download free?

Yes. The desktop app is free to download, and new accounts usually get free credits when they sign up. To keep creating you need a plan, also when you render on your own GPU; prices are on the pricing page (aificient.io/pricing).

#### What's the difference between the desktop app and the web?

It's the same studio with the same account, so your projects, characters, voices and credits come with you. On the web there's nothing to install and everything renders on Aificient Cloud. The desktop app can also render on your own GPU or on one you rent, and joins the final video on your computer instead of in the cloud.

#### What do I need to install it?

On Windows, the 64-bit installer (.exe); on macOS, the disk image (.dmg). Without a GPU of your own everything renders in the cloud, so you don't need a graphics card to use it.

#### Is the installer safe?

Yes. The Windows installer is signed by Concord Software SLU, the company behind Aificient Studio, and the Mac app is signed by Concord Software SLU and notarized by Apple.

#### How do updates work?

The app looks for a new version when it opens and every 15 minutes, and updating keeps you signed in (see "Updates"). The download page always fetches the latest version.

#### Is there an iPhone app?

Yes: the AIFICIENT IOS APP, on the App Store, for iPhone and iPad with iOS 17 or later, with the same account as on your computer. It makes Shorts (video, 3D animation and edit), posters, UGC ads and characters, adds music, edits with AI and publishes to TikTok, Instagram and YouTube. Everything renders in the cloud, and you can follow each render live on the Lock Screen and in the Dynamic Island and get a notification when the video is ready. See "The AIFICIENT IOS APP at a Glance".

#### Can I make a Faceless film on my iPhone?

Not yet. Faceless films are written, narrated, edited and exported in AIFICIENT DESKTOP (the desktop or web app). The iOS app lists them in the side menu's `Faceless` section and plays, shares and publishes them.

#### Do my projects and plan follow me between my computer and my iPhone?

Yes. Projects, characters, voices, skills, credits, the plan, connected social accounts, notifications and each project's `Edit with AI` conversation belong to your account. Only some preferences stay on each device: on the iPhone, the `Audio`, `Video` and `Notifications` pages of Settings; on the desktop, its own per computer; on the web, its own per browser.

#### Can I render on my own GPU?

Yes, on a Windows PC with a 24 GB NVIDIA card and 24 GB of RAM: shorts in the Video format, posters in `Lite`, and the AI clips of faceless films. There's no per-clip cost on your own GPU, though a plan is still required.

#### What does not render on my own GPU?

UGC ads, shorts in the 3D Animation format, posters in `Pro` and `Max`, and anything Edit with AI renders: those go to Aificient Cloud. Shorts in the Video format, posters in `Lite` and the AI clips of faceless films render on your GPU.

#### Which GPUs support local generation?

NVIDIA cards from the RTX 30 series on with 24 GB of VRAM or more: the RTX 3090, RTX 4090 and RTX 5090, and newer workstation cards with as much memory, such as the RTX A5000 or RTX A6000. Older cards such as a Titan RTX don't work even with 24 GB, and the laptop RTX 4090 has only 16 GB. VRAM is the card's own memory. The PC also needs Windows and 24 GB of RAM.

#### Does it work with 16 GB of VRAM?

No. The video engine needs 24 GB on the card, so the app does not install or start the local renderer on a smaller card: not on a 16 GB one such as an RTX 4080 or an RTX 5080, and not on an RTX 4060, 4070, 5060 or 5070. With a smaller card you can rent a GPU by the hour from the desktop app or render in Aificient Cloud.

#### What if I have no GPU, or mine is AMD, Intel or an older GTX?

Then the clips render elsewhere: on a GPU you rent by the hour from the desktop app, or in Aificient Cloud, with nothing to install. Local rendering needs an NVIDIA card with 24 GB of VRAM.

#### Can I render on a Mac?

Yes: in the cloud, or on a GPU you rent from the desktop app with your own Vast.ai account; the final video is joined on your Mac. Every GPU tier gives the same picture; they differ in time and price. Rendering on your own GPU, on the Mac's own hardware, is not possible: it needs Windows with an NVIDIA card.

#### Is local AI video generation free?

The clips your own GPU renders have no per-clip cost, but Aificient Studio is not free to keep using. New accounts usually get free credits when they sign up; after that you need a plan, also to render locally, and the script, the images and the narration use its credits.

#### How much does it cost to rent a GPU?

From about $0.50 an hour for an RTX 4090, $0.65 for an RTX 5090 and $2.60 for an H100, billed by the second to your own Vast.ai account. Those are market prices and they move: the app shows each offer's live price before you rent, and you set a maximum per hour (`Max Price`, $5.00 by default).

#### Do I need a Vast.ai account to rent a GPU?

Yes. You add your Vast.ai key in the desktop app, under `Settings > API Keys`, and the app finds the offers, rents the GPU and sets it up (see "Renting a GPU"). Aificient Cloud needs nothing besides your Aificient Studio account.

#### How long does a clip take on an RTX 4090?

About 4.5 minutes for a 5-second clip in `Lite` at 720p, and about 13 minutes for a 15-second one, as the team measured. At 1080p it takes up to twice as long. An RTX 5090 is estimated at 2 to 4 minutes for the same 5-second clip.

#### Is the video worse on my GPU than in the cloud?

No. Your GPU runs the same video engine as Aificient Cloud, so the picture is the same. What changes is the time each clip takes.

#### Can a 24 GB card render at 1080p?

Yes, more slowly. A card under 40 GB cannot hold the whole model, so at 1080p a clip takes up to twice as long and one past about 6 seconds may not fit. The app asks before it queues them and offers to switch to 720p.

#### How much slower is Pro rendering than Lite?

`Lite` renders each clip in a few fast steps and `Pro` in many more, so `Pro` takes longer on any card. `Lite` suits previews, and a 24 GB card when time matters; `Pro` is for the finished video.

#### Can I render on several GPUs at once?

Yes. Tick several GPUs, your own and rented ones, and the project's scenes are split among them. Each GPU has its own queue, and several projects can wait on the same one.

#### How much disk space does it need?

At least 90 GB free on the drive you pick, or about 126 GB if your PC has less than 94 GB of RAM, because the renderer then keeps a working copy of the model on disk. The model files, about 76 GB, download the first time the runtime starts. You pick the folder in `Settings > Model Config`: use a fast internal drive, not an external USB one.

#### Does local rendering mean the whole app works offline?

No. Local rendering is about where the clips are made: it is not an offline AI video generator. Signing in, the script, the images, the narration and publishing all need a connection.

#### Is it a locally hosted AI video generator?

The video model is: it downloads to your PC and runs on your own NVIDIA card, so the clips are made on your machine. The script, the images, the narration and your account run online, so it is not a fully self-hosted tool.

#### Do I need ComfyUI, workflows or to set up models myself?

No. Aificient Studio is a packaged desktop app: it installs the local renderer and downloads the model for you, and a single GPU is enough. The one thing to have first is Git for Windows, which the installer uses; it tells you if it's missing. There are no node graphs or workflows to build, as in tools such as ComfyUI: you write the idea and it makes the script, the images, the narration and the clips.

#### Is it text to video or image to video?

Both, one after the other. You write the idea as text; Aificient Studio writes the script and makes an AI image for each scene, and your GPU turns each image into a video clip.

### Publishing to Social Networks

#### Which networks can I post to?

TikTok, Instagram Reels and YouTube Shorts, through each network's official API, approved and audited by TikTok, YouTube and Meta. You can connect several accounts on each, as many as you want, and you pick which one each post goes to.

#### Which videos can I publish?

The final cut of what you make in Aificient Studio: shorts, UGC ads and animated posters on all three networks, and faceless films on YouTube.

#### Where can I publish from?

From the web app, the desktop app for Windows and macOS, and the iOS app, with the same connected accounts (see "Publishing the Final Video").

#### How do I schedule a TikTok post?

Finish your video in Aificient Studio and press `Publish`. Choose TikTok and the account, write or generate the caption, set its options and pick the day and time, from five minutes to sixty days ahead.

#### Do I have to leave my computer on?

No. Scheduled posts are published by Aificient Studio's servers, so you can close the app or turn the computer off.

#### Does Aificient Studio see my passwords?

No. You sign in on TikTok's, Google's or Instagram's own page, and the network gives Aificient Studio permission to post for you. That permission is stored encrypted, and disconnecting the account removes it. Instagram keeps listing Aificient Studio in its own settings until you remove it there.

#### Does any Instagram account work?

It has to be a professional account, Business or Creator. You don't need a Facebook Page.

#### Can I post the same video to TikTok, Reels and Shorts?

Yes. You publish it to each one, each with its own caption, options and time.

#### Can I cancel a scheduled post?

Yes. Open `Publish` on the project and click `Posts`: it lists that project's posts, and you can cancel a scheduled one before it goes out.

#### What happens if a network doesn't take the post?

If the network is busy or down, Aificient Studio tries again on its own, up to three attempts in total. If it still fails, or the network refuses the video, `Posts` shows it with the reason.

#### Is the video labelled as made with AI?

The AI-generated label on TikTok and the altered or synthetic content notice on YouTube come switched on, and you can change them before you post. For a faceless film, the YouTube notice starts from the film's own AI disclosure, so it is off when the film has no AI-made shots.

#### Can I run my videos as paid ads on Meta, TikTok or Google?

Yes. `Publish` posts a video to your own account. To run it as a paid ad, download it and upload it to your ad account on Meta, TikTok or Google. Check each platform's rules on AI-made ads and label it as they ask.

### The Affiliate Program

#### How much do I earn?

A percentage of each subscription payment your referrals make, net of taxes: on the first payment and on the renewals. The exact percentage, and how many renewals it covers, are set when you join and shown in your portal.

#### When can I withdraw?

Each commission is pending while the customer could still ask for a refund; after that window it becomes available. You request a payout from the portal: in cash, for your whole available balance once it reaches a minimum, sent when the team confirms it; or in Aificient Studio credits with no minimum, which land in your account at once and stay valid for the time your portal shows.

#### How is a customer attributed to me?

Through your link. The click sets a cookie for your attribution window; if the person signs up, signs in or buys with it, they're attributed to you, and they're yours if their first payment lands before the window ends. Once attributed, a later link doesn't take them, and someone who already pays for a plan can't be attributed.

#### Do free trials count?

The trial itself pays nothing. Its first payment, when the trial ends, earns your commission like any first payment: only if it lands inside your attribution window.

#### Does the iPhone app count?

Yes. Subscriptions bought in the iOS app earn a commission too, on what Apple pays out after its share, once the customer has been attributed to you.

#### Do I need to be a customer?

No. You sign in to the portal with your email and a one-time code, with or without a plan. Your own account and email are the one thing your link can't refer.

#### Can my company have different terms?

Yes. Terms are set per partner: a commission on the first payment only or on the renewals too, the percentage, how many renewals it covers, the attribution window. Tell the team how you work with partners and they'll adapt where they can.

#### How do I apply?

Fill in the form on the affiliates page, or write to info@aificient.io. The team reads every application and answers by email.

### Compared With Other Tools

How Aificient Studio differs from tools people often compare it with, as those tools' public pages described them on December 10, 2026. Their products change, so check their own sites for the latest.

#### What changes from AutoShorts to Aificient Studio?

AutoShorts is built around series that post on a schedule, with still images unless you spend motion credits. In Aificient Studio you make one video from each idea, every scene moves, your characters keep their face, and you can change anything by asking.

#### What changes from SendShort to Aificient Studio?

SendShort is built to cut long videos into clips and caption them, and it also makes faceless videos from a prompt. Aificient Studio starts from an idea. It writes the story, creates your characters, makes every scene with them in motion, narrates it and cuts it together, and you can change anything by asking.

#### What changes from PixVerse to Aificient Studio?

PixVerse makes video clips from text or an image, up to 15 seconds each with its V6 model. Aificient Studio starts from an idea. It writes the story, creates your characters, makes every scene with them in motion, narrates it and cuts it together into one video of up to 3 minutes, and you can change anything by asking.

#### What changes from HeyGen to Aificient Studio?

HeyGen is a video tool with talking AI avatars, made from a script, images or audio, and its UGC avatars can also start from a product link. Aificient Studio tells your ad in scenes. It reads your product's page, writes the ad, casts up to two AI creators, films each scene with your product in up to 6 places and cuts it together, and you can change anything by asking.

#### What changes from Arcads to Aificient Studio?

Arcads is an AI ad platform with a library of AI actors, making ads from a script, a product image or a prompt. Aificient Studio tells your ad in scenes. It reads your product's page, writes the ad, casts up to two AI creators, films each scene with your product in up to 6 places and cuts it together.

#### What changes from Creatify to Aificient Studio?

Creatify makes ads presented by AI avatars, from a product link, a script or your own assets. Aificient Studio tells your ad in scenes. It reads your product's page, writes the ad, casts up to two AI creators, films each scene with your product in up to 6 places and cuts it together.

#### What changes from Higgsfield to Aificient Studio?

Higgsfield is a creative suite for images, videos and voice. Its Ads Studio turns your website into static ads, and its Marketing Studio makes product and UGC videos with avatars. Aificient Studio is made for creator-style ads. It reads your product's page, writes the ad, casts up to two AI creators, films each scene with your product in up to 6 places and cuts it together, and you can change anything by asking.

#### Is there a free alternative to these tools?

Aificient Studio is paid, but you can try it without paying: new accounts usually get free credits, enough to try one or two clips, and there is a free trial of Standard (see "Can I try it for free?").

## 35. Troubleshooting

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. An entry with a *Platform* line is about that app. An entry without one describes a cause common to both apps, with AIFICIENT DESKTOP steps; for the iOS app, find the same control in "AIFICIENT IOS APP: Where Things Are" (section 32).

Each entry names a symptom, why it happens, and what to do. Entries run by theme: sign-in, GPUs and runtimes, cloud and credits, generation and canvas, characters and assets, voices, captions, posters, UGC ads, Edit with AI and skills, publishing, and other.

### I cannot sign in

**Why:** A connection problem, a sign-in interrupted or finished somewhere else, or an app version that needs updating.

**Fix:**

1. Try a different sign-in method. If you use email, request a new code.
2. Match the message to the table.

| Message | What to do |
| --- | --- |
| `Couldn't reach the server to finish signing in. Check your connection and try again.` | Check your internet connection, then retry. |
| `Incorrect or expired code.` or `Code expired, request a new one.` | Request a new code with `Resend code` (or `Request a new code`) and enter the newest one. |
| `Too many incorrect attempts. Request a new code.` | Click `Request a new code`. |
| `Too many requests. Wait a moment before trying again.` | Wait a minute before asking for another code. |
| `We couldn't send the email. Try again in a moment.` or `Email sign-in isn't available right now.` | Try again shortly, or sign in with Google or Apple. |
| `This app build can't sign in by email. Update or reinstall the app.` | Install the latest version of the desktop app. |
| `Sign-in took too long or was already used.` or `That sign-in was not started from this app.` | Start again from the app. On the web, finish the sign-in in the same tab you started it in. |
| An update is required, or this version can no longer sign in | Click `Update now` in the update prompt that opens over the sign-in screen (on the web, `Refresh`). You stay signed in through the update. |
| `You're signed in, but your account couldn't be loaded yet.` | Wait. The app keeps retrying on its own; you do not need to sign in again. |
| The account is closed and set to be deleted | Sign in to the iOS app if the deletion was requested there, or write to info@aificient.io. |

### "Your account is suspended"

**Why:** The account was blocked for breaking the terms of use. Nothing in it can be opened from the web, desktop or iOS app while it lasts.

**Fix:** If you think it is a mistake, write to info@aificient.io from the address you signed in with. On the web and desktop the window has `Copy email` and `Sign out`. On iOS the screen has `Write to support`, `Sign out`, `Delete account` and, with an App Store subscription, `Cancel subscription`.

### How do I report content in the iOS app?

Press and hold the project in the side menu, or the character in Characters, and tap `Report content`. It is also in a project's Settings card and at the foot of a character's page. Pick a reason, add a detail if you want, and tap `Send report`.

### "No devnet access"

**Why:** Only the Aificient test environment (devnet), used by test builds, shows this: an account there stays locked until it is approved. The released apps never show it.

**Fix:** The `No devnet access` window, with your email as subtitle, reads `This account doesn't have access to the Aificient devnet. To request access, write to info@aificient.io from the address you signed in with.` It cannot be dismissed; click `Copy email` to copy the address, or `Sign out`.

### No GPU is available

*Platform: AIFICIENT DESKTOP only (the desktop app). The AIFICIENT IOS APP renders everything on Aificient Cloud.*

**Why:** No runtime is ready, or no rented offer matches your filters.

**Fix:**

1. Check the local runtime is installed and ready, with at least 24 GB of VRAM on the GPU and 24 GB of RAM on the machine. The sidebar says `Needs 24 GB VRAM`, the detail view `insufficient VRAM`, or the RAM message appears in the `Error` block when you start it.
2. For rented GPUs, check the Vast.ai key is configured, an instance is running and ready, and the search filters are not too strict.
3. Or pick `Aificient Cloud` on the initial render-settings screen, or under `Resume Generation` for an existing project whose images and audio are ready. Both need an active plan, enough credits, and eligible scene inputs.

### Local runtime will not install

*Platform: AIFICIENT DESKTOP only (the desktop app on Windows).*

**Why:** A system, hardware, or disk requirement is not met.

**Fix:**

1. Check your system is supported (Windows desktop app).
2. Check the minimums in the table. A smaller card or less RAM means Aificient Cloud or a rented GPU.
3. Check free disk space: about 90 GB on the model folder's drive, or about 126 GB on a PC with less than 94 GB of RAM. Check that Git for Windows is installed and that the card is an RTX 30 series (Ampere) or newer.
4. Open runtime details and review the visible error/logs (`Copy logs` copies them).

| Minimum | Message when it is not met |
| --- | --- |
| GPU with at least 24 GB of VRAM | `The local runtime needs at least 24 GB of VRAM to render MiniMax-H3. This GPU has N GB.` |
| At least 24 GB of system RAM | `This machine has N GB of system RAM. The local runtime needs at least 24 GB — not for the GPU (<GPU> is fine), but because the model's weights stream through it.` |

### A render is refused because the GPU is too small

*Platform: AIFICIENT DESKTOP only (the desktop app).*

**Why:** The selected runtime's card is plainly under 24 GB: `<GPU> has less than 23 GB of VRAM, which MiniMax-H3 cannot render on even with every block streamed. Use Cloud Render, or pick a 24 GB+ GPU (RTX 3090 / 4090 or better).`

**Fix:** Pick Aificient Cloud or a 24 GB+ GPU.

### The app warns that 1080p will be slow

*Platform: AIFICIENT DESKTOP only (the desktop app, rendering on your own GPU).*

**Why:** You queued 1080p onto a GPU under 40 GB, which has to stream the model. Clips past about 6 seconds may not fit at 1080p on such a card.

**Fix:** choose in the `1080p will be slow on <card>` dialog:

- `Switch to 720p` — saves the project at 720p (much cheaper, very similar quality) and queues it.
- `Keep 1080p` — goes ahead.
- `Don't ask again` — silences it on this computer.

### Rented GPU offers do not appear

*Platform: AIFICIENT DESKTOP only (the desktop app).*

**Why:** The Vast.ai key or balance is missing, or the filters exclude every offer.

**Fix:**

1. Check the Vast.ai key and the account balance.
2. Increase max price, lower minimum reliability, or reduce the disk requirement (the search never goes below 100 GB).
3. Pick a different GPU family (`More` in the modal's header shows the other four).
4. `Change settings` on the empty-offers state, or the gear in the header, opens `Settings > GPU Config` without closing the modal.
5. If the modal reads `Under maintenance`, GPU rentals are paused for now; render on Aificient Cloud.

### Aificient Cloud is unavailable

*Platform: AIFICIENT DESKTOP (the render-settings `Runtime` list). In the AIFICIENT IOS APP every render goes to Aificient Cloud; a refused render there names what is missing (credits, storage, or a step to do first).*

**Why:** Cloud needs an active subscription with credits, eligible scenes, and storage under its allowance.

**Fix:**

1. Initial project: check `Aificient Cloud` appears in the render-settings `Runtime` list. Existing project: confirm it has missing scene videos and its scene images and audio are ready, then check `Resume Generation`.
2. Check the subscription is active with enough credits for the displayed estimate. With fewer, only the first scenes the balance covers are sent; the rest wait for more credits.
3. Check the submission has no more than 32 missing scenes, and that each scene's audio plus voice delays is no longer than 13 seconds.
4. Check `Settings > Storage` is not over its allowance.

> **Note:** If a queued or running cloud render fails, open `Generation assets > Aificient Cloud` for its status. Failed and cancelled cloud jobs refund their reserved credits.

### Storage limit reached

**Why:** The account is over its plan's storage allowance. Generation actions that would add assets can stay blocked until it is under the allowance or the plan is upgraded. A cloud clip that has already been rendered is always kept, even past the limit; the grace period and cleanup then apply.

**Fix:** Open `Settings > Storage` to see usage, the plan limit, and available space. Remove unneeded project data, or view the available plans for more storage.

### A clip render was refused because my storage is full

**Why:** Before a cloud clip render (a UGC ad's scenes, a poster animated on `Pro` or `Max`) is charged, the app checks that your storage has room for the finished clips. Nothing was charged.

**Fix:** Click `Manage projects & assets` on the notice to free space in `Settings > Storage`, or `View plans` for more storage, then render again.

### I cannot claim my daily credits

**Why:** Daily credits need an active plan or free trial and can be claimed once per calendar day; an account with no subscription has nothing to claim.

**Fix:**

- Wait for the reset at 00:00 Europe/Madrid (`CET` / `CEST`), not 24 hours after the last claim. Once claimed, the card and popup disappear and the out-of-credits card shows `Free credits in N hours` instead.
- If you claimed on another device, the app re-syncs silently.
- Any other failure shows `Unable to claim your daily credits.` Check your connection and try again from the sidebar card.

### The free trial checkout refused my card

*Platform: AIFICIENT DESKTOP (card checkout on the web). In the AIFICIENT IOS APP the trial starts through the App Store and Apple handles the payment.*

**Why:** Prepaid and disposable cards cannot start a trial, and a card that already started a free trial on another account cannot start a second one.

**Fix:** Click `Try another card` on the result card. The trial stays available.

### My plan is billed through the App Store

*Platform: AIFICIENT DESKTOP (what the desktop and web apps show for a plan bought in the iOS app). In the AIFICIENT IOS APP: `Settings > General` > `Manage subscription`.*

**Why:** A plan bought in the iOS app can only be changed or cancelled in your Apple subscriptions, so web checkout and Stripe actions are refused with `Your plan is billed through the App Store. Manage it in your Apple Account's subscriptions.`

**Fix:** Click `Manage in App Store` (`Settings > Usage` or the plans modal).

### My plan stopped at renewal

**Why:** A card-billed plan is not active again until its renewal payment goes through. If the card is refused, the plan stays off.

**Fix:** Open the plans modal. If your plan's card says `Renewing, back in a moment`, wait. If it says `Renewal payment failed`, click `Retry payment` to charge the card on file again, or the card button (`Update card`) to change the card; the plan returns once a payment succeeds. The same line, with `Retry` and the card button, tops `Settings > Usage`. See "Renewals and Failed Payments".

### `Retry payment` is greyed out

**Why:** Retries are limited to 3 a day, at least 10 minutes apart. The button says when the next one opens (`Retry in <n> min`, `Retry at <time>`, or `Retry tomorrow`).

**Fix:** Update the card with the card button (`Update card`) beside it, or wait until the time shown. The button comes back by itself.

### A retry said `Couldn't confirm the payment`

**Why:** The answer from the payment was lost, so the app cannot tell whether the card was charged.

**Fix:** Don't retry straight away. The app checks your account again by itself; if the payment went through, your plan shows `Renewing, back in a moment` and then returns. If it still says `Renewal payment failed` after a minute, try again or update the card.

### My iPhone plan says `Renewal payment failed`

**Why:** Apple could not charge the renewal and is still trying. Only Apple can charge a plan bought in the iOS app.

**Fix:** Click `Fix in App Store` (on the plan's card or in `Settings > Usage`) and update the payment method in your Apple Account. Apple retries by itself.

### The plans modal says "You already have a plan"

*Platform: AIFICIENT DESKTOP only.*

**Why:** Your account already has a plan billed by card, for example one bought on another device a moment ago, so a plan card cannot start a new checkout.

**Fix:** Close the plans modal and open it again: your plan's card then reads `Manage plan`, and the other cards offer `Upgrade` or `Downgrade`. On a custom plan the cards read `Not with a custom plan`; manage it with `Manage billing` in `Settings > Usage`, or write to info@aificient.io to change it. See "Custom Plans".

### I did not get the "your video is ready" email

**Why:** That email only goes to accounts on welcome credits with no plan, about ten minutes after a project's cloud work ends. It is skipped if you already watched a video of that project in any app, if you took a plan meanwhile, or if more than two days passed.

**Fix:** Nothing is lost: open the project from the left sidebar. Check your spam folder if you expected one.

### I want to stop emails from Aificient

**Why:** Offer emails (the free-trial email) can be turned off; emails about your account, your videos, and your purchases cannot. `Settings > Notifications` only controls alerts on screen.

**Fix:** Click `Unsubscribe from offers` at the bottom of the offer email, then `Unsubscribe` on the page that opens, or use your mail app's Unsubscribe button. See "Emails From Aificient".

### I didn't hear the notification sound

**Why:** The chime plays only while the app is in front, when `Sound` is on, and once for several notifications in a row. News about the project you have open arrives silently. A browser may keep a page quiet until you have clicked in it once.

**Fix:** Check `Settings > Notifications` › `While the Studio is open` › `Sound`. With the app in the background, you get a desktop or browser alert instead, if `Project finished` is on.

### The bell says `Couldn't load your notifications.`

**Why:** The list did not load, usually because the connection dropped.

**Fix:** Click `Retry`. The list also reloads by itself when the connection comes back.

### A notification I never saw is already read

**Why:** Notifications are shared across your devices, and opening a project marks its notifications read everywhere. News about the project you have on screen arrives already read.

**Fix:** Nothing to do; it is still in the list for 30 days.

### I can't clear one notification in a phone browser

**Why:** In a phone browser the rows have no `×`.

**Fix:** Use `Clear all` in the list's header, or clear it from a computer.

### A "Complete your project" card keeps appearing

**Why:** Without a plan, watching a video of an unfinished story, UGC ad, or Faceless film offers the free trial so you can finish it. It shows at most once per project and once a day on a device.

**Fix:** Click `Not now`. The card stops for good once you start a plan or trial, or once the project is finished.

### The "Complete your project" card appeared on my Faceless film

**Why:** Without a plan, watching an unfinished Faceless film (some chapters not yet written, narrated, or filled with pictures, or the film not exported in full) offers the free trial so you can finish it, as for stories and UGC ads.

**Fix:** `Start free trial`, `See all plans`, or `Not now`. It shows at most once per project and once a day on a device.

### I cannot find a font I used in another app

**Why:** The font picker groups 94 fonts; some well-known app fonts are free lookalikes with a note, not the app's own font.

**Fix:** Type the app's name in `Search fonts` (`tiktok`, `instagram`, `iphone`, `apple`). TikTok Sans is TikTok's own font; the Instagram and iPhone entries are noted `Like …`. See "Caption Fonts".

### Generation is incomplete

*Platform: Both apps; the steps below are AIFICIENT DESKTOP's. In the AIFICIENT IOS APP, read the run card and each scene's `Summary` (a failed step says why, for example `Render failed · refunded`), then tap the white next-step button.*

**Why:** One or more scenes failed.

**Fix:**

1. Check the generation error summary box in the top-right of the canvas for the specific failures and their reasons.
2. Open the Schema tab and find the scene with an error.
3. Open the Assets tab to see what is missing, and the runtime detail view to check logs.
4. Use `Resume Generation`.

### Editing is disabled

**Why:** Editing is blocked while generation is active.

**Fix:** Stop generation or wait for it to finish, then edit.

### The sidebar says the project is generating on another device

*Platform: AIFICIENT DESKTOP. In the AIFICIENT IOS APP the project shows `Generating from <device>` or `Rendering on <device>` and refuses a second run (`Generating on another device`); wait, or stop it on that device.*

**Why:** Another computer, the web, or the iOS app is generating this project (`Generating on <place> N%`). A run started here meanwhile is refused with `This project is being generated on <place>.`

**Fix:** Wait for it, or stop it from that device.

### The final video disappeared after I changed a transition

**Why:** Expected: a transition lives in the final cut, so changing one deletes only the final video. Every clip is kept.

**Fix:** Click `Stitch Final Video` at the bottom of the sidebar to rebuild it. No scene renders again.

### `Add music` is greyed out

**Why:** Music goes over the finished video, so the `Music` node waits for the stitch (`Stitch the video first`).

**Fix:** Finish the video (`Stitch Final Video`, or `Resume Generation`), then click `Add music`.

### The final video has no music

**Why:** The music was saved but not mixed in yet, the mix failed, or you downloaded the video before the mix finished.

**Fix:**

1. Look at the `Music` node. `Mixing into the video…` means wait a few seconds.
2. `Not mixed into the video yet` or a red reason: click `Mix in` or `Retry`.
3. When it reads `In the final video`, download or publish again.

### The music covers the voices, or is too quiet

**Why:** Each clip has its own volume on top of a level well under the voices. In the final video the music also dips while someone speaks; the editor's preview doesn't, so it can sound louder there.

**Fix:** Open `Edit music`, select the clip and lower its `Volume` (or drag its level line down), then `Save to the video`. Or ask `Edit with AI`: "the music a bit lower".

### I can't delete a song from My music

**Why:** A song that one of your videos plays can't be deleted (`On this video: take it off first`, `On <n> of your videos: take it off first`).

**Fix:** Remove its clips from those videos and save each one, then delete the song.

### A TikTok sound has no `+`

**Why:** Its owner doesn't allow downloads, so it is `Preview only`.

**Fix:** Pick another sound, or compose a song with AI.

### `This link expired. Reopen the TikTok library and try again.`

**Why:** TikTok search results can be saved for 30 minutes.

**Fix:** Switch to `My music` and back to `Library`, or search again, then press `+`.

### `That description can't be used.`

**Why:** The description names an artist or a song.

**Fix:** Describe the sound instead: genre, mood, tempo, instruments ("warm lo-fi beat with soft keys, relaxed").

### `Write it for me` says `This video has no script to read yet.`

**Why:** The description is written from the script (or the ad's plan), which isn't there.

**Fix:** Use `My own idea` and describe the music yourself.

### I added a character but cannot generate its image

**Why:** A new character is in no scene until you cast them, and nothing regenerates when you add them.

**Fix:**

1. To render the reference image for preview, use `Regenerate images + audio` in the confirmation right after adding, `Edit` > `Regenerate image` on the card, or right sidebar > `Resume Generation` > `Images + Audio only`.
2. The button stays active for an uncast character with no image even when the project's final video already exists. The card shows the progress, and the image lands when the run finishes.
3. To put the character in the video, use the `Cast` strip on the scenes they belong in.

### I cannot edit, delete, or dress a character

**Why:** A card with a `global` badge is a library character and cannot be changed from inside a project (`Global characters cannot be edited from the jamboard`). Every card's actions are also hidden while the project is generating.

**Fix:**

1. Click `Project variant` on its card for an editable copy for this project, or edit the original in `Character list`.
2. If the project is generating, wait for the run to finish or stop it.

### A deleted character or asset still shows up in a new scene image

**Why:** The scene's text still describes it, so the image model draws it from the words.

**Fix:**

1. Use `Rewrite N scenes` in the `Rewrite without <name>` offer that appears right after the delete.
2. If you chose `Leave as it is`, rewrite the scene's text yourself, or open its cast or asset picker, untick what should leave, and `Save and rewrite`.

### "This scene is still being rewritten from your earlier save"

**Why:** An earlier rewrite of that scene is still running (usually after a network error). Nothing is charged twice.

**Fix:** Close the card or wait. It switches to the result as soon as the new text arrives.

### I cannot attach more assets to a story

**Why:** Asset limits are fixed by the service and cannot be changed.

**Fix:**

1. In a story request, remove one from the `Assets` panel to add another.
2. In a project (at most 5 assets per scene and 3 per character), unselect one in the picker to make room.

| Limit | Message you may see |
| --- | --- |
| A story request holds at most 8 assets | `At most 8 assets can be attached to one story.` or `Only N more asset(s) fit — the extras were skipped.` |
| A `3D Animation` short holds at most 3 pictures | `At most 3 pictures can be attached.` or `Only N more picture(s) fit — the extras were skipped.` |
| An `Edit` holds at most 3 photos | `At most 3 photos can be attached.` or `Only N more photo(s) fit — the extras were skipped.` |
| PNG or JPG only, up to 20 MB each | `Only PNG or JPG images are accepted.` or `Image exceeds the 20MB limit.` |
| A project's asset base holds at most 20 assets | `A project can hold at most 20 assets. Delete one to add another.` |

### The uploaded asset got a different name, or the upload says the AI couldn't read it

**Why:** Uploads are named and described by the service from the picture (a small charged call); the file name is never used.

**Fix:**

1. Edit the name or description in the asset's `Details` and `Save`.
2. `The AI couldn't make out that image. Try a clearer picture, or try again in a moment.` means the picture could not be described and nothing was stored. Try a clearer image.

### "Cannot update assets while a task is in progress"

**Why:** Asset, outfit, and cast changes are blocked while a generation task runs.

**Fix:** Wait for it to finish, or stop the generation, then try again.

### An asset tile is dashed / a chip says "pending generation"

**Why:** That asset has no image yet, usually one the script planned. It renders automatically at the start of the next generation run (before characters and scenes); a failed asset never fails the run, the scene generates without that reference.

**Fix:** To render it now, open its tile and click `Generate image`, or use `Resume Generation` > `Images + Audio only`.

### The narrator does not use the voice I picked

**Why:** The service switched the voice while creating the project, typically because the voice does not narrate in the script's language. The `Narrator` card on the canvas shows a notice saying so, and the narrator is on the automatic voice for that language.

**Fix:**

1. Open the `Narrator` card and click `Change voice`.
2. Pick a voice native to that language (the picker opens on them), or one of the multilingual `Global` voices.
3. The `Automatic voice accent` rows in `Settings > Audio Config` decide which Spanish or English accent an automatic narrator speaks with. A voice name with a small `Auto` tag is the one the service picked automatically; play its preview to hear it.

### The voice picker says `No <Language> voices on the shelf yet`

**Why:** The `Narrator` card's picker lists the library voices native to the script's language, and none is on your shelf.

**Fix:** Click `Browse <language> voices` to open the `Voice library` on that language and pick (or save) one. Picking a voice there also saves it under `My voices`.

### I cannot create another voice

**Why:** Your plan caps the voices you keep (Standard 5, Pro 10, Max 20). `Settings > Voices` shows `N/M` beside the heading, where M is that cap.

**Fix:**

1. At the cap, the create tile becomes `Upgrade to keep more voices` and opens the plans modal. On the top plan, delete a voice to make room for another.
2. A tile disabled with `Voice creation is not available on this server` means cloning is not configured there.

### My cloned voice says "Rebuilding" or "Rebuilt on next use"

**Why:** The voice service dropped the model; nothing of yours is lost.

**Fix:** Nothing to do. It is rebuilt automatically the next time the voice narrates, and the voice stays selectable meanwhile.

### I cannot save another library voice

**Why:** The shelf of saved library voices has a cap set by the service (`You already keep N voices. Remove one to save another.`).

**Fix:** Remove one from `Settings > Voices > Saved library voices`, or with `Remove from saved voices` in the `Voice library`. Scripts that already use a removed voice keep it.

### Captions use a different font than the one I chose

**Why:** The chosen font has no characters for the project's language, so the language's default is burned instead. The project's `Font` field says `<Font> has no <Language> characters, so captions use <Font>.` underneath.

**Fix:** Pick a font the project's picker offers; it lists only fonts that can write the language, with the language's own group first for Japanese, Korean, Arabic, and Hindi. The `Settings > Video Config` default lists all 94 fonts, so a default chosen there may not suit every project.

### An animation failed or was not charged

**Why:** Every animation is checked before it is kept. One that fails its checks (`The animation did not pass its checks after its repair. Nothing was charged: try again, or say it another way.`) or runs out of time (`The animation took too long to draw and was stopped. Nothing was charged: try again in a while.`) is thrown away, and nothing is charged.

**Fix:**

1. For a scene of the first run, use `Resume Generation`: it animates only the scenes that are missing.
2. For a change, open `Adjust` or `Redo` again and say it another way, or pick another quality in `Redo`.
3. If the scenes say `Not started: scene N failed on our side. Try again in a while.`, wait a while, then use `Resume Generation`.

### Changing the whole film did not change one scene

**Why:** A scene made before the short had its shared film assets is not reached by `Change the whole film`. A short of one scene, or one made before films had shared assets, cannot be changed at once at all (`This film shares nothing that can be changed at once: it has one scene, or was made before films had a kit. Adjust or redo its scenes instead.`).

**Fix:** `Redo` the scenes that were left as they were, or `Adjust` them one by one.

### The final video disappeared after I changed an animation, a title font, or a version

**Why:** Expected: an adjusted, redone or re-filmed scene, a new title font, and an earlier version put back all change clips that are in the final cut, so the final video is removed with the old clips.

**Fix:** Click `Stitch Final Video` (or `Resume Generation`, when a finished cut is missing too) at the bottom of the right sidebar.

### I cannot use an earlier version of a scene

**Why:** One of these:

- The scene or the project is being generated (`This scene is being made right now. Its earlier versions can be used again once it is done.` or `Wait for the current generation to finish first.`).
- The animation was made for another narration (`This version was animated to another narration of the scene, so it would not match the voice now. Make the scene again instead.`).
- The video clip is shorter than the scene's narration now (`This version's clip is shorter than the scene's narration now. Render the scene again instead.`).

**Fix:** Wait for the run to finish, or make the scene again (`Redo` in a `3D Animation` short, `Delete video` and `Resume Generation` in a `Video` short).

### The Title font field is missing

**Why:** The field appears only in a `3D Animation` short, and only when the service offers title fonts. An `Edit` never has one: its fonts belong to its look.

**Fix:** Check that the project is a `3D Animation` short. If it is, the feature is not available right now; the animations keep their own title font.

### I don't see `Edit` in the Format dialog

**Why:** `Edit` is offered only while the service is making edits.

**Fix:** Try again later. `Video` and `3D Animation` work as usual meanwhile.

### A person is missing from my edit, or a tile says `Not found`

**Why:** No usable photo was found (too small, a child, a collage, or the library was busy). Real people are never invented with AI.

**Fix:** Open the tile in the `Assets` box. Then either `Get it` (optionally say what photo you want), or `Use my own`. Then click `Update scene N`, or `Put it in a scene`.

### I changed a picture but the video still shows the old one

**Why:** A changed picture doesn't reach the clips by itself (amber dot on the tile).

**Fix:** Click `Update scene N · <n> cr` in the `Assets` box, then `Stitch Final Video`.

### `Edit with AI` on a photo is greyed out or refused

**Why:** The photo shows somebody or something real; those are never altered with AI.

**Fix:** `Regenerate` it to get another real photo, or `Use my own`.

### My edit has no captions, title font, quality or "Change the whole film"

**Why:** An edit's words are part of its picture, its fonts belong to its look, and each scene costs the same whatever the effort.

**Fix:** Change a scene with `Adjust` or `Redo`; to get another look, start a new Short.

### `The photo archive is not answering right now…`

**Why:** The photo library is busy.

**Fix:** Wait a few minutes and try again (`Resume Generation` for the film, `Get it` for one picture). Nothing was charged.

### `Update scene` says the voice changed

**Why:** The scene's narration was re-recorded after it was cut, so the old cut no longer fits.

**Fix:** Use `Redo` on the scene; the new cut uses the new pictures too.

### My Short has no sources, or did not search the web

**Why:** On `Auto`, the service searches only when the video cannot be right without it. On `Off`, it never searches. The choice is fixed after the first message of the chat.

**Fix:** Start a new chat, set `Web search` to `Always` in the settings pill, and send the brief again.

### I cannot add another poster reference image

**Why:** Reference images and pinned characters share one budget of 5, and characters have their own limit of 3. The `Assets` pill shows the combined count, and its tooltip explains what is blocking you (`5 references max and each character counts as one — unpin a character to add an image.`).

**Fix:** Unpin a character to free a slot, or remove an image.

### A poster plan will not create

**Why:** Something the plan relies on changed, or it took too long to generate.

**Fix:** match the message:

| Message | What to do |
| --- | --- |
| `This poster has <n> references and the limit is now 5 — each character counts as one. Send any correction in chat to update it: the oldest extras are dropped and the plan comes back ready to create.` | The plan predates the shared image-and-character budget. Send any correction in the chat; the oldest extras are dropped and the plan comes back ready to create. |
| `One of the reference images is no longer in your assets folder. Attach it again to continue.` | Poster references live in your assets folder, not inside the project. If one was deleted, attach it again in a chat correction. |
| `A selected character is no longer in your library. Unpin it and try again.` | Unpin it and send the prompt again. |
| `Reference images must be JPG or PNG.` | Convert the file and attach it again. |
| `The poster took too long to generate. Reference images make it slower — try again, or with fewer of them.` | Reference images make plan generation slower. Try again, or with fewer of them. |
| `This plan has lost its poster image — generate it again.` | An imported poster's plan no longer has its image. Start a new chat with the image attached. |

### The poster render button is disabled

**Why:** A render needs saved settings, a runtime that can render the saved mode, and work left to do.

**Fix:** check, in order:

1. The `Settings` tab has no unsaved changes. A render always uses the saved video config, so the footer warns `Unsaved video settings` and blocks the submit until you `Apply changes`.
2. A runtime is selected in the `Resume Generation` menu (one GPU, or Aificient Cloud when it is available). In `Pro` and `Max` the GPUs are greyed out (`<Mode> renders on Aificient Cloud only. Switch to Lite in Settings to use this GPU.`): pick `Aificient Cloud`, or switch to `Lite` and apply.
3. The animation is not already rendered (`The animation is already rendered`). Once everything is generated, the sidebar shows `Download` and `Publish` instead.

On the `Video settings` screen, `Start generation` is disabled until a runtime is chosen; turn on `Images only` to create the project without one.

### My poster has no captions

**Why:** There is no narration track to transcribe, so a poster has no caption step.

**Fix:** Nothing to do; this is by design. Posters can be published: use `Publish` on the `Final video` node or at the bottom of the right sidebar once the animation exists.

### Pro or Max will not animate my poster

**Why:** `Pro` and `Max` render with a video provider that refuses photos of real people and has its own safety filter. The refusal appears on the `Final video` node and in the generation error summary, for example `The video provider doesn't take photos of real people in Pro or Max. Animate this poster in Lite instead.`

**Fix:** In the poster's `Settings` tab set `Mode` to `Lite`, `Apply changes`, and render again; `Lite` takes any poster. For a refused description, rewrite the video prompt. A render refused when it is submitted is not charged. See "Rendering and Resuming a Poster" for every message.

### My imported poster is refused as the wrong shape

**Why:** An imported poster keeps the shape of its image, and the image must be close to one of the five poster shapes. The composer says `This image is <W>×<H>. Posters must be close to one of 9:16, 3:4, 1:1, 4:3, 16:9 — crop it and try again.`

**Fix:** Crop the image near one of those shapes (very wide or very tall images cannot be posters) and attach it again.

### I want my previous poster back

**Why:** Regenerating, deleting, or rewriting a prompt replaced the poster, but the app kept the old one.

**Fix:** Click the badge in the top-left corner of the `Poster` node (the `First frame` node for an imported poster), then `Use this one` on the version you want. The last 10 versions are kept. If the dialog says `The poster is being made right now. Its earlier versions can be used again once it is done.`, wait for the run to end. See "Earlier Versions of a Poster".

### My poster's new settings did not change the animation

**Why:** Settings apply to the next render. An animation already rendered keeps the mode, resolution, and length it was made with, and unapplied changes are never used.

**Fix:** `Apply changes` in the `Settings` tab, delete the animation on the `Final video` node (it is kept as an earlier version), and render again from `Resume Generation`.

### A UGC ad will not render

**Why:** Something is missing or unsaved; the sidebar's `Resume Generation` tooltip or the clip's `Render` tooltip names it.

**Fix:** match the tooltip:

| Tooltip or state | What to do |
| --- | --- |
| An image is not generated yet (`The photo of <place> … is missing.`) | Use `Generate storyboard only`, or open the tile and `Generate image`. |
| `This ad has spoken lines but no voice. Pick a voice before rendering.` | Click `Edit` on the lead's card (or `Edit voice` on the `Narrator` card) and pick a voice. |
| A scene needs review (red border) | Open it, check the `Prompt` tab and save, or click `Looks right`. |
| Unsaved render settings | Click `Apply changes` in the `Settings` tab. |
| A reference image is still being generated | Wait for it to finish. |
| `A spoken line runs longer than one clip can carry. Shorten it.` | Shorten that scene's line. |
| `Too many scenes are rendering at once` or `Seedance is busy right now` | Wait for some clips to finish, then try again. |
| `This person is a real photo, and the video provider only takes AI portraits. …` | Add the person again with `Add character` > `Generate` and their photo, put them in the scenes, and delete the old one. |

### I cannot add another photo, person, or place to a UGC ad

**Why:** The ad is at one of its limits:

- 6 photos of the product, its assets, and its places together.
- 2 people and 6 places.
- 10 reference images in all; a scene sends at most 5.

**Fix:** Delete a photo or a place you no longer need (`Delete asset` / `Delete location` in its modal), or take an image out of a scene. Photos with people in them are not used as assets; add people with `Add character`.

### A UGC clip says "The read slipped"

**Why:** When a clip lands, the service transcribes it and compares it with the line. The strip under the clip lists the words that differ (`montaña → montañaña`, `+la` for an extra word, `−siempre` for a missing one). It is a warning only; nothing re-renders and nothing is charged.

**Fix:**

1. Hover the strip to read every mismatch, then play the clip; the transcriber can raise a false alarm.
2. If one or a few words are wrong, or a word is said twice, click `Fix pronunciation` in the strip. Only the words you pick are said again or cut out, for a small flat price, and `Undo` is free (see "Fixing a Word").
3. If the whole read is off, click `Regenerate` on the clip for another take (a new render is charged). The old take stays under `Earlier takes`.
4. If only the start or the end is wrong, the scissors on the clip node can trim it out of the final video for free.

### My UGC ad's texts or captions are not in the final video

**Why:** Texts and captions are burned into the scenes' finished cuts, which are made when the ad is finished. Emoji are always left out.

**Fix:**

1. After changing them, use `Stitch Final Video` (or `Finish the video`).
2. If a burn fails, that scene falls back to its plain clip and the report says `Scene N: <error> — its texts are not in the final video`.

### Fix pronunciation is missing on a UGC clip

**Why:** The word fix needs a clip whose scene has a spoken line, and no active run. A silent scene, a silent ad, or a scene without a clip has nothing to fix.

**Fix:**

1. Wait for the current run to finish.
2. If the scene has no clip yet, render it first.
3. If the line was edited after the clip was made, render the scene again (`This clip was made before the scene changed. Render the scene again to fix its words.`).

### A word fix on a UGC clip failed

**Why:** The patch did not fit the clip. Common causes: the word is said too differently, too many words were picked, or the clip or line changed meanwhile.

**Fix:**

1. Read the message on the clip node, and match it in the table under "Fixing a Word".
2. Pick fewer words (at most 6) and try again.
3. If the message says to regenerate, use `Regenerate` for a new take; the current take stays under `Earlier takes`.
4. To go back to the clip as it was delivered, click `Undo` on the `Fixed` chip (free).

### I want an earlier take of a UGC scene back

**Why:** The newest take is the one on show, but the scene keeps its last 10.

**Fix:**

1. Click the badge in the top-left corner of the clip's preview to open `Earlier takes`.
2. Play the takes, then click `Use this one` on the one you want. The current take stays in the list.
3. If the badge is missing, no earlier take was kept: the scene was never rendered again, or storage was full when it was.

### A person I added from a photo will not render in a UGC ad

**Why:** The video provider only accepts AI portraits. An ad made before 2026-10-20 may use a person's photo as it is, and its render stops with `This person is a real photo, and the video provider only takes AI portraits. Add them again from the photo with AI, then render the scene again.`

**Fix:**

1. Click `Add character` > `Generate`, add the same photo under `Photo (optional)`, and click `Add & generate`.
2. Open the new character and put it in the scenes from its Scenes cards.
3. Delete the old character, then render the scenes again.

### A UGC text shows empty boxes, or its ends are cut off

**Why:** The font cannot draw some of the characters, or one word is wider than the frame.

**Fix:**

1. Read the note under the text in the `Texts` tab.
2. For missing characters, click one of the suggested fonts (`Set this text in <font>`), or search the font list for your script (for example `hindi` or `japanese`).
3. For a word that is too wide, add a space or pick a smaller `Size`.

### My UGC captions don't use the template I picked

**Why:** The template's fonts can't write the ad's language, so the captions are drawn as the classic captions. Or the scene is kept classic in `Template on`. Or the finished cuts were made before you applied the template.

**Fix:** Open the ad's `Settings` tab. If the line under `Style` says `… can't write <Language>: these captions are drawn as Classic.`, pick `Classic` or keep it as it is. Check that the scene's button in `Template on` is lit. Then `Apply changes` and finish the video again (`Stitch Final Video`): no clip is rendered again.

### One scene's captions look different from the others

**Why:** That scene is kept classic in `Template on`, so it shows one line at a time in the template's main font.

**Fix:** In `Settings` › `Captions` › `Template on`, click the scene's number so it lights up, then `Apply changes`.

### A UGC scene says "Waiting for another render of this ad to be sent"

**Why:** Another render of the same ad is still being sent, from another device or from this one. Sending both would render the scenes twice.

**Fix:** Wait. The run sends what is still missing once the other send is through, within about six minutes. If you then see `Another render of this ad is still being sent. Wait a moment, then try again.`, try again in a minute. Nothing was charged.

### My UGC ad's sidebar says it is generating on another device

**Why:** The ad is being made on another device (the web app, another computer, or your iPhone). Only the device running it can stop it, and it makes the finished cuts and the final video itself.

**Fix:** Wait for that run to end, or stop it on that device. The chip's tooltip names the device and the stage.

### My silent UGC ad has no voice, captions, or speech pace

**Why:** Nobody speaks in a silent ad, so it has no voice and no captions. Its words are on-screen texts.

**Fix:** Nothing; this is by design. Edit the words in each scene's `Texts` tab. To make an ad spoken, pick another `Angle` in the chat before you create the project.

### My Faceless outline won't continue

**Why:** The outline is missing its chapters or its style guide, or the brief was empty.

**Fix:**

| Message | What to do |
| --- | --- |
| `Describe what the documentary is about.` | Type a brief before sending. |
| `This outline has no chapters yet.` or `This outline has no style guide yet.` | Ask in the chat for the missing part ("lay out the chapters", "add the style guide"), then click `Continue` again. |
| `The outline failed. The API returned an error.` | Send the brief again. |

### I can't change the length, language, kind or characters of a Faceless film

**Why:** Once the outline exists, the composer's pills lock to the outline's values.

**Fix:** Ask for a new length or language in the chat ("make it 30 minutes", "write it in Spanish"). The kind of film and the characters are fixed by the first message: start a new chat to change them.

### "Cloned voices can't narrate a Faceless film yet"

**Why:** A Faceless film needs a library voice.

**Fix:** Pick a library voice, or leave `Automatic`. The `Narrator` picker on `Film settings` lists library voices only. To change it later, use the `Narrator` section in the timeline.

### The Faceless script stopped or paused

**Why:** You ran out of credits, a step failed three times, or you stopped it.

**Fix:**

| Message | What to do |
| --- | --- |
| `Paused: the account ran out of credits. Add credits and continue.` | Add credits, then click `Continue`. It picks up where it paused. |
| `A step failed. Trying again (<n> of 3).` | Wait. It tries again on its own. |
| `Writing stopped after several tries. What's written is safe.` | Click `Write the rest`. Only missing chapters are written and charged. |
| `Writing stopped: the account's storage is full. …` | Free some space, then click `Write the rest`. |
| `Stopped. What's written is safe.` | You stopped it. Click `Write the rest` when you want the rest. |

### I can't edit a Faceless chapter

**Why:** A step that changes the script or its shots is running, another device saved the chapter first, or you are in a phone browser.

**Fix:**

| Message | What to do |
| --- | --- |
| `The script is being written. Stop it or wait for it to finish to edit.` (or `The visuals are being planned.` / `Pictures are being drawn.`) | Wait for the step, or click `Stop`. |
| `This chapter changed elsewhere. Your edit wasn't saved; the latest version is on screen.` | Make the edit again on the version now shown. |
| `The edit could not be saved.` | Click the paragraph and try again. |
| `No film yet. Editing works on a computer: here you can read and listen to the script.` | Open the project on a computer. Phones are read-only for Faceless. |

### The Faceless `Timeline` button is greyed out

**Why:** `The timeline opens once the script is written.` It needs at least one written chapter, and the script must not be in the middle of being written.

**Fix:** Wait for the script to finish, or `Stop` it.

### My Faceless script has "things to check"

**Why:** A figure in a paragraph isn't in any page the research read, or the paragraph doesn't cite it, or a citation pointed at nothing.

**Fix:** Click the row in the `things to check` card to jump to the paragraph. Reword it, or remove the figure. Or ask `Edit with AI` to fix it from the chapter's facts, or to rewrite the chapter with new research.

### `Express` is greyed out on Film settings

**Why:** `Express isn't available on this server yet.`

**Fix:** Use `Economy`. It costs half as much and can take up to about 20 minutes longer.

### Archive films say "left to the cloud"

*Platform: AIFICIENT DESKTOP only (the desktop app).*

**Why:** The desktop app couldn't hear those films on your computer.

**Fix:** Nothing to do: they are heard in the cloud, and the production goes on. To hear names better on your computer, pick `Turbo · 570 MB` in `Settings > Audio Config > Archive films`.

### Plan the visuals or Produce the visuals won't start

**Why:** The app needs current prices before it starts (`The prices didn't load, so it can't start.`). Or the step isn't priced on the service yet (`It can't start yet: the server has no price for it.`). Or another job runs on the project (`<what is running>. This can start when it finishes.`).

**Fix:** Click `Try again`, or wait for the other job, then start again.

### My film has dark or empty shots

**Why:** Some shots have no picture yet. Planning found nothing licensed for them, or the pictures are not drawn yet.

**Fix:** Open the timeline. The chapter overview's `To check` box lists `Shots with no picture`. Click `Produce the visuals` to draw planned pictures, or give each shot a picture from `Find`, `Draw with AI` or `Files`. Exporting before that makes a draft.

### The export asks "Export a draft anyway?"

**Why:** Something is missing, such as empty shots, paragraphs not narrated, animations not written, or files that are gone. The question lists them.

**Fix:** Click `Export draft` to get a draft with those parts dark or silent. Or click `Not now`, finish them, and export again.

### An archive film was read but not used, and I was charged

**Why:** Reading a film means downloading and watching it whole. A film where nothing fits the shot is still charged, because it was read. The shot keeps what it showed, or uses its fallback.

**Fix:** Untick films you don't need in the `Produce the visuals` summary. A film read once is free for the rest of the project (` · read already, free`).

### AI videos failed on my own GPU

*Platform: AIFICIENT DESKTOP only (the desktop app).*

**Why:** On a 24 GB GPU, shots longer than 6 s fail at 1080p. The `Generate on` picker warns about this.

**Fix:** Set the AI videos to 720p in `Advanced options` > `Video and pictures rate`, or pick `Aificient Cloud`. Keep the app open while your GPUs work.

### A written animation failed

**Why:** It didn't pass its checks after a repair. Nothing was charged.

**Fix:** Change the brief or the moment and click `Write it` again, or pick a template from `Or use a template instead (free)`.

### A map shows today's borders instead of the date I set

**Why:** The date can't be read, no place is given, no map exists for that area and day, or the borders aren't drawn yet.

**Fix:** Read the note under the map's fields. Write the date as `1961`, `1961-08-13`, or `218 BC`, add a place, or click `Draw them` or `Try again`.

### A paragraph says "Changed since it was narrated"

**Why:** You edited its text after it was recorded. The take no longer matches.

**Fix:** Click `Narrate` (or `Again` in the `Edit` tab) to record it again. `Earlier takes` keeps the old recordings.

### My exported film has no credits on screen

**Why:** The `Credits` layer is hidden in `Project` > `Layers`.

**Fix:** Show the layer again (eye button) and export again. Only the changed parts are encoded.

### A share-alike photo went into my Faceless film without asking

**Why:** Since December 17, 2026, Faceless films use photos and footage of every licence, credited, without asking first.

**Fix:** Check the shot's `Source` section. To use something else, search in `Find`, draw a picture, or upload your own file in the shot's `Change the picture`.

### My film's thumbnail didn't appear on YouTube

**Why:** YouTube only shows custom thumbnails from verified channels. Or no option was chosen in the thumbnail editor.

**Fix:** Choose an option (`Choose`) before posting, and verify your YouTube channel. You can also `Download` the thumbnail and upload it on YouTube.

### The desktop export stopped at "larger than 4 GB"

*Platform: AIFICIENT DESKTOP only (the desktop app).*

**Why:** A film exported on the desktop must be under 4 GB to be saved to the project.

**Fix:** Shorten the film, then export again.

### Edit with AI did not do what I asked

**Why:** A step failed, the assistant is waiting for your answer, something else is working on the project, or the request does not fit this kind of project.

**Fix:**

1. Read the timeline under its answer: each step it ran is listed, and a failed one is red with its reason.
2. Look for a card under its answer. Before rendering video, anything destructive, or anything costing more than about 5 credits, it asks with a card and waits: click the action (its price is on the button) or `Decline`, or type your answer.
3. It refuses media changes while a generation runs on this project, here or on another device. The exception is a `Video` Short generated on another computer that is only waiting for its clips in the cloud queue. In a Faceless film it also refuses while a job is running. Wait for it, or ask it to stop the generation or the job.
4. An animated short has no cast, assets, still images, or rendered clips. An Edit also has no captions, title font, or animation quality. A silent UGC ad has no spoken lines or voice. Ask for what that kind of project has instead.
5. One message runs up to 12 steps, and it remembers the last 10 messages. For a long job, ask it to continue. If it seems lost, click `Start over` (twice) and ask again in one message.
6. It reads text only. In a Short or a UGC ad, name the scene that looks wrong and it looks at the frames itself; in a poster it already sees the poster and the first frame.

### My conversation with Edit with AI is gone or missing messages

**Why:** `Start over` was clicked, here or on another device, or the project was deleted.

**Fix:**

1. Open the window and wait for `Loading the conversation…` to finish before you type.
2. A deleted conversation cannot be brought back. The project itself is not affected: ask again.

### The assistant's question has no buttons, or they are greyed out

**Why:** Only the card on the latest message can be answered, and only while the assistant is not working. A card the conversation has moved past stays dimmed. A card that shows `Not enough credits` in its place is waiting for credits.

**Fix:** Wait for the assistant to finish, or just type your answer ("yes, render it"). If the conversation moved on, ask for the action again. For `Not enough credits`, get credits with the card's button; the question comes back once your balance covers the price.

### The assistant says a scene has nothing to look at

**Why:** The scene has no clip and no still or storyboard yet, or (on an old card) the picture is no longer kept.

**Fix:** Generate the scene's picture or clip first, then ask again. For an old card, ask it to look again.

### My skill is not being followed

**Why:** It is switched off, the project's assistant uses its own selection, or the skill asks for something the AI does not write in that mode.

**Fix:**

1. Check the `Skills` pill, which shows how many are on (a sent message shows a puzzle glyph with the count). At most 10 can be on at once.
2. In a project's `Edit with AI`, the assistant has its own selection, which starts from the skills the project was planned with. In a Faceless film that selection is also what a script job writes with: set it before you start or rewrite the script.
3. In Shorts a skill shapes the story and narration, not the pictures: put visual wishes in the brief, or ask `Edit with AI` to change the scenes (see "What Skills Shape").
4. A skill never overrides the app's rules or the facts of a Faceless film. Write it as a preference ("open with a question"), and keep it short and specific.

### Ask AI says it doesn't have the answer

**Why:** This guide does not cover the question, so the assistant replied `I don't have the answer in the guide. I've sent the conversation to the team to improve future answers.`

**Fix:**

1. Rephrase the question with the name of the screen, button, or message you see.
2. For a change to your open project, use `Edit with AI` instead: `Ask AI` only explains.
3. The conversation has already been sent to the team; nothing else is needed from you.

### Publishing to social accounts

For the full walkthrough of the Publish dialog (compose, review, scheduling, and Posts), see "Publishing the Final Video".

**Why:** A missing final video, an account that is not connected or whose access expired, a network not switched on yet, or an error reported by the network.

**Fix:** match your case:

| Problem | What to do |
| --- | --- |
| There is no `Publish` button | It appears, beside `Download`, only once the project has its video: a story's final video, a poster's animation, or a UGC ad's final cut. Finish generation first. |
| No accounts to post to | Click `Connect <network>` in the dialog, or connect one in `Settings > Social Accounts`. Instagram needs a professional (Business or Creator) account; YouTube needs a Google account with a channel. |
| The desktop app does not show the account I just connected | Finish signing in in the browser window that opened, then switch back to the app; it picks the account up then. |
| A network's tab shows `Pending` / `Publishing to … is temporarily off` | Publishing to that network is switched off for now. Download the video and post it from the network's app meanwhile; the tab comes back on by itself. |
| An account shows "Access expired — reconnect" | The network stopped honouring Aificient's access. Click **Reconnect** (in the dialog) or the amber refresh/reconnect icon in `Settings > Social Accounts`, and sign in again. |
| `Continue` stays disabled | The footer names what is missing — for example `Choose who can see this video.`, `Write a caption.`, or `Add a title.` |
| TikTok only offers `Only me` | TikTok is limiting what Aificient may post for that account, so posts can only be private (`Only me`) and the review step says so. The TikTok account itself must then be set to private. |
| TikTok refuses the video as too long | TikTok sets a maximum length per account; the dialog shows it. Post a shorter video. |
| A post shows `Failed` | Read the error text under it in **Posts**. Transient errors are retried automatically (`Retrying soon`); otherwise fix the cause and post again. |
| I closed the Publish window or the app | The post keeps going on Aificient's servers. Reopen `Publish` > **Posts** to follow it. |
| I want to stop a post | **Cancel** a scheduled post in **Posts** before it starts. A post that is already uploading cannot be stopped. |
| Scheduling won't accept my time | Scheduled posts must be at least ~5 minutes ahead and no more than 60 days out. |

> **Note:** Publishing goes through each network's official API, run by Aificient's servers. You sign in on the network itself, so Aificient never sees your password; access tokens are kept encrypted on Aificient's servers and deleted when you disconnect.

### Rename project fails

*Platform: AIFICIENT DESKTOP. In the AIFICIENT IOS APP, rename from the project's `Settings` tab > `Project` > `Rename`, or long-press the project in the side menu.*

**Why:** The runtime or cloud API that owns the project is unreachable.

**Fix:** Rename from the project list context menu. If it fails, check that the owning runtime or cloud API is reachable, then try again.

### The what's new card did not come back

**Why:** Each card is shown once per account and is marked as seen the moment it appears.

**Fix:** Nothing to do. It cannot be reopened, on this device or any other.

### The introduction tour did not appear

**Why:** It starts on its own only for an account less than 14 days old, on the home screen, once billing has loaded, and only once per device or browser.

**Fix:** Replay it any time from `Settings > General > Introduction tour > Replay`.

### A project is missing from the sidebar

*Platform: AIFICIENT DESKTOP. In the AIFICIENT IOS APP the side menu lists ten projects per section with `Load more`; the round search button finds any project.*

**Why:** Each section shows its 8 most recent projects at first, a folded section hides its rows, and a pinned project is listed only under `Pinned`.

**Fix:**

1. Unfold the section from its chevron, then use `Load more` at its foot.
2. Check `Pinned` at the top of the list.
3. Use the magnifying glass (`Search projects`): the search covers every project on your account. Opening a found project adds it to the sidebar.

### "Could not update the pin"

*Platform: AIFICIENT DESKTOP only.*

**Why:** The pin could not be saved on your account (for example, the connection dropped). The project goes back where it was.

**Fix:** Check your connection, then choose `Pin to top` or `Unpin` again.

### The left sidebar or the right panel disappeared

*Platform: AIFICIENT DESKTOP only.*

**Why:** It was hidden with `Hide sidebar` or `Hide panel`. The app remembers that on this device.

**Fix:** Click the small tab on the window's edge: `Show sidebar` on the left, `Show panel` on the right.

### A job looks idle after the app reloaded

**Why:** Long jobs on one item keep running on the server through a reload, and the app follows them again when you reopen the project, on the same device or browser.

**Fix:** Reopen the project and wait a moment for the card to show the job again. Do not start it a second time. On another device the job is not shown until it ends; its result then appears in the project.

### My brief from aificient.io did not appear

*Platform: AIFICIENT DESKTOP only (the web app).*

**Why:** Composer links work in the web app only, wait for up to 30 minutes, and must be signed in to in the same browser tab.

**Fix:** Go back to aificient.io and click the prompt again, then finish signing in in the tab that opens. The brief is placed in the composer, never sent: press send yourself.

### Some words stay in another language after translating the page

*Platform: AIFICIENT DESKTOP only (the web app in a browser).*

**Why:** Your browser's translator changed the page's words; the app keeps working, but a translated word can be left behind when the app updates that part of the screen.

**Fix:** Reload the page, or turn the browser's translation off for the app. The app itself is in English.

### No Live Activity shows on my iPhone

*Platform: AIFICIENT IOS APP only.*

**Why:** Live Activities are off for Aificient in the iPhone's Settings, or the run was started on another device and the iPhone has iOS 17.0 or 17.1 (other devices' runs need iOS 17.2 or later). Signing out removes every card, and a finished card leaves after 30 minutes (an hour after `Finished with problems`).

**Fix:** In the iPhone's Settings, open Aificient and turn on Live Activities. Update iOS to 17.2 or later to see runs from your computer. The generation goes on either way: follow it on the project's run card or in `Generations`.

### I get no notification when my video is ready on iPhone

*Platform: AIFICIENT IOS APP only.*

**Why:** Notifications are off for Aificient in iOS, or the alert you expected is one of the two the app posts itself: `Video ready` is off by default, and `Project finished` covers runs on this phone while the app is open. News about the project on your screen arrives silently. Alerts from Aificient's servers (another device's run ending, clips ready, the bell's notices) depend only on the iOS permission.

**Fix:** Open `Settings > Notifications` and tap `Send test notification`. If it says `Blocked — allow notifications for Aificient in iOS Settings.`, tap `Open iOS Settings` and allow them. Turn on `Video ready` if you want an alert for every finished clip. The bell keeps every notice for 30 days.

### I can't find Edit with AI on my iPhone

*Platform: AIFICIENT IOS APP only.*

**Why:** In the iOS app the assistant is the glass capsule with the atom in the project's **top bar, at the right**, beside the share button and the bell. It shows once the project has loaded, only on the project's own page (not on a scene's page), and not in Faceless films.

**Fix:** Go back from the scene to the project page and look at the top bar. To change a Faceless film with AI, open it in AIFICIENT DESKTOP.

### My iPhone has no `Resume Generation` button

*Platform: AIFICIENT IOS APP only.*

**Why:** `Resume Generation` is AIFICIENT DESKTOP's button. The iOS app has one next-step button on each project page that always offers what is missing.

**Fix:** Tap the next-step button (`Generate images & voices`, `Render the video`, `Animate N scenes`, `Generate the video`, `Finish the video` or `Join the final video`). It makes only what is still missing.

### My UGC ad stopped when I left the iPhone app

*Platform: AIFICIENT IOS APP only.*

**Why:** Aificient Cloud finishes a Short or a poster by itself when you leave the app, but not a UGC ad. Clips already sent keep rendering; the finished cuts and the final video wait for the app. If nothing renders and the app stays away for about 20 minutes, the run is closed (`Paused. Open the project to carry on` under the bell).

**Fix:** Open the ad. When every clip is in, it finishes the video by itself; otherwise tap `Generate the video`, and only the gaps are filled.

### The iPhone app keeps asking "How your videos are made"

*Platform: AIFICIENT IOS APP only.*

**Why:** AI data sharing is not allowed on this iPhone for this account, so anything that needs AI (a chat message, a generation, `Edit with AI`, cloning a voice, the Support Assistant) asks first. The answer is kept per account on each phone, and everyone is asked again when the list of AI services changes.

**Fix:** Tap `Allow` on the card, or turn it on in `Settings > General > AI data sharing`. With `Not now` you can still watch, rename, delete and publish what you already made.

### `Restore` finds nothing on my iPhone

*Platform: AIFICIENT IOS APP only.*

**Why:** The App Store is signed in with an Apple Account other than the one that bought the plan, the plan was bought on the web (it needs no restore), or the subscription is shared through Family Sharing, which Aificient can't use.

**Fix:** Sign in to the App Store with the Apple Account that paid, then tap `Restore` again. For a web plan, just sign in with the same Aificient account. For a family-shared plan, subscribe with your own Apple Account.

### The iPhone app shows `Time to update`

*Platform: AIFICIENT IOS APP only.*

**Why:** This version of the app no longer works with your account.

**Fix:** Tap `Update on the App Store`, update, and open the app again: you pick up where you left off.


## 36. Recommended Workflows

> **Platform:** Steps are written for AIFICIENT DESKTOP. In the AIFICIENT IOS APP the same workflows use the controls in each section's `AIFICIENT IOS APP` part and in "AIFICIENT IOS APP: Where Things Are" (section 32).

Step-by-step paths through common jobs; each feature's own section has the details.

### Fast Preview Workflow

Use this when you want to inspect assets before video rendering.

1. Create a concept.
2. Turn on `Images and audio only` (`Voices only` in a `3D Animation` short).
3. Review images and narration.
4. Rewrite weak scenes or characters.
5. Resume generation later with a ready GPU.

### Full Video Workflow

Use this when you want a final video immediately.

1. Create or select a concept.
2. Choose aspect ratio and resolution.
3. Select one or more ready GPUs (pick several to split the render and finish faster), or choose Aificient Cloud by itself when available.
4. Choose `Lite` for speed and lower VRAM, or `Pro` for best quality.
5. Start generation.
6. Monitor the canvas.
7. Download the final video with `Download` at the bottom of the right sidebar, or from the `Output` node.

### Scene Fix Workflow

Use this when only one scene needs changes.

1. Select the scene.
2. Click the text, image, audio, or video node you want to change.
3. Rewrite or delete the asset.
4. Resume generation.
5. Review the updated scene and final output.

### Character Reuse Workflow

Use this when you want consistent characters across projects.

1. Create a character in Character mode (it lands in the library), or save a project character from its card with `Library`.
2. Pin it when creating a new concept, or add it to an existing story from `Add character > Library`.
3. Generate the project.
4. Review scenes where the character appears.
5. If the character needs a project-only change (a different outfit, a scar, an older look), click `Project variant` on its card and edit the copy.

### Add a Character Mid-Project Workflow

Use this when a story needs someone who was not in the original script.

1. Click `Add character` under the cast column. Describe them (`Manual`), let the AI write them from a prompt or reference photos (`AI`), or pick one from `Library`.
2. Click `Regenerate images + audio` in the confirmation (or `Resume Generation > Images + Audio only`) to render the reference image and check the look. Nothing else regenerates yet.
3. Adjust with `Edit` if needed. `Keep the current look as reference` keeps the face while you change details.
4. Open the `Cast` strip on each scene the character belongs in and `Save cast`. Those scenes regenerate their image and video on the next run.
5. `Resume Generation` to rebuild the affected scenes and the final video.

### Brand or Product Placement Workflow

Use this when a real product, logo, or location must appear consistently.

1. In the Shorts composer, attach the packshots and location photos with the `Assets` pill (up to 8), then describe the video.
2. Read the plan card's `Assets` block and the asset chips on each scene row. Ask for corrections in chat if the product should appear elsewhere.
3. Generate. Uploaded assets are never regenerated: what you uploaded is what the image model is shown.
4. On the canvas, fine-tune: `Edit assets` on a scene to add or remove the product, or open the asset's tile and use `Place with AI` (`show it wherever the chemist is drinking`).
5. Missing something? `Upload an image` or `Create from a prompt` on the `Assets` card adds new assets at any time.
6. `Resume Generation` to rebuild only the scenes you changed.

### Consistent Wardrobe Workflow

Use this when a character must wear the same outfit in every scene.

1. Add the outfit to the asset base (upload a photo of the garment, or `Create from a prompt` with kind `Wardrobe`), or attach a reference photo when adding the character.
2. On the character card, `Add outfit` and select the asset (up to 3 per character). Saving regenerates the character's image and the scenes they appear in.
3. `Resume Generation > Images + Audio only` to review the new look before spending render time.
4. `Resume Generation` with a runtime to re-render the affected clips and the final video.

### Swap the Narrator Voice Workflow

Use this when the script is right but the narrator is not.

1. In the project's `Settings` tab, click `Change` under `Narrator`, or open the `Narrator` card on the canvas and click `Change voice`.
2. Pick a voice native to the script's language, a `Global` voice, one of `My voices`, or `Automatic`. Or `Browse thousands more voices` and pick one from the `Voice library` (it is saved to your shelf at the same time).
3. Read the `Change narrator` confirmation: it tells you how many scenes are re-recorded and the approximate credits. Images and rendered clips are kept; in a `3D Animation` short or an `Edit`, each scene is filmed again as it is, in time with the new voice.
4. Click `Change and re-record`. The narration is re-recorded straight away.
5. `Resume Generation` to re-render only the clips whose new narration no longer fits, and to stitch the final video again. A `3D Animation` short or an `Edit` that was finished does this on its own.

### Animate an Existing Poster

Use this when you already have finished artwork.

1. Open `Poster` mode and select `I have a poster` at the right end of the composer's top row.
2. Attach the poster image (or drag it onto the home screen) and describe how it should move.
3. Pick a clip length in the settings pill, then send the prompt.
4. Refine the plan in chat until the motion reads right.
5. `Create project`, choose the resolution, the mode (`Lite`, `Pro`, or `Max`), and one runtime, then `Start generation`. If the poster is a photo of a real person, use `Lite`.
6. Download the animation, or `Publish` it, from the `Final video` node.

### Design and Animate a Poster From Zero

Use this when there is no artwork yet.

1. Open `Poster` mode and select `From zero`.
2. Describe the poster, pick a design style (or keep `Auto`), attach up to 5 references (each pinned character counts as one), and pick the length.
3. Review the plan's three prompts and its style, and refine them in chat. To try another style, pick it and send a correction.
4. `Create project`, choose the aspect ratio, and turn on `Images only` if you want to inspect the poster before spending render credits.
5. Check the designed poster and first frame on the canvas. Rewrite a prompt and regenerate the images if needed; the previous poster stays in its earlier versions.
6. Use `Resume Generation` > pick a runtime > `Add to render queue` to render the animation (`Pro` and `Max` render on Aificient Cloud only).

### Product Ad From a Shop Page

Use this when you sell something online and want a creator-style ad for it.

1. Open `UGC` mode. In the `Assets` pill, paste the product's page into `Product URL` and `Import` it. Open the product card to check the photos, the name, the price, and the key points.
2. Optionally add photos of the places to film in and mark them `Location`, pin a creator with `Characters` (the first person leads), and pick a `Voice` and an `Angle` (or `Silent` for a showcase where nobody speaks).
3. Describe who it is for and the offer, and send. Refine the ad plan in chat ("punchier hook", "add a demo shot", "shorter lines").
4. `Generate`, then turn on `Generate storyboard only` and `Create storyboards` to check every shot as four sketches before paying for video.
5. On the board, fix what needs fixing: open a scene to change its line, camera, or place, play its read line, or `Redraw` a storyboard.
6. `Resume Generation` > `Generate video`. Render a complex scene on `Pro` from its clip node if Lite is not enough.
7. Add on-screen texts in the scenes' `Texts` tab and pick the transitions, then `Stitch Final Video`. Download the ad with `Download` at the bottom of the sidebar (or from the `Output` node), or post it with `Publish`.

### Crazy Hook Ad

Use this when you want an ad that stops the scroll.

1. Open `UGC` mode and switch on `Crazy hook` (at the right end of the strip above the text box). Pick a `Hook idea` (or leave `Surprise me`) and a length.
2. The hook is silent by default, with the twist written on screen. To have it spoken, open the settings pill and set `Speech` to `Spoken`, then pick a `Voice`.
3. Attach clear photos of the product (no people) and describe what you sell and who it is for.
4. Read the `Hook` block of the plan (the event, the reveal, and the twist) and refine it in chat ("a bigger event", "a faster reveal").
5. Check the storyboards: the last panel of the event shows its kicker.
6. Generate with `Max` if the chaos needs more believable physics, or render the key scene alone on `Max`.

### Edit a Project by Asking

Use this when you know what you want changed but not where the button is.

1. Open the project and press `Ctrl+K` (`⌘K` on a Mac), or click `Edit with AI` in the bottom-right corner. In a Faceless film's timeline, open the `AI` tab.
2. Ask for the change in plain words, several at once if you like ("regenerate the image of scene 2, make scene 3's narration more dramatic, and turn captions on").
3. Read the timeline under the answer to see what it did. Before rendering video, anything destructive, or anything costing more than about 5 credits, it shows a card with the price on its button: click it to go ahead, or `Decline`.
4. Keep working on the board while it works; `Stop` ends the current turn.
5. In an animated short, say whether a change is for one scene ("make the label bigger in scene 2") or for the whole film ("make the rocket red"): the whole-film change costs one price for every scene.
6. If a scene looks wrong, just say so ("scene 3 looks off"). In a Short or a UGC ad it looks at the scene's frames first, tells you what it sees, and proposes the fix.

### Fix a Scene That Looks Wrong

Use this when a finished scene of a Short or a UGC ad does not look right and you are not sure what to change.

1. Open `Edit with AI` and say which scene and what bothers you, even vaguely ("scene 2 looks cheap", "her hand looks strange at the end of scene 4").
2. The assistant looks at the scene's frames; the card under its answer shows what it saw. Click the card to check the frames yourself.
3. It names what it sees wrong and the change it would make. For a paid change it shows a card with the plan and the price.
4. Click the action to go ahead, `Decline`, or type a different fix.
5. When the scene is done, ask it to finish the video if you want the final.

### Keep Your House Style With Skills

Use this when every video should sound and be structured the same way.

1. Open `Settings > Skills` > `New skill` and describe the rule in your own words ("open with a bold question, short sentences, end with a call to action to my site"). The AI writes the skill and names it.
2. Group skills into sections (`Brand`, `Kids`, `UGC`…) if you keep several.
3. Switch them on from the `Skills` pill before you send a brief. They stay on for the next chats on this device until you switch them off.
4. In a project's `Edit with AI`, the skills the project was planned with are already on. In a Faceless film, check them there before you start or rewrite the script: the script is written with them.

### Polish the Cuts With Transitions

Use this when the scenes are right but the joins feel abrupt.

1. On the canvas, find the join node between the two scenes (`Scene N-1 → N`) and click its transition row.
2. Hover the tiles to preview them, pick one, set its `Length` (and direction for `Slide` or `Wipe`), and `Apply`.
3. Repeat for the other cuts, or ask `Edit with AI` to suggest transitions.
4. `Stitch Final Video`: only the final cut is rebuilt; no scene renders again.

### Add Music to a Short or an Ad

Use this when your Short or UGC ad is stitched and you want music under it.

1. On the board, click `Add music` on the `Music` node, between `Stitch` and `Output`.
2. In `My music`, click `Create with AI`. Keep `From my video` and click `Write it for me`, read the description, then `Compose`. Or open `My own idea` and describe the mood, the instruments and the pace. To use your own track, click `Import` instead.
3. When the song appears in `Your songs`, play it, then press its `+` to lay it at the playhead, or drag it onto the music lane.
4. Drag the clip's sides to fit the part of the video you want, Alt-drag it to pick the part of the song, and drag its level line down if it covers the voices. Play it back over the video.
5. Click `Save to the video`. Wait for the `Music` node to read `In the final video`, then `Download` or `Publish`.

### Start From a Prompt on aificient.io

1. On aificient.io, click a prompt or its generate button.
2. If you are not signed in, sign in on the page that opens (`Sign in to make your <short|ad|poster|film>.`), in the same tab.
3. The web app opens on a fresh chat of that mode with the brief and its settings in the composer. For an ad, the product page is imported into `Assets` by itself.
4. Change the brief or any setting if you like, then press send. Nothing is sent before you do.
5. Continue as in any chat of that mode.

### Animated Short Workflow

Use this when the video should be a 3D or 2D animation rather than AI footage, for example an explainer.

1. In `Shorts`, pick `3D Animation` with the format button before you write anything.
2. Pick a look with the Style pill (`Animation style`), and optionally attach your logo or a product (up to 3 pictures).
3. Send the brief, then refine the script in chat.
4. Click `Generate`. Pick `Animation quality` and, if offered, a `Title font`. Turn on `Voices only` if you want to hear the narration first.
5. Click `Start generation`. Watch the `Film assets` card, then the scenes, fill in on the board.
6. Fix a single scene with `Adjust` or `Redo` on its clip; change something every scene shares with `Change the whole film`.
7. Click `Stitch Final Video`, then `Download` or `Publish`.

### Edit Short Workflow

Use this for a fast edit of real photos: a biography, a rivalry, a comeback, a list of facts.

1. In `Shorts`, pick `Edit` with the format button before you write anything.
2. Pick a look with the Style pill (`Edit look`: `Epic`, `Magazine`, `Case File` or `Hype`), and optionally attach up to 3 of your own photos with `Photos`.
3. Send the brief, naming the people, places, years and figures it is about. Refine the script in chat.
4. Click `Generate`. Turn on `Voices only` if you want to hear the narration first.
5. Click `Start generation`. The first scene gathers the film's pictures in the `Assets` box, then the other scenes are cut.
6. Check the `Assets` box: fix a `Not found` picture or swap a photo, then `Update scene N`. Change a scene with `Adjust` or `Redo` on its clip.
7. Click `Stitch Final Video`, then `Download` or `Publish`.

### Bring Back an Earlier Version of a Scene

Use this when a new render, an adjustment or a delete made a scene worse.

1. Wait until the scene is not being made.
2. Click the history pill in the top-left corner of the scene's raw clip.
3. Play the versions, then click `Use this one` on the one you want. The current clip stays in the list.
4. Rebuild the final video with `Stitch Final Video` (or `Resume Generation`).

### Research a Short From the Web

Use this for a Short about the news, something recent, or figures that must be current.

1. In `Shorts`, open the settings pill and set `Web search` to `Always` (or leave `Auto`, which searches when the subject needs it).
2. Send the brief. The chat shows `Searching the web`, `Reading the sources`, then `Checking dates and figures`.
3. Open the `N sources` chip on the plan card to check the pages the script was written from.
4. Refine the script in chat; ask for any fact you want checked.

### Bring Back an Earlier Poster

Use this when a regenerated or rewritten poster came out worse than before.

1. Wait until nothing is generating for the poster.
2. On the canvas, click the badge in the top-left corner of the `Poster` node (the `First frame` node for an imported poster).
3. In `Earlier versions`, play or compare the versions with the `Current` one.
4. Click `Use this one` on the version you want. The one you replace stays in the list.
5. If the version had no animation, use `Resume Generation` to render one.

### Fix a Slipped Word in a UGC Clip

Use this when a clip says one or two words wrong, or says a word twice.

1. On the clip node, read the `The read slipped: …` strip and play the clip to confirm the slip.
2. Click `Fix pronunciation`. The flagged and extra words are already picked; tap any other word that sounds wrong.
3. Check the footer (`To fix: …`, `To cut: …`) and the price, then click `Fix N word(s)` (or `Cut N word(s)`).
4. Play the fixed clip. If you prefer the original, click `Undo` on the `Fixed` chip (free).
5. Run `Stitch Final Video` if the final video does not update by itself.

### Silent Product Showcase

Use this when the ad has to work with the sound off: feeds, autoplay, or a product that shows best in action.

1. Open `UGC` mode. Add clear photos of the product (no people) and, if you like, of a real place, marked `Location`.
2. Pick `Silent` in the `Angle` pill. The `Voice` pill disappears.
3. Describe what you sell and the offer, and send. The plan card says `Silent`, and each scene shows its sound cue and the words written on it.
4. Refine in chat ("open on the pour", "a closer detail shot").
5. `Generate`, pick the aspect ratio and quality, and create the project.
6. On the board, open a scene's `Texts` tab to restyle or reword its text, and pick a font from the font list.
7. `Resume Generation` > `Generate video`, then `Download` or `Publish` from the sidebar footer.

### Documentary Film Workflow

Use this when you want a researched, narrated film of 10 to 45 minutes.

1. Click `New project`, pick `Faceless`, and leave `Kind of film` on `Documentary`.
2. Set the length and language in the settings pill. Pin up to 4 characters if the film should feature them.
3. Describe the subject and what makes it worth watching, then send it.
4. Read the outline card: the angle, the chapters and `How it will be told`. Refine it in chat, or pick one of `Other ways to tell it`.
5. Click `Continue`. Pick the `Narrator`, the `Style`, `Pictures` (`Real + AI` for a documentary) and `Animations`. In `Advanced options`, set how much is video, the pacing and `Economy` or `Express`.
6. Click `Write the script` and watch the `Research` panel. You can close the app meanwhile.
7. Open the `things to check` card and fix each paragraph it lists, by hand or with `Edit with AI`.
8. Read and listen to the chapters. Click a paragraph to edit it.
9. Click `Narrate` in the `Voice` step, then go on to the visuals (see "The Visual Plan").

### Story Film Workflow

Use this for a narrated story told with pace.

1. In `Faceless`, set `Kind of film` to `Story`, then the length and language, and pin the characters the story follows.
2. Send the story's idea. Only chapters that state real facts are researched; a globe marks them on the outline card.
3. Refine the outline, click `Continue`, pick a narrator and a `Style`. Use `Only AI` for a fully drawn film, or keep `Real + AI` for a real photo where the story needs one.
4. Click `Write the script`, then edit, narrate and go on to the visuals as for a documentary.

### Produce a Faceless Film

Use this when your Faceless script is written and you want the finished film on YouTube.

1. On the `Script` view, open the guide card's `Voice` step and click `Narrate`. Listen to each chapter with its play button. Fix any paragraph and narrate it again.
2. Open the `Visuals` step and click `Plan the visuals`. Read the summary and click `Start planning`.
3. Click `Produce the visuals`. In the summary, untick any archive films you don't need. On the desktop, pick `Aificient Cloud` or your GPUs under `Generate on`. Click `Start`.
4. Switch to `Timeline`. Watch each chapter and work through its `To check` list. Replace stand-ins and empty shots from `Find`, `Draw with AI` or `Files`.
5. Adjust what you want:
   - camera moves
   - transitions on the cuts
   - animations (`Improve with AI` for words, templates for free)
   - the animation colour and background in `Project` > `Animations`
6. Click `Plan the animations` if the film has none yet, then produce them.
7. Open the `Music` tab and pick library tracks (free), your own file, or `Compose with AI`. Set `How loud, under the voice`.
8. Turn on `Subtitles` > `In the film` if you want them burned in.
9. Click `Make thumbnail`, edit your favourite option, and click `Choose`.
10. Click `Export film`. It is free on the desktop and priced on the web. After later edits, `Export again` encodes only what changed.
11. On the film card, click `Publish`. Check the filled-in title, description and `Altered or synthetic content`, then post.

### Check a Faceless Script by Asking

Use this before you plan the visuals or export a Faceless film.

1. Open the film and click `Edit with AI` (or the `AI` tab in the timeline view).
2. Click `What should I check before this goes out?`. The assistant lists the paragraphs flagged for a figure with no source, or one the paragraph does not cite.
3. Ask it to fix each one ("cite the census figure in chapter 2", "reword that sentence"). Editing a paragraph is free.
4. For a fact the chapter's research does not hold, ask it to research the chapter again with an instruction. It quotes the price first, and the rewrite runs on the server for a few minutes.
5. Ask it to narrate the paragraphs you changed.

### Publish a Finished Video

Use this to post a story, poster animation, or UGC ad to TikTok, Instagram Reels, or YouTube Shorts.

1. Connect your accounts once in `Settings > Social Accounts` (or from the dialog with `Connect <network>`).
2. Finish the project. When the video exists, `Publish` appears beside `Download` at the bottom of the right sidebar.
3. Click `Publish`, choose the network tab and the account.
4. Write the caption with `#hashtags`, or click `Generate` for an AI draft; on YouTube add a title.
5. Set the network's options (on TikTok, `Who can see this video` is required), then `Continue`.
6. Pick the cover or thumbnail, choose `Now` or `Schedule`, and click `Publish now` / `Schedule`.
7. Close the dialog if you like; follow the post in `Posts`.

### Finish a Project on the Free Trial

Use this when your welcome credits ran out partway through a project.

1. Open the unfinished project and watch what is ready, or click `Start free trial` on the out-of-credits card.
2. On the `Complete your project` card, click `Start free trial` and save your card in the secure checkout.
3. Back in the app, click `Finish my project` on the result card.
4. Select `Resume Generation` to render the remaining scenes and the final video.

## 37. Glossary

> **Platform:** AIFICIENT DESKTOP and AIFICIENT IOS APP. Where a term belongs to one app, its entry says so.

Terms used across this guide, in alphabetical order.

### 3D Animation (Animated Short)

One of the three formats of a Short: each scene is a 3D or 2D animation written in code, checked, and filmed in sync with its narration, in one of 12 looks. No GPU is needed; scenes are changed with `Adjust`, `Redo` and `Change the whole film`.

### Aificient Cloud

The subscription-backed render service, available on initial render settings and from `Resume Generation` for eligible scene videos (in AIFICIENT DESKTOP), and the only render service in the AIFICIENT IOS APP. It uses credits and has its own queue, separate from local and rented GPU queues.

### AIFICIENT DESKTOP

This guide's name for the computer app: the desktop app for Windows and macOS and the web app at app.aificient.io, including the web app in a phone browser. It has the left sidebar, the canvas of nodes, the right scene sidebar and `Resume Generation`. See "Two Apps, One Account".

### AIFICIENT IOS APP

This guide's name for the native app for iPhone and iPad from the App Store (iOS 17 or later): the same account, projects, characters, voices, skills, credits and plan, with Shorts, Poster, UGC and Character modes, `Edit with AI`, music, publishing, Live Activities, cloud rendering only, and App Store billing. It has a side menu and project pages with tabs instead of a sidebar and canvas, and it does not make or edit Faceless films. See "The AIFICIENT IOS APP at a Glance".

### Animation Quality

How hard each scene of an animated Short is worked: `Low` (a quick draft), `Medium` (frames checked and fixed once, the default) or `Max` (checked like a director would and fixed twice). Each level has its own flat price per scene.

### Archive Film

A long film from a free archive (Wikimedia Commons, NASA, DVIDS, Pexels, Pixabay) that a Faceless film's visual plan proposes for its shots. It is read only after you agree in the production summary, at a flat price per film. A film the project read once is free to use again. On the desktop, its sound is heard on your computer at no cost. See "Archive Films".

### Asset

A generated file such as an image, audio clip, scene video, or final video. Not to be confused with a project asset (see "Project Asset / Asset Base").

### Automatic Voice

The narrator setting that lets the service choose the library voice for the script's language and accent, honouring the `Automatic voice accent` rows in `Settings > Audio Config`. Shown as `Automatic` on the `Narrator` card and in the pickers.

### Caption Template

A way of drawing a UGC ad's captions: whole phrases in mixed fonts and sizes around one key word, with its own entrance for each word. Four templates (`Editorial`, `Bold stack`, `Pop chaos`, `Signature`), chosen in the ad's `Settings` tab; `Classic` is the usual captions. Scenes can be kept classic one by one.

### Cast

The characters that appear in a scene, shown as chips on the scene card and edited with `Edit cast`. Changing a scene's cast regenerates its image and video; narration is kept.

### Chapter (Faceless)

One part of a Faceless film's outline and script, with a title, a goal and a length of at least a minute. A film has 3 to 14. Chapters are researched and written one at a time, and each can be rewritten through `Edit with AI`.

### Cloned Voice

A narrator voice created from your own recordings in `Settings > Voices`; how many you can keep depends on your plan. It appears under `Cloned` in the `My voices` tab of every voice picker, and any scene whose narrator names it is narrated with it.

### Crazy Hook

A UGC ad that opens on something impossible, an absurd event filmed like real footage, that reveals what you sell. A switch in UGC mode, with its own `Hook idea`, lengths of 10–30 seconds, and a `Speech` setting that is `Silent` by default.

### Custom Plan

A plan agreed with a company: its own price and monthly credits, paid through a link from Aificient, shown under its own name in `Settings > Usage`. It is not one of the plan cards and is managed with `Manage billing`.

### Daily Credits

A free top-up that accounts on a plan or trial can claim once per calendar day (reset at 00:00 Europe/Madrid) from the sidebar card, the daily popup, or the out-of-credits card. It always takes a click.

### Draft Film

A Faceless film exported before it is finished. Missing shots show dark. Its card reads `Draft film`. Export again once the film is finished.

### Earlier Versions

The media a project had before it was made again, deleted, or made out of date, kept so you can bring it back. Each Shorts scene keeps its last 10 clips (with their pictures or animations), each UGC scene its last 10 takes (`Earlier takes`), and each poster its last 10 versions of the poster, first frame and animation together. Open them from the badge in the top-left corner of the node, and click `Use this one` to swap a version with the current one; nothing is charged. See "Earlier Versions of a Scene", "Earlier Takes" and "Earlier Versions of a Poster".

### Edit (Short format)

One of the three formats of a Short: real photos of the people, places and things the story names, found in photo libraries, cut out and cut to the voice, with giant words behind them and captions in front. Four looks (`Epic`, `Magazine`, `Case File`, `Hype`). Its pictures live in the `Assets` box; real people are never made or altered with AI.

### Edit with AI

The in-project assistant in the bottom-right corner of the board (`Ctrl+K` / `⌘K`), or the `AI` tab of a Faceless film's timeline. It works in Shorts, Poster, UGC, and Faceless projects. It changes the open project when you ask, runs the same actions as the buttons, asks with a card (price on the button) before anything costly, can look at a scene's frames in Shorts and UGC ads, and spends credits for the media it makes and a little for each step of its own. Its conversation is saved with the project and is the same on every device until you click `Start over`. Not to be confused with the Support Assistant.

### Faceless Film

A narrated film of 10 to 45 minutes in chapters, a documentary or a story, with no presenter on screen. It is made step by step in the cloud: outline, script, voice, visuals, film. See "Faceless Films".

### Film Assets

The place and the things that come back in an animated Short, built once before the first scene so they look the same in every scene. Shown on the `Film assets` card; changed for every scene at once with `Change the whole film`. An Edit has no film assets: its pictures are in the `Assets` box.

### Film Settings

The form between a Faceless outline and its script: `Narrator`, `Style`, `Pictures`, `Animations` and `Advanced options`. `Write the script` creates the project from it.

### Final Output

The completed video shown in the Output node.

### Finished Cut

A UGC scene's clip with its captions and on-screen texts burned in. The final ad is stitched from the finished cuts (or the plain clips where none is needed).

### First Frame

The opening image of a poster animation, derived from the finished poster. The animation runs from the first frame back to the poster.

### Font Picker

The one list used for every font choice: captions in every mode, UGC scene texts, and the title font of an animated Short. It holds 94 fonts in 13 groups, each drawn in its own face, with `Search fonts` at the top.

### Free Trial

A time-limited trial of one plan: save a card, receive the trial's credits at once, pay nothing until the trial ends. Its buttons carry a gift-box glyph. It is offered in the app, on the `Complete your project` card after you watch an unfinished project, and once by email.

### Generation Run

A record, kept by the service, of one project being generated on one device (the desktop app, the web app, or the iOS app). In AIFICIENT DESKTOP other devices show it as a `Generating on <place> N%` chip; in the AIFICIENT IOS APP as the project's run card (`Generating from <device>`). They wait for it; only the device running it can stop it.

### Generation Speed (`Economy` / `Express`)

How a Faceless script's research and review run. `Economy` waits in line at half price and can take up to about 20 minutes longer. `Express` starts at once at full price.

### Global (Library) Character

A character that lives in your library and is referenced by a project rather than owned by it. It shows a `global` badge on the canvas and cannot be edited, deleted, or dressed from inside a project.

### Headroom

How much of the video model stays on a GPU's memory instead of streaming over PCIe each step. Cards under about 40 GB stream and are slower, especially at 1080p. Hover a tier card in the rental modal for its note.

### History Project

The multi-scene kind of project: a concept becomes a script, scenes, images (or animations), narration, clips, and a stitched final video. It is what the `Shorts` chat produces (including when it brainstorms first), and these projects are listed under `History` in the left sidebar.

### Introduction Tour

The eight-card guided walk through the home screen (a welcome, six spotlighted controls, and a closing card that depends on your account) that starts for new accounts and can be replayed from `Settings > General`.

### iPhone App

See "AIFICIENT IOS APP" (it runs on iPad too).

### Key Word

The word a caption template makes biggest in a phrase: the longest or most important one, a number or a price first. It takes the `Key word` colour.

### Kicker

The last second of a crazy hook's event: one more, smaller surprise after the impact, so the take never ends on the product lying still. The whole event, kicker included, runs 4 to 5 seconds.

Between `Project Variant` and `Raw Clip`:

### Lead

The first person in a UGC ad's cast (never an animal). The lead speaks on camera, and the ad's voice is shown on the lead's card and changed from its `Edit` modal.

### Lead-in (`Before the line`)

Up to 3 seconds of action a UGC scene plays before its spoken line starts, set in the scene editor. It is part of the prompt and the duration, so changing it re-renders the clip.

### Live Activity

AIFICIENT IOS APP only. The card on the Lock Screen and in the Dynamic Island that follows a project's generation step by step and opens the project when tapped. See "Live Activities and the Dynamic Island".

### Local Hearing

The desktop app listening, on your computer and at no cost, to what a Faceless film's archive films say before they are used. Set in `Settings > Audio Config > Archive films`.

### Locked Credits

Credits a running generation is holding, shown as `Locked` in `Settings > Usage`. When the generation ends it is charged what it used, and the rest returns to your remaining credits.

### Music Clip

A stretch of a song laid on part of a Short or a UGC ad, with its place on the video, the part of the song it plays, its volume and its two fades. The gaps between clips are silent. Clips are edited in the music editor, opened from the `Music` node.

### My Music

Your own songs, kept with your account for every Short and UGC ad: the songs you composed with AI, the files you imported, and the TikTok sounds you saved. Up to 500 songs.

### Narration

The spoken audio generated from the scene script.

### Narrator Card

The canvas card between the cast and the scenes that shows the project's narrator voice and offers `Change voice`. Changing the voice re-records the narration; scene images and rendered clips are kept (an animated short's scenes are filmed again as they are, in time with it).

### Needs Review

The red state of a UGC scene whose prompt may still count on an image or place that was deleted, or that names an image it no longer sends. No video renders until it is fixed or marked `Looks right`.

### Next-Step Button

AIFICIENT IOS APP only. The one white button on a project page that always offers what is still missing (`Generate images & voices`, `Render the video`, `Animate N scenes`, `Generate the video`, `Finish the video`, `Join the final video`). It does the job of AIFICIENT DESKTOP's `Resume Generation`.

### Notifications Bell

The bell at the top-right of the window that lists your account's news (generations finished or failed on any device, failed clips, payments, storage warnings) for 30 days. What you read or clear is read or cleared on all your devices. See "The Notifications Bell".

### Outfit (Wardrobe)

The project assets a character wears, shown as chips on the character card and capped at 3 per character by the service. They are attached to the image model when the character's reference image is rendered, so the look follows the character into every scene.

### Outline (Faceless)

What a Faceless chat returns: the title, logline, angle, chapters and style guide. You refine it in chat before any script is written.

### Pacing

How often a Faceless film's picture changes: `Dynamic`, `Normal` or `Slow`, set in `Film settings` > `Advanced options`.

### Pinned Project

A project you moved to the top of the sidebar with `Pin to top`. It is listed only in the `Pinned` section, on every device, until you choose `Unpin`.

### Poster Plan

The output of a poster chat: a title, up to three prompts (poster, first frame, video), the design style of a poster designed from zero, the attached references, and the clip's duration and aspect ratio. Creating a project from it opens the `Video settings` screen and starts generation.

### Poster Project

A project that animates one poster into a short clip (up to 15 seconds) with model-generated sound, rendered in `Lite`, `Pro`, or `Max`. It has no scenes, captions, or stitch step; the rendered animation is the final video, which you can download and publish.

### Poster Style

The design direction of a poster designed from zero: `Auto` (the planner picks) or one of 32 styles browsed by sector. It sets layout, typography, palette, light, and how the poster is revealed, never what the poster shows.

### Project Asset / Asset Base

A reusable reference image in a story project (a product, a wardrobe item, a location, a prop) that scenes and characters reference by id; the asset base is the `Assets` card on the canvas that holds them. Assets come from the composer's `Assets` pill, the script planner (`AI planned`), `Upload an image`, or `Create from a prompt`; uploaded assets are ground truth and are never regenerated, generated ones can be re-rolled, and a `pending` asset has no image yet and renders at the start of the next run.

### Project Status Dot

The small dot at the start of a project's row in the sidebar, in the colour of its type: filled when the final video is ready, a ring when there is none yet, blinking while the project is generating anywhere (including while a project that already has its video renders new clips or a new cut).

### Project Variant

An editable project-only copy of a library character, created with the `Project variant` button. The library entry and every other project using it stay untouched.

### Prototype vs Final

A crazy hook idea: the ad opens on a cheap homemade prototype of what you sell, then cuts to the real thing doing the same job, with `PROTOTYPE` / `FINAL PRODUCT` labels as on-screen texts. `Surprise me` never picks it.

### Question Card

The card the `Edit with AI` assistant asks with: one action to approve, with its estimated price on the button beside `Decline` (red when it deletes finished work), or two to four options plus `Something else`. Clicking a button sends your answer as a message. See "Questions With Buttons".

Between `SFX` and `Skill`:

### Raw Clip

A generated scene video before final stitching.

### Read Check

The comparison the service runs between a delivered UGC clip and its line. A word that differs shows as `The read slipped: …` under the clip. It is a warning only: `Fix pronunciation` fixes just those words, and `Regenerate` gets another take.

### Reference Budget

The five slots a poster's reference images and pinned characters share. Each character counts as one slot, and characters have their own limit of three.

### Render Queue

The per-GPU line of pending work: each scene video is a job that waits its turn on the GPU it was assigned to, so multiple projects can share a GPU and a single project's videos can be split across several GPUs. The final stitch is not a GPU job; it runs locally in the app.

### Renewal Retry

`Retry payment` on a card-billed plan whose renewal was refused: it charges the card on file again, up to 3 times a day, at least 10 minutes apart. See "Renewals and Failed Payments".

### Research Map

The `Research` panel shown while a Faceless script is written. Chapters sit around the film, numbered, and each page read is a dot that grows with the facts taken from it.

### Run Card

AIFICIENT IOS APP only. The card on a project page that follows its generation: a bar per step, the device that runs it (`Generating from <device>`), and a `Stop` pill. See "The Run Card in a Project".

### Runtime

A local or rented GPU environment used for video rendering. It runs the MiniMax-H3 engine, the same one Aificient Cloud uses, and needs a 24 GB GPU (plus 24 GB of system RAM for the local runtime).

### Saved Voice

A voice from the `Voice library` that you bookmarked (`Save voice`) or picked for a field. Saved voices appear under `Saved` in the `My voices` tab of every picker, speak every language, and are listed in `Settings > Voices > Saved library voices`, a shelf with a cap set by the service.

### Scene Image

The still image used as the visual basis for a scene.

### Seamless Join

A join in an animated Short where the next scene opens on the last frame of the one before, so the two play as one shot and no cut is seen.

### SFX

The sound effects and ambience the video model composes into each clip's own soundtrack. There are no separate SFX tracks or cues to edit; the `SFX volume` setting controls how loud this soundtrack plays under the narration.

### Shot (Faceless)

The stretch of a Faceless film's narration that one picture covers. A chapter is a row of shots on the timeline's `Base` lane.

### Silent Ad

A UGC ad where nobody speaks: only the real sounds of what happens, with the words written on screen. An ad picks `Silent` in `Angle`; a crazy hook is silent by default (`Speech`).

Between `What's New Card` and `Write-in`:

### Skill

A standing instruction the AI follows in every chat where it is switched on: your tone, structure, or rules. Written by the AI from your description in `Settings > Skills`, switched on from the `Skills` pill in any mode or in `Edit with AI` (up to 10 at once), and kept with your account. It shapes what the AI writes; it never overrides the app's own rules.

### Spoken Line (Read Take)

The voice's reading of one UGC scene's line, made before the clip. The clip lip-syncs to it word for word, the scene lasts as long as the line, and you can play or re-read it on the scene card.

### Stand-in

An AI picture used when no licensed photo of a real subject was found. It shows a place or an object of the time, never the subject. Replace it with a real or your own photo when you can.

### Start Over

The `Edit with AI` button that deletes a project's conversation with the assistant, on every device. It takes two clicks (`Delete the chat?`) and cannot be undone; the project is not changed.

### Stitch

The process of combining scene clips into the final video: each cloud scene's narration is mixed over its clip's soundtrack, each narrated scene is trimmed to end just after its voice, and the scenes are joined with each cut's transition (or the project's crossfade). In a Short or a UGC ad with music, the music is then mixed over the stitched video. It runs locally in the desktop app once every scene clip is ready; only one stitch or caption burn runs at a time, and the others wait in a local queue.

### Storyboard

Four quick sketches of one UGC scene's shot (opening frame, two key moments, final frame), drawn for a small charge so you can check the shot before paying for its video.

### Style Guide

The part of a Faceless outline that says how the film is told: voice, structure, cast, pictures, real media, animations and what it avoids. It is shown on the outline card (`How it will be told`) and in the project's `Style` tab.

### Support Assistant

The help chat, opened with the `Ask AI` button, that answers questions about using the app based on this guide, in the language of each question. When the guide has no answer it says so and sends the conversation to the team. The same assistant answers in the FAQ on aificient.io.

### Take

One recording of a Faceless paragraph in the narrator's voice. Earlier takes are kept, and `Use this one` brings one back.

### Template Animation

A ready-made Faceless animation, such as `Label`, `Counter` or `Places`, filled from your film. Templates are free. A written animation is made for its moment and priced when written.

### Things to Check

The flags on a Faceless script where a figure or fact isn't backed by the sources read. They are listed at the top of the script, and each one leads to its paragraph.

### Title Font

The font of the big words and numbers in every scene of an animated Short. `Default` is the animation's own; changing it after scenes are animated films them again for a small charge.

### Transition

How a scene comes in after the one before in the final video: a hard cut, a crossfade, a dip to black, a wipe, a zoom, and nine more. Set per cut on the canvas's join nodes; changing one rebuilds only the final video. In a `3D Animation` short a join can also be `Seamless`.

### Trim (UGC)

A cut of up to 10 seconds from the start or the end of a UGC scene's clip, applied in the final video only. The clip stays whole, nothing renders, and `Stitch Final Video` rebuilds the cut; at least 1 second of every scene is kept.

### UGC Ad

A short creator-style ad for a product, a course, or an event: one to ten scenes with beats, a creator on camera (or a voice off screen), rendered on Aificient Cloud from your photos and the voice's reading of each line, then captioned, given on-screen texts, and stitched. Made in `UGC` mode; listed under `UGC ads`.

### Video and Pictures Rate

The `Film settings` slider that sets how many of a Faceless film's AI pictures and b-roll photos are animated into video. The rest stay still with a slow camera move. Real footage and photos of the subject itself are never animated.

### Visual Plan

What each shot of a Faceless film shows: a real photo or footage, an AI picture or video, or an animation. `Plan the visuals` makes it. `Produce the visuals` draws, animates and writes what it planned.

### Voice Library

The explorer of thousands of narration voices, opened with `Browse thousands more voices` from any voice picker or `Explore` in `Settings > Voices`. It filters by language, accent, gender, use case, and sort order, previews each voice, and lets you pick or save it.

### Web Search (Shorts)

The `Auto` / `Always` / `Off` choice in a Shorts chat's settings pill that looks the subject up on the web before the script is written. A researched script lists its sources on the plan card.

### Welcome Credits (Gift Trial)

The small credit gift most new accounts start with, enough for one or two Lite 720p cloud clips. It expires on a set date. Renders made on gift credits carry a small Aificient watermark, and new projects default to `Lite`.

### What's New Card

The once-per-account announcement shown at startup when a feature ships: a picture or a short clip, the day it came out, and one button that can take you to the feature. See "Updates".

### Word Fix (`Fix pronunciation`)

A fix on a UGC clip that says only the picked words again in the scene's voice, or cuts an extra word out, without a new render. Up to 6 words, a flat price, and a free `Undo`.

### Write-in

The option in a scene's cast or asset picker (`Write them into the scene`, `Save and write in`) that has the AI rewrite the scene's description and character reference so a newly added character or asset is actually in the shot, not only attached as a reference. It works the other way too (`Take them out of the scene` / `Save and rewrite` writes a removed one out of the text, and `Rewrite without <name>` does the same for every scene after a delete); it is a charged scene rewrite, and no scene is added.
