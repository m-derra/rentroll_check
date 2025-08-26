## AcquirePad – Gemini Contract Checker (Hackathon Plan)

### Goal

- Build a local demo chatbot with an agent-style UI that accepts a rent/lease contract (PDF/DOCX), analyzes it with Gemini, and highlights issues in color directly in the UI.

### Success Criteria (Demoable on localhost)

- Drag-and-drop upload for PDF/DOCX.
- Chat UI (streaming) with prompts in English/German.
- Gemini analyzes extracted text and returns structured JSON with issue spans.
- Color-coded highlights over the contract text:
  - Critical: red
  - Major: orange
  - Minor: yellow
- Click an issue to scroll to the relevant passage; click a highlight to see the explanation/suggestion.

## Architecture

- **Frontend**: Next.js 14 (App Router) + React + TypeScript, Vercel AI SDK (`ai`) for chat streaming, TailwindCSS + shadcn/ui for rapid UI, `react-dropzone` for uploads.
- **Backend**: Next.js API routes (Node) for:
  - File upload and text extraction (PDF: `pdf-parse`; DOCX: `mammoth`).
  - Calling Gemini via `@google/generative-ai`.
  - Validation with `zod` to ensure safe structured outputs.
- **LLM**: Gemini 1.5 Flash (fast) for analysis during demo; optionally 1.5 Pro for higher accuracy if time allows.
- **State**: Local component state or `zustand` for chat/analysis state.
- **Highlighting**: Client renders extracted text; server returns issue spans `[start, end]` (UTF-16 indices). Client wraps ranges with styled spans.

### Data Flow

1. User drops a contract file into the chat.
2. Client uploads to `/api/upload` (multipart/form-data).
3. Server extracts text. Returns `documentId` and text length metadata.
4. Client calls `/api/analyze?documentId=...` or sends a chat message that triggers analysis.
5. Server sends prompt + extracted text to Gemini with an instruction to return strict JSON for issues.
6. Server validates JSON with `zod` and returns to client.
7. Client shows chat response plus color-coded highlights and an issues sidebar.

## Libraries

- UI: `next`, `react`, `tailwindcss`, `shadcn/ui` (radix primitives), `react-dropzone`.
- AI: `ai` (Vercel AI SDK) + `@google/generative-ai`.
- Parsing: `pdf-parse`, `mammoth` (DOCX → text).
- Validation: `zod`.
- Utility: `clsx`, `uuid`.

## Environment

- `.env.local` contains `GOOGLE_GENERATIVE_AI_API_KEY="<key>"`.
- Run locally with `npm run dev` (Next.js on `http://localhost:3000`).

## Structured Output (contract issues)

Use a strict schema to drive UI rendering and highlighting.

```json
{
  "summary": "string",
  "issues": [
    {
      "id": "string",
      "severity": "critical" | "major" | "minor",
      "category": "string",
      "message": "string",
      "explanation": "string",
      "suggestion": "string | null",
      "start": 0,
      "end": 0,
      "excerpt": "string"
    }
  ],
  "meta": {
    "documentLength": 0,
    "language": "de" | "en"
  }
}
```

Notes:

- `start`/`end` are character indices over the extracted text (UTF-16). Server ensures indices are in-bounds.
- `excerpt` helps when ranges are approximate.

## Prompting Strategy (Gemini)

- System instruction (concise):
  - You are a real estate legal assistant that reviews residential rent contracts in DE. Identify risky clauses, missing essentials (parties, term, rent, deposit, notice, defects, indexation), unfair terms, and inconsistencies.
  - Return only strict JSON matching the provided schema. Do not include prose outside JSON.
  - Prefer precise span indices for problematic text.
  - If unsure, mark severity "minor" with clear explanation.
- User content: first message includes document text (chunked if needed) and constraints (e.g., DE context). Follow-up chat supports Q&A and re-checks.

## UI/UX

- Left: chat window with streaming responses.
- Right: document viewer with color highlights and a filter toolbar (all/critical/major/minor).
- Sidebar list of issues; clicking focuses the matching highlight.
- Basic i18n (en/de) for labels if time permits.

## Implementation Steps (90 minutes)

1. Bootstrap (10 min)
   - Create Next.js app (TypeScript, ESLint) and Tailwind.
   - Install deps: `ai @google/generative-ai zod pdf-parse mammoth react-dropzone clsx uuid`.
2. UI shell (15 min)
   - Chat layout with input, history, and upload dropzone.
   - Basic styles and shadcn/ui components (button, input, sheet/sidebar).
3. Upload + extract API (15 min)
   - `/api/upload` parses multipart, routes PDF→`pdf-parse`, DOCX→`mammoth`.
   - Store extracted text in memory map by `documentId` (for demo).
4. Gemini analyze API (20 min)
   - `/api/analyze?documentId=...` builds prompt and calls Gemini 1.5 Flash.
   - Validate with `zod`. Handle errors and partial results.
5. Highlight rendering (15 min)
   - Render full text; wrap `[start,end]` ranges in colored spans.
   - Issue list with filter and click-to-scroll.
6. Polish + demo script (15 min)
   - Severity legend, minor UI tweaks, loading states.
   - Prepare 1–2 sample contracts for demo.

## Commands (from scratch)

```bash
npx create-next-app@latest contract-checker --ts --eslint --app --src-dir --import-alias "@/*"
cd contract-checker
npm i ai @google/generative-ai zod pdf-parse mammoth react-dropzone clsx uuid
npx tailwindcss init -p
# Add .env.local with GOOGLE_GENERATIVE_AI_API_KEY
npm run dev
```

## Risk/Scope Cuts

- If PDF parsing is slow, support DOCX first (mammoth is fast) and fall back to PDF subset.
- If highlighting by indices is tricky, highlight by `excerpt` fuzzy match with fallback to the first occurrence.
- If time is tight, skip i18n and advanced filters.

## Stretch (if time remains)

- Clause library with configurable rules (JSON) to bias the model.
- Export a summary report (PDF/HTML) with issues and suggestions.
- Save sessions to localStorage.

## Demo Script (2–3 minutes)

1. Upload a sample rent contract PDF/DOCX.
2. Show streaming response and issues panel.
3. Click a critical issue → auto-scroll and red highlight.
4. Ask a follow-up question (e.g., “Ist die Kündigungsfrist fair?”). Show refined answer.
