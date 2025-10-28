# Seen

Seen is an interactive 3D web application for discovering the world’s natural wonders and travel destinations.  
Users can explore a spinning globe, see where the most popular or hidden places are, and read authentic traveler reviews and insights.  
The goal of Seen is to make travel discovery visual, authentic, and data-driven.

---

## Overview

Travel research is often fragmented and uninspiring. Seen combines data visualization, community input, and AI recommendations into one immersive experience.  
It bridges the gap between inspiration and planning — helping users explore the world and decide where to go next.

---

## Features

- Interactive 3D globe built with WebGL
- Global heatmap showing popular destinations
- Search and filtering by season, cost, and travel type
- User profiles for reviews, photos, and saved destinations
- Community-based upvoting for authentic recommendations
- AI-powered discovery suggestions (upcoming feature)

---

## Tech Stack

**Frontend**
- Next.js (React framework)
- Three.js or CesiumJS for 3D visualization
- Tailwind CSS for styling
- Framer Motion for animations

**Backend**
- FastAPI (Python) or Node.js (NestJS)
- Supabase PostgreSQL (database)
- Supabase Auth & Storage (authentication and media)
- OpenAI embeddings + Supabase Vector DB (semantic search)
- Hosted on Vercel (frontend) and Fly.io or Render (backend)

---

## Getting Started

1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/seen.git
   cd seen
   ```

2. Install dependencies
   ```bash
   npm install
   ```

3. Create .env file

4. Run the development server
   ```bash
   npm run dev
   ```

5. Open the app in your browser at http://localhost:1009
