# 💾 The Memory of Kubernetes: Persistent Storage

So far, our applications have been **Stateless**. If a Pod dies, it is replaced by a fresh, empty clone. Any file you wrote inside that container is **gone forever**.

But what if you are running a Database? Or a file server? You need **Persistence**.

In this atelier, we will face the "Amnesia Problem" and solve it using **PersistentVolumeClaims (PVC)**.

---

## 💥 Step 1: The "Amnesia" Problem (Demo)

Let's prove that containers lose data by default.

1.  **Run a simple pod**:

    ```bash
    kubectl run amnesiac-pod --image=alpine --restart=Never -- sh -c "echo 'I was here' > /data.txt && sleep 3600"
    ```

    _We created a file `/data.txt` inside the container._

2.  **Verify the file exists**:

    ```bash
    kubectl exec amnesiac-pod -- cat /data.txt
    ```

    _(Output: "I was here")_

3.  **Kill the pod**:

    ```bash
    kubectl delete pod amnesiac-pod
    ```

4.  **Recreate it**:
    Run the same command again, but without creating the file this time.

    ```bash
    kubectl run amnesiac-pod --image=alpine --restart=Never -- sleep 3600
    ```

5.  **Check for the file**:

    ```bash
    kubectl exec amnesiac-pod -- cat /data.txt
    ```

    **Result:** `cat: can't open '/data.txt': No such file or directory`.

    😱 **DATA LOST.** This is why you cannot just run a Database in a raw container.

---

## 🆚 Concept Comparison: Where does data live?

Before we fix it, let's clarify the differences between the storage types you might know:

| Storage Type                   | Visual Metaphor                                    | Lifetime                                                                                                          | Use Case                                                       |
| :----------------------------- | :------------------------------------------------- | :---------------------------------------------------------------------------------------------------------------- | :------------------------------------------------------------- |
| **1. Ephemeral (Container)**   | Writing on a Notepad 📝 inside a hotel room.       | **Dies with the Pod.** If the pod restarts or moves, the data is shredded.                                        | Temporary cache, scratch space (`/tmp`).                       |
| **2. HostPath (Bind Mount)**   | Plugging a USB stick into the **Physical Server.** | **Stuck to the Server.** If the Pod moves to a _different_ server (Node B), it can't see the USB stick on Node A. | Accessing node logs or Docker internals (rarely used in apps). |
| **3. Persistent Volume (PVC)** | A Network Drive / Dropbox ☁️.                      | **Independent.** The drive "floats" in the cluster. K8s attaches it to _wherever_ the Pod lands.                  | Databases, User Uploads, Critical State.                       |

**We want Option 3.** We want our data to survive even if the Pod moves to a completely different machine.

---

## 🧱 Step 2: The Solution (PVC)

We need a "Hard Drive" that exists _outside_ the pod. In Kubernetes, we don't ask for a specific disk; we ask for a "Claim".

"I need 1 Gigabyte of storage, I don't care where it comes from."

Create a file `storage-claim.yaml`:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: my-important-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 1Gi
```

**Apply it:**

```bash
kubectl apply -f storage-claim.yaml
```

**Verify:**

```bash
kubectl get pvc
```

_Status should be `Bound`. Kubernetes automatically provisioned a "Disk" (PersistentVolume) for you._

---

## 🔗 Step 3: The Mount (Connecting the Disk)

Now we create a Pod that uses this Claim. It mounts the "disk" to a specific folder path (e.g., `/app/data`).

Create `storage-pod.yaml`:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: storage-pod
spec:
  containers:
    - name: writer
      image: alpine
      # Use an infinite loop to keep the pod running
      command: ["/bin/sh", "-c", "sleep 3600"]
      volumeMounts:
        - mountPath: "/app/data"
          name: my-storage
  volumes:
    - name: my-storage
      persistentVolumeClaim:
        claimName: my-important-data
```

**Apply it:**

```bash
kubectl apply -f storage-pod.yaml
```

---

## ✍️ Step 4: The Proof (Write, Kill, Resurrection)

1.  **Write Data**:
    Let's write a file into that mounted directory.

    ```bash
    kubectl exec storage-pod -- sh -c "echo 'Artifacts from the Ancient World' > /app/data/legacy.txt"
    ```

2.  **Verify it's there**:

    ```bash
    kubectl exec storage-pod -- cat /app/data/legacy.txt
    ```

3.  **MURDER THE POD** 💀:
    Delete the pod. The container is destroyed. The process stops.

    ```bash
    kubectl delete pod storage-pod
    ```

4.  **Resurrection**:
    Apply the **exact same YAML** again to create a new pod instance.

    ```bash
    kubectl apply -f storage-pod.yaml
    ```

5.  **The Reveal**:
    Look inside the _new_ pod. Is the file there?

    ```bash
    kubectl exec storage-pod -- cat /app/data/legacy.txt
    ```

    🎉 **SUCCESS!** Output: `Artifacts from the Ancient World`.

    The file survived the death of the Pod because it lived in the **PersistentVolume**, not the Container.

---

## 🧹 Cleanup

Unlike Pods, Storage costs money (in the cloud) or disk space. Always clean up PVCs if you don't need them.

```bash
kubectl delete pod storage-pod
kubectl delete pvc my-important-data
# The 'amnesiac-pod' was already deleted or you can delete it now:
kubectl delete pod amnesiac-pod --ignore-not-found
```
