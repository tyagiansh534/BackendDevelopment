# Assignment 3: Presentation on Cloud Architecture (Serverless FaaS)

**Course:** Backend Development (CSFS3008) — Unit 5  
**Topic:** AWS Lambda vs Google Cloud Run Functions  
**Author:** Ansh Tyagi  
**SAP ID:** 590014867  

---

## 1. Overview
Comparative analysis and presentation covering **Function-as-a-Service (FaaS)** architectures:
- **Presentation Slides**: [`AWS vs Cloud Run Functions_final.pdf`](AWS%20vs%20Cloud%20Run%20Functions_final.pdf)
- **Presenter Notes**: [`Presenter_Notes.pdf`](Presenter_Notes.pdf)

---

## 2. Key Comparison Points
| Feature | AWS Lambda | Google Cloud Run Functions |
| :--- | :--- | :--- |
| **Execution Model** | Event-driven microVMs (Firecracker) | Container-based (Knative / Cloud Run) |
| **Concurrency** | 1 request per execution environment | Up to 1,000 concurrent requests per instance |
| **Custom Runtimes** | Container images (up to 10 GB) or Lambda Layers | Native OCI containers & standard HTTP servers |
| **Cold Start** | Low for Node/Python; SnapStart for Java | Fast scaling; min-instances configurable |

---

## 3. Reference Serverless Handler Code

### AWS Lambda Handler (`lambda_function.py`)
```python
import json

def lambda_handler(event, context):
    """AWS Lambda HTTP API Gateway event handler."""
    name = event.get("queryStringParameters", {}).get("name", "Student")
    return {
        "statusCode": 200,
        "headers": {"Content-Type": "application/json"},
        "body": json.dumps({
            "platform": "AWS Lambda",
            "message": f"Hello, {name}!",
            "sap_id": "590014867"
        })
    }
```

### Google Cloud Run Function (`main.py`)
```python
import functions_framework
from flask import jsonify

@functions_framework.http
def hello_cloud_run(request):
    """Google Cloud Run Functions HTTP handler."""
    name = request.args.get("name", "Student")
    return jsonify({
        "platform": "Google Cloud Run Functions",
        "message": f"Hello, {name}!",
        "sap_id": "590014867"
    }), 200
```
