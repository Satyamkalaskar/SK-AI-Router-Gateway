# SK-AI-Router-Gateway
Lightweight Windows desktop gateway (.exe) unifying multiple free AI models (Nemotron, GLM, Solar, OpenRouter, Kilo) with smart auto-fallback support. 



# SK AI Router Gateway 🚀

**SK AI Router Gateway** is a lightweight desktop gateway application (`.exe`) that brings multiple free AI models together under a single unified interface. Built for reliability and uninterrupted workflows, it features an **intelligent Auto-Fallback system** that automatically switches to another available model if a provider goes down, hits a rate limit, or fails to respond.

---

## ✨ Key Features

* **Unified Multi-Model Access:** Access top free AI models across reasoning, vision-language, coding, and tool-calling categories in one place.
* **Smart Auto-Fallback System:** Automatically detects API timeouts, rate limits, or errors and seamlessly routes your request to a backup model without interrupting your work.
* **Ready-to-Use Executable (`.exe`):** Zero complex setup or environment configuration needed—just download and run on Windows.
* **Fast & Lightweight:** Designed to run smoothly with minimal system resource usage.

---

## 🤖 Supported Free AI Models

SK AI Router Gateway supports a wide range of free-tier models, including:

### 🧠 Reasoning & Flagship Models
* `nvidia/nemotron-3-ultra-550b-a55b.free`
* `nvidia/nemotron-3-super-free`
* `nvidia/nemotron-3-nano-omni-30b-a3b-reasoning.free`
* `z-ai/glm-5.3:free`
* `z-ai/glm-latest.free`
* `recursive/flint-v1.1.free`

### ⚡ Fast & Lightweight Models
* `nvidia/nemotron-3.5-lightning:free`
* `upstage/solar-mini-4-5-free`

### 👁️ Multimodal / Vision-Language Models
* `nvidia/nemotron-3.5-super-vl.free`

### 🛠️ Tool-Calling & Agentic Models
* `scaledown/toolcall-fast-free`
* `scaledown/toolcall:free`

---

## 📥 Download & Installation

1. Go to the **[Releases](../../releases)** section on the right side of this repository.
2. Download the latest **`SK-AI-Router-Gateway.exe`** file.
3. Double-click the `.exe` file to launch the gateway.

---

## 🔄 How Auto-Fallback Works

1. You send a prompt or API request to your selected primary model.
2. If the primary model encounters a **rate limit, timeout, or server error**, the gateway instantly catches the failure.
3. The router automatically reroutes the request to the next healthy free model in the fallback chain so you always get a response.

---

## 👨‍💻 Author

Developed by **Satyam kalaskar**
contact us :-kalaskar2026@gmail.com


---

## ⚠️ Disclaimer

This project acts as a unified router for publicly available free AI model endpoints. Model availability and rate limits are subject to the respective upstream providers.

