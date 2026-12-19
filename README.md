
# 🚀 CodeAlpha DevOps Internship – Task 2

## ⚙️ Jenkins Remoting – Three-Node Distributed Build System

<p align="center">
  <img src="https://img.shields.io/badge/Jenkins-CI%2FCD-blue?logo=jenkins" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-orange?logo=ubuntu" />
  <img src="https://img.shields.io/badge/Java-Agent%20Runtime-red?logo=openjdk" />
  <img src="https://img.shields.io/badge/Distributed-Build-success" />
  <img src="https://img.shields.io/badge/CodeAlpha-Internship-blueviolet" />
</p>

---

## 📌 About The Project

This project was developed as part of the CodeAlpha DevOps Internship – Task 2.

The main objective of this project is to configure Jenkins Remoting and implement a distributed build environment using one Jenkins Controller and two remote Jenkins Agents.

Jenkins Remoting enables communication between the Jenkins Controller and remote Agents, allowing build workloads to execute on different Jenkins execution nodes.

In this project, I configured two permanent inbound agents, connected them to the Jenkins Controller, and implemented a Three-Node Distributed Pipeline.

The project demonstrates remote agent connectivity, distributed pipeline execution, Linux user separation, workspace management, and security practices.


## 🎯 Project Objectives

- Set up Jenkins Remoting to connect remote Jenkins nodes.
- Configure two remote Jenkins Agents.
- Distribute build workloads across multiple Jenkins execution nodes.
- Execute pipeline stages remotely.
- Understand Controller-Agent communication.
- Configure separate Linux users and workspaces.
- Improve security through account separation and agent secret rotation.
- Gain hands-on experience with Jenkins remote execution capabilities.

## ✨ Key Features

- Jenkins Controller: Centralized pipeline management.
- Two Remote Agents: Separate Jenkins execution nodes.
- Inbound Agent Connection: Remote agents connect to the Controller.
- Three-Node Pipeline: Pipeline stages execute on Controller and both Agents.
- Linux User Separation: Independent users for both Agents.
- Workspace Separation: Separate working directories.
- Agent Secret Rotation: Regenerated agent connection secrets.
- Build Verification: Successful execution verified through Jenkins Console Output.

## 🛠️ Technologies & Tools Used

Technology| Purpose
Jenkins| CI/CD Automation
Jenkins Remoting| Controller-Agent Communication
Java| Jenkins Agent Runtime
Ubuntu Linux (WSL)| Remote Agent Environment
Linux| User and Permission Management
Jenkins Pipeline| Distributed Build Execution
Git| Version Control
GitHub| Project Hosting
VS Code / Terminal| Configuration and Development


## 🏗️ Project Architecture


Three-Node Distributed Build Architecture

                    DEVELOPER
                        |
                        |
                   GitHub Repo
                        |
                        v
                JENKINS CONTROLLER
                  (Pipeline Manager)
                        |
                 Jenkins Remoting
                   Communication
                        |
          +-------------+-------------+
          |             |             |
          v             v             v
      CONTROLLER      AGENT 1       AGENT 2
       built-in      remote-agent  remote-agent-2
          |             |             |
          v             v             v
       STAGE 1        STAGE 2       STAGE 3
          |             |             |
          v             v             v
      EXECUTION      EXECUTION     EXECUTION
          |             |             |
          +-------------+-------------+
                        |
                        v
                 BUILD RESULTS
                        |
                        v
                 JENKINS CONSOLE

Actual Infrastructure Architecture

             UBUNTU WSL HOST
                    |
          +---------+---------+
          |                   |
          v                   v
     JENKINS USER        LINUX USERS
      CONTROLLER               |
                         +-----+-----+
                         |           |
                         v           v
                   jenkins-agent1  jenkins-agent2
                         |           |
                         v           v
                    AGENT 1       AGENT 2
                    Workspace     Workspace
                    /home/        /home/
                    jenkins-      jenkins-
                    agent1/agent  agent2/agent

