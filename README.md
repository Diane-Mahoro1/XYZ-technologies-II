Project 2
Building a CI/CD Pipeline for a Tech Company

Introduction to XYZ Technologies Project
XYZ Technologies is an innovative online platform that provides users with access to a wide range of courses. The platform is designed with Admin and User modules, allowing users to securely log in and access content, while administrators can manage users and courses efficiently.
The project aims to enhance the learning experience by expanding the repository, adding popular and trending courses, and eventually providing personalized course recommendations based on user behavior.
To streamline development and delivery, the project leverages DevOps practices for continuous integration, automated testing, and smooth deployment. This approach helps reduce bugs, accelerate feedback, and decrease the time-to-market for new features, ensuring a high-quality, scalable platform for users.
What the project covers
•	Git repo with the Java/Maven app (you already have sample project) pushed to GitHub.
•	Jenkins CI jobs (3 classic jobs + a Pipeline to orchestrate) and a declarative Jenkinsfile for CI/CD.
•	Dockerfile to package the WAR into a Tomcat image.
•	Jenkins builds Docker image, pushes to registry (local Docker or Docker Hub).
•	Ansible playbooks to create images, run containers OR to apply Kubernetes manifests.
•	Kubernetes manifests (Deployment, Service) to deploy the app to a k8s cluster.
•	Prometheus + node_exporter setup (scrape targets) to monitor node CPU, memory, network.

1.	Task 1: Environment configuration and Pre-requisites
Initially I started by cloning the shared project folder on my local machine. Then created my project repository on GitHub which is public and can be accessed via: https://github.com/Diane-Mahoro1/XYZ-technologies-II.git

 
Proceeded to push my project folder from my local machine to GitHub using the command: git add . git commit -m” ” and git push 
 
AWS is where my working server is on using EC2 instance with ubuntu OS shown below which I also associated with an elastic IP address to avoid my changes of my IP address often. 
 
Git 
From my virtual machine I confirmed git is installed by running git –version command.  
 
Java 
Proceeded to install Java with the commands below 
sudo apt update
sudo apt install fontconfig openjdk-21-jre
java -version
 
Jenkins
Installed Jenkins with command ‘sudo apt install Jenkins’ and confirmed it was running 
 
 
Docker
Installed docker as well and confirmed it was running 
 
 
Ansible was installed too 
 

2.	Task 2: Jobs + orchestrating pipeline + master/agent setup
I first set up port 8080 in my AWS to be used to access Jenkins and confirmed I can access it fine under the link: http://34.197.129.202:8080/ and Configured Maven and Java in my Jenkins under Manage Jenkins – tools 
 
 
 
Jenkins comes with a built node which is acts as the master node in my environment and will be used to manage and schedule the pipeline. Then I configured my Jenkins agent (Node1). This is the node that will be used to execute all build, test, containerization, and deployment tasks for the XYZ Technologies application. Also, I used 1 agent to avoid the crush out of my environment to avoid extra cost payment for AWS instance I am using. 
First, I generated the public and private keys which will be used to configure agent Node1, created the agent and it was connected successfully as shown below 
 

 
 

Summary of Jenkins Jobs in XYZ Technologies Project
1. Compiling Job
•	Will pull the latest source code from the Git repository
•	Will compile the application using Maven
•	Will validate that the build is successful before proceeding
2. Testing Job
•	Will execute automated unit tests on the compiled code
•	Will validate application functionality and stability
•	Will provide quick feedback to developers on test results

3. Main CI/CD Pipeline Job
•	Will orchestrate the complete CI/CD workflow
•	Will package the application and build a Docker image
•	Will push the image to Docker Hub
•	Will deploy the application using Ansible and Kubernetes

Creation of the jobs
Created a compiling job, set the source code management to pull from GitHub and used maven to build the job and build the job successfully on the agent node (node1)


 
 
 
 

Configured the second job for testing and it was built successfully as well 
 
 
 
Build the 3rd job as well and was successfully built.  
 
 
 
And my war file was created and currently is stored under targets folder of the workspace of the package job
 


Jenkinsfile. 
On my local machine I created my Jenkins file to run all my jobs together using a pipeline. Pushed the codes to GitHub so they can be pulled to Jenkins 
 
Back to Jenkins, I created a pipeline that will combine the three jobs and automate the build, test, containerization, and deployment process.
 
 

‘Build now’ the pipeline and every stage was executed successfully. 
 







3.	Task 3: Docker Integration and image creation
I created the Docker file below and pushed it on GitHub. This Docker file will package the application into a Tomcat-based Docker image to enable consistent and portable deployments.

 
I then modified my Jenkins file, added in the package stage which now includes the command to package my application. Later, I deleted this command from my package job this is because to build Docker images, the artifact must exist in the same workspace as the Docker build context. Therefore, Maven packaging was executed inside the pipeline job before Docker build.
I then added on the docker build, to build the image. 
 
