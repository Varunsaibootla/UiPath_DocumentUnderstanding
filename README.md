UiPath Document Understanding: Intelligent Document Processing AutomationA robust, end-to-end automation solution built with UiPath Document Understanding framework to intelligently process and extract key data from multiple, variable document types (Invoices and Receipts), ensuring high accuracy through dynamic classification confidence-based human validation and model training.
🚀 Key Features and Highlights
Intelligent Document Classification: Uses a Keyword-Based Classifier to accurately categorize incoming documents (Invoices and Receipts) for subsequent, type-specific extraction.
Dynamic Human-in-the-Loop (HiL) Validation: Implements a conditional workflow where documents with a classification confidence score below a threshold ($0.75$) are automatically routed to the Present Classification Station for human review and correction, boosting accuracy and reliability. 
Classifier Retraining/Self-Correction: Incorporates the Train Classifiers Scope to automatically retrain the Keyword Classifier with human-validated data, enabling the model to learn from new or low-confidence documents and continuously improve performance.
Structured Data Extraction: Leverages a Regex Based Extractor configured via the Taxonomy Manager to accurately pull specific data fields (e.g., Invoice Number, Account Number, Date, Total, Server Name).
Extraction HiL Validation: Utilizes the Present Validation Station to allow human operators to review and correct extracted data before final output, ensuring data integrity.
End-to-End Processing: Manages the full document lifecycle from ingestion (iterating through an input folder) to final data output (exporting results to a structured Excel/CSV file).

🛠️ Technology Stack
RPA Platform: UiPath StudioCore 
Framework: UiPath Document Understanding
OCR: UiPath Document OCR (used for document digitization)
Classifiers: Keyword Based Classifier
Extractors: Regex Based Extractor
HiL Tools: Present Classification Station, Present Validation Station
Data Handling: Taxonomy Manager, Export Extraction Results, Write Range Workbook

⚙️ Project Architecture and Workflow

The project follows a sequential process flow for each document in the input folder:

INIT (File Ingestion): Iterates through files in the configured InputFiles folder.
TAXONOMY: Loads the pre-defined document schema using the Load Taxonomy activity.
DIGITIZATION: Converts the document into a usable format (Document Object Model - DOM and Document Text) using UiPath Document OCR.
CLASSIFICATION: Classifies the document type (Invoice or Receipt) using the Keyword Based Classifier.
VALIDATE & TRAIN (Adaptive HiL):
Checks if the classification confidence is below $0.75$.
If Low Confidence: Routes the document to the Present Classification Station for a human operator to correct the classification. The corrected data is then used to Train Classifiers Scope to update the model's knowledge (classification.json).
If High Confidence: Skips human classification and proceeds directly.
EXTRACTION: Extracts the required fields for the identified document type using the Regex Based Extractor.
VALIDATION: Routes the extraction results to the Present Validation Station for human review and correction.
EXPORT: Converts the final, validated extraction results into a DataSet and exports the structured data to a type-specific Excel file in the OutputFiles folder.

📈 Impact and Value

This project demonstrates a core competence in implementing an advanced Document Understanding solution, providing the following business benefits:

Increased Processing Efficiency: Automates the data capture process, significantly reducing manual data entry time.
High Accuracy ($>95\%$): Achieved through a multi-layer validation strategy, including dynamic confidence-based HiL and manual validation before final export.
Enhanced System Resilience (Self-Learning): The automatic classifier retraining mechanism ensures the automation adapts to new or slightly varied document formats over time, reducing future maintenance effort.
Auditability: All processed data passes through a validation step, ensuring compliance and a clear audit trail for extracted information.