```

Architecture Note: Both remote Agents were configured on the same Ubuntu WSL host. They operate as separate Jenkins execution nodes using independent Linux users and workspaces. They are not separate physical machines.



## 📂 Project Structure


CodeAlpha-Jenkins-Remoting/
│
├── Jenkinsfile
│
├── screenshots/
│   ├── 01_Controller-Dashboard.png
│   ├── 02_Agent1_Configuration.png
│   ├── 03_Agent2_Configuration.png
│   ├── 04_Both_Agents_Online.png
│   ├── 05_Controller_Build_Success.png
│   ├── 06_Agent1_Build_Success.png
│   ├── 07_Agent2_Build_Success.png
│   └── 08_Three_Node_Distributed_Build.png
│
├── .gitignore
|
├── Jenkinsfile
|
└── README.md
```

## ⚙️ Implementation – Step By Step

### 1. Jenkins Controller Setup

Jenkins Controller was configured as the central management node.

The Controller performs the following tasks:

- Manages remote Jenkins Agents.
- Schedules pipeline jobs.
- Distributes workloads.
- Monitors agent connections.
- Collects build logs and results.

### 2. Java Installation

Java is required to run Jenkins Agents.

Update Ubuntu packages:

```bash
sudo apt update
```

Install a Java runtime compatible with your Jenkins version:

```bash
sudo apt install openjdk-17-jre -y
```

Verify Java:

```bash
java -version
```

### 3. Create Separate Linux Users

Two dedicated Linux users were created for remote Agents.

Create Agent 1 user:

```bash
sudo adduser jenkins-agent1
```

Create Agent 2 user:

```bash
sudo adduser jenkins-agent2
```

Verify users:

```bash
id jenkins-agent1

id jenkins-agent2
```

### 4. Create Separate Agent Workspaces

Create independent working directories.

Agent 1:

```bash
sudo mkdir -p /home/jenkins-agent1/agent
```

Agent 2:

```bash
sudo mkdir -p /home/jenkins-agent2/agent
```

### 5. Configure Directory Permissions

Assign ownership to the respective Linux users.

Agent 1:
```bash
sudo chown -R jenkins-agent1:jenkins-agent1 /home/jenkins-agent1
```
Agent 2:
```bash
sudo chown -R jenkins-agent2:jenkins-agent2 /home/jenkins-agent2
```
Verify directory permissions:
```bash
ls -ld /home/jenkins-agent1/agent

ls -ld /home/jenkins-agent2/agent
```

### 6. Configure Jenkins Remote Agents

Two permanent inbound agents were created from the Jenkins Dashboard.

Agent 1 Configuration

Setting| Value
Node Name| CodeAlpha-Remote_Agent
Node Type| Permanent Agent
Launch Method| Inbound Agent
Remote Root| /home/jenkins-agent1/agent
Label| remote-agent
Executors| 2
```
Agent 2 Configuration

Setting| Value
Node Name| CodeAlpha-Remote_Agent-2
Node Type| Permanent Agent
Launch Method| Inbound Agent
Remote Root| /home/jenkins-agent2/agent
Label| remote-agent-2
Executors| 2
```
Both agents were configured using the inbound agent connection method.

### 7. Connect Remote Jenkins Agents

The Jenkins Dashboard generated the agent connection commands.

General command format:

java -jar agent.jar \
  -url <JENKINS_URL> \
  -secret <AGENT_SECRET> \
  -name <AGENT_NAME> \
  -webSocket \
  -workDir <AGENT_WORK_DIRECTORY>

Configuration requirements:

- Replace "<JENKINS_URL>" with the actual Controller URL.
- Replace "<AGENT_SECRET>" with the corresponding agent secret.
- Replace "<AGENT_NAME>" with the exact Jenkins node name.
- Replace "<AGENT_WORK_DIRECTORY>" with the correct workspace path.
- Use the separate command and secret for each Agent.

Security: Never upload agent secrets, passwords, or private credentials to GitHub.

Both agents successfully connected and appeared as Online in the Jenkins Dashboard.

### 8. Create Three-Node Distributed Pipeline
```
A Jenkins Pipeline job was created with the name:

"CodeAlpha-Three-Node-Distributed-Build"

The pipeline distributes execution across three Jenkins nodes:

Pipeline Stage| Execution Node
Controller Stage| built-in
Agent 1 Stage| remote-agent
Agent 2 Stage| remote-agent-2
```
The pipeline was configured using Jenkins node labels.

### 9. Execute and Verify Distributed Builds

