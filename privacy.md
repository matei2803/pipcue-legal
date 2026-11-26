# Privacy Policy for PipCue

**Effective date:** November 5, 2026  
**Last updated:** November 26, 2026

PipCue ("PipCue", "we", "us", or "our") is a local-first Android application designed to help professionals keep track of conversations that may need a reply.

This Privacy Policy explains how PipCue accesses, uses, stores, and shares information.

## 1. Who We Are

PipCue is provided by:

**Developer / Trader:** Matei Sofronie  
**Country:** Romania  
**Email:** mateisof2000@gmail.com 
**Postal address:** Str Sold Ene Modoran 3, Bucharest

For privacy-related questions, you can contact us at the email address above.

## 2. Our Privacy Approach

PipCue is designed around a local-first model.

The content of your conversations is processed on your Android device. PipCue does not upload your notification content, sender names, conversation names, or message bodies to developer-controlled servers.

PipCue does not require a PipCue account.

PipCue does not sell personal data.

PipCue does not contain advertising.

## 3. Notification Access

PipCue uses Android Notification Access to identify conversations that may require a reply.

Android grants notification-listener applications broad access to notifications displayed on the device. PipCue uses this access only for the functionality described in this policy.

PipCue filters notifications and processes eligible notifications from communication applications that PipCue supports and that you choose to monitor, such as WhatsApp, WhatsApp Business, Gmail, Slack, and Telegram.

Depending on the notification provided by the source application, PipCue may locally access information such as:

- the application that generated the notification;
- sender or conversation name;
- notification title;
- notification or message text;
- conversation identifiers or notification metadata;
- timestamps;
- whether a notification belongs to an individual conversation, group, summary, or other notification type;
- other structured Android notification information required to identify, group, and manage follow-ups.

PipCue does not use Notification Access to create a remote history of unrelated notifications.

Notification Access can be disabled at any time through Android system settings. If it is disabled, PipCue will no longer be able to automatically detect new conversations requiring follow-up.

## 4. Information Stored on Your Device

PipCue may store the following information locally on your device:

- pending conversations;
- sender or conversation labels;
- relevant notification or message content;
- timestamps;
- monitored application selections;
- snooze status and snooze times;
- ignore rules;
- conversation state;
- application preferences;
- appearance and theme settings;
- reminder preferences;
- aggregate local usage statistics relating to completed follow-ups.

This information is used to provide PipCue's core functionality.

Sensitive conversation information is kept within PipCue's local application storage and is excluded from Android backup where supported by the application's backup configuration.

## 5. How We Use Information

Information processed by PipCue is used to:

- identify conversations that may require a reply;
- merge notifications belonging to the same conversation;
- display pending follow-ups;
- prioritize unresolved conversations;
- provide snooze, done, ignore, and reminder functionality;
- open the relevant source application when requested;
- maintain local application preferences;
- provide local statistics;
- determine access to PipCue Pro features.

We do not use the content of your notifications for advertising.

We do not use message content to build advertising profiles.

## 6. Information Sent Off Your Device

PipCue processes captured notification content locally on your Android device. PipCue does not upload notification text, message bodies, sender names, or conversation labels to developer-controlled servers. The application does not provide this conversation content to advertising or analytics services or to the Google Play Billing integration.

Certain functions rely on Google Play services and may involve technical information leaving your device.

### Google Play Billing and subscription information

PipCue uses Google Play Billing to display PipCue Pro subscription offers, manage purchases, check subscription status, acknowledge purchases, and restore access to eligible paid features. The app may receive product identifiers, purchase tokens, purchase and subscription states, and related entitlement information from Google Play. PipCue stores limited entitlement-validation information locally to support temporary offline entitlement checks. Depending on the app version, this may include a last-confirmed timestamp or elapsed-time and device-boot information. PipCue does not operate its own purchase-verification server and does not maintain a local archive of payment-card details or purchase tokens.

