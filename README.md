# 🧠 Kubernetes Core Concepts: The Conceptual Guide

This guide connects all the dots from the practical labs. It serves as a dictionary and a mental model for understanding how Kubernetes objects fit together.

---

## 🏗️ The Big Picture

Kubernetes is built on a few simple objects that work together like Lego blocks.

```mermaid
graph TD
    User((User 👤)) -->|Traffic| SVC[Service 🚦]
    SVC -->|Load Balances| POD1[Pod 1 📦]
    SVC -->|Load Balances| POD2[Pod 2 📦]

    DEP[Deployment 👮‍♂️] -->|Manages| POD1
    DEP -->|Manages| POD2

    CM[ConfigMap 📝] -.->|Injects Config| POD1
    CM -.->|Injects Config| POD2

    PVC[PersistentVolumeClaim 💾] <==>|Mounts Storage| POD1
    PVC <==>|Mounts Storage| POD2
```

---

## 📦 1. Pod (The Atom)

- **What is it?**: The smallest deployable unit in Kubernetes. It wraps one (or sometimes more) containers.
- **Metaphor**: A **Single Bee** 🐝.
- **Properties**:
  - **Mortal**: If it dies, it is gone. It is never "restarted"; it is replaced by a new bee.
  - **Ephemeral IP**: It gets an IP address, but that IP changes every time it is replaced.
- **Why not use them directly?**: You don't manage bees individually; you manage the hive.

---

## 👮‍♂️ 2. Deployment (The Manager)

- **What is it?**: A controller that manages a set of Pods. You tell it _what_ you want (desired state), and it ensures the cluster matches it.
- **Metaphor**: The **Hive Queen** 👑 or a **Factory Manager**.
- **Key Responsibilities**:
  - **Self-Healing**: "I want 3 bees." If one dies, the Deployment notices and creates a new one 1 millisecond later.
  - **Scaling**: Change "3 replicas" to "10 replicas" instantly.
  - **Rolling Updates**: Replaces v1 pods with v2 pods gradually (one by one) to ensure zero downtime.

---

## 🚦 3. Service (The Receptionist)

- **What is it?**: A stable network abstraction. It gives you a **Static IP** and a **DNS Name** that never changes, even if the backend Pods usually die and change IPs.
- **Metaphor**: A **Reception Desk** or **Phone Number**.
- **How it works**:
  1.  You call the Service (e.g., `my-service`).
  2.  The Service looks up which Pods are alive and healthy.
  3.  It forwards your request to one of them (Load Balancing).

| Service Type     | Description                                                                            |
| :--------------- | :------------------------------------------------------------------------------------- |
| **ClusterIP**    | (Default) Internal only. Only other pods can reach it.                                 |
| **NodePort**     | Opens a specific port (e.g., 30001) on every server in the cluster.                    |
| **LoadBalancer** | Requests a real external IP (from Google/AWS/Azure) to expose the app to the internet. |

---

## 📝 4. ConfigMap (The Settings)

- **What is it?**: A way to store configuration data (key-value pairs) separately from the application code / Docker image.
- **Metaphor**: **Post-it Notes** 🗒️ you stick on the container.
- **Use Case**:
  - Changing the background color of a website without rebuilding the Docker image.
  - Setting `DATABASE_URL` depending on if you are in Dev or Prod.
- **Power Move**: You can mount a ConfigMap as a file (like `index.html`), effectively injecting files into containers at runtime.

---

## 💾 5. PersistentVolumeClaim - PVC (The Hard Drive)

- **What is it?**: A request for permanent storage.
- **Metaphor**: An **External Hard Drive** or **USB Stick** 💾.
- **The Problem**: Pods are amnesiac. If a Pod restarts, file changes are lost.
- **The Solution**: A PVC attaches a physical disk to the Pod. If the Pod dies and moves to another server, the PVC "follows" it and re-attaches, preserving your data.

---

## 📈 6. HPA - Horizontal Pod Autoscaler (The Brain)

- **What is it?**: A controller that automatically adjusts the number of replicas in a Deployment based on metrics (like CPU or Memory usage).
- **Metaphor**: A **Thermostat** 🌡️.
- **Logic**: "If CPU usage > 50%, add more pods. If CPU usage < 10%, remove pods."

---

## ⚡ Cheat Sheet Summary

| Concept        | "I want to..."                  | Command                         |
| :------------- | :------------------------------ | :------------------------------ |
| **Pod**        | Run a quick test container.     | `kubectl run ...`               |
| **Deployment** | Run an application permanently. | `kubectl create deployment ...` |
| **Service**    | Expose an app to the network.   | `kubectl expose deployment ...` |
| **Scale**      | Change number of copies.        | `kubectl scale ...`             |
| **Logs**       | See what's happening.           | `kubectl logs ...`              |
| **Exec**       | Go inside the container.        | `kubectl exec -it ... -- sh`    |
