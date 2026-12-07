# AI Short Video Generator

AI Short Video Generator is a web app that turns a topic into a short video preview with AI-generated visuals, narration, and captions. Enter an idea, choose a visual style and voice, and preview the result in your browser.

## What you can do

- Generate a video script from a topic.
- Choose a visual style, narration voice, and caption style.
- Generate images and voiceover for the script.
- View your generated videos in a dashboard.
- Play a video preview in the browser.

The current project supports in-browser playback. The **Export & Download** button is present in the interface, and MP4 export still needs implementation.

## How it works

1. **Write the script.** Gemini generates a script from the topic.
2. **Create the media.** An Inngest background job generates narration and images through AI Guru Lab.
3. **Generate captions.** Deepgram transcribes the narration to produce caption timing.
4. **Save and preview.** Convex stores the generated video data, and Remotion plays the preview.

## Tech stack

| Technology | Used for |
| --- | --- |
| Next.js, React, and Tailwind CSS | Web interface and API routes |
| Google Gemini | Script and image prompt generation |
| AI Guru Lab | Image and voiceover generation |
| Deepgram | Transcription and caption timing |
| Inngest | Background video generation workflow |
| Convex | User and video data storage |
| Firebase | User authentication |
| Remotion | In-browser video playback |

## Run locally

You’ll need Node.js, npm, and development credentials for the services listed below.

### 1. Clone the repository and install dependencies

```bash
git clone https://github.com/SaiRithwik25/AI-Short-Video-Generator.git
cd AI-Short-Video-Generator
npm install
npm install @remotion/player@4.0.282
```

The player is imported by the app but is missing from the current `package.json`. The last command adds the version matching the project’s Remotion dependency.

### 2. Configure environment variables

Create a `.env.local` file in the project root. The current code reads these variable names:

```env
NEXT_PUBLIC_CONVEX_URL=
NEXT_PUBLIC_FIREBASE_API_KEY=
NEXT_PUBLIC_GEMINI_API_KEY=
NEXT_PUBLIC_AIGURULAB_API_KEY=
NEXT_PUBLIC_DEEPGRAM_API_KEY=
NEXT_PUBLIC_PAYPAL_CLIENT_ID=
```

Set up a Convex development deployment and enable Google sign-in in Firebase. Review `configs/FirebaseConfig.jsx` for the Firebase project settings. The PayPal client ID is used by the billing integration.

Keep `.env.local` out of Git. Before deploying the app publicly, move private provider credentials to server-only environment variables and update the corresponding code references. Next.js can expose variables prefixed with `NEXT_PUBLIC_` to the browser.

### 3. Start the app and background worker

In one terminal, run:

```bash
npx convex dev
```

In a second terminal, run:

```bash
npm run dev
```

Start the Inngest Dev Server and point it to the app’s handler at `http://localhost:3000/api/inngest`. The generation workflow needs this worker to process jobs locally.

Open [http://localhost:3000](http://localhost:3000), sign in, and go to **Create New Video** to try the workflow.

## Project structure

| Folder | Contents |
| --- | --- |
| `app/` | Pages, dashboard, video preview, and API routes |
| `configs/` | Gemini and Firebase configuration |
| `convex/` | Database schema and data operations |
| `inngest/` | Background generation workflow |
| `remotion/` | Remotion entry point and composition files |
| `public/` | Logo, style previews, and other static assets |
