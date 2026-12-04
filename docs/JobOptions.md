# JobOptions

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**pages** | Option<**String**> | The pages the tool used, such as `1-3,5,8-z`. | [optional]
**pages_per_file** | Option<**i32**> | split_pdf's pages per file. | [optional]
**ranges** | Option<**Vec<String>**> | split_pdf's ranges, one per file. | [optional]
**angle** | Option<**f64**> | rotate_pages' turn in degrees clockwise, or watermark_pdf's angle in degrees anticlockwise. | [optional]
**permissions** | Option<[**models::PdfPermissions**](PdfPermissions.md)> | encrypt_pdf's permissions. | [optional]
**text** | Option<**String**> | watermark_pdf's text, or add_page_numbers' label. | [optional]
**font_size** | Option<**f64**> | The text's size in points. | [optional]
**color** | Option<**String**> | watermark_pdf's text color. | [optional]
**opacity** | Option<**f64**> | watermark_pdf's opacity. | [optional]
**layer** | Option<**String**> | Whether watermark_pdf put its text `over` or `under` the page content. | [optional]
**position** | Option<**String**> | Where add_page_numbers put the numbers, such as `bottom_center`. | [optional]
**start_at** | Option<**i32**> | add_page_numbers' first number. | [optional]
**format** | Option<**String**> | pdf_to_images' image format, `png` or `jpg`. | [optional]
**dpi** | Option<**i32**> | pdf_to_images' resolution in dots per inch. | [optional]
**quality** | Option<**i32**> | pdf_to_images' JPEG quality. | [optional]
**page_size** | Option<**String**> | images_to_pdf's page size, or html_to_pdf's and markdown_to_pdf's paper size. | [optional]
**width** | Option<**String**> | html_to_pdf's and markdown_to_pdf's custom page width. | [optional]
**height** | Option<**String**> | html_to_pdf's and markdown_to_pdf's custom page height. | [optional]
**landscape** | Option<**bool**> | Whether html_to_pdf or markdown_to_pdf turned the page on its side. | [optional]
**margin** | Option<**std::collections::HashMap<String, serde_json::Value>**> | html_to_pdf's and markdown_to_pdf's page margins (`top`, `right`, `bottom`, `left`). | [optional]
**print_background** | Option<**bool**> | Whether html_to_pdf or markdown_to_pdf printed the page's own background. | [optional]
**engine** | Option<**String**> | The engine an html_to_pdf job asked for, `standard` or `chromium`. | [optional]
**scale** | Option<**f64**> | html_to_pdf's scale on Chromium. | [optional]
**additional_properties** | **serde_json::Map<String, serde_json::Value>** | Properties the schema doesn't list (it allows additional properties), in the order they came (with serde_json's `preserve_order` feature) or sorted by name. | [optional]

[[Back to Model list]](../README.md#methods) [[Back to API list]](../README.md#methods) [[Back to README]](../README.md)


