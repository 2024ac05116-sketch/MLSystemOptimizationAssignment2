# Distributed Hybrid K-Means|| and Random Forest System Using Apache Spark

## ML System Optimization Assignment – Group 29

---

## Overview

This project implements a distributed hybrid machine learning system combining K-Means|| clustering and Random Forest regression using Apache Spark. The system improves computational efficiency, scalability, and performance when processing large-scale medical datasets.

The hybrid approach first partitions the dataset using distributed K-Means|| clustering, followed by training cluster-specific Random Forest models in parallel. This enables scalable machine learning and faster training time compared to sequential execution.

The system was evaluated using the CMS Medicare Part D Prescribers dataset and achieved significant performance improvement over sequential machine learning implementation.

---

## Key Features

- Distributed K-Means|| clustering using Spark
- Parallel Random Forest training across clusters
- Hybrid clustering-classification architecture
- Distributed execution using Apache Spark
- Performance comparison with sequential implementation
- Scalability and efficiency analysis

---

## Performance Results

### Overall Execution Time

| Implementation | Execution Time |
|----------------|----------------|
| Sequential | 278.89 seconds |
| Spark Distributed | 114.31 seconds |
| Speedup | 2.44× |
| Time Reduction | 59% |

### Stage-wise Performance

| Stage | Sequential | Spark | Speedup |
|------|------------|--------|----------|
| K-Means | 7.00 s | 11.53 s | 0.61× |
| Random Forest | 267.58 s | 83.63 s | 3.20× |
| Total | 278.89 s | 114.31 s | 2.44× |

Parallel Efficiency: 24.40% using 8 CPU cores.

---

## System Architecture

Medical Dataset  
↓  
Data Loading and Preprocessing  
↓  
Distributed K-Means|| Clustering  
↓  
Cluster-based Partitioning  
↓  
Parallel Random Forest Training  
↓  
Prediction and Evaluation  

---

## Technology Stack

Languages  
Python 3.8+

Frameworks  
Apache Spark 3.4+  
PySpark  
Scikit-learn  

Libraries  
Pandas  
NumPy  
Spark MLlib  
Matplotlib  

Platform  
Apple Silicon M2  
Local Spark execution mode  

---

## Dataset

CMS Medicare Part D Prescribers Dataset

Target variable:  
Tot_Drug_Cst (Total Drug Cost)

Dataset characteristics:

- Large-scale medical dataset
- Millions of records
- High-dimensional structured data

---

## Project Structure

MLSystemOptimizationAssignment2/

- medicare_hybrid_kmeans_rf_optimized_complete.ipynb  
- README.md  
- technical_report.docx  
- requirements.txt  

---

## Installation

Install dependencies:

pip install pyspark pandas numpy scikit-learn matplotlib

Verify Spark installation:

python -c "import pyspark; print(pyspark.__version__)"

---

## Running the Project

Run Jupyter Notebook:

jupyter notebook medicare_hybrid_kmeans_rf_optimized_complete.ipynb

Or run Python script:

python hybrid_kmeans_rf.py

---

## System Configuration

Hardware

CPU cores: 8  
Executor memory: 6GB  
Driver memory: 4GB  

Software

Apache Spark: 3.4+  
Python: 3.8+  

Algorithm Parameters

Clusters: 5  
Random Forest trees per cluster: 50  
Max depth: 15  
Min samples split: 100  

---

## When to Use This System

Recommended for:

- Large datasets (>2M rows)
- Distributed ML workloads
- Parallel model training
- Production-scale ML systems

Not recommended for:

- Small datasets (<1M rows)
- Simple ML workflows
- Single-core environments

---

## Limitations

- Spark overhead in local mode
- JVM optimization limitations on ARM architecture
- Serialization and communication overhead
- Accuracy gap between Spark and sequential implementation

---

## Contributors

| Name | BITS ID | Contribution |
|------|---------|--------------|
| Chinmayanand Mishra | 2024AC05116 | System design, implementation, documentation |
| Jagadish Bimidi | 2024AD05438 | Dataset research and validation |
| Sushmitha R | 2024AD05301 | Code implementation |
| J Kanaka Nayana | 2024AC05998 | Testing and validation |
| D Sundararajan | 2024AC05648 | Parallelization implementation and code review |

---

## Repository

https://github.com/2024ac05116-sketch/MLSystemOptimizationAssignment2

---

## License

Academic Use Only
