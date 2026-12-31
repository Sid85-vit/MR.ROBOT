# The Chameleon 🦎
**An Infinite-Interaction AI Honeypot & Real-Time Threat Analyzer**

Traditional honeypots rely on static file systems. Attackers and automated botnets fingerprint them in seconds and disconnect before defenders can gather meaningful threat intelligence.

**The Chameleon** solves the *Attacker Dwell Time* problem. Instead of hardcoded rules, it routes an attacker's SSH inputs through a Generative AI model prompted to emulate an Ubuntu 22.04 terminal. If an attacker creates a file, the session remembers it. If they probe a sensitive database, the model generates realistic, context-aware responses on the fly.

While the attacker stays engaged in this interactive loop, a secondary "Glass Box" AI model analyzes their commands in real time to build a behavioral threat profile on a live SOC dashboard.

## Key Features
- **Generative File System:** No static files. Directories, error messages, and file contents are generated dynamically based on attacker context.
- **Persistent Session State:** Maintains state across commands so attackers can navigate directories, inspect files, and run follow-up commands consistently.
- **Real-Time SOC Analysis:** Evaluates attacker intent (`Malicious`, `Suspicious`, `Safe`) in the background and surfaces alerts via a Streamlit dashboard without tipping off the intruder.
- **Custom SSH Listener:** Multithreaded Python socket server that binds to Port 22 (or a configurable port) and routes traffic directly to the AI engine.

## Architecture
1. **The Trap:** A multithreaded Python socket server accepts incoming SSH credentials and captures raw terminal input.
2. **The Brain:** Groq API (Llama 3) emulates the Ubuntu 22.04 shell environment and maintains session context.
3. **The Analyst:** A secondary LLM pipeline classifies command intent and logs behavioral telemetry to a real-time Streamlit SOC dashboard.

## Quick Start

### Prerequisites
- Python 3.10+
- A [Groq API Key](https://console.groq.com/)

### Installation
```bash
git clone [https://github.com/Sid85-vit/](https://github.com/Sid85-vit/)MR.ROBOT.git
cd MR.ROBOT
pip install -r requirements.txt
```

### Configuration
Set your Groq API key as an environment variable (or in a `.env` file):
```bash
export GROQ_API_KEY="your_api_key_here"
```

### Running the Honeypot & Dashboard
```bash
# Start the SSH honeypot listener
python chameleon.py

# In a separate terminal, launch the real-time SOC dashboard
streamlit run dashboard.py
```

## Roadmap
- [ ] Containerized deployment (`Dockerfile` & `docker-compose.yml`) for isolated setup
- [ ] Automated IOC (Indicator of Compromise) extraction and JSON/STIX log export
- [ ] Expanded protocol emulation beyond SSH/Telnet
- [ ] Unit and integration test suite for session state and prompt-injection resilience

## Security Disclaimer
This tool is intended strictly for educational, research, and defensive threat-intelligence purposes. Always deploy honeypots inside isolated network segments, containers, or dedicated virtual machines—never on production hosts containing sensitive data.

## Contributing & License
Contributions, bug reports, and feature requests are welcome via GitHub Issues and Pull Requests.

This project is licensed under the terms of the `LICENSE` file in this repository.

## Authors
- Shlok & Sidh
