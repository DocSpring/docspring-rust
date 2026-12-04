# WatermarkPdfRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**input** | [**models::JobSourceInput**](JobSourceInput.md) | The file the job reads. The job shows it as `inputs[0]`. | 
**metadata** | Option<**std::collections::HashMap<String, serde_json::Value>**> | Your own data about the job, such as an ID from your app. Up to 50 keys. | [optional]
**expires_in** | Option<**i32**> | Seconds after the job finishes until its files are deleted, up to 10 years (315360000), sooner or later than the account's expiry setting. Defaults to the account's expiry setting for the PDF tools, which keeps them until you delete the job when it's off. A job that fails is kept for at least 48 hours. | [optional]
**text** | **String** | The watermark's text, such as `CONFIDENTIAL`. Latin letters, numbers and punctuation (the Windows-1252 characters). | 
**font_size** | Option<**f64**> | The text's size in points. Default the largest size up to 96 that fits across the page. | [optional]
**color** | Option<**String**> | The text color, such as `#cc0000`. Default `#888888`. | [optional]
**opacity** | Option<**f64**> | From 0.05 (faint) to 1 (solid). Default 0.25. | [optional]
**angle** | Option<**f64**> | Degrees to turn the text anticlockwise. Default 45. | [optional]
**layer** | Option<[**models::WatermarkLayer**](WatermarkLayer.md)> | `over` the page content (the default), or `under` it, where opaque content hides it. | [optional]
**pages** | Option<**String**> | The pages to use, such as `1-3,5,8-z` (`z` is the last page). Default every page. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


