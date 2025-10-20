# 📄 Top 25 Document Loaders in LangChain (2025)

Document Loaders in **LangChain** are the **first step** in any Retrieval-Augmented Generation (RAG) or document-processing pipeline.  
They convert raw data from various formats — like **PDFs, web pages, cloud files, code repositories, chats, or structured data** — into a unified `Document` format.

These `Document` objects can then be:
- Split into chunks  
- Embedded  
- Indexed  
- Used for search or Q&A over data  

---

## 🧾 Table of Contents
- [Top 25 Loaders](#top-25-loaders)
- [PDFs with Images — Which Loader to Use](#pdfs-with-images--which-loader-to-use)
- [Code Examples (All 25 Loaders)](#code-examples-all-25-loaders)
- [Best Practices](#best-practices)

---

## 🏆 Top 25 Loaders

| #  | Loader Name | Description | Best Use Case |
|----|--------------|-------------|----------------|
| 1️⃣ | `TextLoader` | Loads plain text (`.txt`) files. | Simple text files, logs. |
| 2️⃣ | `CSVLoader` | Loads CSV files (each row becomes a document). | Tabular datasets, spreadsheets. |
| 3️⃣ | `JSONLoader` | Loads JSON/JSONL files; supports schema pointers. | APIs, structured logs. |
| 4️⃣ | `MarkdownLoader` / `UnstructuredMarkdownLoader` | Loads Markdown (`.md`) files. | Readmes, documentation, blogs. |
| 5️⃣ | `HTMLLoader` / `UnstructuredHTMLLoader` | Parses HTML text with tag hierarchy. | Web pages, HTML blogs. |
| 6️⃣ | `WebBaseLoader` | Fetches content directly from URLs. | Articles, research websites. |
| 7️⃣ | `DirectoryLoader` | Loads multiple files from a directory. | Batch document ingestion. |
| 8️⃣ | `PyPDFLoader` | Loads standard text-based PDFs. | Normal PDF documents. |
| 9️⃣ | `PDFPlumberLoader` | Handles PDFs with tables and multi-column layout. | Reports, invoices. |
| 🔟 | `UnstructuredPDFLoader` | OCR and layout-aware PDF loader. | Scanned/image PDFs. |
| 11 | `PyMuPDFLoader` | Uses PyMuPDF for PDFs with embedded images. | PDFs with diagrams or complex layout. |
| 12 | `AmazonTextractPDFLoader` | AWS Textract OCR for PDFs. | Large-scale enterprise OCR. |
| 13 | `S3DirectoryLoader` | Loads documents from AWS S3. | Cloud document ingestion. |
| 14 | `GCSDirectoryLoader` | Loads from Google Cloud Storage. | GCP cloud projects. |
| 15 | `GoogleDriveLoader` | Loads Google Docs and Drive files. | Internal team documents. |
| 16 | `NotionDirectoryLoader` | Loads Notion pages and databases. | Notion workspaces. |
| 17 | `SlackDirectoryLoader` | Loads Slack chat logs. | Internal chat knowledge. |
| 18 | `GitHubFileLoader` | Loads repository files from GitHub. | Source code and documentation. |
| 19 | `TelegramChatFileLoader` | Loads Telegram chat transcripts. | Messaging datasets. |
| 20 | `RedditPostsLoader` | Loads Reddit posts/comments. | Community discussions. |
| 21 | `ArxivLoader` | Loads research papers from arXiv. | Academic content ingestion. |
| 22 | `AirtableLoader` | Loads data from Airtable bases. | No-code database ingestion. |
| 23 | `AirbyteSalesforceLoader` | Loads CRM data via Airbyte connector. | Enterprise data pipelines. |
| 24 | `CodeLoader` / `CodeTextLoader` | Loads source code files. | Code analysis, AI agents. |
| 25 | `Image-rich PDF / OCR Loader` | Specialized OCR loader for PDFs with images (Unstructured + OCR). | Image-heavy PDFs, scanned files. |

---

## 🧩 PDFs with Images — Which Loader to Use?

When working with **PDFs containing images, scanned pages, or diagrams**,  
choose loaders that support **OCR (Optical Character Recognition)** or **layout-aware parsing**:

| Loader | OCR Support | Best For |
|---------|--------------|----------|
| `UnstructuredPDFLoader` | ✅ High (via `ocr_only` or `hi_res`) | Scanned PDFs, images |
| `PyMuPDFLoader` | ✅ Medium | PDFs with embedded images |
| `AmazonTextractPDFLoader` | ✅ Enterprise-level OCR | Large-scale document processing |

---

## 🧠 Most Commonly Used Loaders
| Category | Loaders | Usage |
|-----------|----------|--------|
| File-based | `PyPDFLoader`, `CSVLoader`, `MarkdownLoader` | 70% of pipelines |
| Web-based | `WebBaseLoader`, `HTMLLoader` | Web scraping, blogs |
| Cloud/Enterprise | `S3DirectoryLoader`, `GCSDirectoryLoader`, `SalesforceLoader` | Data ingestion pipelines |
| Communication | `SlackLoader`, `TelegramLoader`, `RedditLoader` | Chat-based knowledge |
| Code/Data | `GitHubFileLoader`, `CodeTextLoader` | Developer tools |

---

## 🛠 Code Examples (All 25 Loaders)

```python
from langchain.document_loaders import *

# 1. TextLoader
txt_loader = TextLoader("data/sample.txt")
docs_txt = txt_loader.load()

# 2. CSVLoader
csv_loader = CSVLoader(file_path="data/data.csv", metadata_columns=['id'])
docs_csv = csv_loader.load()

# 3. JSONLoader
json_loader = JSONLoader("data/sample.json", jq_schema=".data[]")
docs_json = json_loader.load()

# 4. MarkdownLoader
md_loader = MarkdownLoader("docs/readme.md")
docs_md = md_loader.load()

# 5. HTMLLoader
html_loader = HTMLLoader("pages/example.html")
docs_html = html_loader.load()

# 6. WebBaseLoader
web_loader = WebBaseLoader("https://example.com/article")
docs_web = web_loader.load()

# 7. DirectoryLoader
dir_loader = DirectoryLoader("data/folder", glob="**/*.pdf", loader_cls=PyPDFLoader)
docs_dir = dir_loader.load()

# 8. PyPDFLoader
pdf_loader = PyPDFLoader("docs/manual.pdf")
docs_pdf = pdf_loader.load()

# 9. PDFPlumberLoader
pdfp_loader = PDFPlumberLoader("docs/report.pdf")
docs_pdfp = pdfp_loader.load()

# 10. UnstructuredPDFLoader
un_pdf_loader = UnstructuredPDFLoader("docs/scanned.pdf", strategy="ocr_only")
docs_un_pdf = un_pdf_loader.load()

# 11. PyMuPDFLoader
pymu_loader = PyMuPDFLoader("docs/diagrams.pdf")
docs_pymu = pymu_loader.load()

# 12. AmazonTextractPDFLoader
aws_pdf_loader = AmazonTextractPDFLoader("docs/invoice.pdf")
docs_aws_pdf = aws_pdf_loader.load()

# 13. S3DirectoryLoader
s3_loader = S3DirectoryLoader("s3://my-bucket/documents")
docs_s3 = s3_loader.load()

# 14. GCSDirectoryLoader
gcs_loader = GCSDirectoryLoader("gs://my-bucket/data")
docs_gcs = gcs_loader.load()

# 15. GoogleDriveLoader
drive_loader = GoogleDriveLoader(document_ids=["1AbCDeFG12345"])
docs_drive = drive_loader.load()

# 16. NotionDirectoryLoader
notion_loader = NotionDirectoryLoader("notion_workspace")
docs_notion = notion_loader.load()

# 17. SlackDirectoryLoader
slack_loader = SlackDirectoryLoader("data/slack/")
docs_slack = slack_loader.load()

# 18. GitHubFileLoader
github_loader = GitHubFileLoader(repo="owner/repo", branch="main", file_filter="README.md")
docs_github = github_loader.load()

# 19. TelegramChatFileLoader
telegram_loader = TelegramChatFileLoader("data/chat_export.json")
docs_telegram = telegram_loader.load()

# 20. RedditPostsLoader
reddit_loader = RedditPostsLoader(subreddit="MachineLearning", limit=50)
docs_reddit = reddit_loader.load()

# 21. ArxivLoader
arxiv_loader = ArxivLoader(query="transformers", max_results=2)
docs_arxiv = arxiv_loader.load()

# 22. AirtableLoader
airtable_loader = AirtableLoader(api_key="YOUR_API_KEY", base_id="app123", table_name="Data")
docs_airtable = airtable_loader.load()

# 23. AirbyteSalesforceLoader
sf_loader = AirbyteSalesforceLoader(connection_id="xyz123")
docs_salesforce = sf_loader.load()

# 24. CodeTextLoader
code_loader = CodeTextLoader("src/utils.py")
docs_code = code_loader.load()

# 25. Image-rich PDF / OCR Loader
ocr_loader = UnstructuredPDFLoader("docs/diagrams.pdf", strategy="hi_res")
docs_ocr = ocr_loader.load()
