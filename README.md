Password Strength Analyser with Custom Wordlist Generator

📖 Project Overview
This project is a Python-based security tool that analyses the strength of user passwords
and generates a custom wordlist using user-specific information. It demonstrates how weak
passwords can be exploited using targeted brute-force attacks and highlights the importance
of strong password practices.

This project is developed for educational and ethical cybersecurity learning purposes.

---

🎯 Objectives
- Analyse password strength using entropy-based analysis
- Provide feedback and crack-time estimation
- Generate a custom wordlist based on user inputs
- Demonstrate real-world brute-force attack concepts ethically

---

🛠 Tools & Technologies Used
- Python
- zxcvbn library
- itertools module
- Command Line Interface (CLI)
- Text files (.txt)

---

## ⚙️ How It Works
1. User enters a password
2. The tool analyses the password strength and displays:
   - Strength score (0–4)
   - Crack-time estimation
   - Improvement suggestions
3. User enters personal details (name, birth year, pet name, favourite number)
4. The system generates multiple word combinations
5. The generated wordlist is saved as `wordlist.txt`

---

## ▶️ How to Run the Project
1. Install Python (3.x)
2. Install dependency:
   ```bash
   python -m pip install zxcvbn
