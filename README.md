🚀 CodeAlpha DevOps Internship – Task 2

⚙️ Jenkins Remoting – Distributed Build System

<p align="center">
  <img src="https://img.shields.io/badge/Jenkins-Remoting-D24939?logo=jenkins&logoColor=white" />
  <img src="https://img.shields.io/badge/Linux-Ubuntu-E95420?logo=ubuntu&logoColor=white" />
  <img src="https://img.shields.io/badge/Java-21-orange?logo=openjdk&logoColor=white" />
  <img src="https://img.shields.io/badge/CodeAlpha-DevOps_Internship-blue" />
</p><p align="center">
  <b>Connect | Distribute | Execute | Secure</b>
</p>---

📌 1. Project Overview

This project demonstrates Jenkins Remoting by connecting a central Jenkins Controller with two remote Jenkins Agents.

The main objective is to distribute build workloads across multiple Jenkins nodes, execute pipeline stages remotely, and improve security through Linux user isolation.

The project implements a three-node Jenkins environment consisting of one Controller and two remote Agents. Jenkins Pipeline is used to execute build stages on the Controller and both remote Agents.

Internship: CodeAlpha – DevOps Internship
Task: Task 2 – Jenkins Remoting
Project Type: Hands-on DevOps Project
Author: Shubham Asalkar

---

⭐ 2. Project Highlights

- ⚙️ Configured Jenkins Controller and two Remote Agents.
- 🔗 Established Jenkins Remoting connections using Inbound Agents.
- 🖥️ Connected multiple Jenkins nodes to a central Controller.
- 🚀 Implemented a three-node distributed Jenkins Pipeline.
- 🔄 Executed build stages across Controller and Remote Agents.
- 🔐 Created separate Linux users for each remote Agent.
- 📁 Configured independent Agent workspaces.
- 🔑 Regenerated Agent Secrets and reconnected both Agents.
- ✅ Verified successful distributed pipeline execution.

---

🛠️ 3. Technologies & Tools

Technology| Purpose
Jenkins| CI/CD automation
Jenkins Remoting| Controller-Agent communication
Jenkins Pipeline| Distributed build execution
Java| Jenkins Agent runtime
Ubuntu WSL| Linux environment
Bash| Linux commands and administration
Git| Version control
GitHub| Source code hosting

---

🏗️ 4. Project Architecture

                    Developer
                        |
                        v
                 Jenkins Controller
                   (Built-in Node)
                        |
                Jenkins Remoting
                        |
             -------------------------
             |                       |
             v                       v
       Remote Agent 1          Remote Agent 2
       remote-agent            remote-agent-2
             |                       |
             v                       v
       Linux User 1             Linux User 2
       jenkins-agent1           jenkins-agent2
             |                       |
             v                       v
       Independent              Independent
       Workspace                Workspace
             |                       |
             -------------------------
                        |
                        v
              Distributed Build
                  Execution
                        |
                        v
                Pipeline SUCCESS

Note: Both remote Agents were configured on the same Ubuntu WSL host. They use separate Linux accounts and workspaces.

---

📁 5. Project Structure

CodeAlpha-Jenkins-Remoting/
│
├── screenshots/
│   ├── 01_Controller_Dashboard.png
│   ├── 02_Agent1_Configuration.png
│   ├── 03_Agent2_Configuration.png
│   ├── 04_Both_Agents_Online.png
│   ├── 05_Controller_Build_Success.png
│   ├── 06_Agent1_Build_Success.png
│   ├── 07_Agent2_Build_Success.png
│   └── 08_Three_Node_Distributed_Build.png
│
├── Jenkinsfile
├── .gitignore
└── README.md

---

⚙️ 6. Jenkins Controller & Agent Configuration

Jenkins Controller

The Jenkins Controller manages jobs, schedules builds, and coordinates execution across the connected nodes.

Remote Agent 1

Configuration| Value
Node Name| CodeAlpha-Remote_Agent
Label| remote-agent
Executors| 2
Linux User| jenkins-agent1
Remote Root| /home/jenkins-agent1/agent
Connection| Inbound Agent

Remote Agent 2

Configuration| Value
Node Name| CodeAlpha-Remote_Agent-2
Label| remote-agent-2
Executors| 2
Linux User| jenkins-agent2
Remote Root| /home/jenkins-agent2/agent
Connection| Inbound Agent

Both remote Agents were successfully connected to the Jenkins Controller.

---

🚀 7. Jenkins Remoting Implementation

Step 1: Jenkins Controller Setup

- Installed and configured Jenkins.
- Accessed Jenkins Dashboard.
- Verified the built-in Controller node.

Step 2: Create Remote Agents

Created two permanent Jenkins inbound Agents with separate labels and executor configurations.

Step 3: Configure Linux Users

Created dedicated Linux users:

sudo adduser jenkins-agent1
sudo adduser jenkins-agent2

