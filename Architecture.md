## Technologies & Frameworks
Usage for this type of system is expected to be relatively low, and fairly seasonal, so if we can implement a serverless architecture it will likely be much less expensive.

Options:
* DB
  * RDS
  * DynamoDB
* Application
  * Python/Django on EC2
  * Serverless on AWS Lambda

## REST API
- Fully restful for data entities
- Also additional transactions (relationships):
  - Guardian to grant approval for Scout (with end date)
  - Unit leader 'signature'
  - Institutional Head 'signature'
  - Audit/Reconcile against the BSA National data
- Reports
  - Get rechartering/registration status, including remaining actions/next steps