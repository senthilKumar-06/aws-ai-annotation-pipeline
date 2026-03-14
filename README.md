# aws-ai-annotation-pipeline
# Automated AI Data Annotation Pipeline

This project demonstrates a scalable cloud architecture for preparing AI training datasets.

Architecture includes:
- Amazon S3 for dataset storage
- AWS Lambda for automation
- Label Studio for annotation workflows
- Roboflow for dataset management and export

Workflow:
Images → S3 → Lambda → Label Studio/ AWS Sagemaker Ground Truth → Roboflow / AWS Sagemaker → ML Training Dataset
