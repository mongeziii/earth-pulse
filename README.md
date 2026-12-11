# Earth Pulse

> A satellite image shows a moment. Earth Pulse helps us understand the process.

**NASA Space Apps Challenge 2026 — Dancing with the SARs**

## Overview

Earth Pulse is a satellite observation and environmental change intelligence application designed to help users explore, investigate, compare, and forecast changes on Earth's surface using real NASA-ISRO NISAR satellite observations.

Traditional satellite imagery provides snapshots of Earth's surface at particular points in time. However, understanding environmental and surface changes requires analysing observations across different periods and identifying patterns that may indicate ongoing processes.

Earth Pulse aims to make this information more accessible through an interactive application that combines satellite data discovery, geospatial exploration, time-based analysis, machine learning, and AI-assisted reporting.

The application retrieves satellite observations directly through the official ASF Search API, providing an API-first approach to working with NASA's Earth observation data.

**Data integrity principle:** Earth Pulse is designed around real satellite observations. It does not intentionally substitute synthetic or preloaded satellite observations for live NASA data.

## Features

### 1. Live Satellite Data Discovery
- Searches for real NISAR satellite observations.
- Connects to the official Alaska Satellite Facility (ASF) Search API.
- Supports discovery of satellite products based on an area of interest.
- Uses NASA Earthdata authentication where required.

### 2. Watch — Surface Change Exploration
- Provides tools for exploring satellite observations over time.
- Supports investigation of changes across observation periods.
- Helps users understand how Earth's surface may evolve between observations.

### 3. Investigate — Change Intelligence
- Provides analytical functionality for investigating surface change patterns.
- Helps users examine observation characteristics and potential environmental changes.
- Supports evidence-based interpretation of satellite information.

### 4. Compare — Satellite Observation Comparison
- Allows users to compare compatible satellite observations.
- Supports investigation of differences between observations.
- Provides a foundation for understanding changes across different acquisition periods.

### 5. Forecast — Machine Learning
- Implements forecasting functionality for estimating future backscatter measurements.
- Applies machine learning to satellite observation data.
- Explores how historical measurements can support predictions of potential future changes.

### 6. AI Earth Scientist
- Provides AI-assisted analytical reporting.
- Generates evidence-based reports using available observation information.
- Supports the interpretation and communication of satellite analysis.

### 7. 3D Earth Explorer
- Provides a three-dimensional geospatial exploration experience.
- Helps users explore observation locations.
- Connects satellite observation information with geographical context.

### 8. Environmental Watchlist
- Provides functionality for tracking satellite product updates.
- Supports monitoring of relevant observation activity.
- Helps users maintain awareness of new satellite data products.


## Screenshots / Demo



**Live Demo:** https://earth-pulse-qno2.onrender.com/

**NASA Space Apps Challenge:** 2026 — Dancing with the SARs.

## Technology Stack

- **Programming Language:** Python
- **Application Framework:** Streamlit
- **Satellite Data:** NASA-ISRO NISAR observations
- **Data Discovery API:** Alaska Satellite Facility (ASF) Search API
- **Authentication:** NASA Earthdata authentication
- **Machine Learning:** Python-based forecasting models
- **Geospatial Analysis:** Satellite observation and geographical data processing
- **Data Analysis:** Backscatter analysis, observation comparison, and temporal change investigation
- **AI Integration:** AI-assisted evidence-based reporting
- **Version Control:** Git and GitHub
- **Development Environment:** Visual Studio Code

## Architecture

Earth Pulse follows an API-first architecture that retrieves satellite product information from official NASA-supported data infrastructure and processes observations for analytical exploration.

### Data flow

1. **Area Selection:** The user selects an area of interest for satellite observation discovery.
2. **Data Discovery:** The application queries the official ASF Search API for relevant NISAR products.
3. **Authentication:** NASA Earthdata credentials are used where required to access protected resources.
4. **Observation Retrieval:** The application retrieves relevant satellite observation data.
5. **Data Processing:** Python processes the available observations for analytical use.
6. **Change Investigation:** Users explore observation characteristics, compare compatible products, and investigate potential surface changes.
7. **Machine Learning:** Forecasting functionality estimates future backscatter measurements using available observation data.
8. **AI-Assisted Reporting:** The application generates reports based on available analytical evidence.
9. **Visualisation:** Streamlit presents the results through interactive application interfaces.

The live application is designed to process observations in memory without requiring satellite data to be permanently stored on the user's computer.

## Getting Started

### Prerequisites

Ensure the following are installed:

