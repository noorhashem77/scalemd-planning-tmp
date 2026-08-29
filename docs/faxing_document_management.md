Faxing and Document Management

High level overview: A clinic can get one or more fax numbers where outside senders fax documents to those numbers, the app stores each document as a secure record, and clinic users see the incoming document in their inbox where optional automations can label, extract, forward, upload, or route them.

A clinic is represented by an organization, users belong to the organization and the organization may also have departments, roles, EMR credentials, feature flags, and billing configuration. So who owns each fax number? A fax number can be attached at different levels
Organization
Everyone with org level access can generally see documents for that number
Department
The number routes documents to a department specific area/access group
User
The number is tied to a specific users record access
Developer/API account
The number is for API/developer-platform style recieve/send flows rather than normal clinic inbox flows
During onboarding the clinic either gets a new fax number or we can port their existing number
We use the following tools for faxing Phaxio, Telnyx, and Sinch. We use these because the incoming clinic might want to keep their fax number and it might already be with one of these providers so we have to use it via that provider or we can I *think migrate the number to another provider?
When someone sends a fax to the clinic number, one of three paths may occur:
The external fax provider like Phaxio, Telnyx, or Sinch receive the real fax and calls the app with the document and transmission details
If one app-owned fax number sends to another-app owned fax number, the app can copy the document internally and create an incoming fax directly from the receiving organization. Basically if a document moves between two numbers the app already controls, the app does not need to wait for the outside fax vendor to hand the PDF back, it can copy the stored document, create a new incoming fax for the receiving clinic, preserve useful metadata/labels, mark the sending side successful, and notify the receiving clinic
API owned numbers create developer-facing received fax records and usually notify the developers callback URL
For all three ^ the outcome is the same for the clinic, a new incoming fax/document appears in the app
When a fax lands we create a Record row for the document that we save in s3, then we create a ReceivedFax row that has all the info about the actual fax as well as it references the Record row
A ReceivedFax belongs to a FaxNumber, Record, and Organization. It can have labels, AI results, EMR upload, SFTP uploads, SMS messages, referral replies, and callback rows
When a user opens a fax we can return a short-lived signed PDF URL
Document viewing uses PSPDFKit as the main viewer, with react-pdf as fallback. Users can send/reply, print, download, download+archive, edit patient/document info, create secure links, notify/assign, send/create chart, create task/note, SMS from referral inbox, referral replies, SFTP upload, sign/annotate/edit PDF, split, archive/unarchive, update referral status, share referral, and complete assigned docs
Notify: if you enter a users email it emails that user and stores the email in the records tag, if you select a department it does not just tag the record, it reassigns the received fax to that departments first active fax number, or an email attachment to that department's first email address, then emails the department users. This is internal to the org
Assign Document: creates an AssignedDocument task. It links a user, assigner, note, status, and document parent. That parent can be a ReceivedFax, Receiver, or EmailAttachment. It powers the assigned-record work queue and completion/reassignment flow. Must be a user in the same org, when assigning a doc to a user we fill assignee, document status, and optional note. Gives the assignee access to the record, assignee get an email notification if their assigned records notification preference is on, assigned queue reads AssignedDocument rows where completed_at is blank
Share: is a referral portal access, a ReferralShare grants an external partner org access to a referral record via an active share row, it notifies partner users, allows portal collaboration, and can be revoked by setting unshared_at. This is not the same as notify or assign
Send record: is a secure-link fax path, it does not fax the actual document body, it creates an access code, expiry, and can_view status, then generates an access-code cover sheet telling the recipient to go to view.medsender.com and enter the access code plus their fax number
There are three different things users may call “share”:
Secure link: creates/reuses an access code on the Record or Receiver and returns a copyable link. It does not send anything by itself, does not create a new outbound Receiver, and does not appear like a fax/email send. It is basically bearer-link access to view/download the document
Share with Partner: referral portal sharing, this created a ReferralShare between one referral record and one ExternalPartner. It gives the partner org portal access to that referral, it can be revoked, this is not fax/email delivery
Send record: actual outbound delivery, this creates a outbound Receiver rows for provider fax/email sends, duplicates the record for sending, tracks fax/email status, retries, recipient info, cover sheet/direct fac behaviour, and show up in Sent


