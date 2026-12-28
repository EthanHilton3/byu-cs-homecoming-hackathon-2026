# Gig Glide

**Swipe through real job openings, ranked against your resume.** Gig Glide learns from each swipe, then shows what your resume is missing for the jobs you like.

🏆 3rd place, Best Use of AI, BYU CS Homecoming Hackathon 2026. Built by a team of four on the prompt "improve the job hunt."

## How it works

1. **Upload a resume.** PDF or Word, read in your browser and turned into a profile you can correct.
2. **Swipe.** Each card is a real opening from a company's careers page, with a match score and the skills it asks for.
3. **It learns.** Every swipe retrains a small ranking model that weighs resume fit, skills, seniority and how similar a job is to ones you liked or passed on.
4. **Close the gaps.** For a job you like, "Ways to improve" lists the skills you're missing, with links to learn them.

## My part

This is my fork of the [team repo](https://github.com/dougalcaleb/byu-cs-homecoming-hackathon-2026). See its [contributors](https://github.com/dougalcaleb/byu-cs-homecoming-hackathon-2026/graphs/contributors) for everyone's work. I built:

- **The shared data model** ([shared/types.ts](shared/types.ts), [stores](client/src/stores/)): the TypeScript types and Pinia stores for resumes, jobs, swipes and match results that the rest of the app builds on.
- **Ways to improve** ([ImproveView.vue](client/src/views/ImproveView.vue)): the page that shows required and nice-to-have skill gaps, with learning links for each.
- **The profile page** ([ProfileView.vue](client/src/views/ProfileView.vue)): your saved resume, with edit links back into the upload steps.

Teammates built the swipe deck, resume parsing, job sourcing and ranking model, and later extended some of the parts above.

## Tech

- **Client:** Vue 3, TypeScript, Pinia, Tailwind CSS, Vite
- **Server:** Hono on Node, SQLite for swipe history
- **Ranking:** a local embedding model (all-MiniLM-L6-v2) and logistic regression that updates with each swipe
- **Jobs:** public Greenhouse, Lever and Ashby job boards

## Run it

Needs Node 22.18+ or 24.12+. No API keys required.

```sh
npm install
npm run dev     # client on http://localhost:5173, server on :8787
```

The first run downloads the embedding model and indexes the jobs, which takes a few minutes.
