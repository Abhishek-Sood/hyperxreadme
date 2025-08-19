# HyperX

> A Python-Flask web application showcasing our approach to solve the Shell AI Hackathon for Sustainable and Affordable Energy 2025. Our team used TabPFN (Tabular Prior-Fitted Network) along with Feature Engineering to achieve a MAPE score of 94+ on the Hackathon's Leaderboard. This site demonstrates our approach and provides a code playground for users to test TabPFN.

[Live Demo (on Render)](https://hyperx-i9n3.onrender.com/)

[![Python Version](https://img.shields.io/badge/python-3.8%2B-blue)](https://www.python.org/downloads/)  

---

## Table of Contents

- [About Hackathon](#about-hackathon)  
- [Features](#features)  
- [Getting Started](#getting-started)  
  - [Prerequisites](#prerequisites)  
  - [Installation](#installation)  
- [Usage](#usage)  
  - [Running the Web App](#running-the-web-app)
- [Project Structure](#project-structure)    
- [Deployment](#deployment)  
- [Video Demonstration](#video-demonstration)

---

## About Hackathon

The Shell.ai Hackathon (Fuel Blend Properties Prediction) challenged participants with predicting final properties of complex fuel blends from their constituent components and proportions — an engineering problem with safety, performance and sustainability constraints. The participants were from various domains divided into 3 Editions - General Edition, University Edition and Startup Edition. Our team HyperX, participated in the University Edition. This repository demonstrates how we combined feature engineering with TabPFN to build a fast, high-performing tabular model for predicting fuel blend properties.

---

## Features

- **Flask Web Interface** through `app.py`, with template rendering under `templates/` and static assets in `static/`.
- **Cloud GPU Execution** using Modal AI for code playground.

---


## Getting Started

### Prerequisites

- Python 3.8 or newer  
- (Optional) GPU with CUDA if you want faster local TabPFN inference.
- Internet connection to download TabPFN weights.

### Installation

```bash
git clone https://github.com/SAHIL-KUMAR-EE/hyperx.git
cd hyperx
python3 -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

Usage
-----

### Running the Web App

`python app.py`

Open [http://127.0.0.1:5000](http://127.0.0.1:5000) in your browser (or the host/port configured in app.py). The UI allows uploading CSVs, exploring engineered features, and running the TabPFN playground.

* * * * *

Project Structure
-----------------
```txt
hyperx/
├── app.py              # Flask application
├── requirements.txt    # Python dependencies
├── static/             # Static files (CSS, JS, images)
├── templates/          # Flask HTML templates
└── uploads/            # User-uploaded files
```
* * * * *

Deployment
---------------------

### Current Deployments

We currently host our website on Render and on PythonAnywhere (as fallback).

| **Platform**   | **Link**                                                                       |
|----------------|--------------------------------------------------------------------------------|
| Render         | [https://hyperx-i9n3.onrender.com/](https://hyperx-i9n3.onrender.com/)         |
| PythonAnywhere | [https://sahilkumar.pythonanywhere.com](https://sahilkumar.pythonanywhere.com) |


* * * * *

Video Demonstration
---------------------

[![Watch the video](https://img.youtube.com/vi/zP6RobD-CnU/0.jpg)](https://www.youtube.com/watch?v=zP6RobD-CnU)

---------------------

Made by Team Hyper X
