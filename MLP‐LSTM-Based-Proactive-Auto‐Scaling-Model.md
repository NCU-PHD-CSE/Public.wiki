
# MLP-LSTM Based Proactive Auto-Scaling Model

This documentation explains the deep learning model proposed in the paper **"Proactive Auto-Scaling for Service Function Chains in Cloud Computing Based on Deep Learning"**. The model intelligently forecasts the resource needs (CPU, memory, and bandwidth) of services running in cloud environments and automatically scales them based on predictions.

---

## Objective

Traditional auto-scaling systems are often reactive—they only scale resources **after** detecting high usage. This can lead to delays, service degradation, or unnecessary costs.

The model in this paper takes a **proactive approach** by:
- Predicting resource usage before a workload spike.
- Scaling services in advance to avoid bottlenecks or over-provisioning.
- Ensuring **Quality of Service (QoS)** and **cost efficiency** in dynamic cloud environments.

---

## Model Type: Hybrid MLP-LSTM

The authors combined two types of deep learning models into a single architecture:

### MLP (Multi-Layer Perceptron)
- A type of neural network that learns patterns and relationships between multiple inputs.
- Good at processing **non-sequential** data (e.g., CPU vs. memory relationships).
- In this model, MLP processes the resource usage features to extract meaningful signals.

### 🔹 LSTM (Long Short-Term Memory)
- A type of Recurrent Neural Network (RNN) designed to handle **sequential or time-series data**.
- LSTM can remember past inputs and detect patterns that evolve over time (e.g., daily traffic patterns).
- In this model, LSTM handles **temporal dependencies** in the resource usage data.

### Why combine them?
- MLP focuses on **feature learning** (what resources are used and how).
- LSTM focuses on **temporal learning** (when and how resource usage changes over time).
- Together, they create a model that’s both **accurate** and **adaptable** to changing cloud workloads.

---

## Model Architecture

### 1. Input Layer
- Takes in a sequence of features like:
  - CPU usage,
  - Memory usage,
  - Bandwidth usage.
- Each input represents the state of one or more **VNFs (Virtual Network Functions)** over time.
- **Normalization**: Data is cleaned and scaled using **Modified Z-score normalization** to handle outliers.

### 2. MLP Block
- This section uses dense (fully connected) layers.
- Learns **non-linear relationships** between multiple input features.
- Example: Learns that when memory increases, CPU might also increase.

### 3. LSTM Block
- This section uses LSTM layers to learn time-based patterns.
- Understands how past usage influences future demand.
- Example: If CPU spikes every weekday morning, LSTM can learn this and predict future spikes.

### 4. Output Layer
- Final output depends on the prediction goal:
  - **Single output**: Total combined resource usage.
  - **Three outputs**: CPU, memory, bandwidth separately.
  - **Multi-output**: Predictions for each VNF or each resource type.

---

## 🧪 Learning Phases

### Offline Phase
- Model is trained using **historical data** from monitoring tools like **Prometheus** and **Grafana**.
- This phase builds the core predictive capability of the model.
- Evaluation metrics like MSE, MAE, RMSE, and R² are used to check training accuracy.

### Online Phase
- The trained model is deployed and used for **real-time predictions**.
- A mechanism continuously checks if the model’s predictions match actual usage.
- If predictions deviate or data patterns change, the model:
  - Automatically **adjusts** its forecasts using a **correction model**.
  - Or **re-trains** itself with recent data.

---

## Prediction Scenarios

The model supports multiple use cases based on what the cloud operator wants to predict:

| Scenario | Description |
|----------|-------------|
| **Scenario 1: Multi-in → Single-out** | Predicts the total combined resource usage (e.g., total CPU + memory + bandwidth for all VNFs). Useful for global auto-scaling decisions. |
| **Scenario 2: Multi-in → 3-out** | Predicts each resource separately (CPU, memory, bandwidth). Useful for allocating specific resource types. |
| **Scenario 3: Multi-in → Multi-out** | Predicts all features per VNF instance. This provides the most fine-grained control and allows per-service scaling. |

---

## Why This Model Is Better

The authors tested their hybrid model against traditional deep learning models (CNN, LSTM, MLP). The hybrid MLP-LSTM consistently provided better results because:

- It combines **feature analysis** and **time-sequence learning**.
- It handles **real-time data drift** using correction mechanisms.
- It performs well on **complex service chains** like Clearwater IMS, which have many interconnected services (VNFs).
- It scales efficiently without manual intervention.

---

## Key Features

| Feature | Description |
|--------|-------------|
| **Hybrid Learning** | Uses MLP for analyzing relationships between resources and LSTM for learning time-based trends. |
| **Multi-feature Support** | Handles multiple inputs like CPU, memory, bandwidth together. |
| **Online Adaptation** | Automatically corrects predictions if real-time data starts behaving differently. |
| **Error Correction** | Uses previous prediction errors and autocorrelation analysis to fine-tune predictions. |
| **Scalable and Generalizable** | Works for both simple and highly complex service chains. |

---

## Summary

The MLP-LSTM model developed in this paper offers a **smart and proactive solution** for auto-scaling cloud services. Instead of reacting after a problem happens, it predicts and prepares for it in advance.

This approach leads to:
- Better use of resources,
- Lower operational costs,
- Fewer service slowdowns or failures.

It is ideal for modern, dynamic, and large-scale cloud environments, particularly those running service chains like those in telecom and enterprise applications.

---
```
