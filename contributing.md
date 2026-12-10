# 🤝 Contributing to Aegis-Eye Core

Thank you for helping build **Aegis-Eye Core**—an open-source, offline-first Edge AI and AES-256 encrypted CCTV security engine! Whether you are a Python developer, AI scientist, hardware tinkerer, or computer science student, your contributions are welcome.

---

## 🛡️ Non-Negotiable Security Rules (Read Before Coding)
Because this is a global cybersecurity project, every Pull Request (PR) must follow **The Aegis Protocol**:
1. **Zero Hardcoded Secrets:** Never put API keys, passwords, Wi-Fi credentials, or AES encryption keys inside your code. Always load them from environment variables (`os.environ.get(...)`).
2. **Offline-First Resilience:** Any new AI or camera feature must continue working if the internet connection is disconnected.
3. **Zero Open Inbound Ports:** Never add code that requires users to open incoming firewall or router ports.

---

## 🚀 How to Submit a Contribution (4 Simple Steps)

1. **Pick an Issue:** Browse the **[Issues](../../issues)** tab and comment *"I'd like to work on this"* on any open task (look for the `good first issue` label if you are new).
2. **Fork & Clone:** Click **Fork** at the top right of this repository to make your own copy, then clone it to your machine or Google Colab/Codespaces.
3. **Create a Feature Branch:** Never edit `main` directly. Create a clear branch name:
   ```bash
   git checkout -b feature/your-feature-name
   ```
4. **Test & Open a Pull Request (PR):** Test your code locally, push your branch to your fork, and open a **Pull Request** describing what you built and how you tested it.

---

## 🏆 Contributor Rewards
- **Hall of Fame & YouTube Shoutouts:** All contributors with merged PRs are credited in our project documentation and featured on our YouTube channel.
- **Masterclass Scholarship:** Contributors with 2+ merged PRs receive free VIP access to **The 7-Step AI & CCTV Security Masterclass** on Selar.
- **Marketplace Priority:** Top contributors get first priority for paid client setups and security audits on **Aegis-Market**.
