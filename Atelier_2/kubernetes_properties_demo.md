# ⚡ Kubernetes Superpowers: Practical Demos

Now that you've run a single container, it's time to unlock the real power of Kubernetes. A single `Pod` is just a container. A `Deployment` is what gives you superpowers.

In this lab, we will demonstrate **Self-Healing**, **Scaling**, **Load Balancing**, and **Rolling Updates** using the image you built in the previous step.

---

## 🛠️ Setup: Upgrade to a Deployment

First, we need to delete our simple pod and create a legitimate **Deployment**. Deployments manage Pods for you.

1.  **Clean up previous lab**:

    ```bash
    kubectl delete pod my-site
    ```

2.  **Create the Deployment**:

    ```bash
    kubectl create deployment my-deployment --image=my-custom-site:v1 --replicas=3
    ```

    _Note: We are starting with 3 clones (replicas) immediately!_

3.  **Patch for Local Image** (Important!):
    Because we are using a local image, we must tell the deployment not to try downloading it.
    ```bash
    kubectl patch deployment my-deployment -p '{"spec":{"template":{"spec":{"containers":[{"name":"my-custom-site","imagePullPolicy":"Never"}]}}}}'
    ```

---

## 🔮 Property 1: Self-Healing (The "Immortal" App)

Kubernetes guarantees your desired state. You asked for 3 replicas. If one dies, K8s replaces it instantly.

1.  **Watch the pods**:
    Open a new terminal window and run:

    ```bash
    kubectl get pods -w
    ```

    _Keep this running to see the magic happen._

2.  **Kill a Pod**:
    In your main terminal, pick one of the pod names (e.g., `my-deployment-xxxx`) and force delete it:

    ```bash
    kubectl delete pod my-deployment-[YOUR_POD_ID]
    ```

3.  **Observe**:
    Look at the "Watch" window. You will see:
    - `Terminating`: The pod you killed dies.
    - `Pending/ContainerCreating`: **Instantly**, a NEW pod is spun up to replace it.
    - `Running`: The system heals itself back to 3 replicas.

---

## ⚖️ Property 2: Load Balancing (The "Traffic Cop")

We have 3 pods. How do we access them? We don't talk to pods directly; we talk to a **Service**. The Service distributes traffic to whatever pods are alive.

1.  **Create a Service**:

    ```bash
    kubectl expose deployment my-deployment --type=LoadBalancer --port=80 --name=my-service
    ```

2.  **See the Distribution**:
    Check the "Endpoints" (the actual pods the service is pointing to):

    ```bash
    kubectl get endpoints my-service
    ```

    _You will see 3 IP addresses listing under `ENDPOINTS`. The Service balances traffic across these 3 IPs._

3.  **The "Sticky" Problem**:
    If you used `port-forward`, you likely noticed **traffic stuck to one pod**.
    _Why?_ `kubectl port-forward` establishes a persistent connection to a single pod. It is a debugging tool, not a load balancer.

4.  **The Real Test (Internal Traffic)**:
    To see Kubernetes actually balance traffic, we must act like we are inside the cluster. We will create a temporary "hacker" pod to send traffic to the Service properly.

    **Step A: Watch the Logs**
    Keep your log terminal running:

    ```bash
    kubectl logs -l app=my-deployment -f --prefix
    ```

    **Step B: Launch the Load Generator**
    In a **new terminal**, run this command to launch a temporary container inside the cluster and fire 10 requests at `my-service`:

    ```bash
    kubectl run -i --rm --tty load-generator --image=busybox --restart=Never -- sh -c "for i in 1 2 3 4 5 6 7 8 9 10; do wget -q -O- http://my-service > /dev/null; echo 'Hit Service'; done"
    ```

    _Result:_ Watch the log terminal now. Since the traffic is coming from _inside_ the cluster (via the Service VIP), Kubernetes will distribute it. You should see different Pod IDs handling the requests!\_

---

## 📈 Property 3: Instant Scaling (The "Clone Army")

Your app went viral! 3 replicas aren't enough. You need 10.

1.  **Scale Up**:

    ```bash
    kubectl scale deployment/my-deployment --replicas=10
    ```

2.  **Verify**:

    ```bash
    kubectl get pods
    ```

    _Boom. 10 instances running. Traffic is now balanced across all 10._

3.  **Scale Down**:
    Traffic died down? Save money.
    ```bash
    kubectl scale deployment/my-deployment --replicas=2
    ```

---

## 🚀 Property 3a: Auto-Scaling (The "Smart" Army)

Manual scaling (`kubectl scale`) is cool, but **Auto-Scaling** is smarter. We want Kubernetes to detect CPU Usage and create pods automatically.

**Note:** accurate auto-scaling requires the "Metrics Server", which is an addon.

1.  **Requirement (Metrics Server)**:
    Auto-scaling needs a "thermometer" to check CPU temperature. This is called the **Metrics Server**.

    _On Docker Desktop, this is not always installed by default. We will proceed to create the rule to learn the syntax. If you see `<unknown>` in the status later, it means the server is missing, but the HPA object is still valid._\_

2.  **Set the Rule (HPA)**:
    "If CPU goes over 50%, scale up to 10 pods."

    ```bash
    # First, we must limit CPU so K8s knows what "50%" means
    kubectl set resources deployment my-deployment --requests=cpu=50m

    # Creates the Autoscaler
    kubectl autoscale deployment my-deployment --cpu-percent=50 --min=2 --max=10
    ```

3.  **Verify**:

    ```bash
    kubectl get hpa -w
    ```

    _Keep this terminal open._

4.  **The Stress Test (Trigger the Scale Up)**:
    We need to create massive traffic to spike the CPU.
    Open a **new terminal** and run an infinite loop generator inside the cluster:

    ```bash
    kubectl run -i --tty load-generator --rm --image=busybox --restart=Never -- /bin/sh -c "while true; do wget -q -O- http://my-service; done"
    ```

    _Go back to your HPA terminal._

    - You will see TARGETS go from `0%/50%` to `200%/50%` or higher.
    - You will see `REPLICAS` jump from `1` -> `4` -> `8` -> `10`.
    - Use `kubectl get pods` to see the new army being born!
    - _To stop: Ctrl+C the load generator._\_

---

## 🔄 Property 4: Rolling Updates (Zero-Downtime)

You have a new version of the website. In the old days, you'd shut down the server to upload new files (Downtime 😱). K8s changes the tires while the car is moving.

1.  **Create Version 2**:
    Modify your `index.html` to say "Version 2" and build a new image:

    ```bash
    docker build -t my-custom-site:v2 .
    # (Docker Desktop users: You are done. Minikube users: 'minikube image load my-custom-site:v2')
    ```

2.  **Trigger the Update**:
    Tell Kubernetes to change the image.

    ```bash
    kubectl set image deployment/my-deployment my-custom-site=my-custom-site:v2
    ```

3.  **Watch the Rollout**:

    ```bash
    kubectl rollout status deployment/my-deployment
    ```

    _Kubernetes will create a v2 pod, wait for it to be ready, kill a v1 pod, and repeat. Use `kubectl get pods` to see v1 terminating while v2 is creating._

4.  **Oops! A Bug? Rollback!**:
    Was v2 broken? Undo the entire deployment instantly:
    ```bash
    kubectl rollout undo deployment/my-deployment
    ```

---

## 🧹 Cleanup

```bash
kubectl delete service my-service
kubectl delete deployment my-deployment
```
