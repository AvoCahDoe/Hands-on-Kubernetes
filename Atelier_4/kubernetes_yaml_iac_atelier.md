# 📄 Declarative Kubernetes: YAML & ConfigMaps

In the previous steps, we used "Imperative" commands (`kubectl run`, `kubectl scale`). This is like using a remote control: you press buttons to make things happen.

But in the real world, we use **Infrastructure as Code**. We write "Declarative" YAML files that describe the _dream state_ of our system, and Kubernetes works tirelessly to make that dream a reality.

In this atelier, we will:

1.  Stop using `kubectl run`.
2.  Define our app in a **YAML Manifest**.
3.  **HACK THE SYSTEM**: We will update our website's content **without** rebuilding the Docker image, using **ConfigMaps**.

---

## 🛑 Step 0: Clean Slate

Let's clear the clutter so we can build it the "Pro" way.

```bash
kubectl delete deployment my-deployment
kubectl delete service my-service
```

_(It's okay if it says "Configuration not found" if you already deleted them)_

---

## 📝 Step 1: The ConfigMap (The "Content")

Usually, if you want to change your `index.html`, you have to rebuild the Docker image. But what if we treat the HTML _as configuration_?

We will create a **ConfigMap**. Think of this as a virtual file stored in Kubernetes.

Create a file named `k8s-site-config.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: website-content
data:
  # We are literally storing the HTML file inside this YAML key!
  index.html: |
    <!DOCTYPE html>
    <html>
    <body style="background-color: #1a1a1a; color: white; display: flex; justify-content: center; align-items: center; height: 100vh; font-family: sans-serif;">
        <div style="text-align: center; border: 2px solid #50fa7b; padding: 40px; border-radius: 10px;">
            <h1 style="color: #50fa7b;">🚀 Powered by Kubernetes YAML</h1>
            <p>This content lives in a ConfigMap, not the Docker Image!</p>
            <p>We can update this text <b>instantly</b>.</p>
        </div>
    </body>
    </html>
```

**Apply it:**

```bash
kubectl apply -f k8s-site-config.yaml
```

---

## 🏗️ Step 2: The Deployment YAML (The "Blueprint")

Now we write the blueprint for our application. We will use the standard `nginx` image, but we will **overwrite** its default `index.html` with our ConfigMap!

Create a file named `k8s-deployment.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: yaml-website
spec:
  replicas: 2
  selector:
    matchLabels:
      app: my-yaml-site
  template:
    metadata:
      labels:
        app: my-yaml-site
    spec:
      containers:
        - name: nginx
          image: nginx:alpine # We are using the geneic public image!
          ports:
            - containerPort: 80
          # MAPPING THE MAGIC VOLUME
          volumeMounts:
            - name: html-volume
              mountPath: /usr/share/nginx/html
      volumes:
        - name: html-volume
          configMap:
            name: website-content
```

**Apply it:**

```bash
kubectl apply -f k8s-deployment.yaml
```

_Wait, did you see that? We didn't build a Docker image! We used the public `nginx:alpine` image but injected our own personality into it via YAML._

---

## 🔌 Step 3: The Service YAML (The "Front Door")

We need a stable IP address for our pods.

Create a file named `k8s-service.yaml`:

```yaml
apiVersion: v1
kind: Service
metadata:
  name: yaml-service
spec:
  type: LoadBalancer
  selector:
    app: my-yaml-site # Must match the Deployment label!
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
```

**Apply it:**

```bash
kubectl apply -f k8s-service.yaml
```

---

## 🧪 Step 4: Test the Injection

1.  **Open the tunnel**:
    ```bash
    kubectl port-forward service/yaml-service 9090:80
    ```
2.  **View the site**: [http://localhost:9090](http://localhost:9090)

You should see the "🚀 Powered by Kubernetes YAML" page.

---

## ⚡ Step 5: The "Hot Swap" (The Magic Trick)

Now, let's update the website **without** touching Docker, without building images, and without restarting deployments.

1.  **Edit local file**: Open `k8s-site-config.yaml`.
2.  **Change the content**: Change "Powered by Kubernetes YAML" to "**UPDATED LIVE via ConfigMap**".
3.  **Apply the change**:
    ```bash
    kubectl apply -f k8s-site-config.yaml
    ```
4.  **Force Refresh**: Kubernetes updates the volume automatically (it can take ~60 seconds for the cache to clear) OR you can force a quick restart to pick it up instantly:
    ```bash
    kubectl rollout restart deployment/yaml-website
    ```
5.  **Check Browser**: Refresh [http://localhost:9090](http://localhost:9090).

**Boom.** The text changed. You successfully separated **Code** (Nginx server) from **Configuration** (HTML content).

---

## 🧠 Why is this useful?

In a real app, this isn't used for HTML. It's used for:

- Database Connection Strings.
- Feature Flags.
- Environment Variables options (`DEV` vs `PROD`).

This allows you to move the _exact same Docker image_ from Testing to Production, just by swapping the ConfigMap!
