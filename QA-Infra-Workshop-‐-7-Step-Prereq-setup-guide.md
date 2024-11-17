## Prerequisites
To follow this workshop, you need to set up a few tools and ensure your environment is ready for the tasks. The instructions below cover both Windows and macOS systems.

***

1. GitHub Account and GitHub Actions usage => at least 100 minutes
Sign Up / Log In:
Ensure you have an active [GitHub](https://github.com/) account.

Check GitHub Actions Usage: (If you have never used it, don't worry you would have the free minutes) Ensure you have sufficient GitHub Actions minutes. You can check this by:

Navigate to user profile on the top right corner after login
Click on Settings > Billing and plans > Plans and usage
Scroll down to Actions
Screenshot 2024-10-30 at 8 44 11 PM
As per my estimate, we should be using less than 100 minutes of this, so it is good if you are having more than that

2. Local Repo Setup
Log in to GitHub and fork this repository: https://github.com/Raneesh02/selgrid_kube_aws_oct

image

The above step will create a copy of the above repo and add it to your GitHub repositories.

Follow the readme in the forked repo for local repo setup, you should be able to execute the test cases

You should be able to do pull/ push in the forked repo. Try adding / Changing a file and pushing it to your repo.

3. Docker Desktop Installation
Download and run a docker container:
Download and install [Docker Desktop](https://www.docker.com/products/docker-desktop) for your operating system.
Run the Docker Desktop application.
Test by running a demo container:
docker run hello-world
For Windows virtualization issues, do below steps in sequential order :

Enable virtualization through bios - https://support.hp.com/in-en/document/ish_5637142-5637191-16

Enable Windows hyper v feature - https://www.bdrsuite.com/blog/how-to-enable-hyper-v-in-windows-11-and-windows-server-2022/#client

if above setting is not found then do check: https://answers.microsoft.com/en-us/windows/forum/all/missing-optional-features-in-setting-apps-menu-of/31d62e37-ce5c-40cc-bdf3-73b67293c9bb

and let me know which worked for you

The above one is the most important step for 1st day of our workshop, Please make sure this step is done.
4. Install kubectl and Start the Local Kubernetes Cluster
Windows:

Install kubectl: https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/
Start the local Kubernetes cluster in Docker Desktop:
Open Docker Desktop settings
Enable Kubernetes under Kubernetes tab
Verify the cluster is running:
kubectl cluster-info
If Kubernetes is running correctly, you should see output similar to:
Kubernetes control plane is running at https://localhost:6443
CoreDNS is running at https://localhost:6443/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy
macOS:

Install kubectl: https://kubernetes.io/docs/tasks/tools/install-kubectl-macos/
Enable Kubernetes in Docker Desktop settings.
Verify the cluster:
kubectl cluster-info
5. Install Helm and Test with a Demo Chart
Install and verify helm:
Install Helm: https://helm.sh/docs/intro/install/
Verify Helm installation:
helm version
Install a demo Helm chart (NGINX):
helm repo add bitnami https://charts.bitnami.com/bitnami
helm install my-nginx bitnami/nginx
output should be like this :

Name:
Namespace:
State: deployed

6. AWS Account Setup
This section will cost you real money. if you close the instance within an hour it will cost less than 50 INR

Register for an [AWS Account](https://aws.amazon.com/resources/create-account/).
Enable billing by adding a valid payment method (we will be using paid-tier services).
Check if you can launch an EC2 instance:
Go to the AWS Management Console, select EC2
select ubuntu in image type
select instance t3.medium (this is a paid tier instance, we will be using same for our workshop as well)
Go to the AWS Management Console, select EC2
create a key-value pair if you don't have already
Follow this if the above is not clear: https://appinventiv.com/blog/steps-to-launch-aws-ec2-instance/

Screenshot 2024-10-30 at 9 15 21 PM
it will take 3-5 minutes to get the instance up and running with the status check complete

Screenshot 2024-10-30 at 9 22 50 PM
Make sure you stop the running EC2 instance as it will cost more money if you forget ( I got to know this the hard way ;) )
Make sure to choose the closest region to you in the top right corner. This will have billing/ speed impacts. For example for India - ap-south-1 for Mumbai

7. Generate IAM Access Key and Secret
Search IAM in the AWS console top search bar and navigate to IAM
Go to Manage Access keys and create a new user with programmatic access.
Generate an Access Key ID and Secret Access Key for use with AWS CLI or SDK.
Follow this if the above is not clear: https://docs.aws.amazon.com/IAM/latest/UserGuide/access-key-self-managed.html#Using_CreateAccessKey

Screenshot 2024-10-30 at 9 21 22 PM
If All of the above is done. Congo!!! your prerequisite is done. Let's see you on the workshop day.
Recommended System Specifications
To efficiently run all the required software for this QA Infra workshop, including Docker Desktop, Kubernetes, Git, and Helm, the following system specifications are recommended:

1. Operating System
Windows: Windows 10 (64-bit) or higher
macOS: macOS 11.0 (Big Sur) or higher
2. Processor (CPU)
Recommended: Quad-core processor or higher (Intel i5, i7 / AMD Ryzen 5, 7)
Minimum: Dual-core processor (Intel i3 / AMD Ryzen 3)
3. Memory (RAM)
Recommended: 16 GB or higher (to comfortably run multiple containers and local Kubernetes)
Minimum: 8 GB (for basic usage and testing, but performance may be slower)
4. Storage (Disk Space)
Recommended: SSD with at least 256 GB of free space
Minimum: 100 GB free space (Docker containers, Kubernetes images, and tools like Helm and Git require storage)
5. Graphics
No specific requirements for QA infrastructure, but a dedicated GPU helps with overall system performance.
With these specifications, you'll be able to run Docker Desktop, Kubernetes, Helm, and Git tools smoothly, along with any demo applications required for the workshop.

Recommended Pre-Reads for QA Infra Workshop
To get the most out of the QA Infra Workshop, it's beneficial to familiarize yourself with the following concepts and tools. These resources will help you understand the core technologies we will be using.

1. Version Control with Git and GitHub
[Pro Git Book (Chapters 1-3)](https://git-scm.com/book/en/v2)
[GitHub Docs: Getting Started](https://docs.github.com/en/get-started)
Key Concepts:
Version control basics
Cloning, pulling, and pushing code
2. Containers and Docker
[Docker Overview: What is Docker?](https://docs.docker.com/get-started/overview/)
[Docker Tutorial: Get Started](https://docs.docker.com/get-started/)
Key Concepts:
What are containers and why they are useful?
Building and running Docker containers
Docker Compose and orchestration basics
3. Kubernetes Fundamentals
[Kubernetes Basics](https://kubernetes.io/docs/tutorials/kubernetes-basics/)

[Understanding Kubernetes Architecture](https://kubernetes.io/docs/concepts/overview/components/)

[Crash Course Kubernetes youtube](https://www.youtube.com/watch?v=X48VuDVv0do) (I found this super useful)

Key Concepts:

What is Kubernetes?
Deploying applications in a Kubernetes cluster
Pods, services, and deployments
4. Helm - Kubernetes Package Manager
[Helm Docs: Introduction](https://helm.sh/docs/intro/)
[How Helm Works](https://helm.sh/docs/intro/using_helm/)
Key Concepts:
What is Helm and how it simplifies Kubernetes management?
Installing and using Helm charts
Working with Helm repositories
5. AWS (Amazon Web Services) Basics
[AWS Cloud Fundamentals](https://www.geeksforgeeks.org/aws-tutorial/) (This is much detailed, just give it a cursory reading)
[AWS EC2 Introduction](https://aws.amazon.com/ec2/getting-started/)
[EKS Documentation](https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html)
Key Concepts:
Creating and managing AWS accounts
Launching an EC2 instance
EKS Basic idea
6. CI/CD Concepts
[Continuous Integration and Delivery with GitHub Actions](https://docs.github.com/en/actions/learn-github-actions/introduction-to-github-actions)
Key Concepts:
Building simple pipelines using GitHub Actions
Running tests in a CI/CD environment
These resources will provide you with a solid foundation to confidently follow along and participate in the workshop activities. Make sure to review the key concepts for each tool!

Be Ready for Action on the workshop day!!!