# Biochar RAG Redirect Page

Simple static redirect page to point users from old Render URLs to the new home at biocharai.org.

## Deploy to Render (Free)

1. Push this folder to a GitHub repo (or use the existing biochar-rag repo)
2. Go to [Render Dashboard](https://dashboard.render.com/)
3. Click **New** → **Static Site**
4. Connect your GitHub repo
5. Configure:
   - **Name**: `biochar-redirect`
   - **Root Directory**: `render-redirect` (if in main repo)
   - **Build Command**: (leave empty)
   - **Publish Directory**: `.`
6. Click **Create Static Site**

The static site is **free** on Render!

## After Deployment

Once the redirect is live, you can **Suspend** or delete your paid web services:
- biochar-rag-app (Streamlit) 
- biochar-rag-api (FastAPI)

This saves ~$25/month.

