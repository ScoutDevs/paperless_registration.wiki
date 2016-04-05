## Technologies & Frameworks
Usage for this type of system is expected to be relatively low, and fairly seasonal, so implementing a serverless architecture will result in a much less expensive solution.

After some initial testing, going serverless on AWS appears to be feasible, using DynamoDB, API Gateway, Lambda (using Python), and an S3 static web site.

## REST API
- Fully restful for data entities
- Also additional transactions (relationships):
  - Guardian to grant approval for Scout (with end date)
  - Unit leader 'signature'
  - Institutional Head 'signature'
  - Audit/Reconcile against the BSA National data
- Reports
  - Get rechartering/registration status, including remaining actions/next steps