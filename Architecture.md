![Architecture](https://github.com/airavata-courses/dexlab/raw/main/Architecture_diagarma.jpg)

Dexlab is composed of three microservices, viz., **gateway**, **ingestor**, **ORM**. It uses MYSQL for storing data and MYSQL is run in a separate container. Each microservice is responsible for specific functionalities.

### Gateway

This is a **Node.js** app that serves the static content for the webapp and relays requests to other microservices.

### Ingestor

This is a **Flask** app that interacts with NEXRAD's AWS S3 bucket. It provides data about radar availability and generates reflectivity plots for the given day.

### ORM

This is a Spring boot application that is responsible for interacting with the database. This is the only service that interacts with Database. 