Google Play handles payment processing and may process purchase details, transaction information, Google Play account information, and regional pricing information. PipCue does not receive full payment-card details. Google's handling of information is also described in [Google's Privacy Policy](https://policies.google.com/privacy).

### Billing SDK diagnostics

The Google Play Billing Library and related Google transport components can generate and transmit technical diagnostic events to Google. Depending on SDK operation, these events may include billing-operation information and technical context such as the app version, Android version, device manufacturer and model, operating-system build information, locale and country settings, network characteristics, and event timestamps. Billing diagnostics may be generated when the app connects to or checks Google Play Billing, including before a user purchases a subscription.

These technical diagnostics are distinct from the content of your conversations. PipCue does not intentionally supply notification text, sender names, message previews, Gmail subjects, or conversation records to the Billing SDK.

Billing diagnostic events may also include randomly generated identifiers used to correlate operations within a Billing client session or purchase flow, as well as technical events describing the initiation and outcome of the Google Play purchase interface. These identifiers are not conversation identifiers supplied by PipCue, and these events do not constitute general tracking by PipCue of messages, conversations, or navigation throughout the app.

The exact data fields and handling of Google SDK diagnostics may depend on the version and operation of Google's services. We review these practices as part of our Google Play data disclosures.

## 7. Support Communications

If you contact us for support, privacy requests, or other inquiries using the published contact details, we may receive the information you voluntarily provide, such as your email address, message contents, and any screenshots or diagnostic information you choose to attach. Your email service and our email provider may also process the correspondence to deliver it.

Please avoid sending confidential conversation content unless it is necessary for your request.

Support communications are retained while needed to handle a request and, where appropriate, for related follow-up, disputes, preventing abuse, or compliance with legal obligations. The applicable period depends on the nature of the request and any legal requirements. You may request deletion of support information using the privacy contact listed below, subject to applicable legal exceptions.

## 8. Data Sharing

PipCue does not sell personal data or share captured notification or conversation content with advertisers, advertising networks, or data brokers.

The Google Play Billing integration communicates with Google to support purchases, subscriptions, entitlement checks, and technical diagnostics as described in Section 6. This does not involve sending captured conversation content to Google Play Billing.

Information you voluntarily send for support may be handled by email-service providers used to receive and manage that correspondence.

Information may also be disclosed where required by applicable law, valid legal process, or for the establishment, exercise, or defense of legal claims.

If PipCue's data practices materially change, we will update this policy and the applicable Google Play Data safety disclosures as required.

## 9. Data Retention and Deletion

Pending and snoozed conversations, including available message previews and labels, remain stored locally while needed for the follow-up functionality, unless you complete, ignore, or otherwise remove them. PipCue does not apply a universal automatic expiration date to all pending conversations.

When you mark a conversation as **Done**, PipCue deletes the corresponding active conversation record from its local database and updates applicable aggregate statistics. This is a logical database deletion; it is not a guarantee of immediate forensic erasure from all device storage.

When you **Ignore** a conversation, PipCue deletes the current conversation record but keeps a local ignore rule so similar notifications can be skipped in the future. An ignore rule can include the source application, a conversation key, a display name, and its creation time. Removing an ignore rule does not restore the conversation that was previously ignored.

When you **Snooze** a conversation, PipCue retains the conversation data locally so it can become active again when the snooze period ends.

To help avoid duplicate processing, PipCue also keeps local technical event fingerprints, source identifiers, and timestamps. This replay history is limited to a maximum of 10,000 entries. Events older than approximately 30 days are eligible for cleanup when new events are processed; this is not a guaranteed automatic daily deletion.

Local preferences, reminder settings, aggregate usage statistics, and limited local PipCue Pro entitlement-validation information may remain until you clear application data or uninstall PipCue. Google SDK components can also maintain their own technical diagnostic records, which are distinct from PipCue's local conversation database.

PipCue does not maintain a cloud account containing your conversation history and generally cannot access or remotely delete local conversation data on your device.

You can remove locally stored information by using the available Done and Ignore controls, managing ignored conversations in the app, clearing PipCue's application storage through Android settings, or uninstalling PipCue. Clearing storage or uninstalling generally removes PipCue's app-local data, subject to Android platform behavior and any applicable device-backup or transfer mechanisms.

Information associated with Google Play purchases and Google SDK diagnostics may be retained separately by Google under its applicable policies and legal obligations.

## 10. Security

We use technical and architectural measures intended to limit unnecessary exposure of personal information.

These measures include:

- local processing of conversation content;
- Android application sandboxing;
- avoiding transmission of conversation content to developer servers;
- excluding sensitive PipCue data from Android backup where configured;
- limiting use of Notification Access to PipCue's stated functionality.

No software or storage system can guarantee absolute security.

You should keep your Android device protected with appropriate device security controls.

## 11. Third-Party Applications

PipCue can work with notifications generated by third-party applications.

Those applications operate independently from PipCue and have their own privacy practices.

PipCue is not responsible for how third-party applications collect, process, store, or transmit information.

Use of WhatsApp, WhatsApp Business, Gmail, Slack, Telegram, Google Play, Android, and other third-party services remains subject to the applicable third party's terms and privacy policies.

PipCue is not affiliated with or endorsed by those third-party services unless expressly stated otherwise.

## 12. Children

PipCue is designed for adult professionals and is intended for users aged **18 or older**.

PipCue is not designed or directed toward children.

We do not knowingly operate PipCue for the purpose of collecting personal information from children.

## 13. EEA and UK Privacy Rights and Legal Bases

Where the EU GDPR or UK GDPR applies, the legal basis for handling personal data depends on the specific processing activity. In particular, providing app features and managing the access requested by a user may be necessary for performance of our agreement with that user; handling support inquiries may be necessary to respond to a request or pursue legitimate interests in providing support; and certain records may be processed to comply with legal obligations or to protect against misuse and legal claims. Where a legitimate-interest basis applies, we consider the interests and rights of the individuals concerned. Google may act under its own privacy notices and legal bases for some Google Play processing.

Depending on applicable law and the processing involved, you may have rights to:

- access personal data held about you;
- correct inaccurate personal data;
- request deletion or restriction of processing;
- object to processing where the law provides that right;
- receive personal data in a portable format, where applicable;
- withdraw consent where consent is the legal basis for processing; and
- lodge a complaint with the relevant data-protection supervisory authority.

Most conversation information handled by PipCue remains on your device and is not available to us. For those records, you can use the local controls and Android settings described in Section 9. For personal data that we do hold, such as correspondence you send us, you may contact the privacy address in Section 16 to exercise applicable rights.

## 14. International Processing

Google Play services and providers used to handle support communications may process relevant subscription, diagnostic, or correspondence information in countries other than your country of residence, including countries outside the European Economic Area or the United Kingdom.

Where international transfers fall under our responsibility and applicable law requires safeguards, we will use the safeguards required by that law. Processing carried out independently by Google is also subject to Google's applicable privacy information and arrangements.

PipCue does not upload captured conversation content to developer-controlled servers as part of these operations.

## 15. Changes to This Privacy Policy

We may update this Privacy Policy when PipCue's functionality, legal obligations, or data practices change.

The current version will be published at this page with an updated "Last updated" date.

Material changes may also be communicated through the application or Google Play where appropriate.

## 16. Contact

For privacy questions or requests:

**PipCue**  
**Developer / Trader:** Matei Sofronie
**Email:** mateisof2000@gmail.com  
**Postal address:** Str Sold Ene Modoran 3, Bucharest