- Python (version compatible with the project's dependencies).
- pip (Python package manager).
- Git.
- Visual Studio Code or another Python-compatible IDE.
- NASA Earthdata account.
- Internet connection for live satellite data discovery and retrieval.

### Installation

Clone the repository:

```powershell
git clone https://github.com/mongeziii/earth-pulse.git
```

Navigate into the project directory:

```powershell
cd earth-pulse
```

Create a virtual environment:

```powershell
python -m venv venv
```

Activate the virtual environment:

```powershell
.\venv\Scripts\Activate.ps1
```

Install the required dependencies:

```powershell
pip install -r requirements.txt
```

## Configuration

Earth Pulse requires a NASA Earthdata authentication token for accessing relevant protected satellite data resources.

### Obtaining an Earthdata token

1. Visit https://urs.earthdata.nasa.gov/.
2. Create or sign in to your NASA Earthdata account.
3. Obtain the appropriate authentication credentials or token supported by the application.

### Setting the environment variable

**Windows PowerShell:**

```powershell
$env:EARTHDATA_TOKEN = "your-token"
```

**Windows Command Prompt:**

```cmd
set EARTHDATA_TOKEN=your-token
```

**macOS / Linux:**

```bash
export EARTHDATA_TOKEN="your-token"
```

Replace `your-token` with your actual credential.

Never commit your NASA Earthdata token, private credentials, or `.env` files to GitHub.

## Usage

After installing the dependencies and configuring authentication, launch the application:

```powershell
streamlit run app.py
```

Streamlit will provide a local application URL, normally:

```text
http://localhost:8501
```

Open the URL in your browser.

### How It Works

1. Select an area of interest.
2. Search the NASA satellite archive through the ASF Search API.
3. Retrieve relevant NISAR satellite observations.
4. Explore observation characteristics and surface changes.
5. Compare compatible satellite products.
6. Use forecasting functionality to estimate future backscatter measurements.
7. Generate analytical reports through the AI Earth Scientist functionality.
8. Explore geographical observation locations.

**Important:** Successful application startup does not automatically confirm successful live NASA data retrieval. Real-product retrieval and analysis must be verified separately.

## Project Status

**Status: Development phases 1–3 completed; live integration verification outstanding.**

| Development phase | Description | Status |
|---|---|---|
| Phase 1 | Satellite data discovery | Complete |
| Phase 2 | Observation intelligence | Complete |
| Phase 3 | Forecasting | Complete |

Offline tests have passed.

However, the following still require verification:

- Live NASA/ASF data retrieval.
- Analysis using actual NISAR satellite products.
- End-to-end machine learning forecasting with real observations.
- Full application UI functionality.
- AI-generated reports grounded in successfully retrieved and analysed observations.

The distinction between offline testing and verified live functionality is important when evaluating the application's current capabilities.

## What I Learned

Earth Pulse provided an opportunity to combine software development, data analytics, machine learning, geospatial exploration, and scientific data interpretation within a single application.

Key learning areas include:

- **API Integration:** Working with external data services and designing an API-first application architecture.
- **Satellite Data Analysis:** Understanding the role of SAR observations and backscatter measurements in Earth observation.
- **Data Analytics:** Exploring how satellite observations can be processed and compared to investigate changes over time.
- **Machine Learning:** Applying forecasting concepts to estimate future measurements from observation data.
- **Geospatial Intelligence:** Connecting satellite observations with geographical locations and spatial exploration.
- **AI Integration:** Exploring how AI-assisted reporting can make technical analytical findings more accessible.
- **Authentication and Security:** Managing protected external data access through environment variables and authentication tokens.
- **Application Development:** Building an interactive Streamlit application that brings multiple analytical capabilities together.
- **Scientific Integrity:** Understanding why reliable conclusions require real observations, transparent methods, and clearly communicated analytical limitations.

The project strengthened my interest in using data analytics and software engineering to address real-world environmental and scientific challenges.

## Future Improvements

- Complete end-to-end verification against live NASA-ISRO NISAR observations.
- Improve temporal analysis across multiple satellite acquisition periods.
- Expand the machine learning forecasting capabilities using verified real-world observations.
- Introduce more advanced surface change detection techniques.
- Improve geospatial visualisation and interactive 3D exploration.
- Enhance AI-generated reports with stronger evidence traceability.
- Introduce additional environmental monitoring indicators.
- Improve automated satellite product monitoring and watchlist notifications.
- Explore additional NASA Earth observation datasets for broader environmental analysis.
- Deploy the application for public access with secure authentication management.

## Our Principle

**Real satellite data. Transparent analysis. Evidence-based insights.**

Earth Pulse does not invent observations, claim unverified results, or determine environmental causes from radar data alone.

Satellite observations provide evidence of surface characteristics and changes. Understanding the underlying causes requires additional scientific context, supporting datasets, and careful investigation.

## Author

**Elihle Mongezi Shezi**

Data Analytics | Software Development | Machine Learning | Business Intelligence

GitHub: https://github.com/mongeziii

## Licence

No licence has been selected yet. All rights reserved unless otherwise specified by the author.
