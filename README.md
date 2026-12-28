# AI-Powered Textile Intelligence

An end-to-end AI-powered solution that transforms garment images into 
material insights and intelligent textile sourcing plans.

The system combines Computer Vision, Deep Learning, Material Intelligence, 
and Supply Chain Analytics to support textile production planning.

## Project Demonstration

https://github.com/user-attachments/assets/1e0bbd4d-d871-4f1e-8780-b8129ac9e002

## Project Overview

The project consists of two interconnected modules:

- Garment Analysis & Fabric Recognition
- Supply Chain Intelligence

The objective is to bridge the gap between visual garment analysis 
and data-driven textile sourcing, from a garment image to potential 
suppliers across the textile value chain.

## Part 1 — Garment Analysis & Fabric Recognition

### 1. Garment & Audience Detection
Automatically identifies the garment type and its intended target 
audience: women, men, children, or babies.

### 2. Garment Localization & Segmentation
Locates and isolates the target garment from the original image, 
removing irrelevant background information.

### 3. Garment Part Detection
Detects specific garment components, such as sleeves, cuffs, 
necklines, and pockets, that may contain different fabric types.

### 4. Fabric Recognition
Identifies main and secondary fabrics through texture analysis, 
vision-language models, trained classifiers, and multi-model 
prediction fusion.

### 5. Fabric-to-Fiber Mapping
Maps identified fabric types to potential raw materials and fiber 
compositions to support material planning.

## Part 2 — Supply Chain Intelligence

### 1. Fiber Sourcing
Identifies potential fiber suppliers based on material requirements.

### 2. Yarn Sourcing
Matches fiber compositions with compatible yarn production facilities.

### 3. Fabric Sourcing
Identifies potential fabric manufacturers based on fabric types 
and material compositions.

### 4. Garment Sourcing
Identifies garment manufacturing facilities based on product 
categories and material requirements.

### 5. Priority-Based Facility Selection & Contact
Allows the selection of potential facilities according to sourcing 
priorities, including country and material composition, with access 
to available contact information.

## System Architecture

```mermaid
---
config:
  htmlLabels: false
---
flowchart TD

    A["Garment Image"]

    subgraph P1["Part 1 - Garment Analysis & Fabric Recognition"]
        B["Garment & Audience<br/>Detection"]
        C["Garment Localization<br/>& Segmentation"]
        D["Garment Part<br/>Detection"]
        E["Fabric Recognition"]
        F["Fabric-to-Fiber<br/>Mapping"]

        B --> C --> D --> E --> F
    end

    subgraph P2["Part 2 - Supply Chain Intelligence"]
        G["Fiber Sourcing"]
        H["Yarn Sourcing"]
        I["Fabric Sourcing"]
        J["Garment Sourcing"]
        K["Priority-Based Facility<br/>Selection & Contact"]

        G --> H --> I --> J --> K
    end

    A --> B
    F --> G
    K --> L["Bill of Materials<br/>& Sourcing Plan"]

    classDef vision fill:#DBEAFE,stroke:#2563EB,color:#1E3A5F
    classDef sourcing fill:#D1FAE5,stroke:#059669,color:#064E3B
    classDef inputOutput fill:#173B59,stroke:#173B59,color:#FFFFFF

    class B,C,D,E,F vision
    class G,H,I,J,K sourcing
    class A,L inputOutput
```
## Technologies & Methodologies

### Artificial Intelligence & Computer Vision
- Grounding DINO
- Segment Anything Model 2 (SAM2)
- RF-DETR
- FashionSigLIP
- Multi-Layer Perceptron (MLP)
- LoRA Fine-tuning
- Vision-Language Models
- Multi-model Prediction Fusion

### Data Science & Engineering
- Python
- PyTorch
- Hugging Face Transformers
- Scikit-learn
- Pandas
- NumPy
- Data Processing & ETL
- Rule-Based Matching Algorithms

### Supply Chain Intelligence
- Textile Exchange Data
- Material Composition Analysis
- Multi-Tier Supplier Matching
- Priority-Based Facility Selection

## Key Capabilities

- End-to-end garment image analysis.
- Recognition of multiple fabrics within a single garment.
- Mapping fabrics to potential fiber compositions.
- Processing of over 414,000 textile product records.
- Supplier identification across four textile supply chain tiers.
- Data-driven support for textile production and sourcing planning.

## Repository Scope

This repository presents the project overview, system architecture, 
technical approach, and demonstration video.

The source code and underlying datasets are not publicly distributed.

## Author

Ikram Aharchi

Data Scientist | Data Analyst

[LinkedIn](https://www.linkedin.com/in/ikram-aharchi-680a23249/)
