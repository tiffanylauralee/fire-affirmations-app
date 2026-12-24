Peace Check • SmartSpectra Shield

Part of the Tiffany Voice / Healing Out Loud wellness ecosystem, Peace Check • SmartSpectra Shield connects contactless wellness sensing from @smartspectra/node-sdk with a Manifest V3 Chrome extension (Peace Check & Reframe) and the live Tiffany's Voice Amazon Alexa skill.
• Live Web App & Breath Companion: https://tiffanylauralee.github.io/fire-affirmations-app/
• Live AI Studio Companion Preview: https://ais-pre-o2sbrvpwolwv5243bxbeyz-179123288700.us-east1.run.app
• GitHub Repository: https://github.com/tiffanylauralee/tiffanys-divinely-guided-affirmations
• Demo Video: [Add YouTube / Vimeo link once uploaded]
Wellbeing Notice: This project is designed strictly for general mindfulness, stress awareness, and digital wellbeing. It is not intended for medical diagnosis, treatment, or clinical decision-making.

What's Inside

• Web App & SmartSpectra Bridge (React 19 + Vite + Express + @smartspectra/node-sdk)
	• Environment & SDK: Verifies Node.js/camera readiness, server-side PRESAGE_API_KEY presence, and runs a live SmartSpectra SDK probe (including Vulkan GPU availability).
	• Baseline Monitor: Opt-in camera monitoring via @smartspectra/node-sdk (with a browser optical estimate fallback when GPU/Vulkan drivers are unavailable) and a customizable Guided Breathing Pacer ring.
	• Peace Check Shield: Dashboard displaying pulse/breathing status, Simulate Elevated Stress toggle, full-screen Hermit Mode reset overlay, a CloudFront player for all 11 audio tracks (greeting.mp3, affirmation_01.mp3–affirmation_09.mp3, goodbye.mp3), a Chrome extension handshake tester, and the live Alexa sync feed.
	• Tiffany Voice Studio: Record, upload, manage, and preview affirmation clips stored locally in your browser.
	• Milestone 1: Interactive setup, consent, and integration checklist.
• Chrome Extension (chrome-extension/ — Manifest V3)
	• One-click Hermit Mode (filter: blur(8px) on the active tab), 5 grounding affirmations and scriptures, CloudFront MP3 playback, live sync with /api/peace-check, auto-blur on elevated stress, and graceful offline standalone mode.
• Alexa Skill Sync (/api/alexa-sync)
	• Lightweight session feed aligning the web dashboard, Chrome extension, and the live "Tiffany's Voice" AWS Lambda Alexa skill (us-east-2) via the shared CloudFront audio library.

Requirements

• Node.js 20+
• A Presage developer API key from smartspectra.presagetech.com
• Webcam (optional for UI/simulation testing; required for live SmartSpectra signals)
• Google Chrome (for loading the unpacked extension)

Quick Setup


1. Run the Web App & SmartSpectra Bridge

bash
git clone https://github.com/tiffanylauralee/tiffanys-divinely-guided-affirmations.git
cd tiffanys-divinely-guided-affirmations
npm install
cp .env.example .env
Use code with caution.
Add your server-side keys to .env (never commit .env to Git):
env
PRESAGE_API_KEY=your_presage_api_key_here
AWS_REGION=us-east-2
AWS_LAMBDA_URL=your_proxy_lambda_https_endpoint
AWS_SHARED_SECRET=your_shared_secret_token
Use code with caution.
Start the development server:
bash
npm run dev
Use code with caution.

2. Load the Chrome Extension (chrome-extension/)

1. Open Google Chrome and go to chrome://extensions.
2. Enable Developer mode in the top-right corner.
3. Click Load unpacked and select the chrome-extension/ folder from this repository.
4. Click the extension icon to test Hermit Mode, play CloudFront affirmations, or sync live with /api/peace-check.

Consent & Data Handling

• Upfront Camera Consent: Camera access never starts automatically. Users must review the on-screen privacy notice and explicitly opt in via the Baseline Monitor before any video frames are captured.
• Local Processing & Zero Video Storage: Camera frames are processed locally in real time to estimate pulse and breathing pace and are never recorded, saved, or uploaded to external servers.
• Minimal Cloud Sync: Only a non-identifiable calm or tense wellness flag is synced via /api/peace-check and /api/alexa-sync to align the Chrome extension and Tiffany's Voice Alexa skill.
• Non-Medical Disclaimer: Built strictly for everyday mindfulness, stress awareness, and digital wellbeing. Not intended for medical diagnosis, treatment, or clinical decision-making.
