# Realtic

**Realtic** is a flexible cybersecurity tool with a graphical user interface built on top of **PyQt**. By combining several specialist tools into a single, integrated program, it simplifies cryptographic operations and vulnerability evaluations. The design places a high value on efficiency and simplicity, making it ideal for security enthusiasts and professionals who want to perform rapid scans and analysis without juggling multiple command-line tools.

---

## ✨ Features

- **Unified GUI** — A single PyQt-based interface consolidating multiple security utilities, removing the need to switch between separate CLI tools
- **Cryptographic operations** — Perform common crypto tasks (hashing, encoding/decoding, encryption/decryption) directly from the interface
- **Vulnerability evaluation** — Run quick scans and checks to assess potential weaknesses in a target
- **Streamlined workflow** — Designed for speed and simplicity, so results are just a few clicks away
- **Beginner-friendly** — No command-line expertise required to get started, while still being useful for experienced practitioners

---

## 🧱 Tech Stack

| Layer         | Technology   |
|---------------|--------------|
| Language      | Python       |
| GUI Framework | PyQt         |

---

## ⚠️ Legal & Ethical Use

Realtic is intended **only** for use against systems, networks, and accounts you own, or for which you have **explicit, documented authorization** to test (e.g. a signed penetration testing agreement or authorized security assessment). Unauthorized scanning or access to computer systems is illegal in most jurisdictions.

The maintainers of this project are not responsible for misuse of this tool. Always operate within the bounds of your engagement's scope and applicable law.

---

## 🔑 Prerequisites

- Python 3.8 or later
- pip
- PyQt5 (or PyQt6, depending on your setup)

---

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/<your-org>/Realtic.git
cd Realtic

# (Recommended) Create a virtual environment
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt
```

---

## ▶️ Usage

Launch the application:

```bash
python main.py
```

Once the GUI opens, you can:
1. Select the module you want to use (cryptographic operations or vulnerability evaluation)
2. Enter the required input (text, file, target, etc.)
3. Run the operation and view results directly in the interface

---

## 🗺️ Roadmap

- [ ] Add support for additional hashing/encryption algorithms
- [ ] Expand vulnerability scanning modules
- [ ] Export scan results to PDF/CSV
- [ ] Dark mode / theme customization
- [ ] Plugin system for community-contributed modules

---

## 🤝 Contributing

Contributions are welcome. Please open an issue to discuss significant changes before submitting a pull request.

1. Fork the repo
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Commit your changes
4. Push to your branch and open a PR

---

## 📄 License

This project is licensed under the [MIT License](LICENSE) — see the LICENSE file for details.
