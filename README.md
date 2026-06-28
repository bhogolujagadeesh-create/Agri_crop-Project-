# Agri_crop-Project-
AgriCrop is a full-stack AI-driven geospatial intelligence network built to mitigate crop yield losses. Utilizing a MobileNet model for disease identification and a regression model for soil moisture prediction via a FastAPI backend and MongoDB, the system enables remote field monitoring to help smallholder farmers take timely.

# AgriCrop

AgriCrop is a full-stack AI-driven geospatial intelligence network built to mitigate crop yield losses in smallholder farms. By leveraging machine learning and real-time geospatial data, the system empowers farmers to detect fungal infections early and manage field conditions proactively.

## Features
* **AI Disease Identification**: Uses a pre-trained MobileNet model to identify crop diseases from uploaded leaf images.
* **Soil Moisture Prediction**: Employs a sequential regression model to forecast soil moisture evaporation levels.
* **Geospatial Intelligence**: Utilizes MongoDB with `2dsphere` indexing to map field coordinates and track regional outbreak trends.
* **Interactive Dashboard**: A web-based interface built with Leaflet.js to visualize active outbreak zones and field data.

## Technology Stack
* **Backend**: Python, FastAPI
* **AI/ML**: TensorFlow, Keras
* **Database**: MongoDB (with Motor for async operations)
* **Frontend**: Leaflet.js
* **Image Processing**: Pillow

## Setup & Installation

### Prerequisites
* Python 3.x
* MongoDB instance with `2dsphere` index support

### Installation
1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd agricrop
   
