# Invoice-Extractor-LLM
Extracts particular fields from a scanned/digital pdf using OCR and returns in a required format

### Description

A lightweight invoice extraction web app built using Django (REST Framework) for the backend and React for the frontend.
It allows users to upload invoice PDFs, automatically extract important details that follows
- Invoice Number 
- Invoice Date
- Total Amount
- Due Date

### Features

1. Upload invoice PDF files directly from the browser

2. Extracts text from both digital and scanned invoices

3. Uses Google Gemini API for intelligent data extraction in desired format

4. Simple Basic Authentication for user access

5. React frontend for easy interaction

- **Backend:** Django, REST Framework
- **Tools/Libraries:** pdfminer.six, pytesseract, Pillow, pdf2image, google-genai
- **Frontend:** React.js, Axios 
- **Database:** SQLite 
- **AI API:** Google Gemini API  

### How It Works

1. User logs in using Basic Authentication.

2. The user uploads an invoice in PDF format.

3. The backend extracts text from the PDF using pdfminer, or OCR if needed.

4. Extracted text is processed by the Google Gemini API.

5. The API returns structured information as JSON.

6. The frontend displays extracted fields in a readable layout.

The backend handles file upload, OCR text extraction, and intelligent field detection using Google Gemini AI.
This project was designed to be simple, accurate, and easily extendable — ideal for automating financial data entry and invoice processing workflows.
