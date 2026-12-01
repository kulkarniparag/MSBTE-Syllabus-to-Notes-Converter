MSBTE Syllabus to Notes Converter
OCR-powered syllabus digitization and study-resource discovery
<p align="center">
  <strong>Convert scanned syllabus PDFs and images into searchable text, download the extracted content, and quickly look up syllabus topics.</strong>
</p><p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white" alt="Flask">
  <img src="https://img.shields.io/badge/OCR-Tesseract-blue?style=for-the-badge" alt="Tesseract OCR">
  <img src="https://img.shields.io/badge/Frontend-HTML%20%7C%20CSS%20%7C%20JavaScript-orange?style=for-the-badge" alt="HTML CSS JavaScript">
</p>Overview
The MSBTE Syllabus to Notes Converter is a web-based academic utility created to reduce the manual effort involved in working with scanned or image-based syllabus documents.

A scanned PDF often behaves like a collection of page images: students cannot select, copy, or directly search its syllabus text. This application uses Optical Character Recognition (OCR) to extract text from uploaded PDFs and images. The extracted content can then be reviewed, downloaded, searched through selected search engines, and used to discover relevant study resources.

The project was developed as a Diploma-level project in Artificial Intelligence & Machine Learning at MIT Polytechnic, Aurangabad, Maharashtra.
The problem
Students using scanned syllabus documents may need to:
- Read each page and manually type syllabus topics.
- Re-enter topics into a search engine to find learning material.
- Copy extracted content into separate notes or documents.
- Locate useful learning websites listed in syllabus content.
These repetitive steps take time. This project brings document text extraction and study-resource discovery together in one web interface.
Features
1. Upload a PDF or image
Upload a scanned syllabus PDF or a supported image file through the web interface.
2. Extract text using OCR
The application processes the uploaded document and displays the recognized text. For PDFs, pages are converted into images before OCR processing.
3. Download extracted content
Save the extracted text for later use:
- Download as a .txt file.
- Download as a Word .docx file.
4. Search syllabus topics
Enter a topic and choose a search engine:
- Google
- DuckDuckGo
- Brave
This helps students move from extracted syllabus text to relevant online learning resources.
5. Find notes / topic information
Use the topic-search area to look up a syllabus concept and view the returned information in the application.
6. Extract website addresses
Paste text into the website-extraction area to identify website addresses mentioned in the content.
Application screenshots
The screenshots below show the application's workflow. They are included as supplied and can be reorganized or replaced with newer captures later.
Step 1 — Select and upload a document

Step 2 — View the extracted text

Step 3 — Download the extracted content

Step 4 — Search for syllabus topics

Step 5 — View topic search results

Step 6 — Enter text to extract website addresses

Step 7 — View extracted website addresses

Workflow
```mermaid
flowchart TD
    A[Upload scanned syllabus PDF or image] --> B{File type}
    B -->|PDF| C[Convert PDF pages to images]
    B -->|Image| D[Prepare image for OCR]
    C --> E[Tesseract OCR]
    D --> E
    E --> F[Extracted text]
    F --> G[Display text in web application]
    G --> H[Download TXT or DOCX]
    G --> I[Search selected topic]
    I --> J[Google / DuckDuckGo / Brave]
    G --> K[Extract website addresses]
    G --> L[Find topic information]
```
Technology
Technology / tool	Role
Python	Application logic and document processing
Flask	Web application backend
Tesseract OCR	Recognizes text in document images
PDF2Image	Converts PDF pages into images for OCR
HTML	Web page structure
CSS	Interface styling
JavaScript	Frontend interactions
Pillow (PIL)	Image handling
Python-docx	Word document generation


Note: This list describes the technologies associated with the current project implementation. Keep it aligned with the actual imports and dependencies in the repository as the code is updated.

Getting started
Prerequisites
Install the following before running the application:
- Python 3
- pip
- Tesseract OCR
- Poppler (used by PDF2Image for PDF conversion)
1. Clone the repository
git clone https://github.com/kulkarniparag/MSBTE-Syllabus-to-Notes-Converter.git
cd MSBTE-Syllabus-to-Notes-Converter
2. Create and activate a virtual environment
Windows
python -m venv venv
venv\Scripts\activate
macOS / Linux
python3 -m venv venv
source venv/bin/activate
3. Install Python dependencies
If the repository contains a requirements.txt file:
pip install -r requirements.txt
If a dependency is missing, install the package required by the corresponding import in the application. External programs such as Tesseract OCR and Poppler must also be installed separately; installing Python packages alone does not install these programs.
4. Configure OCR paths if required
On Windows, if Tesseract is not available on your system PATH, configure its executable location in the application:
pytesseract.pytesseract.tesseract_cmd = (
    r"C:\Program Files\Tesseract-OCR\tesseract.exe"
)
Configure the Poppler binary path as required by your local installation and the PDF2Image configuration.
5. Run the Flask application
Run the Python file that starts the Flask server (for this project, the application entry point is combine.py):
python combine.py
Open the local address printed by Flask in your browser. The default development address is commonly:
http://127.0.0.1:5000/
Example use case
A student receives an MSBTE syllabus PDF for a subject such as Network and Information Security. The PDF pages are scanned, so the student cannot select the syllabus text.

With this application, the student can:
1. Upload the scanned syllabus PDF.
2. Extract the text using OCR.
3. Review the extracted syllabus content.
4. Download the content as a text or Word document.
5. Search for a topic using Google, DuckDuckGo, or Brave.
6. Use the topic lookup and website extraction features to continue finding learning resources.
Limitations and considerations
- OCR output depends on scan quality, image clarity, page alignment, and text formatting.
- Extracted text may contain recognition errors and should be reviewed before use.
- Search results and topic information depend on the selected external service and its availability.
- The application is an academic assistance tool; it does not guarantee that extracted text or discovered study material is error-free.
Future scope
Possible enhancements include:
- Better image preprocessing to improve OCR quality.
- Automatic identification of subjects, units, and individual syllabus topics.
- Structured notes generation for each syllabus topic.
- Improved NLP-based text cleaning and topic classification.
- Multilingual OCR support.
- User accounts and saved document history.
- A more responsive and accessible user interface.
Academic information
Detail	Information
Project	MSBTE Syllabus to Notes Converter
Academic level	Diploma
Branch	Artificial Intelligence & Machine Learning
Institution	MIT Polytechnic
Location	Aurangabad, Maharashtra, India
Domain	OCR, AI/ML and Web Development


Developer
Parag Amol Kulkarni
- GitHub: @kulkarniparag
- Project repository: MSBTE Syllabus to Notes Converter
<p align="center">
  <strong>Making syllabus content easier to access, search, and use through OCR and web-based tools.</strong>
</p>