Optional automation can run after a fax arrived, creating a ReceivedFax can trigger follow up work:
Auto reply: sends a configured reply when a fax arrives
SFTP auto-upload: uploads received docs to a configured SFTP location
Fax-to-email forwarding: forwards the received fax to configured email recipients
Webhooks: Notifies an external system that a fax was created
AI labelling/extraction: creates/runs extraction jobs when enabled so the document can be categorized and important fields can be pulled out
EMR upload: Later workflow can upload the document or extracted info into the clinics EMR (create chart, upload to chart, tasking)
Once the fax is visible in the inbox the clinic workers can:
Open and review the PDF
Rename or categorize the doc
Adding label/tasks/statuses
Archive/unarchive it
Forward it as a fax or email
Trigger upload or chart/task creation in their EMR
Sending faxes: When a user sends a fax, the app first marks it as in progress, then sends it through the correct fax vendor (Sinch, Telnyx, Phaxio) for that sender number, the vendor gives back an ID, later the vendor calls the app back to say whether the fax succeeded or failed and how many pages were sent.
When we send a fax we can send a normal send_record which is not a full document fax, it sends an access-code cover sheet so the recipient retrieves the document securely. Direct fax sends the actual PDF payload, optionally with a cover sheet.
We use mailgun as our email vendor, when sending emails we usually send a secure Medsender link
Clinics/locations do not get a shared “clinic login”, People get User logins a clinic group is usually one organization, locations are usually Departments, and each department/location can own one or more FaxNumber
Organization: is the tenant/account and has many users, departments, and fax numbers
User: is the login identity. A user can belong to multiple orgs through organization_users, and can belong to multiple departments through department_users
Department: Is the location/sub-unit model. It has many users and can own fax numbers
FaxNumber: is polymorphically owned by an Organization, Department, User or Developer.
For normal org/user/department fax numbers, organization_id is required, so the fax number still belongs to one tenant
For multi location clinics the common setup is:
One org for the whole clinic group
One department per location
Each department gets its own fax number
Staff get individual user logins
Users are added to one or more departments, so they can see/send from those department fax numbers
Org-owned fax numbers are shared broadly; department-owned numbers are location-scoped user-owned numbers are individual-scoped


In the UI we have the following (note that the main thing to keep in mind is that the UI makes everything look like a document row, but backend reality is usually: Document file + source envelope + workflow state, so when a user click a button, the app needs to know: is this uploaded, received fax, internal share, email attachment, referral item, sent receiver, or assigned task):
Uploads
Documents the org directly uploaded into the platform
Some actions on this page are:
Upload
Send: turns the selected uploaded record into outbound delivery object, usually receiver rows for fax/email sender
Send to chart / create chart / create task, uses the selected Record for EMR workflows
Edit: changes document/patient metadata on the Record
Merge: creates a combined document from multiple records, optionally archives originals
Archive: hides the uploaded record from the active view
Create Copy: duplicated the uploaded record
Inbox
A union view, one row can be:
ReceivedFax: inbound fax to one of your org/user/department fax numbers
Receiver: an internally shared record from another user/org
EmailAttachment: inbound email attachment
Sometimes jobform/reply-related records depending on enabled flows
That is why the UI has a hidden but important idea: receiver_type, the row may look like a “document”, but backend actions need to know what kind of parent it really is.
Common actions:
Download: the underlying document
Send to chart / create new chart / create task
Upload to SFTP folder: only applies to inbound faxes, bc SFTP upload is tied to ReceivedFax
Edit: patients document metadata
Labels: tags the document for workflow/filtering
Notify: shares/alerts another user or department internally
Assign Document: creates an AssignDocument task pointing at the inbox parent
Archive: archives the inbox parent, no necessarily the underlying GCS file
Merge: combines compatible selected documents
Referrals
A specialized inbox for referral workflow, it still shows received/shared documents, but filtered and enriched with referral-specific state
Extra referral concepts:
Referral status tracks where the referral is in the workflow
Referral replies are structured outbound responses, often back to the referring provider
SMS is patient outreach from the referral context
Partner approvals/portal features are collaboration around the referral
Referral entity/grouping helps tie related referral documents and activity together
Common actions:
Edit, labels, archive, download
Send to chart / create chart / forward to EMR
SMS: send patient text messages from the referral inbox
Call: call workflow tied to the referral / patient
Notify: internal user / department notification
Referral Replies: generate/send a templated reply tied to the referral
Assign Document: create a task for someone to work the referral
Upload to SFTP Folder: again only when the row is a received fax
Sent
The outbound history page, it is mostly about Receiver rows: “we set this record to this recipient”
It can show different categories:
Fax sends to providers
Email sends to providers
Referral replies sent to providers
Patient sends, including email/SMS-like patient delivery flows
Common Actions:
Resend: send the same outbound item again
Resend All Failed: retry failed fax sends where allowed
Filters: switch between provider fax, provider email, referral replies, patient sends
Send to Chart: upload a sent document to the EMR
Sent is “delivery attempts and delivery history”, the same original document may appear multiple times if sent to multiple recipients
Assigned
A task queue not a document store
An AssignedDocument points to a parent document source, usually:
ReceivedFax
Receiver
EmailAttachment
The assigned row includes assignee, assigner, note, status, completion state, and the underlying document info
Common actions:
Download
Send to chart / create chart / create task
Edit the document / patient metadata
Update Assigned Document: change status or assignee
Labels: tag the underlying document
Mark Complete
Mark Complete and Reassign: finish your task and create a new one for someone else
Mark Complete and Assign back: send the task back to the original assigner
Assigned is “work assigned to people” completing an assignment does not mean the document disappear or is deletes, it only completes that task layer
Recapture
Inbound
Outbound
Contacts
Settings
Admin