Step 4: Configure Independent Workspaces

sudo mkdir -p /home/jenkins-agent1/agent
sudo mkdir -p /home/jenkins-agent2/agent

Set directory ownership:

sudo chown -R jenkins-agent1:jenkins-agent1 /home/jenkins-agent1
sudo chown -R jenkins-agent2:jenkins-agent2 /home/jenkins-agent2

Step 5: Connect Remote Agents

Connected both Agents to the Jenkins Controller using inbound agent connections.

WebSocket-based communication was used for Agent connectivity.

Step 6: Verify Agent Connections

Verified that both remote Agents were online in the Jenkins Nodes dashboard.

---

📜 8. Jenkins Pipeline Configuration

Created a Jenkins Pipeline to distribute execution across three Jenkins nodes.

Pipeline Execution Stages

Stage| Execution Node
Controller Build| Built-in Controller
Remote Agent 1 Build| CodeAlpha-Remote_Agent
Remote Agent 2 Build| CodeAlpha-Remote_Agent-2

The pipeline uses node labels to schedule execution on the intended Jenkins nodes.

Pipeline Verification

The build execution was verified through Jenkins Console Output.

Each stage displayed its execution node and Linux user identity.

Expected final result:

Finished: SUCCESS

---

🔐 9. Security & Node Isolation

Security was improved using separate Linux accounts and independent workspaces.

Security Implementation

- Created dedicated Linux users for both remote Agents.
- Configured separate workspace directories.
- Verified Linux user identities.
- Regenerated both Jenkins Agent Secrets.
- Reconnected both Agents using their new authentication secrets.
- Verified that both Agents were online.
- Executed the final distributed pipeline successfully.

Linux User Verification

id jenkins-agent1
id jenkins-agent2

Workspace Verification

ls -ld /home/jenkins-agent1/agent
ls -ld /home/jenkins-agent2/agent

Security Note: Agent authentication secrets are not included in this repository.

---

🧪 10. Distributed Build Testing

The distributed pipeline was tested across the following Jenkins nodes:

1. Jenkins Controller
2. Remote Agent 1
3. Remote Agent 2

Verification Checklist

- ✅ Controller build executed successfully.
- ✅ Remote Agent 1 build executed successfully.
- ✅ Remote Agent 2 build executed successfully.
- ✅ Linux user identities verified.
- ✅ Both remote Agents showed Online status.
- ✅ Final three-node pipeline completed successfully.

---

📸 11. Project Screenshots

1. Jenkins Controller Dashboard

<img src="./screenshots/01_Controller_Dashboard.png" alt="Jenkins Controller Dashboard" width="100%">2. Remote Agent 1 Configuration

<img src="./screenshots/02_Agent1_Configuration.png" alt="Agent 1 Configuration" width="100%">3. Remote Agent 2 Configuration

<img src="./screenshots/03_Agent2_Configuration.png" alt="Agent 2 Configuration" width="100%">4. Both Remote Agents Online

<img src="./screenshots/04_Both_Agents_Online.png" alt="Both Agents Online" width="100%">5. Controller Build Success

<img src="./screenshots/05_Controller_Build_Success.png" alt="Controller Build Success" width="100%">6. Remote Agent 1 Build Success

<img src="./screenshots/06_Agent1_Build_Success.png" alt="Remote Agent 1 Build Success" width="100%">7. Remote Agent 2 Build Success

<img src="./screenshots/07_Agent2_Build_Success.png" alt="Remote Agent 2 Build Success" width="100%">8. Three-Node Distributed Build

<img src="./screenshots/08_Three_Node_Distributed_Build.png" alt="Three Node Distributed Build" width="100%">---

⚠️ 12. Project Limitations

- Both remote Agents were hosted on the same Ubuntu WSL machine.
- Separate physical machine execution was not tested.
- Different CPU architectures such as x86_64 and ARM64 were not tested.
- Linux user isolation and separate Agent workspaces were implemented, but this does not provide complete virtual machine or container-level isolation.

These limitations are documented to accurately represent the tested environment.

---

🎓 13. Learning Outcomes

Through this hands-on project, I gained practical experience in:

- Jenkins Controller and Agent architecture.
- Jenkins Remoting and inbound Agent connections.
- Jenkins Pipeline configuration.
- Distributed build execution.
- Jenkins node labels and executors.
- Linux user and workspace management.
- Agent authentication and secret rotation.
- Build execution monitoring and troubleshooting.
- CI/CD infrastructure and security fundamentals.

---

👨‍💻 14. About the Developer

Shubham Asalkar

☁️ DevOps & AWS Cloud Enthusiast
🚀 Aspiring DevOps Engineer

Internship: CodeAlpha – DevOps Internship
Project: Task 2 – Jenkins Remoting

---

<p align="center">
  ⭐ Built as a hands-on DevOps learning project ⭐
</p>
