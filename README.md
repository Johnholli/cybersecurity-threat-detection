# 🛡️ Cybersecurity Threat Detection with Machine Learning

An end-to-end machine learning project that uses AWS services to detect cybersecurity threats in network traffic data. This project demonstrates the complete ML pipeline from data preprocessing to automated model deployment.

## 📋 Project Overview

This project builds a comprehensive cybersecurity threat detection system using machine learning techniques and AWS cloud services. The system analyzes network traffic patterns to identify potentially malicious activities in real-time.

## 🏗️ Project Structure

This project demonstrates building an end-to-end machine learning pipeline for cybersecurity threat detection using Amazon Web Services (AWS). The system processes network traffic data, trains a machine learning model to classify threats, and provides real-time inference capabilities.

### 🔑 Key Components

#### 1. 📊 Data Preprocessing & Feature Engineering
- Load and clean network traffic datasets (UNSW-NB15)
- Engineer meaningful features for threat detection
- Normalize and prepare data for machine learning

#### 2. 🤖 Model Training & Evaluation
- Train XGBoost classifier for binary threat classification
- Evaluate model performance using standard metrics
- Optimize hyperparameters for best results

#### 3. ⚡ Pipeline Automation
- Create automated ML workflows using SageMaker Pipelines
- Implement continuous training triggers with AWS EventBridge
- Set up monitoring and alerting

#### 4. 🚀 Model Deployment & Serving
- Deploy trained model as a real-time SageMaker endpoint
- Create API for live threat detection
- Test inference capabilities with sample data

## ✨ Features

- 🎯 **Real-time threat detection** using machine learning
- 🔄 **Automated data preprocessing** and feature engineering
- ☁️ **Scalable cloud-based training** with Amazon SageMaker
- 🤖 **Automated retraining pipeline** triggered by new data
- 🌐 **RESTful API endpoint** for threat classification
- 📊 **Comprehensive monitoring** and logging

## 🛠️ Technologies Used

- **Python** - Primary programming language
- **XGBoost** - Machine learning algorithm for classification
- **Pandas & NumPy** - Data manipulation and analysis
- **Scikit-learn** - Data preprocessing and evaluation
- **Jupyter Notebooks** - Development environment

## 📥 Installation and Setup

### 1. 📂 Clone the Repository
```bash
git clone https://github.com/Johnholli/cybersecurity-threat-detection.git
cd cybersecurity-threat-detection
```

### 2. 📦 Install Dependencies
```bash
pip install -r requirements.txt
```

### 3. ⚙️ AWS Configuration
- Ensure you have an AWS account with appropriate permissions
- Configure AWS CLI or use AWS Console for resource creation
- Review the cost implications before starting

### 4. 📖 Follow Step-by-Step Guides
The project is organized into sequential steps. Each step builds upon the previous one:
1. Start with data preprocessing
2. Proceed to model training
3. Implement pipeline automation
4. Deploy and test the model

**⚠️ Important:** Complete each step thoroughly before moving to the next, as later steps depend on resources created in earlier steps.

## 🚀 Getting Started

### 📋 Prerequisites

- AWS Account with appropriate permissions
- Basic knowledge of Python, machine learning, and AWS services
- Familiarity with Jupyter notebooks

### 📘 Step-by-Step Implementation

#### 🔧 Step 1: Data Preprocessing and Feature Engineering

**🎯 Objective:** Prepare network traffic data for machine learning model training.

**📝 Key Activities:**
- Create IAM Role for SageMaker with necessary permissions
- Set up Amazon SageMaker Notebook Instance
- Download UNSW-NB15 dataset and upload to S3
- Load and explore the dataset
- Perform data cleaning and feature engineering
- Apply one-hot encoding and normalization
- Save preprocessed data to S3

**🔍 Features Created:**
- `byte_ratio`: Source bytes / (Destination bytes + 1)
- `is_common_port`: Binary flag for common ports (80, 443, 22)
- `flow_intensity`: Packet rate calculation

#### 🎯 Step 2: Model Training and Testing

**🎯 Objective:** Train an XGBoost model to classify network activities as normal or malicious.

**📝 Key Activities:**
- Load preprocessed data from S3
- Split data into training and testing sets (80/20 split)
- Convert data to LIBSVM format for SageMaker
- Configure XGBoost hyperparameters
- Train model using SageMaker's built-in XGBoost
- Evaluate model performance with accuracy and classification metrics

