# Knowledge Graph Recommendation System


## Overview
This project implements a **Knowledge Graph-based Recommendation Engine** that leverages product attributes, user behavior, and external knowledge graph data to deliver personalized, explainable product recommendations. It combines graph embeddings (Node2Vec), semantic similarity search (FAISS), and a modern web interface for a sleek, professional user experience.


---
<br>

<img width="1295" height="694" alt="Screenshot 2025-10-23 204627" src="https://github.com/user-attachments/assets/dff10f34-f3a8-4c60-b0d3-2592b932ccfe" />

<img width="1361" height="902" alt="Screenshot 2025-10-23 204648" src="https://github.com/user-attachments/assets/4c631c59-5a76-42ef-8471-5e450ca35324" />

<img width="1548" height="784" alt="Screenshot 2025-10-23 204735" src="https://github.com/user-attachments/assets/2599a5f1-6687-41fc-96cf-802028319885" />

<img width="1250" height="899" alt="Screenshot 2025-10-23 204758" src="https://github.com/user-attachments/assets/ce775b22-f0c6-4b61-8e12-47df5b8db6aa" />

<img width="905" height="912" alt="Screenshot 2025-10-23 204712" src="https://github.com/user-attachments/assets/3834f1fa-dd79-4e39-977a-44069fc7046e" />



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
