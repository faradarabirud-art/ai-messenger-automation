# Recreate the workflow

1. Connect your own Facebook Page and Messenger webhook to Make’s Facebook Messenger → Watch Messages. Check your Meta app access for the intended audience. Ignore outgoing echoes, duplicates and empty text.
2. Use Data store → Get a record keyed by Sender PSID. Store conversation history, last question, last answer, country, study level, last updated, human_handover (Boolean), handover_time (date) and handover_reason (text). Allow a first-time sender with empty memory. Stop if human_handover is true.
3. Put your reviewed reference in Google Sheets. For the sample CSV, create a separate tab and use =TEXTJOIN(CHAR(10),TRUE,Reference!C2:C) in A2 after naming the imported tab Reference. Read A2 with Get a Cell.
4. Insert the prompt into Make AI Toolkit → Simple Text Prompt. Replace square-bracket placeholders with mapped fields. Keep history bounded to recent turns.
5. Route on the trimmed Answer. An exact HUMAN_HANDOVER goes to the handover branch. Send a nonempty normal answer only when it contains no internal marker. Hold malformed marker responses for review.
6. Send replies using HTTP POST to https://graph.facebook.com/{supported-version}/{page-id}/messages. Use a protected Make connection restricted to https://graph.facebook.com with the Authorization header and a Bearer Page token. Use structured JSON fields for recipient.id (Sender PSID), messaging_type (RESPONSE) and message.text (Answer). After success, update the sender’s history with the question and reply.
7. For handover, update or insert the sender record with human_handover true, timestamp and reason. Send a fixed acknowledgement such as “কাউন্সেলরের সঙ্গে কথা বলার অনুরোধটি পেয়েছি।” Log a Pending row in a restricted sheet and notify authorised staff through Gmail. Staff should check the Page inbox and set the flag to false when finished. Monitor notification failures so paused enquiries are not forgotten.

Use synthetic data for testing. Keep access tokens, webhook URLs, customer IDs, history, staff emails and production exports private. Limit retention and update the privacy notice to reflect active services. Write untrusted spreadsheet values as raw text and escape user text in HTML emails.

## Blueprint configuration

Import praxis.blueprint.json into a new, inactive scenario. This is a sanitized template, not a backup. Make import and live service delivery have not been tested on this copy. The embedded prompt comes from the export. prompt.txt is an optional shorter alternative.

- Recreate webhook 1, select AI connection 2, and bind modules 6, 7 and 9 to one new data store. See schema.json for the field types.
- Reconnect Sheets 5 and 13. Select your spreadsheet again in both. Name the helper tab Messenger Canada and use A2. Create Human Handover with the header row in handover.csv. Confirm the sheet is private.
- For HTTP 4 and 11 replace YOUR_PAGE_ID, select your own credential and recreate the JSON body structure from reply.json. Check the recipient and text mappings after reselecting it. Use the fixed Bengali acknowledgement in 11.
- Connect Gmail 14 and replace the invalid example recipient with an authorised test inbox.
- Resource IDs and editor restore labels were removed. The public copy maps the missing-flag check, sets false on ordinary saves, trims leading tabs, disables HTTP redirects and uses RAW sheet writes. The live export uses exact, untrimmed answer comparisons. The additional safeguards in the guide, including deduplication and malformed-answer handling, are recommendations.
