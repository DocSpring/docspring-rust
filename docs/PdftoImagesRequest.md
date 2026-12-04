# PdftoImagesRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**models::JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional]
**expires_in** | Option<**i32**> | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional]
**format** | Option<[**models::ImageFormat**](ImageFormat.md)> | `png` (the default) or `jpg`. | [optional]
**dpi** | Option<**i32**> | The images' resolution in dots per inch. Default 150 (1275 by 1650 pixels for a Letter page). | [optional]
**quality** | Option<**i32**> | For `jpg` only (a 422 with `png`), from 1 (smallest) to 100 (best). Default 90. | [optional]
**pages** | Option<**String**> | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


