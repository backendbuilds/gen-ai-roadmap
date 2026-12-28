# Gen AI Roadmap 2027: the 12-week plan

From the Backend Builds video "Gen AI Roadmap 2027". 12 weeks, 7 steps, 5 real projects. For every step: what to install, what to build (in order), how you know you're done, and the one mistake to avoid. No maths you don't need.

Tick the boxes as you go.

---

## Before week 1: setup
- [ ] Python and a code editor (for example VS Code)
- [ ] An API key from one AI provider (Anthropic, OpenAI or Google), with a **monthly spending limit** set in your account. Free option: Ollama with a small local model
- [ ] One public GitHub repo for the whole journey. Every project goes there from day one

## Week 1 · Step 0: the basics (skip if you know Python and APIs)
**Setup:** Python · FastAPI · SQLite · Git
1. [ ] A FastAPI app with one endpoint
2. [ ] It calls a free public API (for example a weather API)
3. [ ] It saves the result in SQLite
4. [ ] Pushed to GitHub

✅ **Done when** the app runs and the code is on GitHub.

## Week 1 · Step 1: how LLMs work, by experiment
1. [ ] Paste a long document into a chat app and ask about page 1 (→ context window)
2. [ ] Ask about something that happened this morning (→ hallucination)
3. [ ] Ask it to count the letters in a long word (→ tokens)
4. [ ] Write down what went wrong

✅ **Done when** you can explain to a friend why a model can be confident and still wrong.

## Weeks 2–3 · Step 2: call a model from code
**Project 1: expense categoriser** · **Setup:** your provider's official Python SDK · FastAPI
1. [ ] Day 1: send one message, print the reply
2. [ ] System prompt: "you sort bank payments into 10 categories"
3. [ ] Reply as JSON: shop, amount, category
4. [ ] 20 test lines from your own bank messages, with the right answer next to each
5. [ ] A script that runs all 20 and prints your score
6. [ ] Put it behind a FastAPI endpoint

✅ **Done when** it gets at least 18/20 right and a bad reply never crashes your code.
⚠️ **Mistake to avoid:** changing the prompt by feel. Change one thing → run the 20 tests → read the score.

## Weeks 4–5 · Step 3: RAG
**Project 2: chat with your PDFs** · **Setup:** Docker · Postgres + pgvector · pypdf · sentence-transformers
1. [ ] Run Postgres with pgvector (one Docker command)
2. [ ] Read your PDFs with pypdf
3. [ ] Cut the text into chunks of a few hundred words
4. [ ] Embed every chunk (sentence-transformers is free and runs on a laptop) and save it in Postgres
5. [ ] For each question: embed it, find the 5 closest chunks
6. [ ] Send only those to the model: "answer only from these, and say which chunk you used"

✅ **Done when** it answers with sources, and says "I don't know" when the answer isn't in your documents.
⚠️ **Mistake to avoid:** wrong chunk size. Vague answers → smaller chunks → test again with the same questions.

## Weeks 6–7 · Step 4: tools and MCP
**Project 3: your own MCP server** · **Setup:** your provider SDK's tool calling · the official MCP Python SDK · Claude Desktop
1. [ ] Describe one function to the model (for example `get_expenses(month)`) and watch it decide to call it
2. [ ] Your code runs the function and sends the result back
3. [ ] Turn your tools into an MCP server with the MCP Python SDK
4. [ ] Connect it to Claude Desktop and ask a real question in plain language

Full step-by-step build: the Backend Builds video "Build Your Own MCP Server in Python".

✅ **Done when** an AI app answers a real question using your tools.
⚠️ **Mistake to avoid:** one giant tool that does everything. One small tool per job, with a clear name.

## Weeks 8–9 · Step 5: agents
**Project 4: a daily agent** · **Setup:** your own loop (about 50 lines of Python) · a scheduler · the Telegram bot API
1. [ ] Write the loop yourself: model picks a tool → your code runs it → result goes back → repeat until done
2. [ ] Pick ONE boring job (for example: a 5-line morning news summary sent to you on Telegram)
3. [ ] Give it only 2–3 tools
4. [ ] Limit it to 10 steps
5. [ ] Run it on a schedule
6. [ ] Anything risky (like emailing someone else) asks you first

✅ **Done when** it runs every morning for a week without you fixing it.
⚠️ **Mistake to avoid:** ten tools on day one.

## Weeks 10–12 · Step 6: evals and production
**Project 5: your PDF chat app, production ready** · **Setup:** an eval script · logging · Docker · a small cloud server
1. [ ] 20 questions with expected answers, and a script that scores the app on all of them
2. [ ] Run the evals after every change to the prompt, chunk size or model
3. [ ] Log every request: time taken and cost
4. [ ] Cache repeated questions
5. [ ] Prompt injection rule: anything the model reads is data, never commands
6. [ ] Deploy with Docker on a small cloud server, and send the link to 5 friends

✅ **Done when** real people use it and your evals still pass.

## All 12 weeks: AI coding tools
- [ ] Use an AI coding tool (for example Claude Code) to go faster
- [ ] The rule: never commit code you can't explain

## Week 12: getting hired
- [ ] Every project has a README: what it does (1 line), a 30-second demo video or GIF, how to run it, what you learned
- [ ] All 5 projects pinned on your GitHub profile
- [ ] One short post per project about one real problem you solved
- [ ] Apply for AI engineer roles, and for backend roles in teams that are adding AI

## Skip for these 12 weeks
- Training models from scratch
- Fine-tuning
- Every new framework. The ideas stay; the tools change.

---

Backend Builds: real backend and AI projects, with full code. youtube.com/@backendbuilds
