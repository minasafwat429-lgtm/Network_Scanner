# Network Scanner

A simple Python network scanner that discovers devices connected to a local network and displays their IP and MAC addresses.

## Features

- Scan a network using ARP requests
- Discover connected devices
- Display IP and MAC addresses

## Requirements

- Python 3
- Scapy library
- Root privileges

## Installation

Clone the repository:

git clone https://github.com/USERNAME/Network_Scanner.git

Navigate to the folder:

cd Network_Scanner

Install dependencies:

pip install -r requirements.txt

## Usage

Run the script with root privileges:

sudo python3 scanner.py -r 192.168.1.1/24

Example:

sudo python3 scanner.py -r 192.168.1.0/24

## Disclaimer

This tool is for educational and ethical cybersecurity purposes only.
