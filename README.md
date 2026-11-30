# 🤖 AI-to-SAP Integration Simulator

## 📌 Overview
This project is a Proof of Concept (PoC) demonstrating how an external AI system (like an AI agent extracting data from emails or PDFs) can securely send data to an SAP backend. 

The frontend is a web-based simulator. The backend architecture represents an **SAP RAP (RESTful Application Programming Model)** OData V4 service built in SAP BTP (ABAP Cloud).

👉 **[Click here to view the Live Interactive Demo](https://farhadabap.github.io/sap-ai-integration-demo/)**

---

## 🏗️ The Architecture
Modern integrations require **Clean Core** principles. Instead of writing directly to SAP database tables, the AI sends a JSON payload to a RESTful OData API.

1. **AI Extraction:** The external system extracts order data.
2. **JSON Payload:** Data is sent via HTTP POST as JSON.
3. **SAP RAP Service:** Receives the request, validates the data, and saves it to the database.

---

## 🛡️ The Business Problem: Error Handling
AI is not perfect. What happens if the AI extracts a negative quantity (`-5`) or a material that doesn't exist? 

If the SAP system blindly accepts this, it corrupts the database. This project demonstrates **Robust Error Handling**.

### SAP Backend Logic (ABAP RAP Validation)
In the Behavior Definition, a validation is hooked into the `on save` event:

```abap
managed implementation in class zbp_i_ai_order unique;
strict ( 2 );
define behavior for ZI_AI_ORDER alias AIOrder
{
  create;
  update;
  delete;
  validation validateQuantity on save { field quantity; }
}
