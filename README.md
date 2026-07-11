🛠️ Tech Stack & Architecture
Language: Python

Distributed Engine: Apache Spark (PySpark)

Data Manipulation: Spark SQL, Pandas

Visualization: Matplotlib, Seaborn

Environment: Google Colab / Jupyter Notebook (Configured for T4 GPU/Standard Cluster environments)

Spark Distributed Execution Note:
Each preprocessing task (categorical conversion, filtering, handling null values) is distributed automatically by Spark into parallel execution tasks without the need to write complex low-level multithreading logic.
