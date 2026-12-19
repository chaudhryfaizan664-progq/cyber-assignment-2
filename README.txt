Nessus Practical Lab

About:

This project shows how to use Nessus, a tool that finds security weaknesses in computers.

Warning

Only scan computers that you own or have permission to test. This project is for a private practice lab.

Lab Setup
Machine	Job	IP address
Kali Linux	Runs Nessus	192.168.56.101
Metasploitable 2	Gets scanned	192.168.56.102

Both are on a Host-Only network, so they are cut off from the internet while scanning.

Folders:

Nessus-Vulnerability-Scanner-Lab/
├── README.md       (start here)
├── docs/           (step-by-step guide)
├── configs/        (lab setup and scan settings)
├── screenshots/    (pictures of the work)
└── reports/        (final report)


How to Start:

1. Install Nessus (download it from the Tenable website first)

bash
sudo dpkg -i Nessus-*.deb

2. Start Nessus

bash
sudo systemctl enable --now nessusd.service

3. Open it in your browser: https://localhost:8834

4. Run these scans

Host Discovery (finds machines)
Basic Network Scan (finds weaknesses)
Credentialed Scan (logs in and checks deeper)
Web Application Test (checks websites)

5. Check the results

Fix the most serious problems first, then scan again to make sure they are gone.

Author,
Faizan Ahmad Introduction to Cybersecurity, Assignment 2.

