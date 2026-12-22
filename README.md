# Glow Beauty Clinic – AI Customer Service Assistant

A Telegram chatbot built with **n8n** that answers customer questions in Arabic or English, stores conversations, and hands sensitive cases over to a human.

> Demo project: Glow Beauty Clinic is a fictional business.

## The problem

Clinics receive the same questions about services and prices all day, while complaints and medical questions need a real person. This assistant handles the first and escalates the second.

## Features

- Answers from Google Sheets data, with instructions not to invent information
- Refuses off-topic requests, diagnosis and medication advice
- Stores customers, conversations and messages in Supabase
- Keeps short-term chat memory per user
- Records escalations and can notify staff by Gmail

## How it works

1. A customer sends a message on Telegram.
2. The workflow finds or creates the customer and the conversation.
3. The AI Agent replies using its rules and data tools.
4. The reply is sent and saved.
5. If a human is needed, the case is recorded as an escalation.

![Workflow](workflow.jpg)

## Demo
<img src="demo1.jpg" width="300"> <img src="demo2.jpg" width="300"> <img src="demo3.jpg" width="300"> <img src="demo4.jpg" width="300">
## Tech stack

n8n · OpenAI (gpt-4o-mini) · Telegram Bot API · Supabase · Google Sheets · Gmail · n8n Data Tables

## Setup
1. Import `workflow.json` into n8n.
2. Connect your Telegram, OpenAI, Supabase, Google Sheets and Gmail credentials.
3. Create the Supabase tables: `customer`, `conversations`, `message`, `escalations`.
4. Select your Google Sheet and Data Table in their nodes.
5. Replace `YOUR_EMAIL@example.com` with the staff email.
6. Activate the workflow and message your bot.
