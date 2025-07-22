# PokeHub Architectural Design

This document outlines the infrastructure and workflow of the PokeHub application.

## Infrastructure Diagram

```mermaid
graph TD
    frontend["Frontend (React.js)"] --> backend["Backend (Python Container)"]
    backend --> db["Postgres Database"]
    e_api["External Pokemon API"] --> backend
    dataset["Pokemon Dataset"] --> training["Training Pipeline"]
    training --> model["Saved Model (.h5)"]
    model -..-> backend
```

## Application Overview

### Dataset

1. Curate the Pokémon dataset and card images for model training.
2. Use a convolutional neural network (CNN) to train the model for card image recognition and text extraction, cross-referencing images with dataset entries.
3. After training for several epochs, save the results as a `.h5` model file. This file will be used by the backend for card prediction.

### Backend (Python)

1. Build an API container to handle multiple functions.
2. The API uses the `.h5` model file to analyze and identify uploaded images.
3. The API interacts with the PostgreSQL database for dataset queries and user authentication.

### Frontend (React.js)

1. Login portal for user authentication.
2. Profile management (Pokedex).
3. Image upload feature for card identification.