The pipeline was executed from the Jenkins Dashboard.

The following results were verified:

- Controller executed its pipeline stage.
- Agent 1 executed its pipeline stage.
- Agent 2 executed its pipeline stage.
- Console Output displayed the expected execution nodes.
- The final pipeline result was SUCCESS.

## 🔐 Security & Node Isolation

Security practices implemented in this project:

- Separate Linux users for both Agents.
- Independent agent working directories.
- Dedicated agent connection secrets.
- Agent secret rotation.
- No secrets committed to the GitHub repository.
- Git ignore rules for sensitive and temporary files.

Isolation limitation: This project implements Linux account-level separation and workspace separation. Full VM-level or container-level isolation was not implemented.

## 🧪 Testing & Verification
```
Test Case| Result
Jenkins Controller Setup| Successful
Agent 1 Connection| Online
Agent 2 Connection| Online
Separate Linux Users| Verified
Separate Agent Workspaces| Verified
Agent Secret Rotation| Completed
Controller Pipeline Stage| Successful
Agent 1 Pipeline Stage| Successful
Agent 2 Pipeline Stage| Successful
Three-Node Pipeline| SUCCESS
```

## 📸 Project Screenshots

### 1. Jenkins Controller Dashboard

![Controller Dashboard](screenshots/Controller-Dashboard.png)

### 2. Agent 1 Configuration

![Agent 1 Configuration](screenshots/CodeAlpha-Remote-Agent.png)
![Agent 1 Configuration](screenshots/CodeAlpha-Remote-Agent1.png)

### 3. Agent 2 Configuration

![Agent 2 Configuration](screenshots/CodeAlpha-Remote-Agent-2a.png)
![Agent 2 Configuration](screenshots/CodeAlpha-Remote-Agent-2b.png)

### 4. Both Remote Agents Online

![Both Agents Online](screenshots/Jenkins-Nodes.png)

### 5. Controller Build Execution

![Controller Build](screenshots/Controller-Build-Success.png)

### 6. Agent 1 Build Execution

![Agent 1 Build](screenshots/Console-Output1.png)

### 7. Agent 2 Build Execution

![Agent 2 Build](screenshots/Console-Output2.png)

### 8. Three-Node Distributed Pipeline

![Three Node Pipeline](screenshots/CodeAlpha-Three-Node-Distributed-Build1.png)

## 📊 Project Outcome

Successfully implemented a Jenkins Remoting environment with:

- One Jenkins Controller.
- Two connected remote Jenkins Agents.
- Three-node distributed pipeline execution.
- Independent Linux users and workspaces.
- Agent secret rotation.
- Successful build execution and verification.

This project provided practical experience with Jenkins Controller-Agent architecture and distributed CI/CD execution.

## ⚠️ Project Limitations

- Both Agents were hosted on the same Ubuntu WSL machine.
- Separate physical machines were not used.
- Different CPU architectures such as x86_64 and ARM64 were not tested.
- Full VM or container-level node isolation was not implemented.

These limitations are documented to accurately represent the actual implementation.

## 📚 Key Learnings

Through this project, I gained hands-on experience with:

- Jenkins Remoting architecture.
- Controller-Agent communication.
- Permanent inbound agent configuration.
- Distributed Jenkins Pipeline execution.
- Linux user and permission management.
- Agent workspace configuration.
- Jenkins node labels and executors.
- Agent secret rotation.
- Build monitoring and troubleshooting.
- CI/CD security fundamentals.

## 👨‍💻 About The Developer

Shubham Asalkar

DevOps & AWS Cloud Enthusiast | Computer Science Graduate

Interested in building practical projects using AWS, Linux, Docker, Kubernetes, Jenkins, and CI/CD automation.

Connect With Me

- GitHub: https://github.com/shubhamasalkar02
- LinkedIn: https://www.linkedin.com/in/shubham-asalkar-223281285/
- Email: shubhamasalkar02@gmail.com

🔗 Project Repository

GitHub: https://github.com/shubhamasalkar02/CodeAlpha-Jenkins-Remoting

---

<p align="center">
  <b>🚀 Built with Jenkins, Linux & DevOps Practices</b>
  <br>
  <i>CodeAlpha DevOps Internship – Task 2</i>
</p>
