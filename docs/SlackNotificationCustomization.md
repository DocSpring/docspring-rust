# SlackNotificationCustomization

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**enabled** | **bool** | Whether the account Slack notification posts for this template. It also needs to be on itself (`enabled`). | 
**customized** | [**Vec<models::SlackNotificationSetting>**](SlackNotificationSetting.md) | The settings this template changes. The others follow the account Slack notification. | 
**created_at** | **chrono::DateTime<chrono::FixedOffset>** | When the template first changed the Slack notification. | 
**updated_at** | **chrono::DateTime<chrono::FixedOffset>** | When the template's changes last changed. | 

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


