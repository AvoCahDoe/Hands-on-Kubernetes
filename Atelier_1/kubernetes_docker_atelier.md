# 🚀 From Code $\rightarrow$ Docker $\rightarrow$ Kubernetes: The DevOps Atelier

Welcome to this interactive atelier! We will embark on a journey through the modern DevOps workflow. By the end of this guide, you will have built a custom web application, packaged it into a portable container, and orchestrated it using Kubernetes.

## 🌟 Motivation: Why Kubernetes?

Before we dive into the code, let's understand **why** we are doing this.

### The Docker Revolution

Docker solved the **packaging** problem. It famously allowed developers to say, _"It works on my machine!"_ and guarantee it works on the server too. It bundles code, runtime, and dependencies into a single "Image".

### The Kubernetes (K8s) Necessity

But what happens when you have **100 containers**? Or when one crashes at 3 AM? Or when your app goes viral and you need 50 more instances instantly?

**This is where Kubernetes shines.** It is not just about running containers; it's about **orchestrating** them.

| Feature            | The Problem                                | The Kubernetes Solution                                                                |
| :----------------- | :----------------------------------------- | :------------------------------------------------------------------------------------- |
| **Self-Healing**   | A server or app crashes manually.          | K8s automatically restarts failed containers or kills unresponsive ones.               |
| **Auto-Scaling**   | Traffic spikes crash your single server.   | K8s detects load and spins up new replicas instantly.                                  |
| **Load Balancing** | Distributing users across servers is hard. | K8s intelligently distributes network traffic so the deployment is stable.             |
| **Rollouts**       | Updating an app causes downtime.           | K8s progressively updates containers (rolling updates) so users never notice a hiccup. |

### The Workflow

We will simulate a mini production environment right on your machine.

```mermaid
graph LR
    A[Code 💻] -->|Create| B[Docker Image 📦]
    B -->|Build & Tag| C[Local Registry 🗄️]
    C -->|Load| D[Kubernetes ☸️]
    D -->|Deploy| E[Running Pod 🚀]
```

---

## 🛠️ Prerequisites

- **Docker** Installed and running.
- **Kubernetes Environment**: Minikube (recommended) or Docker Desktop with K8s enabled.
- **Terminal**: PowerShell or Bash.

---

## 📍 Step 1: The Code (Create your App)

First, we need existing software to deploy. We will create a clean, custom HTML page.

1.  **Create a new workspace**:

    ```bash
    mkdir k8s-docker-lab
    cd k8s-docker-lab
    ```

2.  **Create information**:
    Create a file named `index.html` with the following content:

    ```html
    <!-- index.html -->
    <!DOCTYPE html>
    <html>
      <body>
        <div
          style="text-align: center; margin-top: 20%; font-family: sans-serif;"
        >
          <h1 style="color: #326CE5;">Hello/Bonjour from Kubernetes! ☸️</h1>
          <p>I am running inside a Docker container, orchestrated by K8s.</p>
        </div>
      </body>
    </html>
    ```

---

## 📦 Step 2: The Package (The Dockerfile)

We need to tell Docker how to "wrap" this application. We will use `nginx`, a high-performance web server, as our base.

Create a file named `Dockerfile` (no extension):

```dockerfile
# Dockerfile
# Start from the official lightweight Nginx image
FROM nginx:alpine

# Copy our custom HTML file to the specific folder where Nginx looks for content
COPY index.html /usr/share/nginx/html/index.html
```

---

## 🏗️ Step 3: The Build (Create the Image)

Now we "bake" the code and configuration into an immutable image.

Run the following command in your terminal:

```bash
docker build -t my-custom-site:v1 .
```

- `-t my-custom-site:v1`: We tag the image with a name and version.
- `.`: Context is the current directory.

**Verify it worked:**

```bash
docker images
```

_You should see `my-custom-site` with tag `v1` in the list._

---

## 🤝 Step 4: The Handoff (The "Local" Trick)

🔴 **STOP & READ CAREFULLY** 🔴

By default, Kubernetes looks for images on the internet (Docker Hub). It has no idea you just built an image on your laptop's local Docker daemon. We must manually transfer it.

**Choose your tool:**

### Option A: Minikube (Most Common)

Transfer the image from your Docker daemon to Minikube's internal Docker daemon:

```bash
minikube image load my-custom-site:v1
```

### Option B: Kind

```bash
kind load docker-image my-custom-site:v1
```

### Option C: Docker Desktop

If you are using Docker Desktop with Kubernetes enabled, you can **skip this step**.

**Why?**
Docker Desktop is unique because the Docker daemon you use to build images (`docker build`) is the **same** daemon that its internal Kubernetes cluster uses. There is no need to "load" or "push" images.

**How to verify Kubernetes is running in Docker Desktop:**

1.  Look for the Kubernetes icon (☸️) in the bottom-left corner of the Docker Dashboard. It should be green.
2.  If it's not enabled:
    - Open Docker Desktop Settings (Gear Icon).
    - Go to **Kubernetes**.
    - Check **Enable Kubernetes**.
    - Click **Apply & Restart** (this takes a few minutes).
3.  Verify your context is set to Docker Desktop:
    ```bash
    kubectl config use-context docker-desktop
    ```

---

## ☸️ Step 5: Run in Kubernetes

Now the magic happens. We tell Kubernetes to summon a "Pod" (the smallest unit in K8s) running our container.

Execute this command:

```bash
kubectl run my-site --image=my-custom-site:v1 --image-pull-policy=Never
```

### 💡 Why `--image-pull-policy=Never`?

This is crucial for local development. It forces Kubernetes to use the **local image** we just loaded. If you omit this, K8s will try to pull `my-custom-site` from the public internet, fail, and give you an `ErrImagePull` error.

**Check the status:**

```bash
kubectl get pods
```

_You should see `STATUS: Running`._

---

## 🧪 Step 6: The Test

Your pod is running in the cluster, but it's isolated on a private network. Let's create a tunnel to access it.

**Port Forwarding:**

```bash
kubectl port-forward pod/my-site 8080:80
```

**View the Result:**
Open your browser and navigate to: [http://localhost:8080](http://localhost:8080)

🎉 **Success!** You should see your custom HTML page served from inside the cluster.

---

## 🧹 Step 7: Clean Up

A good engineer always cleans up resources.

1.  **Delete the Pod**:
    ```bash
    kubectl delete pod my-site
    ```
2.  **Remove the Local Image** (Optional):
    ```bash
    docker rmi my-custom-site:v1
    ```

---

## 📝 Summary

You have successfully closed the loop!

1.  **Code**: Wrote `index.html`.
2.  **Build**: Created a Docker Image.
3.  **Ship**: Loaded it into the Cluster.
4.  **Run**: Scheduled it with `kubectl`.

This is the fundamental building block of cloud-native engineering. In the real world, you would use `Deployments` instead of raw Pods for scaling, and `Services` instead of port-forwarding for networking, but the core concept remains the same.
