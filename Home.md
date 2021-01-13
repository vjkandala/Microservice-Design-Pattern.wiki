https://www.youtube.com/watch?v=uPndlp0kbok&list=PLq3uEqRnr_2EDsuxPboP9_WtVRR_TaMrF

Monolithic :

* Easy to develop
* Simple Testing
* Easy to scale
* Less Technicality 
* Better to small scale apps

Disadvantages :

* Limitation in size 
* Long time to release new features
* Even small change in one module needs to redeploy whole application 
* no fault tolerance 
* Reliability and availability 

Microservices : 

Advanges : 

* Quick Response to change 
* Increase uptime 
* Loose coupling between services 
* can experiement with any technology
* Zero downtime

Disadvantages : 
* communication between the services 
* testing each service is challenge

Design Principles :

* Independent/Autonomous - 
* Fault Tolerant 
* Observable - monitoring the services  
* Discoverable - 
* Domain Driven - Focus on Business, core domain and Domain logic
* Decentralisation - Database for each services
* High Cohesion - Each service need to do one thing - Single Resposibility principle (SRP ) 
* Single source of Truth - 

Our Services :

* Scalability 
* Availabilty
* Resilient to failures 

Patterns : 

Decomposition :  Design 

 1. Monolithic to microservices 
 2. Microservices from scratch 

a. Strangler Pattern : https://www.youtube.com/watch?v=9qfhb9rQ9Q8&list=PLq3uEqRnr_2EDsuxPboP9_WtVRR_TaMrF&index=6
   Account Services -> Order Service 
   
   Order service builded new microservice, now microservice we can route old monolithic and micro-service 
   
b. Sidekick or side car : https://www.youtube.com/watch?v=NQzZq9uRmtg&list=PLq3uEqRnr_2EDsuxPboP9_WtVRR_TaMrF&index=7

   Common features to take care for each service :
   
    Logging - Monitoring - Configuration - Proxy to remove service - Associate with application and attached to each application as sidecar

c. Service Mesh https://www.youtube.com/watch?v=u0-nWUL1I8g&list=PLq3uEqRnr_2EDsuxPboP9_WtVRR_TaMrF&index=8

   - This will come into picture when there are more services 
     - Communication complexity 
     - Failure Isolation 
     - Service Discovery 
     - Config changes

   - Its Dedicated infracture layer for service to service communication
   - Its way to control how different parts of an application share the data amoung themselves 
   - For cloud native application    
	

	 
   
Database : Design

1. Database per service : 
    As names says Databse per service
	
	Pros : 
	Loosely Coupled

	Cons : 
	Queries that needs join over multiple db 
	transaction across multiple db
	
	Solution : 
	
	Queries needs join over multiple database
	
	CQRS
	Event Sourcing
	API Composition
	
	Transaction across multiple DB 
	
	Saga Pattern 
	
	BrownField Project - DB shared across multiple services, only max 2-3 services can share DB  

2. 	CQRS :  Command Query responsibilty Segregation

    Command - Create,update, Delete 
	Query - View 
	
	Product and Order services will seperate DB but for Query will have seperate DB 

        https://www.vinsguru.com/cqrs-pattern-microservice-design-patterns/

        @ConditionOnProperty(name = "app.write.enabled", havingValue = "false") -- Read

        @ConditionOnProperty(name = "app.write.enabled", havingValue = "false") -- Write
       
        So based on a property, we change if the app is going to behave like a read-only node or write-only node. It gives us the ability to run multiple instances of an app with different modes. I can have 1 instance of my app which does the writing while I can have multiple instances of my app just for serving the read requests. They can be scaled in-out independently. We can place them behind a load balancer / proxy like nginx – so that READ / WRITE requests could be forwarded to appropriate instances using path based routing or some other mechanism. 

3. Data Consistency - Has two parts : Eventual and Strong 
    
	https://www.youtube.com/watch?v=SI9Ocb691ps&list=PLq3uEqRnr_2EDsuxPboP9_WtVRR_TaMrF&index=12
	
	Eventual Consistency - Very fast responds to User 
	
	Strong - Provides acknowledge once all nodes(Db) replicated across nodes 

4. Event Driven Architecture : 

   Message Brokers - Kafka, Acive MQ, Rabbit MQ 

5. Event Sourcing System 

