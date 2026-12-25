# VProfile on AWS: Lift and Shift

Migration of VProfile, a multi-tier Java web application, to AWS using a lift-and-shift (rehost) strategy. Each service runs on its own EC2 instance, with a load balancer in front and private DNS between the tiers.

## Architecture

![Architecture diagram](vprofile-project-arc.jpg)

### Request flow

1. The user's domain name resolves to the Application Load Balancer (ALB) endpoint.
2. The user connects to the ALB over HTTPS.
3. The ALB forwards requests to Tomcat on port 8080.
4. Tomcat reaches MySQL, Memcached and RabbitMQ by name through a Route 53 private hosted zone.

## Components

| Component | Service | Role |
|---|---|---|
| Load balancer | Application Load Balancer | HTTPS entry point |
| Application server | Tomcat on EC2 | Runs the Java application |
| Database | MySQL on EC2 (`db01`) | Persistent data |
| Cache | Memcached on EC2 (`mc01`) | Caches database queries |
| Message broker | RabbitMQ on EC2 (`rmq01`) | Messaging |
| Artifact storage | Amazon S3 | Holds the build artifact for the app server |
| Internal DNS | Route 53 private hosted zone | Maps service names to private IPs |

## Repository structure

| Path | Contents |
|---|---|
| `src/` | Application source code |
| `userdata/` | EC2 bootstrap scripts |
| `ansible/` | Ansible files |
| `vagrant/` | Vagrant files for a local setup |
| `Jenkinsfile` | Jenkins pipeline definition |
| `pom.xml` | Maven build configuration |
| `al2023rmq.repo` | Package repository file for RabbitMQ on Amazon Linux 2023 |

## Deployment

### Prerequisites

- An AWS account and the AWS CLI
- A JDK and Maven
- A domain name and an SSL/TLS certificate for HTTPS

### Steps

1. **Security groups:** create one each for the load balancer, application and backend.

   | Security group | Inbound port | Source |
   |---|---|---|
   | Load balancer | 443 | Internet |
   | Application | 8080 | Load balancer group |
   | Backend | 3306, 11211, 5672 | Application group |
   | Backend | All traffic | Backend group itself |

2. **Backend instances:** launch MySQL, Memcached and RabbitMQ using the scripts in `userdata/`.
3. **Private DNS:** create the Route 53 private hosted zone and add A records for `db01`, `mc01` and `rmq01`.
4. **Configuration:** set those hostnames in `src/main/resources/application.properties`.
5. **Build:**
   ```bash
   mvn install
   ```
6. **Upload the artifact:**
   ```bash
   aws s3 cp target/<artifact>.war s3://<your-bucket>/
   ```
7. **Application instance:** launch Tomcat with an IAM role that can read the bucket, then deploy the WAR file from S3.
8. **Load balancer:** create a target group on port 8080 and an ALB with an HTTPS listener.
9. **Public DNS:** point your domain to the ALB endpoint.

### Verify

Open your domain over HTTPS, log in, and check that the database, cache and message queue features respond.
# Prerequisites
#
- JDK 11 
- Maven 3 
- MySQL 8

# Technologies 
- Spring MVC
- Spring Security
- Spring Data JPA
- Maven
- JSP
- Tomcat
- MySQL
- Memcached
- Rabbitmq
- ElasticSearch
# Database
Here,we used Mysql DB 
sql dump file:
- /src/main/resources/db_backup.sql
- db_backup.sql file is a mysql dump file.we have to import this dump to mysql db server
- > mysql -u <user_name> -p accounts < db_backup.sql