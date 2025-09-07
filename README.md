# Cybersecurity Threat Detection System with Amazon SageMaker ⚡

This project builds and deploys a **Cybersecurity Threat Detection System** using Amazon SageMaker to identify anomalous network activity that may indicate cyberattacks such as DDoS attacks, unauthorized access, or phishing attempts.

## Overview of Project ☁️

Build a machine learning pipeline that automates the detection of cybersecurity threats using network traffic data. The system processes raw network logs, trains an XGBoost model for threat classification, and deploys it for real-time inference.

## Architecture 🏗️
```
Raw Network Logs → S3 → Lambda (Preprocessing) → SageMaker (Training) → Model Endpoint → Real-time Threat Detection
```

## Key Components

### Data Ingestion & Preprocessing
- Raw network traffic logs are collected and stored in S3
- AWS Lambda performs data transformation and feature engineering
- Structured datasets are created for model training

### Model Training & Evaluation
- XGBoost algorithm classifies network activity as normal or malicious
- SageMaker handles distributed training and hyperparameter tuning
- Model performance is evaluated using security-specific metrics

### Deployment & Inference
- Trained models are deployed as SageMaker endpoints
- Real-time threat detection with low-latency inference
- CloudWatch monitoring for model performance

### Pipeline Automation
- End-to-end SageMaker Pipelines automate the entire ML workflow
- Automated retraining based on new threat patterns
- CI/CD integration for model updates

## Services Used 🛠

- **Amazon SageMaker**: Machine learning model training, deployment, and serving [ML Platform]
- **Amazon S3**: Storage for network logs, preprocessed data, and model artifacts [Storage]  
- **AWS Lambda**: Automated data preprocessing and feature extraction [Compute]
- **Amazon CloudWatch**: Model performance monitoring and threat logging [Monitoring]
- **AWS IAM**: Permissions and security policy management [Security]

## Prerequisites 📋

- AWS account with SageMaker access
- Python 3.9+
- AWS CLI configured with appropriate permissions
- Basic understanding of machine learning and cybersecurity concepts

## Setup Instructions

### 1. Clone the Repository
```bash
git clone https://github.com/Johnholli/cybersecurity-threat-detection.git
cd cybersecurity-threat-detection
```

### 2. Create Virtual Environment
```bash
python3 -m venv sagemaker_env
source sagemaker_env/bin/activate  # On Windows: sagemaker_env\Scripts\activate
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Configure AWS Credentials
```bash
aws configure
# Enter your AWS Access Key ID, Secret Access Key, Region, and output format
```

### 5. Create S3 Buckets
```bash
# Create bucket for data storage
aws s3 mb s3://cybersecurity-threat-data-$(date +%s)

# Create bucket for model artifacts
aws s3 mb s3://cybersecurity-models-$(date +%s)
```

### 6. Set Up IAM Roles
```bash
# Create SageMaker execution role (via AWS CLI or Console)
aws iam create-role --role-name SageMakerCyberSecurityRole --assume-role-policy-document file://trust-policy.json
aws iam attach-role-policy --role-name SageMakerCyberSecurityRole --policy-arn arn:aws:iam::aws:policy/AmazonSageMakerFullAccess
```

## Project Structure 📁
```
cybersecurity-threat-detection/
├── data/
│   ├── raw/                    # Raw network traffic logs
│   └── processed/              # Preprocessed datasets
├── notebooks/
│   ├── data_preprocessing.ipynb
│   ├── model_training.ipynb
│   └── inference_testing.ipynb
├── src/
│   ├── preprocessing/
│   │   ├── feature_engineering.py
│   │   └── data_cleaning.py
│   ├── training/
│   │   ├── train.py
│   │   └── evaluate.py
│   └── inference/
│       └── predict.py
├── lambda/
│   └── data_processor.py       # Lambda function code
├── pipelines/
│   └── threat_detection_pipeline.py
├── requirements.txt
├── README.md
└── .gitignore
```

## Step-by-Step Implementation

### Step 1: Data Preprocessing and Feature Engineering
```python
# Features extracted from network traffic:
- Source/Destination IP addresses
- Protocol types (TCP, UDP, ICMP)
- Packet sizes and frequencies
- Connection duration
- Port numbers
- Anomalous patterns in traffic flow
```

### Step 2: Model Training with XGBoost
```bash
# Train the threat detection model
python src/training/train.py --data-path s3://your-bucket/processed-data/
```

### Step 3: Model Deployment
```bash
# Deploy model to SageMaker endpoint
python src/inference/deploy_model.py --model-name cybersecurity-xgboost
```

### Step 4: Automated Pipeline Setup
```bash
# Create SageMaker Pipeline
python pipelines/threat_detection_pipeline.py
```

## Model Performance Metrics 📊

- **Precision**: Minimizes false positive threat alerts
- **Recall**: Maximizes detection of actual threats
- **F1-Score**: Balanced performance metric
- **AUC-ROC**: Model's ability to distinguish threats vs normal traffic
- **False Positive Rate**: Critical for production cybersecurity systems

## Real-time Threat Detection

### Inference Example
```python
import boto3
import json