6. 2 Phase commit : 

   ACID - 
            Atomicity - Atomicity of the task doing.
			Consistency - Consistent during saving
			Isolation - Shouldnt be distributed by concurrent transaction
			Durability - once commited should be persisted in DB 

   a. XA - Extended Architecture 
   b. Its pattern for distributed transaction
   c. ACID like global/distributed transaction processing
   d. Transaction Manager manages the transaction : 

        Prepare - Prepare
        perform - Action

	Transaction Manager will send message to all the services to prepare for commit and services will respond with YES/NO
	Based on YES/NO, TransactionManager takes action to Abort or Save also TransactionManager will send Rollback to all services  
	Action or Commit failure after YES, 

    Disadvantages 

    a. It will be holding the resources and locked unless and untill service responds in the prepare phase
	b. Completly dependent on TransactionManager when only one transactionManager 
	
7. 	Saga Pattern : 
    a. It's a way to manage data consistency across microservices in distributed transaction scanerios
	b. It's a sequence of transaction that updates each service and publishes a message or event to trigger the next transaction
	c. if any transaction is failed then saga publishes compensating transaciton to all services which are commited
	
	Compensable Transaction - Point of Failure where transaction is reverted and informs other services  
    Pivot Transaction - go/no-go point in saga.if pivot transaction commit then run until completion, it can become niether compensable or retryable transaciton
	Retry Transaction - follow pivot transaciton and guranteed for success.
    
    Saga Implementation 
    a. Choreography 
	    Successfull scanerio : Service 1 -> Message Broker -> Service 2 -> MB -> Service 3 
		Failed Scanerio : Service 1 -> Message Broker -> Service 2 - Failes -> emits message to MB -> Service 1 to revert 
		
		Advantages : 
		
		good for simple few services 
		
		Disadvantages : 
		
		can be confusing when adding new steps 
		Cyclic Dependency risk 
		Integration Testing is difficult 
		
    b. orchestration 	
        
	   a. Co-Ordinator or Orchestration to co-ordinator the transaction 

		Advantages : 
		
		good for complex workflows and many services 
		suitable when there is control over all participants and control over the flow of activities 
		no cyclic dependency 
		clear seperation of concern 
		
		Disadvantages : 
		
		additional design complexity 
		addition point of failure 

https://www.vinsguru.com/architectural-pattern-orchestration-saga-pattern-implementation-using-kafka/
		
Communication between Services : Design

     3 ways can communicate

     HTTP
	 RPC
	 Message 
	 
	 Synchronous 
		Easy to Implement,test,debug and Blocking(Slow) due to waiting for response
	 
	 Asychronous
	 
	 Difficult due to message broker
	 Difficult to test,debug but fast response time  
	 
	 Two ways we can achieve : 
	  a. Message Based 
	  b. callback 
	 
Integration : Design 

    1. API Gateway : 
	
	   Advantages
	    
	   a. Aggregating data from multiple services.
       b. Adress cross cutting concerns like security,logging,load balanching , caching,circuit breaker 
       c. Request/Response transformation

       Disadvantages :

       Extra application 
       Increased complexity of overall application	   
	
	2. Aggregator :

       Transforming the reponse as per the need of client by calling different services - composite micro-service

        a. branch pattern - s1 -> s2 -> s3 but s1 call s4 (message)
        b. chained pattern - synchronous call  		
 
    3. Client Side UI composition - In front end we can have micro front end 
 
Observability : Design 

     1. Log Aggregation
	    combine all logs in one place
		
	    Tool : Splunk, ELK , graylog, fluentd
	 
	 2. Distributed tracing 
	 
	    Tool : Zipkin(Sleuth), Jaegar, openTracing
	     
	 3. Performance
		
		Performace of response with the individual microservice :
		
		tools : uptrends, dotcom-monitor,dynatrace 
	 
	 4. Health 
	 
	    health of the individual services
		
		tools : spring boot actuator 
	    
Cross Cutting Concern : Design 

     1. Circuit Breaker | Fault Tolerant :
	 
	 2. Service Registry and Discovery 
	 
	 3. Load Balancer
	 
	 4. Configuration Management  
	 
Deployment : Design 

     VM and Container : 
	 
	    VM - virtualise the hardware to run multiple OS instances - Virtualise hardware 
		   - Designed by running software on top of physical server to emulate particular hardware system
		   Hypervisor - creates and run VM's and sits between VM and host OS, virtual machine monitor 
		
        		
		Container - Virtualise OS, sits between physical server and its Host OS.
		
	1. Multiple Service Instance per host 

    2. Service Instance per host


    Deployment Patterns : 

	* ROlling - 

*         Canary - Based on Geography topic diverting the traffic 

*         Blue Green - 
		


 









