# AGENTS.md

This file provides guidance to Codex (Codex.ai/code) when working with code in this repository.

## Git Commits

When committing, use the user's own git name and email (from git config) instead of Codex's attribution. Do not include the "Co-Authored-By: Codex" line.

## Repository Overview

This is a documentation-only repository for [darkinterview.com](https://darkinterview.com) containing technical interview questions and solutions. There are no build systems, tests, or executable code to run.

## Structure

Interview questions are organized by company, one directory per company slug on darkinterview.com (`openai/`, `anthropic/`, `meta/`, ...). `README.md` lists every company and question file in its "Companies Covered" table and "Repository Structure" tree; update both when adding a question or company.

`guides/` holds general preparation guides mirrored from darkinterview.com's free learning content (for example the AI Coding interview guide from `/blog/ai-coding-interview-guide`). `README.md` lists them in its "Interview Guides" table and the structure tree; each guide ends with the same `<!-- darkinterview-footer -->` footer linking to its page on the site.

## Relationship to darkinterview.com

This repo is a public funnel to darkinterview.com. It mirrors the questions marked free on the site (`is_free`), plus some older questions that were free when added and stay here.

- A question's body comes from the site's question Markdown with the frontmatter and the `<QuestionTags />` line removed, and `<Callout type="...">` blocks turned into GitHub alerts (`> [!TIP]`).
- LeetCode-style questions on the site have no Markdown body, so their files are rendered from the problem statement, examples, constraints and Python solution.
- Each question file ends with a footer after a `<!-- darkinterview-footer -->` marker that links to the question's page on darkinterview.com (free questions) or to the company's question bank (older questions). Keep it when editing a file.
- Leave archived questions out.

Each question is a standalone markdown file containing:
- Problem description and requirements
- Follow-up questions for deeper exploration
- Solution implementations with explanations
- Discussion topics for verbal interviews

## Content Guidelines

When adding or editing questions:
- Questions are reconstructed from publicly shared candidate experiences
- Do not include proprietary or confidential employer material
- Include both the problem statement and a reference solution
- Add relevant follow-up questions and discussion topics
