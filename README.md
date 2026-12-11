# CivicFix AI

**AI-assisted civic reporting, incident triage, and community infrastructure prioritization.**

CivicFix AI helps local organizations turn scattered community reports into a severity-ranked queue of infrastructure issues. Residents can submit a photo, video, voice note, written description, and location. The system analyzes available evidence, groups likely duplicate reports, and recommends what should be reviewed first—with human verification before action.

> Built by Aluong Yak Kon (Miles) and Makuei Geu during the GoMyCode × NVIDIA Real World AI Impact Hackathon in September 2026.

## The problem
Reports about damaged roads, water points, drainage, sanitation, and street lighting can arrive through disconnected channels. Teams may struggle to identify duplicate incidents, assess urgency consistently, and decide where limited response capacity should go first.

## What CivicFix does
- **Multi-format reporting:** Written descriptions and photo, video, or voice evidence with a reported location.
- **AI-assisted classification:** Issue category, severity score, confidence score, and suggested response.
- **Duplicate detection:** Compares report text and location to flag likely repeat reports.
- **Prioritized queue:** Primary incidents ordered by severity, with duplicates grouped for review.
- **Report tracking:** Generates a tracking code for follow-up.
- **Human review:** AI output is decision support—not automatic authorization to dispatch teams or spend resources.

## Demo dataset
The project includes a prepared benchmark dataset of **247 reports** for demonstration and queue exploration. This is demo data, not evidence of a live deployment or validated real-world impact.

## Architecture and technology
- **Frontend:** React 19, TypeScript, Vite, Tailwind CSS
- **Node server:** Express, TypeScript, Multer
- **AI integrations:** Google Gemini API for voice transcription; NVIDIA Nemotron Nano Vision-Language Model through a configurable Brev/NIM-compatible endpoint for report analysis
- **Persistence:** JSON file storage for the MVP and prepared seed data
- **Media handling:** File uploads; optional FFmpeg video-frame extraction

The repository also contains a separate FastAPI implementation in `main.py`. The primary app entry point defined in `package.json` is the Express/Vite server (`server.ts`).

### AI and demo fallback disclosure
When the NVIDIA endpoint is not configured or fails, the Node server returns clearly labeled heuristic/mock results. These fallback responses are not model-generated predictions and should not be presented as validated AI performance. Voice transcription also falls back to a generic placeholder when Gemini is not configured or unavailable.

## Run locally

### Requirements
- Node.js (current LTS recommended) and Bun, or adapt the commands to your preferred package manager
- API credentials only for live Gemini/NVIDIA integrations; the app has demo fallback behavior

### Install and start
```bash
git clone https://github.com/aluong-kon/CivicFix-ai.git
cd CivicFix-ai
bun install
cp .env.example .env
bun run dev
```
Open the local URL printed by Vite (the development server uses port 3000).

### Environment variables
| Variable | Purpose |
|---|---|
| `GEMINI_API_KEY` | Enables Gemini-based voice transcription |
| `BREV_MODEL_ENDPOINT` | NVIDIA NIM/Brev-compatible endpoint for report analysis |
| `BREV_API_KEY` | Optional bearer token for the NVIDIA endpoint |
| `PORT` | Express server port (defaults to 3000) |

Keep real API keys in local environment or deployment secrets. **Never commit credentials to GitHub.**

### Useful scripts
```bash
bun run dev      # Vite development server
bun run start    # Express server with Vite middleware
bun run build    # Build frontend assets
bun run preview  # Preview built frontend
bun run lint     # TypeScript type check
```

## API overview
| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/reports` | Submit a report with evidence and location |
| GET | `/reports` | Retrieve the severity-ranked incident queue |
| GET | `/reports/track/:tracking_code` | Look up a report by tracking code |
| POST | `/reports/seed` | Load the prepared demo reports |
| GET | `/api/health` | Check server health and NVIDIA endpoint configuration |

## Current limitations and responsible use
- This is an MVP; JSON file persistence is not suitable for concurrent production workloads or robust multi-user operations.
- Duplicate matching uses text and location similarity heuristics and can produce false positives or miss related incidents.
- Severity and confidence scores require evaluation against human-labeled real-world cases before operational use.
- Voice transcription depends on Gemini configuration; the fallback is not a real transcript.
- Demo data and mock fallback outputs must be clearly distinguished from real reports and live model inference.
- Reporter names, phone numbers, locations, and uploaded media may be sensitive. A production deployment needs access controls, consent, retention rules, secure storage, and privacy safeguards.

## Roadmap
- Pilot with a community organization or local authority in Kakuma.
- Evaluate classification, severity ranking, and duplicate detection against human-reviewed cases.
- Replace JSON persistence with a production database and add role-based access.
- Add local-language support, privacy controls, and an auditable response workflow.
- Measure whether prioritization improves response time and issue resolution.

## Team
- **Aluong Yak Kon (Miles)** — Co-builder
- **Makuei Geu** — Co-builder

## License
No license has been declared yet. All rights remain with the repository owner(s) unless a license is added.
