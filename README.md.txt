IT Project Portfolio Dashboard (Full-Stack)
This repository contains a full-stack, enterprise-grade application for monitoring an IT project portfolio. It features a modern, decoupled architecture with a Python (FastAPI) backend and a React (Vite) frontend.

This project is designed to be a robust foundation for a real-world dashboard, moving beyond a simple demo to a scalable and maintainable system.

Project Architecture
The project is organized into distinct, professional components:

/dashboard: Contains the core web application.

/backend: The FastAPI application that serves project data via a REST API.

/frontend: The React single-page application that consumes the API and renders the user interface.

/sample-data: Holds mock data used by the backend, simulating a database or external service.

/documentation: (Future) Will contain user guides, technical specifications, and deployment instructions.

/*-integration: (Future) Directories for scripts and templates for integrating with tools like Jira, Smartsheet, etc.

Tech Stack
Backend:

Python 3.9+

FastAPI: For building a high-performance, modern REST API.

Pydantic: For data validation and type enforcement.

Uvicorn: As the ASGI server to run the API.

Frontend:

Node.js & npm

React 18: For building the dynamic user interface.

Vite: As the frontend build tool for a fast development experience.

Tailwind CSS: For utility-first styling.

Chart.js: For data visualizations.

Lucide-React: For icons.

Getting Started: Running the Application
You need to run the backend and frontend servers in separate terminal windows.

1. Backend Setup
First, navigate to the backend directory and set up the Python environment.

# Navigate to the backend directory
cd dashboard/backend

# (Recommended) Create and activate a virtual environment
python -m venv venv
source venv/bin/activate  # On Windows, use `venv\Scripts\activate`

# Install required Python packages
pip install "fastapi[all]" "uvicorn[standard]"

# Run the backend server
python app.py

The API will now be running at http://localhost:8000. You can visit this URL in your browser to see the welcome message.

2. Frontend Setup
Next, set up and run the React frontend in a new terminal window.

# Navigate to the frontend directory
cd dashboard/frontend

# Install Node.js dependencies
npm install

# Run the frontend development server
npm run dev

The React application will now be running, typically at http://localhost:5173. Open this URL in your browser to see and interact with the dashboard.

Next Steps & Future Enhancements
This code provides the core of your application. The next steps to build out your full vision include:

Database Integration: Replace projects.json in the backend with a real database connection (e.g., using PostgreSQL with SQLAlchemy or a NoSQL DB like MongoDB).

Jira/Smartsheet Integration:

In the backend, create new services in /services that use the official APIs for Jira and Smartsheet.

Write scripts to pull data from these services and populate your database.

Create new API endpoints to expose this integrated data.

Authentication: Add user login and role-based access control (e.g., using JWT tokens) to secure the dashboard.

Documentation: Flesh out the user guides and technical specifications in the /documentation directory.

Deployment: Write a deployment guide explaining how to containerize the application with Docker and deploy it to a cloud provider like AWS, Azure, or Google Cloud.