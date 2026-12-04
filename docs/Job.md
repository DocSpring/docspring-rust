# Job

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**id** | **String** | The job's ID. | 
**operation** | [**models::JobOperation**](JobOperation.md) | The tool the job runs, from the endpoint that created it (`split_pdf` for POST /jobs/split_pdf). | 
**state** | [**models::JobState**](JobState.md) | `pending` until the job has run, then `processed`, or `error` when it couldn't run (`error_message` says why). | 
**inputs** | [**Vec<models::JobSource>**](JobSource.md) | The files the job reads, in order. Empty for an html_to_pdf or markdown_to_pdf job whose request sent the document itself. | 
**options** | [**models::JobOptions**](JobOptions.md) | The tool's options, as they were sent. Passwords are never shown, and options left out aren't either. | 
**files** | [**Vec<models::JobFile>**](JobFile.md) | The files the job made, in order. Empty until it has run, and once it has expired. | 
**credits** | Option<**i32**> | The credits the job used: one unit of the tool's price for up to 10 pages, more for longer or larger files. Null until it has run. | 
**metadata** | **std::collections::HashMap<String, serde_json::Value>** | Your own data about the job, such as an ID from your app. Up to 50 keys. | 
**error_message** | Option<**String**> | Why the job couldn't run, when `state` is `error`. | 
**expired** | **bool** | An expired job's files, metadata and input URLs have been deleted. | 
**expires_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the job's files are deleted. Null until it finishes. | 
**processed_at** | Option<**chrono::DateTime<chrono::FixedOffset>**> | When the job ran. Null until then. | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** | When the job was created. | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** | When the job was last updated. | 
**additional_properties** | **serde_json::Map<String, serde_json::Value>** | Properties the schema doesn't list (it allows additional properties), in the order they came (with serde_json's `preserve_order` feature) or sorted by name. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


