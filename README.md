# Tally Prime Customization Module

This repository contains TDL (Tally Definition Language) source code and TCP files for advanced Tally Prime enhancements, including Stock Management, Excel Integration, and Invoice Customization.

## 🚀 Features

### 1. Stock Item Customization
* **Basic Cost Details:** Adds a custom pop-up screen to manage purchase rates and sales rates.
* **New Fields:** Added 'Stock Box' and 'Unit of Measure' (UOM) at the item level.
* **Tracking:** Better visibility of stock levels and storage locations.

### 2. Excel Import Utility
* **Bulk Import:** Import stock items and pricing directly from Excel to Tally.
* **Validation:** Error checking to ensure data accuracy before importing.

### 3. Invoice Customization
* **Professional Layout:** Modified Sales Invoice format for a cleaner look.
* **Custom Fields:** Added specific business-related fields to the print format.

### 4. Gmail Integration
* **Email Alerts:** Send cost details and stock updates directly to Gmail.
* **Format:** Data is converted into a clean, readable mail body.

---

## 🛠️ Installation

1. Download the `.tcp` file from this repository.
2. Open **Tally Prime**.
3. Go to **F1: Help** > **TDLs & Add-ons** > **F4: Manage Local TDLs**.
4. Set 'Load selected TDL files on startup' to **Yes**.
5. Select the file path where you saved the `.tcp`.

---

## 📧 Gmail Setup (Important)

To send emails directly from this module, configure your Tally Email settings:

* **E-Mail Server:** `smtp.gmail.com`
* **Port:** `465` (SSL) or `587` (TLS)
* **Authentication:** Use a **Google App Password**.
    * *Note: Do NOT use your regular Gmail password. Generate an App Password in your Google Account Security settings.*

---

## 📂 File Structure
* `/Source`: Contains the `.txt` TDL source code.
* `/Build`: Contains the compiled `.tcp` file.
* `/Templates`: Excel sample files for importing data.
