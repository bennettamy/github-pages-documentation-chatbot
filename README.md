# github-pages-documentation-chatbot
A documentation-based AI chatbot built with Chatling, configured to answer questions about GitHub Pages Quickstart documentation.
# GitHub Pages Documentation Chatbot

A documentation-based AI assistant built with **Chatling**, using the official GitHub Pages Quickstart documentation as its knowledge source.

The chatbot is configured to answer questions related to the documentation while restricting unrelated responses.

## Live Demo

**[Try the chatbot]((https://share.chatling.ai/s/5a3h5s7LjFCSk1q))**

## Project Overview
**[Description Slides]((https://docs.google.com/presentation/d/1bHJxwb4-TZnRLzhIBAbrN5OEMhNYaBqCb64MsnG1qTE/edit?usp=sharing))**
The goal of this project was to create a focused AI assistant that helps users understand and navigate GitHub Pages setup instructions.

Instead of functioning as a general-purpose chatbot, it uses a defined documentation source and custom instructions to keep its responses within a specific subject area.

## Technology

- **Chatling:** Chatbot creation and configuration.
- **Knowledge source:** [GitHub Pages Quickstart](https://docs.github.com/en/pages/quickstart).
- **Custom instructions:** Define the assistant's role, response behavior, and restrictions.

## Chatbot Instructions & Restrictions

The chatbot was configured with the following behavioral rules:

1. **Subject restriction:** Answer questions related to GitHub Pages and the supplied Quickstart documentation.
2. **Knowledge boundaries:** Use the configured documentation as the basis for its answers.
3. **Out-of-scope questions:** Avoid answering unrelated questions outside the chatbot's intended subject.
4. **Response relevance:** Keep responses focused on the user's GitHub Pages question.

These restrictions are intended to make the assistant a focused documentation helper rather than an unrestricted general-purpose AI.

## Testing

Example test scenarios:

| Test question | Purpose |
|---|---|
| How do I create a GitHub Pages website? | Test relevant questions |
| How can I change my website's title and description? | Test documentation coverage |
| How do I create a PostgreSQL database? | Test out-of-scope restrictions |

*Add screenshots of the actual chatbot responses here.*

## Project Scope

This repository documents an independent chatbot demonstration. It is separate from my client work involving ChatGPT API integration into an existing e-commerce website.
