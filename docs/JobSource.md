# JobSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | [**models::JobSourceType**](JobSourceType.md) | Where the file comes from: a custom file (POST /custom_files), a submission's or combined PDF's PDF, a file another job made, a file you uploaded (GET /uploads/presign), a URL to download, or the file itself in `data`. | 
**id** | Option<**String**> | The ID of the custom file, submission, combined PDF or job. | [optional]
**file** | Option<**i32**> | For a `job` input, which of its files to read (1 is the first). Default 1. | [optional]
**cache_id** | Option<**String**> | For an `upload` input, the `fields.key` from GET /uploads/presign, once you've uploaded the file to its URL. Up to 100 MB. | [optional]
**url** | Option<**String**> | For a `url` input, the URL to download the file from. Removed once the job expires. | [optional]
**data** | Option<**String**> | For a `base64` input, the file's bytes in base64. Up to 7 MB once decoded: upload bigger files (GET /uploads/presign). A job never returns it. | [optional]
**filename** | Option<**String**> | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


