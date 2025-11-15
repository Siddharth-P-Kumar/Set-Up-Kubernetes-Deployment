<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Set Up Kubernetes Deployment

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-compute-eks2)

**Author:** siddharthpk nextwork  
**Email:** siddharthpknextwork@gmail.com

---

## Set Up Kubernetes Deployment

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-compute-eks2_45e6c3de5)

---

## Introducing Today's Project!

In this project, I will prepare an application's backend for deployment on Kubernetes. This involves cloning the backend code from GitHub, building a Docker image, and pushing it to Amazon ECR, because this is a crucial step before deploying to an EKS cluster. Amazon EKS is not AWS Free Tier eligible. AWS charges $0.10 for every hour my EKS cluster is running. To minimise costs, I will delete all my resources today.

### Tools and concepts

I used Amazon EKS, Git, Docker, Amazon ECR, eksctl, and kubectl to deploy a backend application to a Kubernetes cluster. Key steps included launching an EC2 instance, creating the EKS cluster, pulling the backend code from GitHub, building and pushing a Docker image to ECR, creating Kubernetes Deployment and Service manifests, and finally deploying the application using kubectl.

### Project reflection

This project took me approximately 2 hours to complete. The most challenging part was definitely troubleshooting the Docker permissions error and later the eksctl installation and IAM permissions, but understanding how to resolve those issues was a great learning experience. My favourite part was successfully deploying the backend application to the Kubernetes cluster and then diving into the Secret Mission to understand the backend code, Dockerfile, and requirements.txt file, which gave me a much clearer picture of what was actually being deployed.

Something new that I learned from this experience was the critical importance of understanding not just the deployment tools like EKS and kubectl, but also the underlying components of the application itself, such as the Dockerfile and requirements.txt. Troubleshooting issues like Docker permissions and IAM roles highlighted how crucial it is to grasp the entire ecosystem for a successful Kubernetes deployment.

---

## What I'm deploying

To set up today's project, I launched a Kubernetes cluster. Steps I took to do this included launching and connecting to an EC2 instance, setting up eksctl and AWS credentials, and then creating the EKS cluster.

### I'm deploying an app's backend

Next, I retrieved the backend that I plan to deploy. An app's backend is the "brain" of an application, processing user requests and managing data on the server side. I retrieved the backend code by installing Git and making a local copy of the code from the GitHub repository.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-compute-eks2_1ebb86c71)

---

## Building a container image

Once I cloned the backend code, my next step is to build a container image of the backend. This is because Kubernetes needs to pull the application from a container image to deploy it. A container image bundles the app's code, libraries, and settings into a single file, ensuring consistent behavior across different environments and allowing Kubernetes to launch identical containers for scaling.

When I tried to build a Docker image of the backend, I ran into a permissions error because, by default, only the root user has the necessary permissions to run Docker commands. My ec2-user needed to be added to the Docker group to execute the Docker build command.

To solve the permissions error, I added my ec2-user to the Docker group using the command sudo usermod -a -G docker ec2-user. The Docker group is a Linux system group that grants users the necessary permissions to execute Docker commands without needing to use sudo every time.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-compute-eks2_45e6c3de5)

---

## Container Registry

I'm using Amazon ECR in this project to store the Docker image of my backend application. ECR is a good choice for the job because it's an AWS service that integrates seamlessly with Elastic Kubernetes Service (EKS), allowing Kubernetes to easily find and pull the image for deployment with minimal authentication setup.

Container registries like Amazon ECR are great for Kubernetes deployment because they provide a centralized, accessible location for container images. This allows Kubernetes to easily pull the correct image for deployment, ensuring consistent application behavior across environments and enabling rapid scaling by spinning up identical containers.

![Image](http://learn.nextwork.org/mischievous_red_fierce_pony/uploads/aws-compute-eks2_l2m3n4o5)

---

## EXTRA: Backend Explained

After reviewing the app's backend code, I've learned that the requirements.txt file specifies all the Python dependencies, ensuring consistent installations. The Dockerfile provides the instructions for building the container image, detailing the base image, copying code, and installing those dependencies. Finally, the app.py contains the core Flask application logic, defining routes and handling requests. This exploration gave me a clear understanding of what's packaged inside the Docker image and how the application functions before deployment.

### Unpacking three key backend files

The requirements.txt file lists all the Python packages and their specific versions that the backend application depends on. This ensures that when the Docker image is built, all necessary libraries are installed, making the application run consistently in any environment.

The Dockerfile gives Docker instructions on how to build a container image for the backend application. These instructions specify the base image, copy the application code, install dependencies, and define how the application should run within the container. Key commands in this Dockerfile typically include FROM to set the base image, WORKDIR to define the working directory, COPY to add files, RUN to execute commands like installing packages, and CMD to specify the command to run when the container starts.

The app.py file contains the main application logic for the Flask backend. It defines the routes, handles incoming requests, and orchestrates how the application responds, making it the core of the web service running inside the container.

---

---
