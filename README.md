# Plant Leaf Disease Detection Using Machine Learning

## Overview

Plant Leaf Disease Detection is a machine learning-based application that identifies diseases 
in plant leaves from uploaded images. The system helps farmers and agricultural professionals
detect diseases at an early stage and provides appropriate remedies to reduce crop loss.

## Features

* Upload leaf images for disease detection
* Image preprocessing and feature extraction
* Machine Learning/Deep Learning-based disease classification
* Disease information and recommended remedies
* User-friendly web interface
* Fast and accurate predictions

## Technologies Used

* Python
* Flask
* TensorFlow / Keras
* OpenCV
* NumPy
* Pandas
* HTML, CSS, JavaScript
* SQLite (for user authentication)

## Dataset

The model was trained on a plant leaf disease dataset containing healthy and diseased leaf images across multiple plant species.

## Project Structure

```text
Plant-Leaf-Disease-Detection/
│
├── static/
├── templates/
├── model/
├── dataset/
├── app.py
├── requirements.txt
├── README.md
└── database.db
```

## Installation

1. Clone the repository

```bash
git clone https://github.com/tejaswigadhe/Plant-Leaf-Disease-detection.git
```

2. Navigate to the project directory

```bash
cd Plant-Leaf-Disease-detection
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the application

```bash
python app.py
```

5. Open the browser and visit:

```text
http://127.0.0.1:5000
```

## How It Works

1. User uploads a leaf image.
2. The image is preprocessed.
3. The trained model analyzes the image.
4. The system predicts the disease class.
5. Disease details and treatment recommendations are displayed.

## Results

The trained model achieves high accuracy in identifying plant leaf diseases and assists in timely disease management.

## Future Enhancements

* Mobile application support
* Real-time camera detection
* Multi-language support
* Disease severity estimation
* Integration with IoT-based smart farming systems

## Author

Tejaswi Gadhe

## License

This project is intended for educational and research purposes.
