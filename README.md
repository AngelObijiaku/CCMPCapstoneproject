# CCMPCapstoneproject
Capstone project for AWS serverless image resizing pipeline
# Serverless Image Resizing Pipeline

This project implements a serverless image processing workflow using:
- S3
- Lambda
- Step Functions
- API Gateway

## How it Works
1. Upload an image to the  original-images-bucket2764 S3 bucket.
2. go to Api gateway and deploy the routes and stage.
3. Execute the state fuction with the code below
4. {
    "bucket": "original-images-bucket2764",    ##bucket name
    "key": "EI.jpg"      ##image key
} .
5. Output image is stored in resized-images-bucket2764.

## Files in This Repository
- `lambda_function.py` — Lambda code
- `state_machine.json` — Step Functions definition
- `README.md` — project documentation
