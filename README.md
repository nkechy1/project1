
# Server Report

## Project Description

This is a beginner Python project that reads server information from a JSON file and generates an inventory report.

## Features

- Reads server information from servers.json.
- Counts running and stopped servers.
- Identifies servers without owner tags.
- Identifies servers with CPU usage of 80% or more.
- Saves high CPU servers into report.csv.
- Handles missing input files.

## Requirements

- Python 3.10 or newer.

## How to Run

1. Clone this repository.
2. Open the folder in VS Code.
3. Open the terminal.
4. Run:

python inventory.py

## Files

- servers.json: Server input data.
- inventory.py: Main Python program.
- report.csv: Generated report.
