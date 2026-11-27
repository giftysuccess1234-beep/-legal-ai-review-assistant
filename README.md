# Legal AI Review Assistant

A small portfolio prototype demonstrating an AI-assisted legal-document triage workflow with human-in-the-loop safeguards.

## What it demonstrates

- Structured extraction of obligations and a plain-language summary
- Potential issue spotting with exact source quotes
- Separation of evidence, assumptions, and uncertainty
- Missing-information prompts for a human reviewer
- Human-review checklist and downloadable JSON draft
- Prompt-injection-aware handling of pasted document text
- No automated legal decisions or irreversible actions

## Important limitations

This is a prototype, not a production legal product and not legal advice. It does not verify legal authorities, determine enforceability, or replace qualified counsel. Use fictional or properly authorized, redacted material only. Model output can be wrong or incomplete and must be independently reviewed.

## Run locally

1. Install Python 3.10 or newer.
2. Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Set your API key as an environment variable (never commit it):

   **macOS/Linux**
   ```bash
   export OPENAI_API_KEY="your-key"
   export OPENAI_MODEL="gpt-4.1-mini"
   ```

   **Windows PowerShell**
   ```powershell
   $env:OPENAI_API_KEY="your-key"
   $env:OPENAI_MODEL="gpt-4.1-mini"
   ```

5. Start the app:

   ```bash
   streamlit run app.py
   ```

## Suggested evaluation plan

Before using this beyond a demo, test with a small, human-reviewed set of fictional documents that include:
- Clear clauses and obligations
- Ambiguous language
- Exceptions and conditional requirements
- Missing jurisdiction or definitions
- Conflicting clauses
- Prompt-injection text embedded in the document

Track: evidence-quote accuracy, missed exceptions, unsupported claims, consistency across repeated runs, and whether the system correctly states uncertainty. Do not evaluate only on whether the summary sounds convincing.

## Product workflow

Document intake → AI draft triage → evidence-linked issue list → human review → approved annotation/export.

The prototype intentionally does not sign, send, modify, or make decisions about legal documents.
