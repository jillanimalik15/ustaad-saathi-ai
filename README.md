# Ustaad Saathi AI 🇵🇰

Ustaad Saathi AI is a free, browser-based lesson planning assistant for teachers in Pakistan. A teacher enters the grade, subject, topic, duration, class size, curriculum, learner level, available resources and classroom needs. The app then produces a practical, structured lesson plan in English, Urdu or bilingual format.

## Live App

**Live URL:** Add your Vercel URL here after deployment, for example: `https://ustaad-saathi-ai.vercel.app`

## The Real Problem

Teachers often prepare lesson plans under severe time pressure. Generic online plans may not reflect Pakistan's curriculum context, large class sizes, limited classroom technology, mixed-ability learners or bilingual teaching needs. Ustaad Saathi AI reduces preparation time while keeping the teacher in control of review and adaptation.

## Features

- AI-generated, classroom-ready lesson plans
- English, Urdu and bilingual output
- Grade Prep/KG through Grade 12
- Pakistan SNC, provincial, Federal Board and Cambridge contexts
- Measurable objectives and success criteria
- Timed lesson sequence
- Teacher and student actions
- Formative assessment and exit ticket
- Differentiation for struggling and advanced learners
- Inclusion, misconceptions and life-skills guidance
- Low-resource classroom support
- Copy, download and Print/PDF options
- Recent plans saved locally in the browser
- Offline fallback plan if the AI service is unavailable
- Responsive mobile and desktop interface

## AI Feature and System Instructions

The app uses `puter.ai.chat()` through Puter.js. No developer API key is placed in the repository. The user may be asked to authenticate through Puter.

The custom prompt instructs the model to:

1. Act as an instructional designer for Pakistani schools.
2. Use the teacher's grade, subject, topic, duration, class size and curriculum.
3. Account for low-resource and large-class realities.
4. create measurable learning objectives.
5. Keep lesson timings close to the selected duration.
6. Include differentiation, inclusion, misconceptions and teacher reflection.
7. Use locally relatable but non-stereotypical examples.
8. Produce English, Urdu or bilingual output as selected.
9. Return a consistent Markdown lesson-plan structure.

The complete prompt is visible in `index.html` inside the `buildPrompt()` function.

## Technology Used

- HTML5
- CSS3
- Vanilla JavaScript
- Puter.js AI API
- GPT-5.4 Nano through Puter.js
- Browser Local Storage
- Google Fonts
- GitHub for source control
- Vercel for free public deployment

## Screenshots

```markdown
![Home screen](screenshots/01-home.png)
![Generated lesson plan](screenshots/02-generated-plan.png)
![Mobile view](screenshots/03-mobile-view.png)
```## App Screenshots

### Home Page

![Ustaad Saathi AI home page](screenshots/01-home-page.png)

### Generated Lesson Plan

![AI-generated lesson plan](screenshots/02-generated-lesson-plan.png)

### Mobile or Print View

![Mobile responsive or print view](screenshots/03-print-or-mobile-view.png)

## Run Locally

No installation is required.

1. Download or clone the repository.
2. Open `index.html` in a modern browser.
3. For the most reliable behavior, run a simple local server:

```bash
python -m http.server 8000
```

4. Open `http://localhost:8000`.

## Free Deployment on Vercel

1. Create a new **public** GitHub repository named `ustaad-saathi-ai`.
2. Upload all files from this folder.
3. Sign in to Vercel with GitHub.
4. Choose **Add New → Project**.
5. Import the `ustaad-saathi-ai` repository.
6. Framework Preset: **Other**.
7. Build Command: leave blank.
8. Output Directory: leave blank.
9. Click **Deploy**.
10. Copy the public Vercel URL into the Live App section of this README.

## Suggested Test Cases

- Grade 5, Science, Water Cycle, 40 minutes, 45 students, low resources
- Grade 8, English, Persuasive Writing, 60 minutes, mixed ability
- Grade 3, Mathematics, Fractions, Urdu output
- Grade 10, Pakistan Studies, Climate and Agriculture, bilingual output

## Privacy and Safety

- No API key is stored in the project.
- Plans are saved only in the user's browser local storage.
- Teachers should review AI output for curriculum accuracy, age appropriateness and classroom context.
- The app avoids collecting names, phone numbers or student records.

## Originality

This project was designed specifically for Pakistani teachers and combines curriculum selection, low-resource planning, large-class adaptation, Urdu support, local plan history and an offline fallback in one lightweight application.

## License

MIT License. See `LICENSE`.
