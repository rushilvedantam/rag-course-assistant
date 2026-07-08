# RAG-Based Course Assistant

A retrieval-augmented generation (RAG) chatbot that answers student questions about a course using only official course materials, with strict citation requirements. Built for CIS 406 (AI Foundations in Business) at Arizona State University, April 2026.

**Live bot:** https://app.aiml.asu.edu/da32e55ff63b487cb35ae62780e36d44

## Overview

The goal was to design an AI assistant students could trust — one that answers only from real course materials (syllabus, slides, lecture notes, announcements), cites its sources, and clearly says "I don't have that material yet" rather than guessing. I also wanted it to help with brainstorming project ideas, not just fact retrieval.

## System Design

The assistant was built around a strict source policy:

- Answers must come from provided course materials first, not general web knowledge
- Every factual claim (due dates, point values, rubric criteria) requires a citation in the format `(Source: <document>, <section>, <page>)`
- If an answer isn't supported by the materials, the bot asks a clarifying question or requests the missing document rather than guessing
- Academic integrity guardrails: the bot can explain concepts and debug code but will not produce submission-ready solutions for graded work

## Iteration Process

**Iteration 1 (baseline):**
- Retrieval type: Chunk | Top K: 10 | Temperature: 0.3 | Knowledge base only
- Result: Direct, accurate answers from syllabus/schedule, but struggled to retrieve from lecture notes

**Iteration 2:**
- Retrieval type: Neighbor | Top K: 14 | Temperature: 0.6 | Knowledge base + model's built-in knowledge
- Result: Meaningfully better. The bot could now retrieve lecture-note concepts more reliably and help brainstorm project ideas, plans, and outlines — not just answer factual questions
- Found that prompts referencing lecture note file-naming conventions (e.g., "pull from files labeled 04") improved retrieval accuracy further

**Iteration 2.5:**
- Tested Top K between 10–14 for response speed; kept 14 since answer quality mattered more than latency

## Key Takeaways

- Switching retrieval type from Chunk to Neighbor was the single biggest improvement — it let the bot explain concepts in context rather than returning isolated snippets
- Allowing the model to draw on its own general knowledge (in addition to the course knowledge base) made the assistant meaningfully more useful for brainstorming, without sacrificing source-grounding for factual claims
- Raising temperature from 0.3 to 0.6 struck a balance between staying focused and being flexible enough to help with open-ended questions

## Tools

ASU AI/ML platform (RAG configuration: retrieval type, Top K, temperature tuning), prompt engineering, system prompt design