# Initialize SageMaker runtime client
runtime = boto3.client('sagemaker-runtime')

# Sample network traffic data
network_data = {
    'src_ip': '192.168.1.100',
    'dst_ip': '10.0.0.50',
    'protocol': 'TCP',
    'packet_size': 1024,
    'connection_duration': 30
}

# Get prediction
response = runtime.invoke_endpoint(
    EndpointName='cybersecurity-endpoint',
    ContentType='application/json',
    Body=json.dumps(network_data)
)

threat_prediction = json.loads(response['Body'].read().decode())
```

## Monitoring and Alerts 📈

- CloudWatch dashboards for model performance
- Real-time threat detection alerts
- Model drift monitoring
- Automated retraining triggers
- Security incident logging

## Cost Considerations 💰

- **SageMaker Training**: ~$0.50-2.00 per training job
- **SageMaker Endpoints**: ~$0.048 per hour (ml.t2.medium)
- **S3 Storage**: ~$0.023 per GB
- **Lambda**: First 1M requests free
- **CloudWatch**: ~$0.50 per million log events

**Estimated Project Cost**: $1-2 for learning/testing

## Security Best Practices 🔒

- Use IAM roles with least-privilege access
- Encrypt data at rest and in transit
- Enable VPC endpoints for secure communication
- Regular model retraining with new threat intelligence
- Audit logs for compliance requirements

## Troubleshooting 🔧

### Common Issues:

1. **Insufficient IAM Permissions**
   - Verify SageMaker execution role has required policies
   - Check S3 bucket permissions

2. **Training Job Failures**
   - Validate data format and schema
   - Check CloudWatch logs for detailed errors

3. **Endpoint Deployment Issues**
   - Ensure model artifacts are properly stored in S3
   - Verify endpoint configuration parameters

### Debug Commands:
```bash
# Check SageMaker training jobs
aws sagemaker list-training-jobs

# View CloudWatch logs
aws logs describe-log-groups --log-group-name-prefix /aws/sagemaker

# Test endpoint
aws sagemaker-runtime invoke-endpoint --endpoint-name your-endpoint --body file://test-data.json output.json
```

## Advanced Features

- **Multi-class Threat Classification**: DDoS, Malware, Intrusion attempts
- **Anomaly Detection**: Unsupervised learning for zero-day threats  
- **Real-time Streaming**: Integration with Kinesis for live traffic analysis
- **Threat Intelligence Integration**: External threat feeds for model updates
- **Automated Response**: Lambda-triggered security actions

## Cleanup Instructions 🧹

```bash
# Delete SageMaker endpoints
aws sagemaker delete-endpoint --endpoint-name cybersecurity-endpoint

# Delete S3 buckets
aws s3 rb s3://your-cybersecurity-bucket --force

# Delete IAM roles
aws iam delete-role --role-name SageMakerCyberSecurityRole

# Delete CloudWatch log groups
aws logs delete-log-group --log-group-name /aws/sagemaker/TrainingJobs
```

## Contributing 🤝

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/threat-detection-improvement`)
3. Commit your changes (`git commit -am 'Add new threat detection feature'`)
4. Push to the branch (`git push origin feature/threat-detection-improvement`)
5. Create a Pull Request

---

**Author**: John Holly  
**Date**: September 2025  
**Version**: 1.0  
**Estimated Time**: 2-3 hours  
**Estimated Cost**: $1-2

**Note**: This system provides near real-time threat detection optimized for learning and cost-effectiveness. For production environments, consider additional security hardening and compliance requirements.