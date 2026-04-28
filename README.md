# DarkZone-Honeypot-SIEM
A Honeypot-SIEM Framework for Real-Time SSH Attack Detection using Cowrie + Wazuh
DarkZone is a cybersecurity lab project that I built to detect and monitor SSH attacks in near real-time.

## Project Idea

The goal of this project is to simulate a real SOC (Security Operations Center) environment by connecting a honeypot with a SIEM system.

## Technologies Used

* Cowrie SSH Honeypot
* Wazuh SIEM
* Ubuntu Linux
* Kali Linux (for attack simulation)

## How the System Works

1. An attacker targets the honeypot (Cowrie).
2. The honeypot logs all attacker activity.
3. Logs are sent to Wazuh for analysis.
4. Wazuh applies detection rules and generates alerts.
5. High-severity alerts are sent via email.

## Detection Features

* Detects SSH brute-force attacks
* Identifies successful logins
* Tracks attacker commands (whoami, uname, etc.)
* Generates alerts based on custom rules

## Results

* Attack activity appears in the dashboard in less than 10 seconds
* Alerts are delivered within 60 seconds
* All attack stages were successfully captured

## Files Included

* DarkZone IEEE.pdf (Research paper)
* architecture-diagram.jpg (System architecture)

## Notes

This project was built for educational purposes to practice detection engineering and SOC workflows.
