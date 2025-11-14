📌 Project Overview

The goal of this automation is to extract client details (Client ID, Client Name, and Client Country), concatenate them in the required format, and then generate a SHA1 security hash. The hash is then uploaded back to the ACME system under that specific client record.

This project demonstrates practical implementation of:

Data extraction from web systems

Secure string hashing

Transaction-based workflow logic

Error handling and automation best practices



🛠 Technologies & Tools Used

UiPath Studio / UiPath StudioX

Robotic Enterprise Framework (REFramework) – optional depending on your implementation

UiPath Orchestrator (if applicable)

ACME Test System

Activities: Web Automation, SHA1 Hashing, Data Manipulation, Logging

📂 Project Structure

Typical folders in this project:

ClientSecurityHash/
│
├── Main.xaml
├── GenerateHash.xaml
├── GetClientDetails.xaml
├── UpdateRecord.xaml
│
├── Config/                # Configuration files (if REFramework used)
├── Data/                  # Input/Output data
└── Screenshots/           # Reference images (optional)

🔍 Key Features

Extracts client data from the ACME website

Cleans and formats the required input

Generates SHA1 hash using built-in UiPath activities

Updates the Work Item with the calculated hash

Includes logging and basic exception handling

Follows UiPath best practices for modular workflow design

🚀 How to Run

Clone the repository or download the ZIP file

Open the project in UiPath Studio

Provide your ACME credentials in the configuration file or asset

Run Main.xaml

The bot will:

Log in to ACME

Process client items

Generate and upload the security hash

📈 Skills Demonstrated

UiPath Fundamentals

REFramework Workflow Structuring

Web Automation

Data Manipulation & String Operations

Debugging & Troubleshooting

Exception Handling

SHA1 Hash Generation

📜 Learning Outcome

This project helped strengthen practical RPA development skills such as:

Breaking down automation steps into reusable components

Understanding end-to-end automation flow

Implementing secure and consistent data processing

Managing selectors and browser interactions

Using Debug Mode to troubleshoot efficiently
