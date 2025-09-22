**E-Pilot: A System to Predict Hard Landing During the Approach Phase of Commercial Flights**



**Abstract**



More than half of all commercial aircraft operation accidents could have been prevented by executing a go-around. Making timely decisions to execute a go-around manoeuvre can potentially reduce the overall aviation accident rate.

This project presents a cockpit-deployable machine learning system to support flight crew go-around decision-making based on the prediction of a hard landing event. A hybrid approach is used that models temporal dependencies of aircraft variables as inputs to a neural network.

Using a large dataset of 58,177 commercial flights, the system achieves:

•	Average Sensitivity: 85%

•	Average Specificity: 74% at the go-around decision point

E-Pilot demonstrates a recommendation system that outperforms traditional methods and can be deployed directly in cockpits to enhance aviation safety.

--------------------------------------------------------------------------------------------------------



**Introduction**

Welcome to the forefront of aviation safety with E-Pilot, an innovative system designed to predict hard landings during the critical approach phase of commercial flights. By integrating advanced algorithms with real-time data analysis, E-Pilot empowers pilots with predictive insights to anticipate and mitigate potential hard landing scenarios.

Between 2008 and 2017, nearly half of all fatal commercial jet accidents occurred during final approach and landing. A large proportion involved runway excursions linked to unstable approaches. Studies show that 83% of runway excursion accidents could have been avoided with timely go-around decisions.

E-Pilot addresses this challenge by:

•	Providing real-time predictive recommendations

•	Assisting pilots and air traffic controllers with decision-making

•	Potentially reducing overall accident rates in the aviation industry

--------------------------------------------------------------------------------------------------------

**Problem Statement**



The aviation industry faces a persistent challenge in reducing accidents caused by hard landings.

•	Many of these accidents could be prevented by timely go-around decisions.

•	Current tools available to flight crews are not effective in predicting hard landing events.

•	Traditional approaches fail to account for the temporal dependencies in aircraft parameters, limiting accuracy.

There is a strong need for a cockpit-deployable system that can:

•	Reliably predict hard landings in real time

•	Model and interpret temporal dependencies of pilot, actuator, and physical aircraft variables

•	Provide accurate and actionable recommendations to flight crews

--------------------------------------------------------------------------------------------------------

**Features**



•	GUI built with Tkinter for dataset upload and algorithm execution.

•	Preprocessing with feature scaling, normalization, and train/test splits.

•	Implements multiple algorithms:

o	Logistic Regression

o	Support Vector Machine (SVM)

o	Hybrid Deep Learning with LSTM:

	AP2TD (Physical Features)

	AP2DH (Actuator Features)

	DH2TD (Pilot Features)

•	Performance metrics:

o	Sensitivity (recall)

o	Specificity

o	Comparative performance graphs

•	Visualization of datasets and algorithm results using Matplotlib.

--------------------------------------------------------------------------------------------------------

**Tech Stack**

•	Language: Python 3.7

•	Libraries \& Frameworks:

o	Tkinter

o	Pandas

o	NumPy

o	Scikit-learn

o	TensorFlow / Keras

o	Matplotlib

--------------------------------------------------------------------------------------------------------



**Dataset**



•	Pilot Dataset – control inputs such as sidestick pitch/roll and throttle levers.

•	Actuator Dataset – actuator positions (flaps, ailerons, elevators, etc.).

•	Physical Dataset – aircraft physical parameters with labeled outcomes (Hard Landing / Not Hard Landing).

•	Dataset size: ~660 records with 28 features (4 pilot, 8 actuator, 16 physical).

Note: Dataset is not included in this repository. Please ensure Pilot.csv, Actuators.csv, and Physical.csv are placed inside the Dataset/ folder before running the project.

--------------------------------------------------------------------------------------------------------

**How to Run**



Prerequisites

•	Python 3.7

•	Install required packages:

•	pip install -r requirements.txt

Steps

1\.	Clone the repository:

2\.	git clone https://github.com/your-username/E-Pilot.git

3\.	cd E-Pilot

4\.	Place dataset files (Pilot.csv, Actuators.csv, Physical.csv) into the Dataset/ folder.

5\.	Run the application:

6\.	python main.py

7\.	Use the GUI to:

o	Upload dataset

o	Preprocess data

o	Run algorithms (SVM, Logistic Regression, AP2TD, AP2DH, DH2TD)

o	View performance metrics and comparison graphs

--------------------------------------------------------------------------------------------------------



**Results**

\## 📈 Results  



| Model                         | Sensitivity | Specificity |

|----------------------        |-------------|-------------|

| SVM                            | 0.90        | 0.76        |

| Logistic Regression   | 0.59        | 0.59        |

| AP2TD (Physical)       | 0.94        | 0.98        |

| AP2DH (Actuator)     | 0.99        | 0.98        |

| DH2TD (Pilot)            | 0.94        | 0.93        |

| Hybrid LSTM             | 0.96        | 0.96        |



Comparative analysis shows LSTM-based deep learning models outperform classical ML methods, making the system highly suitable for deployment in real-time aviation scenarios.

--------------------------------------------------------------------------------------------------------

**## 🖼️ Screenshots**  



\### GUI Overview  

!\[GUI Screenshot](images/gui.png)  



\### Algorithms Performance  

!\[Performance Graph](images/performance.png)  



\### Comparative Analysis  

!\[Comparison](images/comparison.png)  



--------------------------------------------------------------------------------------------------------

**Future Scope**



•	Integration with real-time flight data streams.

•	Expansion of dataset size for improved generalization.

•	Exploring ensemble and hybrid models for better performance.

•	Deployment as a web-based aviation analytics tool.

-------------------------------------------------------------------------------------------------------- 



**Author**

Komaravolu Naga Lalitha Sri

📧 nagalalithakomaravolu96@gmail.com



