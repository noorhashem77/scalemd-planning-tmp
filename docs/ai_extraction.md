AI Extraction:
A stateless FastAPI service on Cloud Run, it received GCS document URIs, calls Google Vertex/Gemini and sometimes Google vision, then returns structured JSON extraction/classification results to the Rails App.
It does not use its own DB, redis, kafka, sidekiq, or internal queue. The service uses:
FastAPI + uviron
Google Cloud Storage
Google Vertex AI / Gemini
Google Vision OCR
App internal API only for patient matching, it does not talk to EMA or the Rails DB directly
There is no persistent state except temporary /tmp files during PDF truncation and temporary truncated ODFs in GCS
How a request works:
Rila sends a JSON POST with a gcs_uri
Ai-service verifies the Google ID token service account
The extractor decides whether to pass the pDF directly to Gemini vision, truncation it first, OCT it with vision, or read text from GCS
It builds a prompt and structured output schema
It calls Gemini/Vertex
It parses/repairs/validates JSON into Pydantic models
It returns structured JSON to Rails
The shares behaviour in the services/base.py are reuters on Vertex quota/availability/internal/deadline errors, generic model calls can rotate regions, PDFs can be page-limited, and non-vision PDFs go through OCR
Cloud Run configuration is 100 * 60 = 6000 concurrent request slots
Rails uses Redis and DB around this service:
redis/sidekiq: jobs and retires
Redis checkpoint cache: AiService:CheckpointStore caches successful AI step responses for 6 hours so a Sidekiq retry does not re-call already successful AI endpoints
App owns business logic, it decides whether extraction should run, which extraction endpoint to call, how to interpret the response, how to write au_results and records, and whether to enqueue downstream auto-upload
Ai-service owns model extraction, it accepts a GCS URI plus request options, prepares the document, calls Vertex/Demini, validates the structured output, and returns JSON
Patient data, insurance, provider lists, classify category, classify records, multi patient detection for split-suggest to split the document, authorization details, health-codes, marketing-reps, date-of-service, providers, etc.
AiResult is the Extraction status/result row for normal inbox records. parent_type/parent_id can point at ReceivedFax or EmailAttachment
We use OCR and an LLM but not always for the same thing:
LabelAndExtractInformationWorker still starts Google Vision OCR first
It waits until OCR output exists in GCS, it is saved in the same GCS bucket as the document
Then it enqueues PateitnInformationExtractionWorker
PateitnInformationExtractionWorker reads that OCR output, but the main unified extraction call sends the PDF GSC URI to ai-service
Ai-service then uses Gemini on the PDF/vision input for /extract/unifies or /extract/unified-with-provider
So the mina patient/title/unsurance/provider unified extraction is LLM on the PDF not “LLM on OCR text”
Why OCR still exists:
Auto_labelling still depends on OCR
Some old classification
Ai-service is basically stateless from the app db perspective, it takes a GCS URI, runs Gemini/Vertex, returns JSON over HTTP
Title generation, file_title comes from unified document. The final title is truncated to 100 character and written to both AiResult.file_title and Record.document_title
Core app entities:
ReceivedFax: normal inbox parent for inbound faxes, has a record, organisation, fax_number, extraction result, and downstream, context
EmailAttachment: email attachment parent that can run the same extraction worker
Record: Durable document row, stores the GCS-backed file identity and user-facing extracted fields such as patient name, DOB, title, category, provider, phone, address
AiResult: Extraction status/result row for normal inbox records, parent_type/parent_id can point at ReceivedFax or EmailAttachment
EmrUpload: Downstream EMR upload status row, AI extraction creates failed rows only for records that were true upload candidates
FaNumber: can carry per-number settings such as auto_upload and owner routing that affect extraction consequences
Normal Inbox trigger:
LabelAndExtractInformationWorker is the bridge from document ingestion to AI extraction
Important distinction: for the current normal inbox path, OCR is not the main input to unified extraction. Rails still starts Google OCR first, waits for OCR output, and passes that text into PateitnInformationExtractionWorker, but the main unified ai-service call sends the original PDF GCS URI to the LLM, along with the page count. The OCR text remains useful for auto-labelling, legacy Rails-side prompts, classififcation/special org branches, page/text helpers, and gating the worker sequence
It loads a ReceivedFax or EmailAttachment
It returns unless the org has auto_labelling or ai_extraction
On the first attempt, it captures record.file_name and record.num_pages and starts Google Vision OCR against the actual file in the GCS bucket path
It polls GCS for files with prefix <ocr_prefix-output>
When OCR output exists, it enqueues:
LabelReceivedRecordWorker when auto_labeling is enabled
PatientInformationExtractionWorker when au_extraction
Main extraction worker:
PatientInformationExtractionWorker owns the normal inbox logic. It runs on queue patient_information_extraction with retry 7 and a roughly 3h retry window
The worker:
Loads OCR JSON from GCS using the captured OCR prefix
Builds OCR text from that JSON for Rails-side logic such as Athena detection, legacy prompts, split-suggestor input, provider fallback input, and other special branches
Runs inside PATEINT_INFORMATION_EXTRACTION_AI_LIMITER
Calls unified ai-service extraction unless the record is a split child that can safely skip it. This unified call sends the PDF GCS URI, not the OCR JSON to ai-service
Runs optional feature/org-specific steps. Some of these use OCT text, some use ai-service on the PDF, etc.
Writes AiResult and Record
Ensures referral status exists if the document is categorized as Referral
Enqueues downstream EMR upload or creates a failed EmrUpload row when appropriate
Clears redis checkpoints only after terminal success or exhausted retires
Persistence:
ai_results: file title, patient name, dob, phone, gender, email, address, provider, date of service, failed column, status, parts_json
records: patient dob, patient name, gender, address, city, state, zip, phone, email, document title, practitioner name
Features:
Ai_extraction
Auto_labelling
Document_classification
Multiple_patient_detection
Extract_provider
Extract_patient_insurance
Extract_referring_provider
Auto_upload_emr
Task_auto_upload
Extract_authorization_details
Ai_service_titling
extract_health_codes


