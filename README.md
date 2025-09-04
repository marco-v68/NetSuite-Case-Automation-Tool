# NetSuite-Case-Automation-Tool
### **README File**

**NetSuite Case Automation Tool**

This Tampermonkey script automates the creation of support cases in NetSuite by intelligently parsing unstructured data from emails or other sources. It transforms messy text into a structured data model, then uses that data to automatically populate form fields, look up items, and apply standard business logic.

### **Features**

* **Intelligent Parsing Engine:** Analyzes unstructured text to extract key data points (e.g., model number, serial number, customer information) and maps them to a structured format.
* **Automated Field Population:** Fills a wide range of NetSuite form fields, including title, serial number, PO, and custom events.
* **Robust Item Lookup:** Handles complex item lookup logic by directly interacting with NetSuite's suggestion links to ensure a precise match, even with messy input.
* **Intuitive User Interface:** Provides a clean, floating UI panel that allows users to paste data and execute the script with a single click, streamlining the case-creation workflow.

### **Technical Details**

This script is built using vanilla JavaScript and is designed to run in a browser environment with a user-script manager like Tampermonkey. It utilizes browser events to interact with and control the NetSuite UI.
