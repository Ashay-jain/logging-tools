# 📊 Kubernetes Logging Stack (EFK Stack)

This repository contains Kubernetes manifests to deploy a full **EFK (Elasticsearch, Fluentd, Kibana)** logging stack.  
It enables centralized logging, storage, and visualization of logs from all pods in your Kubernetes cluster.

---

## 🚀 Features

- **Elasticsearch** – Centralized log storage and search engine  
- **Fluentd** – Collects and ships logs from all pods  
- **Kibana** – UI for log visualization and analytics  
- Everything is deployed under the namespace: `kube-logging`

---

## 🧩 Prerequisites

Make sure you have the following installed:

- [Minikube](https://minikube.sigs.k8s.io/docs/start/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- [Docker](https://docs.docker.com/get-docker/)

---

## 🏗️ Setup Instructions

### 1. Start a Minikube Cluster

```bash
minikube start
This will spin up a local Kubernetes cluster.

2. Apply All Kubernetes Manifests
Clone this repository and apply all manifests to your cluster:

kubectl apply -f .
This will create all resources inside the kube-logging namespace.

3. Verify All Pods Are Running
Check the status of all pods:


kubectl get pods -n kube-logging
Wait until all pods show the status Running.

4. Configure Elasticsearch Passwords
Once Elasticsearch pods are ready, open a shell inside one of them:


kubectl exec -it -n kube-logging <elasticsearch-pod-name> -- /bin/bash
Then run the following command:


bin/elasticsearch-setup-passwords interactive
When prompted, set the passwords.
For the elastic user, use this password:


Ashay#234
After setup, exit the container:


exit
5. Check Logs of All Pods
Verify that all components are working correctly by checking their logs:


kubectl logs -n kube-logging <pod-name>
Ensure there are no major errors in the output.

6. Access Kibana Dashboard
Port-forward the Kibana service or pod to access the web UI:


kubectl port-forward -n kube-logging svc/kibana 5601:5601
Now open your browser and go to:

👉 http://localhost:5601/

Login Credentials:

Username: elastic

Password: Ashay#234

Once logged in, you can start exploring and visualizing logs from your Kubernetes environment.

🧹 Cleanup
To delete all resources created by this stack:


kubectl delete -f .
Or to delete the entire namespace:

bash
Copy code
kubectl delete namespace kube-logging
🧠 Notes
This setup is designed for local testing and learning using Minikube.

Do not use the provided passwords in production environments.

Make sure your Minikube has at least 4GB RAM and 2 CPUs allocated for smooth operation.

Logs may take a short while to appear in Kibana after the initial setup.