Questions:
So for app owned fax numbers do we not use the fax providers at all?
How does the share option work for documents? And how is share different from send_record?
Tell me more about task templates and providers etc.
I want to know more about these two:
Partner approvals/portal features are collaboration around the referral
Referral entity/grouping helps tie related referral documents and activity together

Settings options for users:
Notification Options
Get email notifications when records are received
Get email notifications when records are received via email
Get email notifications when records are assigned to you
Get email notification when EMR uploads fail
Get email notifications on total failed faxes sent in a day
Manage labels:
Add labels, tag incoming documents to organize, filter, and route work in your inbox. Add keywords to a label and we’ll apply it automatically when a matching document arrives. We can also autolabel records using ai
Manage categories
The categories are assigned to your incoming documents, each one maps to a category dropdown value in your EMR, selected automatically when auto-upload files the record. When a document arrives the AI picks one of these categories, if auto-upload is enabled on the receiving fax line, the matching EMR Category is selected in your EMR’s category dropdown so the record files in the right place, edit the EMR category on a row to change which value gets picked.
Manage Task templates
Save common task setups so you don't re-type them, link a template to a document category to auto-fire it on matching auto-uploads. Templates also appear in the Send to Chart and Create Task modals for manual use. Set Score to control who can pick a template, yourself, a department, or the whole organization. Note, autotasking only fires when auto-upload is enabled on the receiving fax line.
Task templates are EMR task presets, a task template stores task name, task type, task details, priority, notes, assignees, optional document category, scope: organization, department, or user
They are used when users create tasks manually, create charts with follow-up tasks, or when auto-upload creates an EMR task automatically after a document is classified.
Providers are the assignee list for those EMR tasks. They can be users or staff groups, active/inactive, and optionally tied to a specific EMR credential. If an org has multiple EMR credentials, the app tries to pick providers from the credential tied to the fax number
Manage providers
The people and groups in your EMR that tasks can be assigned to. Add or sync providers here so they show up in the Assign To list on Task Templates. Task Providers mirror your EMR’s Assign To Options (users and staff groups). Templates use them to route auto-created tasks to the right person or group. Keep this list in sync when staff join, leave, or change roles in your EMR.
Toggle features



Feature Access, Billing, and Charging
We use chargebee for billing
Feature access is controlled by features and subscriptions
Money movement is handled by Chargebee subscriptions, invoices, add-ons, and plan/subscription metadata
Usage is measured from production DB rows such as receivers, received_faxes, patient_records, API fax rows, referral records, and SFTP processing logs
Buying a plan or add-ons gives an account feature access. The app stores that access as feature rows attached to the organization, when a user tries to send, extract, upload, use SFTP, or manage referrals, the app checks those features
Billing is a separate path, when Chargebee creates a pending invoice, the app calculates the customers usage for billing window, adds overage charges when needed, closes the invoice, and only then marks the counted usage rows as billed
Features is the catalog row, Subscription joins a feature to an organization and can store settings/trial expiration, the app commonly calls organization.feature_enabled? Or checks organization.features.pluck(:name) before enabling behaviour
BillingAccount which is one chargebee customer, a BillingSubscription which is one chargebee subscription under a billing account, BillingSubscriptionAssignment which assigns a subscription to an Organization, Developer, or SuperOrganization, and a billingLedgerEntry which is intended ledger record for billed usage by category
We can measure and bill based off of:
App fax pages: sent fax pages from Receiver rows and received fax pages from ReceivedFax rows
Sent email records: counted as one page each in several billing paths
Sent patient records: counted as one page each in several billing paths
API fax pages: Sent/received API fax pages from ApiSentFax and ApiReceivedFax
Careviso SFTP AI usage: Completed SFTPPorcessinglog rows with billable successful file page counts
Referral Management: unique referral patients based on records in the organizations Referral document category
Fax numbers: Active fax-number count, minus included number allowance when the subscription/add-on metadata says to charge number overages

Infra:



Questions
How do we handle this in the app:
State-transition correctness.
Atomic “update state and enqueue next job.”
Recovery from worker crashes.
Expired job leases.
Retry and timeout policies.
Human-wait states.
Scheduled wakeups.
Duplicate event handling.
Parallel-step coordination.
Cancellation.
Workflow migrations after deployments.
Operational status views.
Stuck-workflow reconciliation.
Event history or equivalent audit details.
