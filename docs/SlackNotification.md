# SlackNotification

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | The Slack notification's ID. | 
**template_id** | Option<**String**> | The ID of the template it belongs to. Null for an account Slack notification, which posts for many templates. | 
**template_ids** | **Vec<String>** | For an account Slack notification: the IDs of the templates it posts for. With `folder_ids`, it posts for a template that either list includes. Both empty posts for every template. Always empty for a template's own Slack notification. | 
**folder_ids** | **Vec<String>** | For an account Slack notification: the IDs of folders whose templates it posts for, including the templates in the folders inside them. Always empty for a template's own Slack notification. | 
**name** | Option<**String**> | A name for the Slack notification, shown in the dashboard. Null shows its channel instead. | 
**enabled** | **bool** | Whether it posts messages. DocSpring turns a Slack notification off after 3 days of failed messages, or straight away when Slack says its webhook no longer works, such as when the channel was archived or the webhook removed. | 
**channel** | Option<**String**> | The Slack channel and workspace it posts to, such as "#errors in Acme", for a Slack notification that was connected with Add to Slack in the dashboard. Null for one that was given a webhook URL. | 
**events** | [**Vec<models::SlackNotificationEvent>**](SlackNotificationEvent.md) | The events it posts a message for. Each one is posted when a webhook for the same event would be sent. A new Slack notification posts for `submission.processed` only. | 
**messages** | **std::collections::HashMap<String, String>** | Your own message for any of the events, by event name, such as `{"submission.failed": "{{ template.name }} failed: {{ submission.error }}"}`. An event without one posts its default message. Each message is a Liquid template with the variables `account.name`, `template.name`, `template.id`, `template.url`, `submission.id`, `submission.url`, `submission.document` ("PDF" or "Word document"), `submission.error` (why a submission failed), `event.name`, the submission's values as `data.<field name>` (`data["field name"]` for a name with spaces) and its metadata as `metadata.<key>`. A signature request's events also have `signer.name`, `signer.email` and `signer.description`, such as "Ada Lovelace (ada@example.com)". The text is Slack's mrkdwn, so it can use `*bold*` and `<url|text>` links. Every value a variable prints is escaped, so it shows as text and never as a mention or a link. Sending `messages` replaces all of them. | 
**include_links** | **bool** | Whether each message has links under it to the submission in the dashboard, and to its files once they're generated. True for a new Slack notification. | 
**submission_type** | [**models::SlackNotificationSubmissionType**](SlackNotificationSubmissionType.md) | Which submissions post messages: `live`, `test` or `all`. A new Slack notification posts for `live` submissions. | 
**failure_notifications_enabled** | **bool** | Whether the account's owner gets an email when the Slack notification's messages keep failing. | 
**consecutive_failures** | **i32** | How many messages in a row have failed. | 
**failing_since** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the current run of failures started. Null when the last message was posted. | 
**last_failure_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When a message last failed. | 
**last_failure_message** | Option<**String**> | Why the last failed message failed. | 
**disabled_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the Slack notification was turned off. Null while it is on. | 
**disabled_reason** | Option<**String**> | Why DocSpring turned the Slack notification off, such as after 3 days of failed messages or a webhook that Slack says no longer works. | 
**customization** | Option<[**models::SlackNotificationCustomization**](SlackNotificationCustomization.md)> | In a template's list of Slack notifications, its changes to an account Slack notification, or null when it changes nothing. The Slack notification's settings are then the ones it posts with for that template. Null everywhere else. | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** | When the Slack notification was created. | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** | When the Slack notification was last changed. | 
**additional_properties** | **serde_json::Map<String, serde_json::Value>** | Properties the schema doesn't list (it allows additional properties), in the order they came (with serde_json's `preserve_order` feature) or sorted by name. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


