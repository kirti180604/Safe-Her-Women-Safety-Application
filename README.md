SafeHer – Women Safety Web Application
Overview

SafeHer is a women’s safety web application designed to provide real-time, data-driven safe route suggestions. By calculating district-level safety scores from crime datasets, the system helps users make informed travel decisions and avoid unsafe areas. With features like live safety scoring, route visualization, and community reporting, SafeHer aims to create a safer travel experience for women.

Features
🔐 Real-Time Safety Scores

Computes district-wise safety scores based on crime data.

Helps users choose safer travel routes.

🗺️ Interactive Map Visualization

Displays routes on an interactive map using Leaflet.js.

Highlights safe, moderate, and unsafe zones.

📍 User Report System

Users can submit reports for unsafe locations, suspicious activities, or incidents.

These reports help improve future safety recommendations.

🧭 Smart Route Planning

Suggests safe travel paths using safety scores and user reports.

Avoids high-risk districts automatically.

Technology Stack
Frontend

HTML, CSS, JavaScript – UI design and client-side scripting

Leaflet.js – Interactive maps for route visualization

OpenCage API – Geocoding (address → coordinates)

Backend

Python (Flask) – Backend logic, server routes, and API handling

Database

MySQL – Stores crime data and user reports

Data Processing

Pandas, NumPy – Processing and analyzing crime datasets to generate safety scores

Dataset

Government Crime Dataset – Used for district-wise safety score calculation

How It Works
1️⃣ Safety Score Calculation

Crime rates from each district are analyzed using Pandas and NumPy. Based on frequency and severity, a safety score is calculated.

2️⃣ Route Analysis

The system checks available routes and highlights:
✔ safest route
✔ risk-prone districts
✔ areas with recent reports

3️⃣ User Reports

Users can submit new safety incidents which get stored in the database and influence route suggestions for future users.

4️⃣ Map-Based Interaction

Users view safety levels, routes, and hotspots directly on the Leaflet map.

Use Cases

Late-night travel: Women find safest routes during nighttime.

Daily commute: Ensures a secure path to the workplace or college.

Incident reporting: Users report suspicious or unsafe incidents.

Travel planning: Groups use SafeHer to plan safe travel across districts.

Getting Started
Clone the repository
git clone https://github.com/yourusername/safeher.git
cd safeher

Install dependencies
pip install -r requirements.txt

Database setup

Create a MySQL database

Import the crime dataset

Update DB configurations in your Flask app

Run the application
python app.py


Open the app in your browser:

http://localhost:5000

Contributing

Contributions are welcome!
To contribute:

Fork this repository

Create a new branch

Make your changes

Submit a pull request
