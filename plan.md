## **1\. Executive Summary**

The goal is to transform the existing ad-hoc analysis (Jupyter Notebook) into a persistent, branded web application. By utilizing **Streamlit**, we leverage the team's existing Python/Pandas expertise while delivering a modern, interactive user interface.

## **2\. Technology Stack & Decisions**

Based on the planning document, here are the recommended decisions:

* **Frontend & Charting:** **Streamlit \+ Plotly**.  
  * *Why?* Streamlit turns Python scripts into web apps instantly. Plotly provides the specific "manipulate and export" features requested (zooming, panning, saving as PNG) without extra coding.  
* **Data Persistence:** **Google Sheets (via API) or AWS S3**.  
  * *Why?* Streamlit Community Cloud is ephemeral (files uploaded are lost on reboot). To allow "Any team member... to update the data," the data must live outside the app. Google Sheets is often the easiest "database" for this scale, but S3 is more robust for large CSVs.  
* **Hosting:** **Streamlit Community Cloud**.  
  * *Why?* It is free, connects directly to a GitHub repository, and handles authentication (if you restrict the repo to your organization).

## **3\. Brand Identity Implementation**

We will enforce the Wonderstreet brand through two layers:

1. **Global App Theme (config.toml):** Sets the background, text, and primary button colors.  
2. **Chart Specific Theme:** Custom color sequences in Plotly to ensure lines and bars use Moss, Stone, and Licorice.

| Brand Color | Hex | Usage |
| :---- | :---- | :---- |
| **Moss** | \#393310 | Primary Chart Lines, Headers |
| **Cotton** | \#DEDCD4 | App Background, Panel Backgrounds |
| **Licorice** | \#020202 | Body Text, Axes, Titles |
| **Stone** | \#85836E | Secondary Chart Lines, Accents |

## **4\. Development Roadmap**

### **Phase 1: MVP (The Code Provided)**

* \[x\] Port Pandas logic from Notebook to Script.  
* \[x\] Implement Plotly charts with Brand Colors.  
* \[x\] Create "Dashboard" tab for visualization.  
* \[x\] Create "Data Manager" tab for uploading files.  
* \[ \] *Action Item:* Run dashboard.py locally to test interactivity.

### **Phase 2: Persistence Connection**

* **Objective:** Make the "Upload" feature permanent.  
* **Task:** Replace the local dataframe merging in dashboard.py with a connector to Google Drive or AWS S3.  
  * *Input:* User uploads monthly CSV.  
  * *Process:* App reads current Master CSV from Cloud \-\> Appends new rows \-\> Saves back to Cloud.  
  * *Output:* Dashboard auto-refreshes with new data.

### **Phase 3: Deployment**

* **Task:** Push code to GitHub.  
* **Task:** Connect GitHub repo to Streamlit Community Cloud.  
* **Task:** Add secrets (API keys for Google/AWS) to Streamlit secrets management.

## **5\. Metrics & Charts Logic**

(Derived from your Notebook)

1. **Inventory (Line):** Filter by Area, Plot over Time.  
2. **Median Sales Price (Line):** Filter by Area, Plot over Time.  
3. **Asking Price (Line):** Filter by Area, Plot over Time.  
4. **Sales Volume (Bar):** Filter by Area, Plot over Time.  
5. **CAGR (Line \- Derived):**  
   * Logic: df.groupby('areaName')\['price'\].pct\_change(periods=12) \* 100  
   * *Note:* Ensure data is sorted by Date before calculating.

## **6\. Access Control**

* **Public Access:** If hosted publicly, anyone with the link can view.  
* **Private Access:** If hosted on Streamlit Cloud, you can restrict viewer access to email addresses in your domain (e.g., @wonderstreet.com).