flowchart TD
    A["Need to automate vector embeddings?"] --> B{"Can you tolerate eventual consistency for vector embedding updates?"}
    B -- No --> C{"What are your architecture needs?"}
    B -- Yes --> D@{ label: "What's your data volume and architecture needs?" }
    D -- Low to moderate + Microservices architecture --> K["**Approach 3: Lambda Asynchronous**<br>✅ Loose coupling<br>✅ Microservices friendly<br>⚠️ No immediate consistency"]
    D -- Moderate volume + Want simplicity --> J["**Approach 5: pg_cron Scheduled**<br>✅ Best balance of simplicity/reliability<br>✅ Minimal complexity<br>✅ Database ecosystem only<br>⚠️ Near real-time not required"]
    D -- High volume + Need enterprise reliability --> I["**Approach 4: Amazon SQS + Lambda Batch**<br>✅ High scalability<br>✅ Enterprise-grade reliability<br>✅ Excellent error handling<br>⚠️ Some latency acceptable"]
    C -- Database oriented --> G["**Approach 1: Synchronous aws_ml Extension**<br>✅ Real-time updates<br>✅ Minimal infrastructure<br>⚠️ Database transaction impact"]
    C -- Microservices/decouple --> H["**Approach 2: Lambda Synchronous**<br>✅ Immediate consistency<br>✅ Separate embedding logic<br>⚠️ Database transaction impact"]

    D@{ shape: diamond}
    style K fill:#fff3e0
    style J fill:#fce4ec
    style I fill:#e8f5e8
    style G fill:#e1f5fe
    style H fill:#f3e5f5