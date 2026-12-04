# JobFileJobSource

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**r#type** | **String** | Must be `job`. | [default to job]
**id** | **String** | The ID of the custom file, submission, combined PDF or job. | 
**file** | Option<**i32**> | For a `job` input, which of its files to read (1 is the first). Default 1. | [optional]
**filename** | Option<**String**> | The file's name. The job names the files it makes after it (contract.pdf makes contract-1.pdf). Default the name of the custom file, job file or URL path. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


