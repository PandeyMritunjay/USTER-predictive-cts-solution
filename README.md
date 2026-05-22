# USTER-predictive-cts-solution
Here is a comprehensive README.md tailored for your repository. It encapsulates the full theoretical architecture, the hyperparameter configurations, the mathematical backing, and the real-world business impact you delivered.

---

# MVS Prescriptive Analytics Engine: Probabilistic Online Learning

## Overview

This repository contains the end-to-end architecture for an automated, online-learning telemetry pipeline designed for Murata Vortex Spinners (MVS). Currently deployed across 13 customer sites, this system ingests daily streaming MVS machine data and Uster quality metrics (focusing on critical parameters for 30s PV dyed and 100% viscose yarns).

Instead of static, reactive reporting, this engine provides **prescriptive analytics** for Customer Technical Support (CTS) teams. Using a Mixture Density Network (MDN) trained via Maximum Likelihood Estimation (MLE), the model generates dynamic 95% confidence intervals ($\mu \pm 2\sigma$) for machine parameters, allowing CTS to rapidly tune machines and resolve breakdown or quality issues.

---

## 🏗️ System Architecture

1. **Ingestion Layer:** Apache Kafka aggregates daily, continuous streams of MVS hardware telemetry and Uster laboratory results from 13 independent facilities.
2. **Processing Layer:** Micro-batch streaming (via Apache Flink/PySpark) aligns high-frequency machine states with destructive Uster test results.
3. **Modeling Engine:** Custom PyTorch neural network employing online learning (.backward() on daily mini-batches) to prevent concept drift caused by raw material variance.
4. **Deployment Layer:** FastAPI backend serves recommendations to a mobile-friendly CTS dashboard used on the factory floor.

---

## 🧠 Modeling Decisions & Architecture

### 1. Why Probabilistic?

Traditional regression outputs point estimates (e.g., "Set speed to 410 m/min"). In textile manufacturing, inherent raw material variability makes point estimates brittle. We formulated this as a conditional density estimation problem. By predicting both the expected mean ($\mu$) and variance ($\sigma$), we empower CTS engineers with a scientifically backed **safe operating window** rather than a rigid, single-number directive.

### 2. Network Topology (Bifurcated MLP)

The model is a shallow, wide Multi-Layer Perceptron (MLP) featuring a shared feature-extraction base that splits into two distinct output heads:

* **Base Network:** Extracts nonlinear interactions between Uster targets (CVm, Neps) and current states.
* **$\mu$ Head (Mean):** A linear layer predicting the optimal center-point parameter.
* **$\sigma$ Head (Variance):** A linear layer followed by a Softplus activation function to ensure standard deviation predictions remain strictly positive and differentiable.

---

## 🧮 Loss Function

The network is optimized using **Gaussian Negative Log-Likelihood (NLL)**. This loss function naturally penalizes the model for inaccurate predictions (distance from $\mu$) while simultaneously penalizing overconfidence (a $\sigma$ that is too narrow when uncertainty is high).

$$ \mathcal{L}(\mu, \sigma) = \frac{1}{2} \log(2\pi\sigma^2) + \frac{(y - \mu)^2}{2\sigma^2} $$

---

## ⚙️ Hyperparameters Configuration

| Component | Hyperparameter | Value | Rationale |
| --- | --- | --- | --- |
| **Architecture** | Hidden Layers | [64, 32] | Shallow network chosen to prevent overfitting on noisy daily mini-batches. |
| **Architecture** | Activation | ReLU | Standard non-linearity for shared layers. |
| **Variance Head** | Activation | Softplus | Enforces $\sigma > 0$; smoother gradient near zero than ReLU. |
| **Optimizer** | Algorithm | Adam | Adaptive moment estimation handles sparse gradients in streaming data. |
| **Optimizer** | Learning Rate | 1e-3 | Kept low to ensure stable weight updates during daily online learning. |
| **Training** | Batch Size | 128 | Balances memory efficiency with gradient stability during daily updates. |
| **Preprocessing** | Scaling | Incremental Standard | Running mean/variance to scale features without requiring full historical recalculations. |

---

## 💻 Sample Output (CTS Dashboard Console)

When a CTS engineer inputs current failing metrics (e.g., high Uster CVm in 100% viscose) into the application, the API returns the following prescriptive tuning ranges:

```json
--- CTS Prescriptive Tuning Ranges (95% Confidence) ---

Target Yarn: 30s 100% Viscose
Current Issue: High Uster CVm

Recommended Parameter Adjustments:

Delivery Speed (m/min):
  Target Ideal (μ): 415.50
  Safe Range (μ ± 2σ): [405.10  to  425.90]

Total Draft:
  Target Ideal (μ): 38.20
  Safe Range (μ ± 2σ): [36.80  to  39.60]

Nozzle Pressure (kg/cm²):
  Target Ideal (μ): 5.10
  Safe Range (μ ± 2σ): [4.95  to  5.25]

```

---

## 📈 Business Impact & Resume Snippets

*The following metrics highlight the ROI of the pipeline, ready for executive summaries or CV integration:*

* **Architected an Edge-to-Cloud Telemetry Pipeline:** Engineered a daily streaming ingestion system via Apache Kafka across 13 distinct customer manufacturing facilities, aggregating MVS machine parameters and Uster quality data to power prescriptive analytics.
* **Developed an Online-Learning Probabilistic Engine:** Designed a PyTorch neural network optimizing Maximum Likelihood Estimation (MLE) that updates daily, bypassing the compute costs of historical retraining while adapting to real-time raw material drift in PV and viscose yarns.
* **Reduced CTS Resolution Time:** Replaced static troubleshooting manuals with a dynamic API that provides Customer Technical Support teams with 95% confidence operational ranges ($\mu \pm 2\sigma$), directly accelerating breakdown resolution and minimizing downstream yarn defects.
* **Established Empirical Coverage Monitoring:** Implemented rolling horizon evaluation to monitor the 95% empirical coverage ratio, ensuring statistical reliability of recommended parameter tunings for CXO-level quality assurance.
