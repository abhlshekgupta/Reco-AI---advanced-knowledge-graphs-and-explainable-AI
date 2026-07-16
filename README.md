# Knowledge Graph Recommendation System


## Overview
This project implements a **Knowledge Graph-based Recommendation Engine** that leverages product attributes, user behavior, and external knowledge graph data to deliver personalized, explainable product recommendations. It combines graph embeddings (Node2Vec), semantic similarity search (FAISS), and a modern web interface for a sleek, professional user experience.


---
<br>

<img width="1442" height="785" alt="Screenshot 2026-07-16 185420" src="https://github.com/user-attachments/assets/7d9d2432-6bbf-4688-926e-131ce991de71" />
<img width="1201" height="855" alt="Screenshot 2026-07-16 185437" src="https://github.com/user-attachments/assets/6661b227-e770-4608-8db5-8eb55dfde3ed" />
<img width="924" height="722" alt="Screenshot 2026-07-16 185534" src="https://github.com/user-attachments/assets/79caa4d3-32c8-45a4-8670-5637c00b8bf2" />
<img width="909" height="773" alt="Screenshot 2026-07-16 185518" src="https://github.com/user-attachments/assets/b5710837-df40-40ff-9b5e-284ec9b6f468" />

<br>
---


## Features
- Knowledge Graph representation of products, users, and interactions
- Graph embeddings with Node2Vec for capturing complex relationships
- Semantic search using FAISS for fast similarity queries
- Explainable recommendations with clear reasoning based on graph structure
- FastAPI backend exposing RESTful API endpoints
- Modern, animated frontend web app with responsive design and smooth interactions
- Docker support for easy deployment
- Comprehensive documentation and deployment guides

## Technology Stack
- Backend: Python, FastAPI, NumPy, Pickle
- Graph Embeddings: Node2Vec algorithm
- Semantic Search: FAISS (Facebook AI Similarity Search)
- Frontend: Modern HTML, CSS, and JavaScript with animation effects
- Containerization: Docker, Docker Compose

## Architecture
The system consists of:
- **Backend API**: Serves product data, user info, recommendations, and semantic search endpoints
- **ML Models**: Pre-trained Node2Vec embeddings and FAISS index stored as pickle files
- **Frontend Web App**: Interactive UI for browsing products, getting recommendations, performing semantic search, and visualizing knowledge graph



### Setup Steps
1. Clone the repository:
