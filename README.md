---

# 🧠 AI Content Writing Plateform

A **AI-powered application** built for **specialized content creation**, featuring real-time AI chat, streaming responses, dynamic AI agents, and live web search integration.

This project demonstrates how modern **AI SaaS platforms** are engineered beyond simple LLM wrappers, focusing on **streaming architectures, agent lifecycle management, and tool orchestration**.

---

## 🚀 Overview

This application is a **real-time AI writing assistant** designed to help users generate platform-specific content such as:

* LinkedIn posts
* YouTube scripts
* Blogs & articles
* Professional emails
* Marketing and creative copy

Unlike generic chatbots, this platform is **task-focused**, **tool-augmented**, and built with **scalability and extensibility** in mind.

---

## ✨ Key Features

* **Real-Time AI Chat**

  * Live, streaming responses (token-by-token)
  * Typing indicators and threaded conversations

* **Dynamic AI Agents**

  * AI agents created per chat session
  * Cached to optimize cost and performance
  * Automatically cleaned after inactivity

* **Streaming Architecture**

  * Chunked AI responses forwarded in real time
  * Event-driven backend → frontend updates

* **Tool Integration (Web Search)**

  * AI can invoke external tools during conversations
  * Fetches up-to-date information when required

* **Multi-User Collaboration**

  * Real-time messaging using scalable chat infrastructure
  * Supports concurrent users and conversations

* **Production-Oriented Design**

  * JWT-based authentication
  * Robust error handling
  * Race-condition prevention
  * Session and token lifecycle management
  * Content moderation hooks

---

## 🖼️ Screenshots

> Home Page 
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/ab76bca8-7a8c-4891-971c-631ffdd104df" />

> Chat
<img width="500" height="350" alt="image" src="https://github.com/user-attachments/assets/fc499b28-53f1-4ced-a41d-eca3c203be3a" />


---

## 🛠️ Tech Stack

### Backend

* Node.js
* Express
* TypeScript
* OpenAI SDK (model-agnostic design)
* Stream Chat SDK
* Axios / Fetch

### Frontend

* React
* TypeScript
* Stream Chat React Components
* Tailwind CSS
* ShadCN UI

### External Services

* OpenAI – AI language models
* GetStream.io – Real-time chat infrastructure
* Tavi API – Real-time web search integration

---

## 🔐 Authentication & Security

* JWT-based authentication
* Secure environment variable handling
* Session-isolated AI agents
* Moderation and safety checks
* Controlled tool execution

---




