# Antigravity Prompt: Build AushadhiCare

Build a full-stack application named **AushadhiCare: A Safety-First Digital Platform for Medicine Tracking and Drug Interaction Checking**.

The platform should help patients and caregivers in Nepal reduce unsafe self-medication and polypharmacy risk. It must let users create accounts, maintain a personal medicine cabinet, enter two or more medicine names through a chip-based search input, normalize those names through RxNorm, check for drug interaction evidence from official medical data sources, and present patient-friendly safety summaries with a persistent medical disclaimer.

## Product Requirements

- Use a React frontend and a FastAPI backend.
- Provide signup, login, JWT authentication, and current-user profile retrieval.
- Provide a medicine cabinet where authenticated users can add, list, and delete medicines.
- When a medicine is added, resolve the entered name to an RxNorm RxCUI when possible.
- Provide a public interaction checker where a user enters 2 to 10 medicines.
- Normalize each entered medicine with RxNorm using `/REST/drugs.json` first and `/REST/approximateTerm.json` as fallback.
- Check every unique pair of resolved medicines.
- Fetch clinical interaction text from official labeling data, prioritizing openFDA Structured Product Labeling drug interaction sections.
- Cache interaction results by normalized RxCUI pair to reduce repeated external API calls.
- Generate a supportive 3-sentence patient summary from the retrieved clinical reference text using an LLM only after factual data has been fetched.
- Never invent medical facts. If a medicine cannot be resolved or clinical data is unavailable, say so clearly.
- Display categorized severity with a traffic-light hierarchy: High, Medium, Low, None.
- Always show a legal disclaimer that the system is informational and does not replace a doctor or pharmacist.

## Backend Architecture

Create this FastAPI structure:

```text
backend/
  app/
    main.py
    config.py
    database.py
    models.py
    schemas.py
    routers/
      auth.py
      cabinet.py
      checker.py
    services/
      rxnorm.py
      clinical_data.py
      llm_summary.py
  requirements.txt
  Dockerfile
```

Use PostgreSQL with SQLAlchemy async models:

- `users`: `id`, `username`, `email`, `password_hash`, `created_at`
- `user_medications`: `id`, `user_id`, `medication_name`, `resolved_rxcui`, `dosage_info`, `added_at`
- `interaction_cache`: `id`, `rxcui_a`, `rxcui_b`, `severity_level`, `clinical_raw_text`, `ai_summary`, `cached_at`

Add indexes for user medication lookup and interaction pair lookup. Add a uniqueness constraint for cached drug pairs.

## Backend Endpoints

- `POST /api/auth/signup`
- `POST /api/auth/login`
- `GET /api/auth/me`
- `GET /api/cabinet/`
- `POST /api/cabinet/`
- `DELETE /api/cabinet/{med_id}`
- `POST /api/checker/check`
- `GET /api/checker/suggest?q=...`

## LLM Prompt

Use this system prompt:

```text
You are an expert clinical safety assistant. Your job is to translate complex medical interactions into plain, simple, supportive language for a patient. Never make up facts. Base your reply entirely on the provided Clinical Reference Text.
```

Use this user prompt template:

```text
Patient Is Currently Taking: [List of Resolved Generic Items]
Clinical Reference Text: [Raw Text Block from openFDA/PubChem]

Instructions:
Write exactly a 3-sentence summary explaining:
1. What the general interaction risk is in easy-to-understand terms.
2. What everyday side-effects or warning signs they should keep an eye on.
3. A clear, supportive instruction directing them to coordinate with their primary doctor.

Keep the tone empathetic, clear, and professional.
```

Use `gpt-4o-mini` by default. If no API key is configured or the LLM request fails, return a conservative fallback summary that quotes only a short preview of the clinical reference text and directs the patient to a qualified professional.

## Frontend Architecture

Create this React structure:

```text
frontend/
  src/
    main.jsx
    App.jsx
    api/client.js
    context/AuthContext.jsx
    pages/
      Home.jsx
      Login.jsx
      Signup.jsx
      Dashboard.jsx
      Checker.jsx
    components/
      Navbar.jsx
      SearchBar.jsx
      MedCabinet.jsx
      AlertCard.jsx
      Disclaimer.jsx
    styles/global.css
```

The first usable screen should be the actual app experience, not a marketing-only landing page. The UI should feel like a calm healthcare safety tool: readable, trustworthy, responsive, and efficient.

## Frontend Behavior

- The search input should support chips, autocomplete suggestions, clear-all, and loading states.
- The dashboard should show the medicine cabinet and a quick interaction checker.
- Interaction results should show the resolved medication names, confidence level, severity badge, patient summary, expandable clinical reference text, and disclaimer.
- The interface must work on mobile and desktop without overlapping text or controls.
- Use concise microcopy and avoid claiming certainty when the backend data is limited.

## Environment Variables

Provide an `.env.example` with:

```text
DATABASE_URL=postgresql+asyncpg://aushadhi_user:aushadhi_pass@localhost:5432/aushadhicare
SECRET_KEY=change-me-to-a-long-random-string
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=1440
OPENAI_API_KEY=sk-your-openai-api-key-here
CORS_ORIGINS=["http://localhost:5173","http://localhost:3000"]
VITE_API_URL=http://localhost:8000
```

## Acceptance Criteria

- The app runs locally with separate backend and frontend commands.
- A user can sign up, log in, and stay authenticated with JWT.
- A user can add and remove medicines in their cabinet.
- A user can check at least two medicines for interactions.
- The backend handles unresolved medicines safely.
- The app shows no fabricated clinical claims.
- The UI always includes medical disclaimer language.
- The final code is clean, modular, and ready for a capstone demonstration.
