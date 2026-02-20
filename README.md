# MQTT Intrusion Detection & Trust Framework

## Description

This project implements a Kubernetes-native security architecture for Smart Building IoT environments built around an EMQX MQTT broker.

The system performs application-layer deep packet inspection (DPI) on MQTT traffic, extracting TCP- and protocol-level behavioral features (e.g., timing patterns, payload entropy, QoS characteristics, and topic metadata). These features are processed by a locally trained machine learning model to classify traffic as benign or malicious.

Based on the classification outcome, the platform dynamically adjusts a trust score for each node and enforces adaptive security policies. Devices whose trust score drops below a defined threshold are automatically isolated through network-level enforcement (iptables-based IP banning) within a Kubernetes environment.

System components communicate through a Redis-backed queue, enabling distributed processing, asynchronous analysis, and scalable security orchestration.

## Prerequisites

- Docker and Docker Compose
- Kubernetes (Minikube for local development)
- kubectl
- Python 3.9+


## Architecture

The system consists of the following components:

- **EMQX Broker**: MQTT message broker deployed on Kubernetes.
- **Publishers**: Benign publishers that send MQTT messages.
- **Subscribers**: Components that subscribe to MQTT topics.
- **FastApiServer**: Emqx authorization backend
- **Sniffer**: Monitors mqtt traffic and sends packet features to backend via Redis for analysis.
- **Score Manager**: Manages trust score for publishers.
- **Ban Service**: Bans IPs and client ids based on their score.
- **Attackers**: Simulated attackers for testing.
![Architecture Diagram](image-1.png)
## Setup and Running

1. Open PowerShell as administrator
2. Navigate to the project path: `cd <project_path>`
3. Set execution policy: `Set-ExecutionPolicy Bypass -Scope Process -Force`
4. Run the start script: `Get-Content ./start_project.ps1 -Encoding UTF8 | Out-String | Invoke-Expression`

## Ban Service Configuration

To run the ban-service, you need to access the EMQX dashboard:

1. Run: `minikube service emqx -n emqx`
2. Open the dashboard using the link given
2. Go to System -> API Keys -> Create
3. Copy the API Key and Secret Key to `ip_ban/ban-service.yaml` in the fields `EMQX_API_SECRET_KEY` and `EMQX_API_KEY`

## Note on Attackers

The attackers do not run from the script. If you want to run the attackers as well:

`kubectl apply -f attackers/attackers.yaml -n emqx`

## AI Model

The AI model is used for detecting malicious MQTT traffic. It is trained on dataset located in the `AI model/` folder.

To train or test the model:

1. Navigate to `AI model/`
2. Open `model_train.ipynb` in Jupyter Notebook.
3. Run the cells to train the model using the provided dataset (e.g., `mqtt_dataset_final_combined.csv`).

The model can classify traffic as benign or malicious.