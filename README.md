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

<h3>Step-by-Step Explanation of the Project</h3>
<p><b>Note:</b>Have already attached a screenshots of the process steps in a photos folder.</p>

<h4>1. Deploy Backend with AWS Lambda + API Gateway</h4>
<ul>
  <li><b>AWS Lambda</b>: Create a serverless function to handle the application's backend logic.</li>
  <li><b>Amazon API Gateway</b>: Create an API endpoint that allows the frontend to communicate with the Lambda function.</li>
  <li><b>Result</b>: The backend can receive requests and return facts without managing a server.</li>
</ul>
<h4>2. Enhance with DynamoDB (Store Facts in a Table)</h4>
<ul>
  <li><b>Amazon DynamoDB</b>: Create a NoSQL database to store interesting facts.</li>
  <li>Store facts in a DynamoDB table.</li>
  <li>Update the Lambda function to retrieve facts from the database.</li>
  <li><b>Result</b>: Facts are stored and can be retrieved whenever users request them.</li>
</ul>
<h4>3. Integrate Amazon Bedrock (GenAI) to Make Facts Witty</h4>
<ul>
  <li><b>Amazon Bedrock</b>: Connect a Generative AI model to the backend.</li>
  <li>Send retrieved facts to the AI model.</li>
  <li>Ask the model to rewrite the facts in a funny, creative, or witty way.</li>
  <li><b>Result</b>: Users receive entertaining and AI-enhanced facts instead of plain text.</li>
</ul>
<h4>4. Deploy Frontend with AWS Amplify (Display Facts)</h4>
<ul>
  <li><b>AWS Amplify</b>: Host and deploy the frontend application.</li>
  <li>Build a user interface where users can view facts.</li>
  <li>Connect the frontend to the API Gateway endpoint.</li>
  <li>Display the facts returned by the backend.</li>
  <li><b>Result</b>: Users can access the application through a web browser and enjoy witty facts.</li>
</ul>

<h3>Final Outcome</h3>
<p>This setup reflects how modern applications are built today: serverless-first architecture, API-driven communication, database-backed data storage, and Generative AI integration for added engagement.</p>
<p>A serverless, AI-powered web application that retrieves interesting facts from DynamoDB, makes them witty using Amazon Bedrock, and displays them through a frontend hosted on AWS Amplify.</p>

