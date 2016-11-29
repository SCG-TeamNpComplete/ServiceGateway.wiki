##Service Gateway
###Service Gateway URL:
Production Server: http://ec2-35-161-48-143.us-west-2.compute.amazonaws.com:11000/SG_MICROSERVICE_SERVICEGATEWAY/gateway/servicegateway/{microservice}

###Service Gateway Functionality:
Service Gateway is the entry point for accessing all other Microservices. This is deployed as a microservice on EC2 and it takes care of load balancing and fault tolerance within the system. 