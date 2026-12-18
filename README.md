# Cloud Fun Facts Generator
<h3>Services used:</h3>
<ul>
  <li><b>AWS Lambda</b>: Serverless backend to generate cloud fun facts.</li>
  <li><b>Amazon API Gateway</b>: Exposes the Lambda as a REST API endpoint.</li>
  <li><b>Amazon DynamoDB</b>: Database for storing facts.</li>
  <li><b>Amazon Bedrock</b>: Generative AI to make facts witty.</li>
  <li><b>AWS Amplify</b>: Hosting service for the React frontend.</li>
  <li><b>AWS IAM</b>: Identity and Access Management for secure permissions.</li>
</ul>

<h3>Architectural Diagram</h3>
<img width="820" height="470" alt="Screenshot 2026-12-17 at 9 22 25 PM" src="https://github.com/user-attachments/assets/4fbb89d5-bf3b-4af4-a776-261a4354d44e" />

<h3>Final Result</h3>
<img width="1020" height="518" alt="cloudfunfacts_finalresult" src="https://github.com/user-attachments/assets/807b62ce-fa4d-47cf-a025-7aa96bf53e80" />

<h4>1. Deploy Backend with AWS Lambda + API Gateway</h4>
<ul>
  <li><b>AWS Lambda</b>: Create a serverless function to handle the application's backend logic.</li>
  <li><b>Amazon API Gateway</b>: Create an API endpoint that allows the frontend to communicate with the Lambda function.</li>
  <li><b>Result</b>: Database for storing facts.</li>
</ul>
<h4>2. Enhance with DynamoDB (Store Facts in a Table)</h4>
<ul>
  <li><b>Amazon DynamoDB</b>: Create a NoSQL database to store interesting facts.</li>
  <li>Store facts in a DynamoDB table.</li>
  <li>Update the Lambda function to retrieve facts from the database.</li>
  <li><b>Result</b>: cts are stored and can be retrieved whenever users request them.</li>
</ul>

