# ResumeLens 2.0 — Resume-to-JD Matching & Benchmarking

A static, responsive document analysis project. Compare multiple resume PDFs with one job description, score textual alignment out of 100, select the highest-matching document as a benchmark, and export all results. No backend, account, database, or API key is required.

## Deploy on GitHub Pages
1. Extract this ZIP. Create a public GitHub repository (e.g. `ResumeLens`).
2. Upload the **contents** of the extracted folder to the repository root, including `.nojekyll`. `index.html` must be in the root, not inside a nested folder.
3. Commit to `main`. Go to Settings → Pages → Build and deployment → Deploy from a branch. Select `main` and `/ (root)`, then Save.
4. When deployment completes, GitHub will display your site URL, typically `https://YOUR-USERNAME.github.io/ResumeLens/`.
5. Open the site, click **Try sample**, then test with your own text-based PDFs. Do not upload your personal resumes to the public repository.

For local development: run `python -m http.server 8000` from the project folder and open `http://localhost:8000`. Opening index.html directly using file:// may block JavaScript module loading.

## Workflow
- Paste one job description, or import a TXT/PDF job description.
- Select or drag in up to 100 resume PDFs (15 MB and 15 pages each). Files are processed sequentially to limit memory usage; actual capacity depends on your device.
- Click Extract scoring terms and review the advanced settings. Automatic term extraction is heuristic; edit the terms to reflect the actual role, especially mandatory vs preferred requirements and education wording. Terms are comma-separated. Adjust weights if needed.
- Click Analyze resumes. Each readable resume gets its own JD score. The highest unrounded match is the automatic benchmark. An exact score tie shares rank; first upload among tied documents is the default benchmark. Select a different reference if you wish; JD scores do not change.
- Inspect detailed matched/missing terms, benchmark-only skills, formatting estimates, first-page previews, exact extracted-text duplicates, and improvement suggestions. Filter or search the report, or choose anonymous report labels. Anonymous labels are not full anonymization of the original files; the upload list still displays filenames.
- Download Excel to get a real `.xlsx` workbook (six sheets: Ranking, Criterion evidence, Benchmark, Formatting, Suggestions, Method). Export includes the complete batch even when the dashboard is filtered. Choose Print / Save PDF and select Save as PDF in the browser print dialog. The full batch and all detail sections are included.

## Scoring methodology
Default weights: required skill terms 35; project-section evidence 20; experience-section evidence 20; preferred skill terms 10; education-section wording 5; general role keywords 10. Every category receives matched terms / specified terms. Categories with no terms or weight zero are excluded; the active weights are normalized to 100. Required/preferred terms and general role keywords use the full text; project, experience, and education terms use recognized heading sections only. Education terms are intentionally blank until supplied by the user. No actual duration, qualification, proficiency, truthfulness, or eligibility is inferred. The same term can contribute to multiple categories if deliberately configured that way.

Benchmark comparison: weighted layout-feature similarity (heading order, font class, body size, margins, page count, aspect ratio, layout and column estimate), cosine similarity of word-count vectors, and Jaccard similarity of recognized skill sets. These measures are independent of the JD score. Layout estimates use first-page metrics and aren't exact font/margin measurements. Duplicate detection checks exact normalized extracted text, not all near-duplicates. A document with insufficient selectable text or extraction errors receives N/A rather than a zero score.

## Tech stack and file map
- `index.html`, `styles.css` — responsive interface, dark mode, print styling
- `app.mjs` — upload workflow, controls, dashboard and report exports
- `pdf.mjs` — pinned PDF.js 4.10.38 via cdnjs, with jsDelivr fallback; text, preview, annotations
- `analysis.mjs` — text/skill extraction, cosine and Jaccard similarity, layout metrics
- `batch.mjs` — role criteria, weights, scoring, ties and reference selection
- `xlsx.mjs` — native OOXML workbook and uncompressed ZIP generator, no Excel export library dependency
- `tests.mjs` — `node tests.mjs` to run unit checks

## Limitations and privacy
- PDF files and the JD are processed in memory in your browser; no server upload, analytics or persistent storage is implemented. PDF.js loads from a third-party CDN; an internet connection and CDN access are required for real PDF processing. Do not assume this is a fully offline tool.
- This release accepts text-based PDFs for resumes, not Word files. OCR for scans, simultaneous multiple JDs, near-duplicate analysis and parallel batch extraction are not included. A PDF can contain complex layouts that extract poorly; review extracted evidence manually. Skill dictionaries and synonyms are limited, editable criteria are provided.
- The score is a transparent document-text match estimate, not an official ATS score or a measure of candidate merit. Do not use this tool for automated hiring, rejection or eligibility decisions. It is intended to support resume improvement and human review.
- Tests: scoring/section matching/ties/duplicates/override, synthetic demo, filter, anonymous labels, workbook generation and browser print layout checked. The hosted PDF.js dependency could not be reached in the build environment, so live extraction and GitHub deployment have not been end-to-end verified. Test your real PDFs after deployment.

The sample data is fictional. No personal resume PDFs are included.