**⚙️ XGBoost Configuration:**
- Objective: `binary:logistic`
- Number of rounds: `100`
- Max depth: `5`
- Learning rate (eta): `0.2`
- Gamma: `4`
- Min child weight: `6`
- Subsample: `0.8`

#### ⚡ Step 3: Pipeline Automation

**🎯 Objective:** Create automated ML workflows for continuous model improvement.

**📝 Key Activities:**
- Define SageMaker Pipeline workflow
- Create pipeline with data processing, training, and evaluation steps
- Set up automated retraining triggers using AWS EventBridge
- Configure Lambda functions for pipeline orchestration
- Test automation with sample data uploads

**🔄 Pipeline Components:**
- Data Processing Step
- Training Step with XGBoost
- Model Evaluation Step
- Conditional Deployment Step

#### 🚀 Step 4: Model Deployment and Serving

**🎯 Objective:** Deploy the trained model as a real-time API endpoint for threat detection.

**📝 Key Activities:**
- Register the trained model in SageMaker Model Registry
- Create endpoint configuration with ml.m5.large instance
- Deploy model as a SageMaker real-time endpoint
- Test endpoint with sample network traffic data
- Implement prediction interpretation logic

**🌐 Deployment Features:**
- Real-time inference capability
- Scalable endpoint configuration
- CSV input format support
- Binary classification output (THREAT/SAFE)

### ☁️ AWS Services Used

- **Amazon SageMaker**: ML model training, deployment, and pipeline orchestration
- **Amazon S3**: Data storage and model artifacts
- **AWS Lambda**: Serverless automation triggers
- **Amazon EventBridge**: Event-driven pipeline automation
- **AWS IAM**: Security and access management
- **Amazon CloudWatch**: Monitoring and logging

### 📈 Key Results

- 🎯 **Model Performance**: High accuracy in classifying network threats vs. normal traffic
- 🤖 **Automated Pipeline**: Continuous training and deployment workflow
- ⚡ **Real-time Inference**: Sub-second response times for threat detection
- 📈 **Scalable Architecture**: Cloud-native design supporting production workloads

### 📊 Dataset Information

The project uses the **UNSW-NB15 dataset**, which contains:
- Network traffic features from normal and malicious activities
- Binary classification labels (0=normal, 1=malicious)
- Comprehensive feature set including protocol information, byte counts, packet statistics
- Real-world network attack scenarios

### 💰 Cost Considerations

This project uses several AWS services that incur costs:
- SageMaker notebook instances and training jobs
- S3 storage for data and models
- SageMaker endpoints for real-time inference
- Lambda function executions

**💵 Estimated costs for a complete project run:** $10-25 USD (depending on training time and endpoint usage).

## Clean-up Instructions

**Important:** To avoid ongoing charges, follow these steps after completing the project:

### SageMaker Resources
1. **Delete Endpoints**: Go to SageMaker Console → Inference → Endpoints
   - Delete `cybersecurity-threat-endpoint`
   - Delete associated endpoint configurations

2. **Delete Models**: Go to Models section
   - Delete `cybersecurity-threat-xgboost` model

3. **💻 Stop Notebook Instance**: Go to Notebook → Notebook Instances
   - Stop and delete `cybersecurity-notebook`

### 📁 Storage and Data
4. **🗄️ Delete S3 Bucket**: 
   - Empty bucket `cybersecurity-ml-data1`
   - Delete the bucket entirely

### Automation Resources
5. ** Delete Lambda Function**: 
   - Remove `trigger-cybersecurity-pipeline` function

6. ** Delete EventBridge Rule**:
   - Remove `cybersecurity-data-trigger` rule

### IAM Cleanup
7. **Delete IAM Roles**:
   - Remove `SageMakerCybersecurityRole`
   - Remove any Lambda execution roles created

### Monitoring
8. **Delete CloudWatch Logs**:
   - Remove log groups starting with `/aws/sagemaker/`

## Learning Outcomes

By completing this project, you will gain hands-on experience with:

- **End-to-end ML pipeline development** in the cloud
- **Feature engineering** for cybersecurity applications  
- **Automated model training and deployment** workflows
- **Real-time inference** system design
- **AWS cloud services** integration and management
- **Production ML system** architecture patterns

