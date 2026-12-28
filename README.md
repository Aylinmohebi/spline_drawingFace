# 3D Facial Surface Reconstruction using Cubic Spline Interpolation

## 📌 Overview
This project implements a 3D facial surface reconstruction using **Cubic Spline Interpolation**. The data points are extracted from multiple 2D facial profiles (Front, Three-quarter, Quarter, Profile) and then interpolated to build a smooth 3D surface.

## 🎯 Features
- Cubic Spline interpolation for each facial profile
- Angular interpolation to generate a continuous 3D surface
- 3D visualization using Matplotlib
- Support for multiple viewing angles (Front, Three-quarter, Quarter, Profile)

## 🛠️ Technologies
- Python 3.x
- NumPy
- SciPy (`CubicSpline`)
- Matplotlib (`mplot3d`)

## 📂 Project Structure
- ├── main.py # Main script (data + interpolation + plotting)
- ├── README.md
- └── requirements.txt


## 🚀 Usage
1. Install dependencies:
pip install requirements.txt

2.Run it
python main.py

## 📊 How it Works
Data Extraction: 2D profile points are extracted from images of a face at different angles.

Cubic Spline: Each profile is interpolated using CubicSpline from SciPy.

Angular Interpolation: The profiles are interpolated across angles (0° to 180°) to form a continuous surface.

3D Plot: The resulting surface is plotted using Matplotlib's plot_surface.

## 📈 Output
The script generates a 3D surface plot of the reconstructed face, viewable from different angles.

## 👤 Author
Aylin Mohebi

## 📝 License
This project is for educational purposes.


