# 🧠 AWS Lambda + Amazon Bedrock Blog Generator

An end-to-end **serverless AI content generation system** that uses **AWS Lambda** and **Amazon Bedrock (LLMs)** to generate high-quality blog posts from user prompts.

---

## 📌 Overview

This project demonstrates how to integrate **Large Language Models (LLMs)** with a **serverless architecture** to build a scalable and cost-efficient blog generation system.

The application sends prompts to Amazon Bedrock (e.g., Meta Llama 3) and returns AI-generated blog content.

---

## 🚀 Features

* ⚡ Serverless execution using AWS Lambda
* 🧠 AI-powered blog generation using Bedrock
* 🔐 Secure access via IAM roles
* 📈 Scalable and cost-efficient architecture
* 🔄 Easily extendable to APIs, UI, or pipelines
* 🧩 Supports multiple foundation models

---

## 🏗️ Architecture

```
User / Event Trigger
        ↓
AWS Lambda Function
        ↓
Amazon Bedrock (LLM)
        ↓
Generated Blog Content
```

---

## 🛠️ Tech Stack

* **AWS Lambda**
* **Amazon Bedrock**
* **Python (boto3)**
* **IAM (Identity & Access Management)**

---

## 📂 Project Structure

```
AWS_Lammda_Bedrock_content-generation/
│── lambda_function.py
│── requirements.txt
│── README.md
```

---

## ⚙️ Setup & Deployment

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ANKUSHSINGH-PAT/AWS_Lammda_Bedrock_content-generation.git
cd AWS_Lammda_Bedrock_content-generation
```

---

### 2️⃣ Install Dependencies

```bash
pip install -r requirements.txt
```

---

### 3️⃣ AWS Configuration

#### ✅ IAM Role Setup

Create an IAM role with the following permissions:

```json
{
  "Effect": "Allow",
  "Action": [
    "bedrock:InvokeModel",
    "bedrock:InvokeModelWithResponseStream"
  ],
  "Resource": "*"
}
```

Attach this role to your Lambda function.

---

#### ✅ Enable Bedrock Model Access

* Go to **Amazon Bedrock Console**
* Navigate to **Model Access**
* Enable:

  * Meta Llama 3 (e.g., `meta.llama3-8b-instruct`)

---

#### ✅ Region

Ensure your setup uses:

```
us-east-1
```

---

### 4️⃣ Deploy Lambda Function

* Runtime: **Python 3.10+**
* Timeout: **30–60 seconds**
* Memory: **512 MB or higher**
* Attach IAM role created above

---

## 💻 Sample Lambda Code

```python
import json
import boto3

def lambda_handler(event, context):
    client = boto3.client("bedrock-runtime", region_name="us-east-1")

    prompt = event.get("prompt", "Write a blog on Artificial Intelligence")

    response = client.invoke_model(
        modelId="meta.llama3-8b-instruct-v1:0",
        body=json.dumps({
            "prompt": f"<s>[INST] {prompt} [/INST]",
            "max_gen_len": 300,
            "temperature": 0.7
        })
    )

    result = response["body"].read().decode("utf-8")

    return {
        "statusCode": 200,
        "body": result
    }
```

---

## 🧪 Testing

You can test the Lambda function using:

### 🔹 Test Event

```json
{
  "prompt": "Write a blog on Machine Learning in Healthcare"
}
```

---

## ⚠️ Common Issues & Solutions

### ❌ AccessDeniedException

* Ensure IAM role has `bedrock:InvokeModel` permission
* Verify Lambda is using correct execution role

---

### ❌ Model Not Found / Deprecated

* Use latest supported model (e.g., Llama 3)
* Check Bedrock model lifecycle

---

### ❌ Lambda Timeout

* Increase timeout to 30+ seconds
* Increase memory to improve performance

---

### ❌ Region Issues

* Ensure Bedrock-supported region (e.g., `us-east-1`)

---

## 🔐 Security Best Practices

* Use **least privilege IAM policies**
* Avoid using `AdministratorAccess`
* Restrict model access to specific ARNs in production

---

## 📈 Performance Optimization

* Increase Lambda memory for better CPU allocation
* Use async architecture for large workloads
* Cache frequent prompts if needed

---

## 🔮 Future Enhancements

* 🌐 API Gateway integration (REST API)
* 🧾 Store generated blogs in S3 / DynamoDB
* 🤖 Multi-model orchestration
* 🔄 Async processing using SQS / Step Functions
* 📊 Monitoring using CloudWatch

---

## 🧠 Learning Outcomes

* Serverless architecture design
* IAM role-based access control
* LLM integration with AWS services
* Handling real-world issues (timeouts, permissions, model lifecycle)

---

## 🤝 Contributing

Contributions are welcome!
Feel free to fork this repository and submit pull requests.

---

## 📜 License

This project is licensed under the MIT License.

---

## 👨‍💻 Author

**Ankush Singh**

* GitHub: https://github.com/ANKUSHSINGH-PAT

---
