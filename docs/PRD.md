# Product Requirements Document: AI CV Reviewer

## Problem

Job seekers often have difficulty assessing whether a CV clearly communicates their qualifications for a specific role. Generic feedback can be difficult to act on, while manual comparisons against job descriptions are time-consuming. Applicants need focused, actionable feedback without having their experience misrepresented.

## Target users

- Job seekers preparing or tailoring a CV for a specific role.
- Career changers who want to identify relevant transferable experience and keyword gaps.
- Students and early-career applicants seeking structured feedback before applying.

## Goals

- Provide a clear, role-specific assessment of a CV in a few minutes.
- Turn feedback into concrete improvements the applicant can make.
- Help applicants understand alignment with a supplied job description.
- Preserve factual accuracy when suggesting revised bullet-point wording.

## Features

### CV input

Applicants upload one PDF CV and enter a target job role. A job description is optional. The first release reads selectable PDF text and clearly explains when a PDF is empty, scanned, encrypted, or unreadable.

### Structured review

The app uses Google's Gemini API to produce a structured assessment containing:

- An overall score out of 100.
- CV strengths and weaknesses.
- Potentially missing role-related keywords.
- Five prioritized, actionable improvements.
- A job-description match percentage when a description is supplied.

### Bullet-point rewrite

Applicants can request wording improvements for weak bullet points. Revisions must retain the original meaning and facts and must not add unsupported skills, duties, outcomes, metrics, or experience.

### Export

Applicants can download a plain-text report of the review and any generated rewrites.

### Privacy and error handling

The interface warns users not to upload sensitive personal details. CVs are processed in the app session and sent to Gemini for analysis; the app does not persist them. The app provides helpful messages for empty or unreadable PDFs, missing API credentials, and Gemini API failures.

## User flow

1. The applicant opens the app and reads the instructions and privacy note.
2. The applicant uploads a PDF, enters a target role, and optionally adds a job description.
3. The applicant starts the review and sees a progress indicator while Gemini analyzes the CV.
4. The applicant reviews the score, strengths, weaknesses, keyword gaps, improvements, and optional match percentage.
5. The applicant may rewrite weak bullet points and download the report as a text file.

## Technology stack

- **Python** for application logic.
- **Streamlit** for the interactive web interface.
- **pypdf** for extracting selectable text from PDFs.
- **Google GenAI SDK (`google-genai`)** with the `gemini-3.1-flash-lite` model for structured analysis and rewrites.
- **Streamlit secrets or environment variables** for API-key configuration.

## Success metrics

- Applicants can complete a review without assistance.
- A successful review returns every required assessment section, exactly five improvements, and an optional match percentage when a job description is supplied.
- The rewrite action produces wording-only revisions without intentionally adding unsupported claims.
- Users can download the complete review in plain-text format.
- Common input and API failures are communicated with clear recovery guidance.

## Future scope

- Add support for DOCX input and OCR for scanned PDFs.
- Allow users to compare multiple CV versions.
- Add configurable review criteria and regional CV conventions.
- Provide editable report formatting and export to PDF.
- Evaluate output quality with a privacy-conscious, representative test suite.
