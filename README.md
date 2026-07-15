# Kanan.co Counsellor Evaluation System

A comprehensive, professional HTML-based web application for Kanan.co's Counsellor Evaluation System. This single-page application transforms the paper-based evaluation process into an AI-enhanced digital solution.

## Features

1. **Complete Evaluation Form**: Implement all 32 questions across 12 sections with correct weights and scoring engine (50 total marks).
2. **Specialised Scoring Rules**: Special "Not Applicable — Non-Band Enquiry" options for Q10, Q11, and Q12 which automatically award full marks to non-band enquiries.
3. **Advanced AI Integration**: Powered by OpenAI's API (gpt-4o-mini) to provide real-time suggestions, evaluator observations sentiment analysis, and performance prediction dashboards.
4. **Voice-to-Text Dictation**: Integrated Web Speech API for evaluator note transcription.
5. **Interactive Analytical Dashboard**: Real-time evaluation stats, score level distribution, and branch performance comparison charts using Chart.js.
6. **Data Portability**: Export reports to professional PDFs via jsPDF, compile multiple records into Excel spreadsheets via SheetJS, and backup/restore data using JSON format.
7. **Offline-first Capability**: Real-time autosave and data persistence powered by Web LocalStorage.

## Tech Stack
- **HTML5 & CSS3**: Responsive design with clean grid/flex layouts and custom CSS transitions.
- **JavaScript (ES6+)**: Fully standalone vanilla logic.
- **Chart.js**: Metrics & comparison visualisations.
- **jsPDF & SheetJS**: PDF and Excel exporting.
- **OpenAI API**: Intelligent summaries and predictions.
- **Web Speech API**: Dictation & voice notes.

## Scoring Matrix
- **45-50**: Outstanding (Green) ⭐
- **38-44**: Excellent (Blue) ★
- **30-37**: Good (Yellow) ✓
- **20-29**: Needs Improvement (Orange) ⚠️
- **Below 20**: Critical Action Required (Red) ❌
