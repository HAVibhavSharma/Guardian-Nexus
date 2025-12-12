# Guardian-Nexus

Real-time traffic anomaly detection and intelligent route recommendation system using CCTV feeds, Graph Neural Networks, and containerized inference infrastructure.

## Overview

Guardian-Nexus is an end-to-end traffic intelligence platform that processes live CCTV feeds to detect vehicles, analyze traffic patterns, and provide intelligent route recommendations. The system leverages Graph Neural Networks (GNN) for junction classification and uses distributed computing with Kubernetes for scalable inference.

## Architecture

The system is organized into six core layers:

### 1. Data Collection Layer - Preprocessing
- **CCTV Traffic Feed**: Ingests live video streams from traffic cameras
- **YOLO v12 Model**: Detects and classifies vehicles with type, count, and speed metrics
- **Prometheus Metrics Collection**: Monitors system performance and traffic metrics
- **Postgres Local**: Stores raw detection data for immediate processing

### 2. Data Storage Layer
- **Postgres Global**: Historical data warehouse for long-term traffic analysis
- **Redis Global Cache**: High-performance caching for real-time queries
- **Grafana Monitoring**: Visualization and alerting for system metrics

### 3. Compute Layer - Preprocessing
- **Time-based Analysis**: Identifies congestion patterns across different time periods
- **Graph Builder**: Constructs road network graph representation

### 4. ML Layer - Fine-tuning
- **Neo4j Graph Database**: Stores road network topology and relationships
- **GNN Training**: Daily training of Graph Neural Networks for junction classification
- **Scenario Computation**: Calculates route probabilities based on traffic conditions

### 5. Container Orchestration
- **Kubernetes**: Auto-scaling and orchestration of inference pods
- **Docker**: Containerization of all services for consistent deployment

### 6. Inference Layer - Kubernetes Cluster
- **Pod Instances**: Multiple containerized model instances for horizontal scaling
- **LLM Inference**: Natural language processing for recommendation generation
- **Load Balancer**: Nginx/HAProxy for request distribution

### 7. Output Layer
- **Analytics Dashboard**: Insights and traffic trend visualization
- **REST API**: Programmatic access to route recommendations
- **Map Visualization**: Real-time traffic conditions on interactive maps

## Key Features

- **Real-time Vehicle Detection**: YOLO v12-based vehicle classification with speed and count metrics
- **Graph Neural Network**: Junction-level congestion prediction using GNN
- **Horizontal Scaling**: Kubernetes-managed inference pods for handling variable load
- **Intelligent Routing**: LLM-powered route recommendations based on real-time traffic
- **Historical Analysis**: Time-series analysis for pattern recognition and forecasting
- **Multi-source Data Integration**: Combines CCTV feeds, graph topology, and temporal patterns

## Technology Stack

### Data Processing
- **Computer Vision**: YOLO v12
- **Databases**: PostgreSQL, Neo4j, Redis
- **Message Queue**: (Add if applicable)
- **Monitoring**: Prometheus, Grafana

### Machine Learning
- **Framework**: PyTorch/TensorFlow (specify your framework)
- **GNN Library**: PyTorch Geometric/DGL (specify)
- **LLM**: (specify your model)

### Infrastructure
- **Containerization**: Docker
- **Orchestration**: Kubernetes
- **Load Balancing**: Nginx/HAProxy
- **API**: FastAPI/Flask (specify)



## System Requirements

### Hardware
- GPU-enabled machines for YOLO inference
- Minimum 16GB RAM for graph processing
- SSD storage for database performance

### Software
- Docker 20.10+
- Kubernetes 1.24+
- Python 3.9+
- CUDA 11.7+ (for GPU support)






