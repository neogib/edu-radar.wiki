### Welcome to our project wiki!

## CORE functionality of the app - MVP

### 🎯 Primary Goal

To rank schools numerically (0️⃣-💯)) based on standardized exam performance and visualize their rankings on a map using a color-coded system.

### 📋 Main Functionality

🧮 School Scoring System

- Calculate school scores (📉 0 → 📈 100) via a weighted formula applied to exam results.
- Normalize outcomes using statistical scaling to ensure the 0-100 range.
- Store schools information and scores in a PostgreSQL database 🗄️.

🗺️ Interactive Map Visualization

- Plot schools on a dynamic map using 📌 geo-coordinates.
- Color markers using a gradient scale 🔴 (low score) → 🟡 (medium score) → 🟢 (high score).

#### Take a look at:

- [Backend Architecture](presentation/backend_architecture.pdf)
- [Database Design](Database-Design)
- [REST API Basics](REST-API-Basics)
- [SQL vs NoSQL](SQL-vs-NoSQL)
