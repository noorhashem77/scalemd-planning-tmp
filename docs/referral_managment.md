Referral Management:
A workflow on top of documents, a record is categorized as Referral gets a referral entity, status row, du date/assigned, activity history, optional SMS/reply automation, appointment tracking, sharing/portal, and analytics. It groups related referral docs around the patient/referral.
Referral SMS is patient texting from a referral record, in the referral inbox/viewer the user can click on send SMS, picks/edits a template, confirms the patient phone number, and submits. The app creates an SMSmessage attached to the document parent, usually a ReceivedFax, sometimes a Receiver or EmailAttachment.
Referral portal is for external partner orgs to view and collaborate on referrals, the flow is:
Your org invited a partner
Partner signs up and gets their own lightweight org/user account with no_features + referral_portal
If the partner is new they become pending_approval
Your org approves or reject them from the Partner Approvals
Once approved, specific referrals are exposed through ReferralShare
The portal shows shared records, mapped external statuses, activity, messages, uploaded documents, appointments, unread counts, etc.
Referral entity grouping:
ReferralEntity is the grouping layer for “tis patient referral as a case” not just one document A referral entity has:
One primary record
Linked secondary records through ReferralEntityRecord
Current status through the primary record
patient/provider filed copied from the primary record
Activity history through ReferralEntityActivity


