Predicción del Precio de Vehículos mediante Machine Learning
Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar y comparar distintos modelos de Machine Learning para predecir el precio de vehículos a partir de sus características técnicas y comerciales.

El trabajo comprende todas las etapas de un proyecto de Ciencia de Datos, incluyendo el análisis exploratorio de los datos (EDA), la preparación del conjunto de datos, el entrenamiento y evaluación de múltiples modelos de regresión, la optimización de hiperparámetros y el análisis de interpretabilidad mediante SHAP y Permutation Importance.

* Objetivos
Realizar un análisis exploratorio del conjunto de datos.
Identificar patrones y relaciones entre las variables.
Preparar y transformar los datos para el entrenamiento.
Comparar distintos algoritmos de regresión.
Optimizar los modelos con mejor desempeño mediante GridSearchCV.
Interpretar las predicciones utilizando SHAP y Permutation Importance.
Seleccionar el modelo con mejor capacidad predictiva.

 Dataset
El conjunto de datos contiene información sobre vehículos y sus principales características técnicas y comerciales.

Variables incluidas
Car_ID
Brand
Model_Year
Engine_Size
Fuel_Type
Transmission
Mileage
Doors
Owner_Count
Horsepower
Price (Variable objetivo)

* Flujo de trabajo
Comprensión del problema
Análisis exploratorio de datos (EDA)
Limpieza y preparación de datos
Codificación de variables categóricas
Entrenamiento de modelos
Optimización de hiperparámetros
Interpretabilidad de los modelos
Selección del modelo final

* Modelos evaluados

Durante el proyecto se entrenaron y compararon los siguientes modelos:

Regresión Lineal
Lasso Regression
Decision Tree Regressor
Random Forest Regressor
Extra Trees Regressor
Gradient Boosting Regressor
XGBoost Regressor
K-Nearest Neighbors (KNN)

* Resultados
Modelo	MAE	RMSE	R²
Lasso Regression	1467.77	1708.54	0.9651
Gradient Boosting Optimizado	1583.36	1888.17	0.9574

Modelo seleccionado: Lasso Regression.

* Interpretabilidad de los modelos

Con el objetivo de comprender el comportamiento de los modelos y explicar sus predicciones, se aplicaron dos técnicas de interpretabilidad:

Permutation Importance
SHAP (SHapley Additive exPlanations)

Ambas metodologías identificaron consistentemente como variables más influyentes:

Engine_Size
Horsepower
Model_Year
Mileage

Estos resultados coinciden con los hallazgos obtenidos durante el análisis exploratorio de datos.

* Tecnologías utilizadas
Python
Google Colab
Pandas
NumPy
Matplotlib
Seaborn
Scikit-Learn
XGBoost
SHAP

* Estructura del repositorio
vehicle-price-prediction/
│
├── data/
│   └── cars.csv
│
├── notebooks/
│   └── Prediccion_Precio_Vehiculos.ipynb
│
├── images/
│
├── requirements.txt
│
└── README.md

* Cómo ejecutar el proyecto
1. Clonar el repositorio
git clone https://github.com/usuario/vehicle-price-prediction.git
2. Instalar las dependencias
pip install -r requirements.txt
3. Ejecutar el Notebook

Abrir el archivo:

Prediccion_Precio_Vehiculos.ipynb

en Google Colab o Jupyter Notebook.

Autora

Natalia Marcela Alvarez

Proyecto desarrollado como parte de la formación en Ciencia de Datos y Machine Learning.
