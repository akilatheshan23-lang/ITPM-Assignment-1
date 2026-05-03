# ITPM Assignment 1 - Option 1 Test Automation

## Prerequisites
Please ensure you have Python 3.11 or higher installed on your computer.

## Installation Instructions
If the standard `pip` or `playwright` commands are not recognized by your system's PATH, please use the `python -m` module approach. 

Open your Command Prompt or Terminal and run the following commands sequentially to install the required dependencies:

1. `python -m pip install -U pip`
2. `python -m pip install playwright openpyxl`
3. `python -m playwright install`

## How to Run the Tests
1. Clone this repository or download the files to your local machine.
2. Open Command Prompt and navigate to the directory containing the files (e.g., `cd /d E:\test_automation\test_automation`).
3. **Important:** Ensure that the Excel file (`Assignment 1 - Test cases.xlsx`) is closed before running the script.
4. Execute the following command to start the automation:
   
   `python test_automation.py`

5. The script will automatically launch the browser, execute all 50 test cases, and update the Excel file with the actual outputs and statuses.
