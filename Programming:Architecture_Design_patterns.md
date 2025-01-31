    This is for Questions relating to Architecture and Design Patterns

1. <details>
     <summary> What is the SAGA design Pattern and how does it help to improve performance on microservice based applications?</summary>

     **Answer:**
     The **Saga** design pattern is a distributed transaction management pattern used in microservices architecture. It ensures data consistency across multiple services when dealing with long-running transactions without using a two-phase commit (2PC). 
     
     This is particularly important when the services have different databases, The Saga pattern provides a way to maintain consistency across services by breaking a transaction into multiple smaller steps, each with a corresponding compensating action in case of failure.

     There are 2 major types of Saga patterns:
     - **Chorography (event) based saga**: 
       - Each service triggers the next step without a central coordinator, so it is distributed and no single point of failure.
       - Services are loosely coupled but communicate using events (event-driven) with kafka etc.
       - Works well when there are a small number of services as the complexity grows as services increase.
  
       - **Order Processing example**
         - Order Service → Creates an order, publishes OrderCreated event.
         - Payment Service → Receives event, processes payment, publishes PaymentProcessed event. If payment fails, the Order Service cancels the order.
         - Inventory Service → Deducts stock, publishes StockUpdated event. If inventory update fails, Payment Service refunds the payment.
         - Shipping Service → Ships the order.
     -  **Orchestration (REST, gRPC) Based Saga**
        - Uses a central orchestrator service to manage the flow so the services are more tightly coupled.
        - The orchestrator calls each service in a sequence and handles failures hence single point of failure.
        - Works well for complex workflows as there is better control over the process.
        
        - **Order Processing Example**
          - Order Orchestrator → Calls Order Service (create order).
          - If successful, calls Payment Service (process payment).
          - If successful, calls Inventory Service (deduct stock).
          - If successful, calls Shipping Service (ship order).
          - If any step fails, the orchestrator triggers compensating transactions.

   </details>