Service Mapping:
Main file is just a FastAPI app, routes, middleware registration
auth/ is for google-id token validation
config/ is used for model/page-limit/safety.runtime config, loads and exposes YAML config
modes/ all of the pydantic request/response models. In this repo the model files are simply just the Pydantic schemas, like the shape of the request and response HTTP requests.
services/ the extraction engines. The service files are the ones that do the actual work, they are the extractor classes, download the document, call Gemini, parse JSON, handle retires, and return a types result.
clients/ internal callback client to rails app

DB schema:
Ai_results.parent_id is the id of the recieved_faxes when the parent_type = ‘ReceivedFax’
Records table:
The shared document row, ai writes a subset of extracted filed here because the UI, search, analytics, referral management, and EMR upload code read from records, not only from ai_results
Important columns AI updates:
Patient fields: like name, mrn, dob etc.
Document fields: document_title, document_category_id, preactitioner_name
Referral fields: current_referral_status_id, referring_provider, provider_office
storage/count: file_name, file_Extension, num_pages
so , ai_results is the extraction audit/result object, records is the app-facing document object
Ai_results table:
This is the normal inbox extraction results table
Parent_type, parent_id columns: polymorphic link to ReceivedFax or EmailAttachment
Organization_id: tenant scope
Status: enum unattempted, in_progress, successful, failed
Failed_column: which patient field failed
Patient_info_edited, is_label_edited: whether a user corrected AI output
Patient fields: patient name dob mrn etc
Document fields:
Provider fields: provider, referring provider, provider name fields, provider_office, npi, provider address fields
Health codes, icd_codes_json, cpt_codes_json_ hcpcs_codes_json
Authorization fields: authorization_number, authorization_number_of_visits etc.
Split fields: is_multipatient, unique_patients_json_ parts_json, etc.
Document_categories table:
This is the org facing category table, records.document_category_id points here
Columns
Organization_id each org owns its category rows
Emr_category: display/EMR category name
Ai_supported_document_category_id: links the org category to the global AI catalog
Classification_hints: org-specific hints sent to catalog classification
Ai_supported_document_categories: this is the global finite category catalog
Auto_upload_categories: this is the per-fax-line category gate, this table answers: for this received fax number, is this classification document category allowed to auto-upload
Emr_uploads: this table records chart upload, chart creation, task creation, insurance population, and failed rows
Failed extraction with upload eligibility created a failed emr_uploads row so staff and support can see why automation stopped


Infra:
AI service runs on cloud run, cloudrun calls Certex / Gemini models, then Vertex returns to CloudRun and cloudrun calls app
Max scale 100, min scale 36, 4Gi, 1 CPU, no CPU throttling




Questions:
What is prior authorization
Explain better how we use redis
Explain how we use any sort of queue or batch processing if we do, what if 1000 documents come in at once, how does our system handle them all?
Does the app just wait on the response from the HTTP request it sent to the ai-service, doesn't that take a while to run?
Why are things saved in both ai_results and records? It feels a little confusing, why not save everything in one or the other?
What happens if a PDF has too many pages, how do we deal with that and is that logic in the app or the ai-service?
What are “strategies” for things like title generation and how do they work?
Why does the app need workers if the ai-service is the one doing the actual work?
app/models vs app/services in the ai-service what do each do?
In the app what is the difference between the app workers and the app/services/ai_service
How does this work: “Redis checkpoint cache: AiService:CheckpointStore caches successful AI step responses for 6 hours so a Sidekiq retry does not re-call already successful AI endpoints”
