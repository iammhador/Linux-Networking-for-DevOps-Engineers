# ⚙️ COURSE 3: THE DEVOPS CONNECTION
*A Complete, In-Depth Offline Study Guide*

Welcome to Course 3. This is where we bring everything together.
You now understand how the Linux Engine works (Course 1), and how the Networking Roads connect them (Course 2).
Now, let's look at how a DevOps pipeline actually drives the car.

---

## 26. Linux + Networking in DevOps Workflows

### The DevOps Pipeline Diagram
Here is how code flows from a Developer's laptop to Production, and how Linux and Networking power every single step.

```text
┌──────────────────────────────────────────────────────────────────────┐
│                        DEVOPS PIPELINE                               │
│                                                                      │
│  Phase 1:      Phase 2:        Phase 3:             Phase 4:         │
│  Developer     CI/CD Server    Container Registry   Production Env.  │
│  (Laptop)──────►(Jenkins/GH)───►(Docker Hub)────────►(K8s Cluster)   │
└──────────────────────────────────────────────────────────────────────┘
```

### Phase 1: The Developer's Laptop
A developer writes Python code for a new web feature.
*   **Linux Skill Used:** They use Bash commands (`git commit`, `git push`) to push the code up to GitHub.
*   **Networking Skill Used:** Their laptop uses **DNS** to find GitHub's IP address, and establishes an encrypted **HTTPS** connection over port 443 to transmit the code securely.

### Phase 2: The Continuous Integration (CI) Server
GitHub receives the code, and triggers a webhook to a CI server (like Jenkins or GitHub Actions).
*   **Linux Skill Used:** The CI server spins up an isolated Linux container. It runs a massive **Bash Script** that uses **Package Managers** (`pip install` or `npm install`) to download testing dependencies. It compiles the code and runs unit tests.
*   **Networking Skill Used:** If the tests pass, Jenkins must build a Docker image and push it to a Private Docker Registry (like AWS ECR). It must use secure **API Tokens** over HTTPS to authenticate.

### Phase 3: The Containerization Magic
Under the hood, Docker is simply a brilliant wrapper around primitive Linux features.
*   **Linux Skill Used:** Docker uses Linux `Namespaces` to trick the Python app into thinking it's the only process running on the server (PID 1). It uses Linux `cgroups` (Control Groups) to ensure the container cannot consume more than 512MB of RAM, preventing it from crashing the host server.
*   **Linux File System Used:** Docker uses OverlayFS to layer the filesystem. The bottom layer is a basic Alpine Linux OS, the next layer adds Python, and the top layer adds your app's code.

### Phase 4: Production Deployment (Kubernetes)
The CI server sends a command to Kubernetes to pull the new Docker container and run it on the massive production servers.
*   **Linux Skill Used:** Using **SSH** and **Keys**, an automation tool like Ansible or Terraform communicates with the cloud servers to ensure they are configured correctly with the right systemd services running.
*   **Networking Skill Used:** The new Pod boots up. Kubernetes assigns it a dynamic **Private IP Address** using its internal CNI (Container Network Interface).
*   **Load Balancing Used:** The Kubernetes **Ingress Controller** notices the new Pod is alive. It updates its internal Nginx configuration and begins routing live user HTTP traffic to via **Reverse Proxy** rules.
*   **Firewalls Used:** AWS **Security Groups** ensure that ONLY the Load Balancer is legally allowed to talk to the web Pods on Port 80.

---

## Conclusion: Diagnosing an Outage (The DevOps Mindset)
Imagine it is 3:00 AM. PagerDuty goes off. "Users cannot log in to the application."
A Junior developer assumes the Python code is broken.
A Senior DevOps Engineer works through the stack systematically:

1.  **Is it a DNS issue?** Run `dig api.myapp.com`. Is it resolving to the correct Load Balancer IP? *Yes.*
2.  **Is it a Load Balancer issue?** Run `curl -v https://api.myapp.com`. Does the Load Balancer return a `502 Bad Gateway`? *Yes. This means the Load Balancer cannot reach the backend server.*
3.  **Is it a Firewall issue?** SSH into the Load Balancer. Run `nc -zv 10.0.1.50 8080` to test if you can reach the backend Node server. *It succeeds. The firewall is open.*
4.  **Is it a Linux Process issue?** SSH into the backend server (`10.0.1.50`). Run `systemctl status node-api`. *It says "Running".*
5.  **Is it a Resource issue?** Run `top` or check `free -h`. *Memory is at 100%.*
6.  **The Root Cause:** The server is out of memory (OOM). The Linux Kernel's OOM-Killer froze the Node.js process. It claims it is "running" via systemctl, but it is actually frozen and cannot accept HTTP requests from the Load Balancer, causing the `502 Bad Gateway`.
7.  **The Fix:** You run `kill -9 <PID>` to terminate the frozen Node process. `systemd` immediately restarts a fresh, clean process. The memory drops to 10%, the LB reconnects, and the outage is resolved.

**This is why you learned Linux and Networking.** Not to pass an exam, but to see through the matrix when production breaks. You are now equipped with the fundamental knowledge required to master Docker, Kubernetes, Terraform, and CI/CD pipelines.

Keep practicing. Build things, break them, and use these tools to figure out why they broke.
Good luck! 🐧🌐🚀
