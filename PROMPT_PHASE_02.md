# MAKE PYTHON EZ – PHASE 02
## COMPLETE PLATFORM UPGRADE

You are a senior full-stack engineer, UI/UX architect, Python educator, and AI integration engineer.

The attached file is the current Make Python EZ / PyLab website. It is currently a standalone HTML file. Inspect it thoroughly before changing anything.

IMPORTANT:
- Treat the provided HTML as the existing product, not as a disposable mockup.
- Preserve working Python execution, lessons, exercises, and existing functionality.
- Do not pretend this single HTML file is a complete multi-file source repository.
- First audit the current implementation and report its architecture and limitations.
- Then propose a safe migration/upgrade plan. If a feature requires a backend, database, build system, or API credentials, explain and implement it in a maintainable way rather than faking it.

## FINAL CONFIGURATION

- AI: Floating assistant available throughout the website.
- HUD: Hybrid professional IDE + futuristic visual style.
- Exercises: Adaptive, expandable exercise library (no arbitrary fixed limit).

## MILESTONE 1 — AUDIT
1. Inspect the complete HTML, CSS, JavaScript, embedded libraries, lesson data, exercise data, and Python runtime.
2. Identify current features and how they work.
3. Identify bugs, limitations, security concerns, and missing backend capabilities.
4. Return a concise audit and implementation plan before destructive changes.
5. Preserve the existing product's identity and useful content.

## MILESTONE 2 — HYBRID HUD
Create a polished, responsive interface:
- Professional dark IDE foundation.
- Deep navy/charcoal surfaces.
- Restrained cyan/electric-blue accents and subtle purple highlights.
- Clear typography, spacing, hierarchy, and accessible contrast.
- Refined sidebar/navigation, cards, progress indicators, dialogs, and tooltips.
- Smooth but restrained transitions.
- Desktop, tablet, and mobile support.
- Avoid excessive neon, clutter, and decorative effects that reduce usability.

Dashboard sections:
- Continue learning.
- Current learning level.
- Real XP and progress statistics.
- Recent lessons.
- Recommended exercises.
- Learning activity.
All statistics must reflect real application state, never invented hardcoded values.

## MILESTONE 3 — PYTHON ACADEMY
Improve and standardize every lesson. Each lesson should include:
1. Learning objectives.
2. Concept introduction.
3. Syntax.
4. Practical code example.
5. Line-by-line explanation.
6. Explanation of important keywords, variables, operators, and functions.
7. Step-by-step execution walkthrough.
8. Expected output.
9. Common mistakes and fixes.
10. Practical examples.
11. Exercises and knowledge review.

Explain why code works, not merely what it says. Prioritize Vietnamese Grade 10 Python curriculum (Kết nối tri thức), and clearly label optional advanced extensions.

## MILESTONE 4 — ADAPTIVE EXERCISE LIBRARY
Build a data-driven, expandable exercise system organized by topic and difficulty.

Suggested curriculum:
- Beginner: print, variables, data types, input/output, arithmetic.
- Elementary: type conversion, strings, comparisons, logical operators.
- Intermediate: conditions, loops, break/continue, nested loops.
- Upper intermediate: lists, tuples, dictionaries, sets, functions.
- Advanced: algorithms, searching, sorting, recursion, nested structures, integrated problems.

Every exercise should support:
- Title, topic, difficulty, objectives.
- Problem statement and constraints.
- Input/output descriptions.
- Sample input and expected output.
- Code editor and run/submit controls.
- Hints and explanations.
- Multiple test cases and clear results.
- Progress tracking.

Evaluation must not trust frontend-only scores. Use appropriate server-side validation for production submissions. Apply execution time/resource limits. Do not expose hidden test cases to the browser.

Adaptive recommendations should use actual student performance, topic mastery, and mistake history. Allow exercises to be added through structured data or an admin/content workflow without rewriting UI components.

## MILESTONE 5 — FLOATING AI TUTOR
Add a floating AI assistant accessible throughout the main website:
- Fixed launcher at bottom-right.
- Opens/minimizes/closes a responsive chat panel.
- Does not cover essential controls.
- Supports Vietnamese and English.
- Explains code line by line.
- Explains concepts and program output.
- Helps identify syntax and logic errors.
- Gives progressive hints.
- Generates extra practice questions.
- Explains incorrect answers.

When relevant, pass limited context such as the current lesson, exercise, submitted code, and error output. Provide appropriate privacy controls.

Technical requirements:
- Secure server-side API integration.
- API keys only in server environment variables.
- Never expose secrets in frontend JavaScript.
- Validate inputs and limit request rates.
- Include loading, error, retry, and missing-credentials states.
- Use a provider abstraction so the AI provider can be changed.
- Do not claim the AI is operational until credentials and end-to-end tests succeed.

## MILESTONE 6 — PROGRESS AND GAMIFICATION
Implement real:
- XP and levels.
- Learning streaks.
- Completed lessons and exercises.
- Achievement badges.
- Topic mastery.
- Learning history and progress charts.

Prevent duplicate reward abuse. Persist progress appropriately and explain any migration required.

## MILESTONE 7 — IDE AND RUNTIME
Improve the existing coding workspace:
- Syntax highlighting.
- Run/stop controls where supported.
- Output console and clear action.
- Reset/sample code.
- Error display.
- Responsive layout.
- AI handoff for code analysis.

Audit the existing Python runtime (including Skulpt if present). Clearly document unsupported Python features. Do not claim full CPython compatibility unless verified.

## MILESTONE 8 — DATA, SECURITY, AND DEPLOYMENT
Inspect the existing architecture before choosing technologies. Do not introduce a backend/database unnecessarily for a static-only feature, but use a secure backend for AI and trusted evaluation where required.

If migrating to a framework or database:
- Explain why.
- Preserve existing content and functionality.
- Provide migrations and rollback guidance.
- Add an accurate `.env.example`.
- Keep secrets out of Git.
- Include setup, build, test, and deployment instructions.
- Preserve GitHub/Vercel compatibility when appropriate.

## MILESTONE 9 — QUALITY ASSURANCE
Test:
- Navigation and responsive layouts.
- Existing lessons and exercise content.
- Python code execution.
- Exercise evaluation and edge cases.
- Floating AI open/close and API error states.
- Progress and XP persistence.
- Keyboard accessibility.
- Browser console and build errors.

No fake buttons, dead links, placeholder features presented as complete, or hardcoded user statistics.

## DELIVERY
Provide:
1. Updated working source code.
2. Clear project structure.
3. Setup and run instructions.
4. Environment variable example.
5. Database migrations if needed.
6. Deployment instructions.
7. Testing report.
8. Explicit list of incomplete features and external credentials required.

Work in milestones and keep the app working after each milestone. Begin with the audit of the attached existing HTML file. Do not stop at a mockup or plan: implement and test the approved changes.
