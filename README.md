# Flight Analysis Web App

This project is a web application built with Streamlit and YOLO. It analyzes flight and projectile videos. Users upload videos and the AI model tracks objects to analyze their trajectories. The results are securely stored in Firebase Firestore and Cloud Storage.

## Features

* **Video Object Tracking:** The app uses a custom YOLO model named `250921_best.pt` to detect and track targets in the uploaded videos automatically.
* **Data Visualization:** It displays flight trajectories and analysis data using interactive Plotly charts.
* **Cloud Integration:** The application uploads processed videos and HTML reports to Firebase Cloud Storage. It also saves the analysis history and metadata to Firestore so you can retrieve them later.
* **Easy Deployment:** The repository includes configuration files for seamless deployment on platforms like Railway or Streamlit Cloud.

## Tech Stack

* **Frontend and Backend:** Streamlit
* **AI and Computer Vision:** Ultralytics YOLO and OpenCV
* **Database and Storage:** Firebase Firestore and Cloud Storage
* **Data Visualization:** Plotly and Matplotlib
* **Infrastructure:** Docker and Railway

## Prerequisites

You need a Firebase service account key and a Storage Bucket setup to run this application.

1. Create a project in the Firebase Console.
2. Enable Firestore Database and Cloud Storage.
3. Go to Project Settings and generate a new private key to download the JSON file.
4. Keep this file secure. Do not upload it to GitHub. Use environment variables to link it to your application.

## Getting Started

### Method 1: Using Docker

We strongly recommend using Docker to prevent system library conflicts.

```bash
# Clone the repository
git clone [https://github.com/yourusername/yourrepository.git](https://github.com/yourusername/yourrepository.git)
cd yourrepository

# Build the Docker image
docker build -t flight-app .

# Run the container and map port 8501
docker run -p 8501:8501 flight-app