# 🍽️ Foodie – Social Network for the Culinary World


Foodie is a vertical social networking platform designed specifically for the culinary world. It connects food enthusiasts (Foodies) with verified recipe creators (Chefs), allowing users to discover recipes, share food experiences, and explore AI-powered cooking recommendations.

This project was developed as a **Final Year Project (FYP)**.

---

## 🌟 Key Features

### 👥 1. Dual User Roles

- **Foodies:** Explore and save recipes, share food Snaps, and interact with the community.
- **Chefs:** Verified creators who can publish detailed and structured Recipe Cards.

### 🔍 2. Smart Ingredient Search

- Search for recipes using ingredients available at home.
- Uses AND-logic search to find recipes matching the selected ingredients.

### 📸 3. Multiple Content Formats

- **Snaps:** Share quick food posts with up to 10 photos and captions.
- **Recipe Cards:** Publish structured recipes with ingredients, cooking steps, timings, and dietary information.
- **Reels:** Share short cooking videos linked to recipes.

### 🍳 4. Cooked It – Social Proof

- Users can mark recipes as "Cooked It".
- Helps validate recipes through community participation.
- Builds trust between Foodies and Chefs.

### 🤖 5. SmartChef AI Integration

- Identifies food items from uploaded images using machine learning.
- Generates customized recipes using AI.
- Uses Retrieval-Augmented Generation (RAG) for recipe generation.

---

## 🏗️ Project Architecture

The repository follows a monorepo architecture consisting of two main services:

### 💻 1. Main Web Application (`/foodie`)

| Technology                 | Purpose                      |
| -------------------------- | ---------------------------- |
| Next.js 16                 | Frontend and web application |
| TypeScript 5               | Programming language         |
| Tailwind CSS v4            | UI styling                   |
| PostgreSQL                 | Database                     |
| Prisma ORM                 | Database management          |
| NextAuth.js (Auth.js Beta) | Authentication               |

### 🧠 2. SmartChef AI Backend (`/models/smart-chef`)

| Technology       | Purpose                         |
| ---------------- | ------------------------------- |
| Python           | Backend programming             |
| FastAPI          | AI backend and API services     |
| Swin Transformer | Food image classification       |
| Groq LLM         | AI-powered recipe generation    |
| RAG              | Context-based recipe generation |

---

## 🛠️ Technologies Used

- **Frontend:** Next.js, React, TypeScript, Tailwind CSS
- **Backend:** Python, FastAPI
- **Database:** PostgreSQL, Prisma ORM
- **Authentication:** NextAuth.js
- **AI/ML:** Swin Transformer, Groq LLM, RAG
- **Deployment:** Vercel, AWS EC2
- **Media Storage:** Cloudinary
- **Database Hosting:** Supabase

---

## 🚀 Getting Started

### 💻 Web Application Setup

```bash
cd foodie
npm install
```

Configure the environment variables using `.env.example` and add your PostgreSQL `DATABASE_URL`.

```bash
npx prisma db push
npx prisma generate
npm run dev
```

### 🧠 AI Backend Setup

```bash
cd models/smart-chef
pip install -r requirements.txt
uvicorn app:app --host 0.0.0.0 --port 8000
```

---

## ☁️ Deployment Strategy

The recommended deployment architecture includes:

- **Frontend & Web API:** Vercel
- **Database:** Supabase (PostgreSQL with PgBouncer)
- **AI Backend:** AWS EC2 running FastAPI behind Nginx
- **Media Storage:** Cloudinary

---

## 🎯 Project Objective

The primary objective of Foodie is to create a dedicated culinary social platform where food lovers can share their experiences, discover recipes, connect with chefs, and use AI technology to make cooking easier and more accessible.

---

## 👩‍💻 Project Team

This project was developed collaboratively as a Final Year Project.

| Team Member       | Contribution        |
| ----------------- | ------------------- |
| **Sawera Yaseen** | Project Team Member |
| Mehreen Elahi     | Project Team Member |
| Anas Kashif       | Project Team Member |
| Fahad Yaseen      | Project Team Member |

---

## 📌 Project Information

- **Project Name:** Foodie – Social Network for the Culinary World
- **AI Module:** SmartChef AI – Recipe Generation from Food Images
- **Project Type:** Final Year Project (FYP)
- **Academic Institution:** University of Management and Technology (UMT), Sialkot Campus

---

## 👨‍💻 Repository Owner

**Fahad Yaseen**

- GitHub: [sawera-yaseen-dev]