Build my pipeline again successfully, Docker image was created successfully. 
 
Confirmed the image has been created as well from my server. 
 




4.	Task 4: Ansible, and Kubernetes Integration 
I then created the playbook for ansible.  This will automate the deployment process by configuring systems and deploying the application without manual intervention.
  
In my Jenkins file, I added in a deployment stage with ansible. This runs an Ansible playbook to deploy the application inside a Docker container automatically.
 
pushed these changes to GitHub again and built my pipeline successfully 
 
Confirmed again from server that my container with the image was created and Tomcat has successfully deployed the WAR file which is then pushed into Tomcat webapps directory to later allow me to access my web app. 
 
Modified my security group rules to allow traffic to port 8081 which is where I can now access my application successfully as shown below from the link: http://34.197.129.202:8081/
 


Pushing docker image 
I first created docker hub credentials token for my app and added them in my Jenkins. So when docker pushes the images Jenkins has permission access.  
 
 
Modified Jenkins file to include the push stage, at this stage the built Docker image is pushed to Docker Hub to make it available for deployment across environments. Run my pipeline successfully  


 
Kubernetes
First, I created three manifest files below for Kubernetes. 
1.	Pod.yaml: Defines a running instance of the application container in Kubernetes.
 
2.	Service.yaml: Exposes the application to internal or external traffic and provides stable networking.
 
3.	Deployment.yaml: Manages the desired number of pods, handles updates, and ensures availability.
 
I then created an ansible playbook below that automates deploying the application and exposing it on Kubernetes using Ansible.
 
Added Kubernetes stage in my Jenkins file to be executed by my pipeline
 
Build my pipeline successfully, which confirms Deployment and Service resources in Kubernetes were created and applied via Ansible.
 
Pipeline Accomplishments:
At this stage, the Jenkins pipeline successfully automates the entire CI/CD process for the XYZ Technologies application. It performs the following steps:
1.	Source Code Management: Fetches the latest code from the Git repository.
2.	Build & Test: Compiles the application using Maven and runs unit tests to ensure code quality.
3.	Package & Containerize: Packages the application as a WAR file and builds a Docker image containing the application.
4.	Docker Push & Deployment: Pushes the Docker image to Docker Hub and deploys it on a Docker container using Ansible.
5.	Kubernetes Deployment: Deploys the application to a Kubernetes cluster by creating the Deployment and Service resources via an Ansible playbook.
Outcome: The pipeline fully automates building, testing, containerizing, and deploying the application, ensuring faster, reliable, and repeatable releases.
5. Task 5: Monitoring with Prometheus
At this stage, I am configuring Prometheus with Node Exporter to monitor CPU, memory, and network metrics of the instance in real time using local endpoints. 
I first Installed node exporter 
  
Allowed traffic to port 9100 which is where node exporter can be confirmed it is pulling the metrics successfully as shown below
 

Then Installed Prometheus successfully and configured prometheus.yml with the stats of where to pull the data from and add the port 9090 in my instance to access it.
 
 

I can now access Prometheus via link http://34.197.129.202:9090/
 
I then added in the following panels for monitoring. 
CPU utilization 
 


CPU Usage per Core
 
CPU Usage Breakdown (User/System)
 
Memory Utilization
 
Network Receive Throughput 
Network Transmit Throughput
 
Concluding task 5, Prometheus is used to monitor system and application resources on the instance. Node Exporter is installed to expose system metrics such as CPU utilization (total usage, per-core usage, and usage breakdown), memory consumption, and network activity. Prometheus is configured with local host endpoints to scrape these metrics from Node Exporter, enabling real-time monitoring and visibility into the performance and health of the infrastructure.

Project Overview – XYZ Technologies
This project focuses on improving how the XYZ Technologies application is built, released, and monitored by using automation. Instead of relying on manual steps, the entire process is streamlined to make software delivery faster, more reliable, and less error prone.
Whenever new updates are made to the application, the system automatically checks the code, prepares it for release, packages it, and deploys it without manual intervention. The application is delivered in a consistent and controlled way, ensuring it works the same across different environments.
The project also ensures that the application can run smoothly at scale by using modern deployment technology that manages availability and service access automatically. In addition, a monitoring system is put in place to continuously track system performance, such as CPU usage, memory, and network activity, allowing potential issues to be identified early.
Overall, this project helps XYZ Technologies release features faster, reduce downtime, improve system reliability, and provide a better experience for both users and administrators.
My projects codes can be accessed from https://github.com/Diane-Mahoro1/XYZ-technologies-II.git



