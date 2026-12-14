# Job matcher

A React web app that finds recent jobs matching your CV and checks ATS keywords. It runs entirely in your browser.

1. Load your CV (.docx). Roles come from the "Target Roles:" line, and skills come from "Core Skills".
2. Save your free JSearch key from RapidAPI.
3. Pick days, countries and roles, then search.

Each job shows a match %, LinkedIn and original links, details, company info and its ATS keywords (in your CV vs missing). "Prepare application" downloads the job and its keywords, then opens the apply page. You submit yourself.

Your CV and key are stored only in your own browser (localStorage) and are never uploaded here.
