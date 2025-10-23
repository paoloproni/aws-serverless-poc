# AWS Serverless PoC – Python Lambda with S3 Integration

This proof-of-concept demonstrates a minimal serverless architecture on **AWS** using **Python** and **boto3**.

---

## 🧭 Architecture

```mermaid
flowchart LR
    subgraph CLIENT [Client]
        U[User / API Test]
    end

    subgraph AWS [AWS Cloud]
        APIG[API Gateway]
        L["Lambda (Python)"]
        S3["S3 Bucket"]
        STS["STS Identity"]
        CW["CloudWatch Logs"]
    end

    U --> APIG --> L
    L -->|List Buckets| S3
    L -->|Get Identity| STS
    L --> CW
```

---

## How to test (Invoke URL)

`GET https://ss7ran9mae.execute-api.eu-south-1.amazonaws.com/default/poc-lambda`

```bash
curl -s https://ss7ran9mae.execute-api.eu-south-1.amazonaws.com/default/poc-lambda | python -m json.tool
```

### Sample Output

```json
{
  "ok": true,
  "identity": {
    "UserId": "AROAU6GDW5HKR77PJEV7C:poc-lambda",
    "Account": "***",
    "Arn": "arn:aws:sts::339712862677:assumed-role/poc-lambda-role-e01k02ul/poc-lambda",
    "ResponseMetadata": {
      "HTTPStatusCode": 200
    }
  },
  "buckets": [
    "kb-contoterzi",
    "kb-contoterzi-milan"
  ]
}
```

---

## Notes

- **Region:** eu-south-1  
- **Permissions:** `AWSLambdaBasicExecutionRole` + `AmazonS3ReadOnlyAccess`  
- **Logging:** CloudWatch Logs enabled  
- **Architecture:** HTTP API → Lambda (Python) → S3 + STS  
- **Cost:** negligible (free-tier resources)

---

**dott. Paolo Proni**  
Senior Cloud Architect – AWS / Serverless / Python
