# Stack Map

For each service, write about three sentences in your own words:
1. What problem does it solve in this project?
2. What does it cost, or what free tier/limits apply?
3. What is one alternative?

| **Service**           | **What problem does it solve?** | **Cost / limits** | **Alternative** |
| --------------------- | ------------------------------- | ----------------- | --------------- |
| AWS Lambda            | Runs Python code without needing to manage a server. It will execute the UGC-Radar backend functions. | Pay per request and execution time. Has a limited free tier. | Amazon EC2 |
| API Gateway           | Creates an HTTP endpoint that allows users or applications to communicate with Lambda. | Charges based on API requests. Has a limited free tier. | Application Load Balancer |
| IAM                   | Controls permissions and access to AWS services and resources. Helps protect the project. | No additional charge for IAM. | AWS IAM Identity Center |
| CloudWatch Logs       | Stores Lambda execution logs so errors and application activity can be monitored. | Charges may apply for log ingestion and storage. | Amazon S3 |
| Amazon RDS PostgreSQL | Stores UGC-Radar information in a managed PostgreSQL database. | Charges for database instance hours, storage, and applicable backups. | Neon PostgreSQL |

## Notes
Do not paste descriptions you do not understand. Explain each service in your own words.
