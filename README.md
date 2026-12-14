# DocSpring Rust SDK

The official Rust client for the [DocSpring API](https://docspring.com/docs/api/). DocSpring fills PDF
forms with your data, generates PDFs and Word documents from HTML and Word templates, combines PDFs and collects
e-signatures.

[Documentation](https://docspring.com/docs/) · [API reference](https://docspring.com/docs/api/) ·
[crates.io](https://crates.io/crates/docspring) · [Changelog](https://github.com/DocSpring/docspring-rust/blob/main/CHANGELOG.md)

The code in this repository is generated from DocSpring's OpenAPI spec ([About this SDK](#about-this-sdk)). Issues and
pull requests are welcome.

Outside Rust code, the [DocSpring CLI](https://docspring.com/docs/cli/) calls the same API from a terminal or a
shell script, and the [MCP server](https://docspring.com/docs/mcp/) connects AI assistants to your account.

Version 4.11.0. Requires Rust 1.88 or later.

## Install and configure

Add the crate to your `Cargo.toml`, with Tokio to run its async methods and serde_json to build the data you send:

```toml
[dependencies]
docspring = "4.11.0"
serde_json = "1"
tokio = { version = "1", features = ["macros", "rt-multi-thread"] }
```

Dates and times, such as the `created_after` filter, are `chrono::DateTime` values: add `chrono = "0.4"` if you pass
one.

Configure authentication via environment variables:

```bash
export DOCSPRING_TOKEN_ID="API_TOKEN_ID"
export DOCSPRING_TOKEN_SECRET="API_TOKEN_SECRET"
```

You can also configure the region or host. The host takes priority over the region:

```bash
export DOCSPRING_REGION="US" # US or EU (defaults to US)
export DOCSPRING_HOST="docspring.yourcompany.com" # For on-premise deployments
```

Create the client. Its methods are the `docspring::Api` trait's:

```rust
use docspring::Api;

let client = docspring::Client::from_env()?;
```

Or provide credentials directly:

```rust
let client = docspring::Client::builder()
    .token_id("API_TOKEN_ID")
    .token_secret("API_TOKEN_SECRET")
    .build()?;
```

## Create a submission

Fill a template with data (use your template's ID in place of `tpl_1234567890abcdef01`):

```rust
let template_id = "tpl_1234567890abcdef01";
let body = docspring::models::CreateSubmissionRequest {
    data: Some(std::collections::HashMap::from([
        ("first_name".to_owned(), serde_json::json!("John")),
        ("last_name".to_owned(), serde_json::json!("Smith")),
        ("phone_number".to_owned(), serde_json::json!("+11234567890")),
    ])),
    metadata: Some(std::collections::HashMap::from([(
        "user_id".to_owned(),
        serde_json::json!(42),
    )])),
    test: Some(true),
    ..Default::default()
};

let result = client
    .create_submission(
        docspring::CreateSubmissionParams::builder()
            .template_id(template_id)
            .body(body)
            .build(),
    )
    .await;
match result {
    Ok(result) => println!("{result:#?}"),
    Err(error) => eprintln!("{error}"),
}
```

By default the call waits for the PDF, for up to 95 seconds, and the submission in the response has a link to
download it (`files.pdf.download_url`). Set `wait` to false to get a pending submission straight away.
[Sync vs. async processing](https://docspring.com/docs/api-guide/synchronous-requests/) covers the time limit, status
checks and webhooks.

The methods are the `docspring::Api` trait's, and they're async, so run them in a Tokio runtime. Each one takes its operation's parameters, built with a builder (`CreateSubmissionParams::builder()`), so an optional parameter added to the API later doesn't break your code. With the `mockall` feature, `docspring::MockApi` stands in for the client in your tests.

## Methods

[docs/Client.md](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md) has each method's parameters and return type, and
[docs/](https://github.com/DocSpring/docspring-rust/tree/main/docs) has the models. The [API reference](https://docspring.com/docs/api/) has
Rust code for every method.

| Method | Description |
| ------ | ----------- |
| [`add_page_numbers`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#add_page_numbers) | Add page numbers |
| [`add_template_fields`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#add_template_fields) | Add fields to a template |
| [`ask_support_help`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#ask_support_help) | Ask for help |
| [`cancel_submission`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#cancel_submission) | Cancel a submission's signature requests |
| [`compress_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#compress_pdf) | Compress a PDF |
| [`copy_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#copy_template) | Copy a template |
| [`create_account_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_account_email_action) | Create an account email action |
| [`create_account_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_account_slack_notification) | Create an account Slack notification |
| [`create_combined_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_combined_pdf) | Combine PDFs |
| [`create_custom_file_from_upload`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_custom_file_from_upload) | Create a custom file from an upload |
| [`create_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_email_action) | Create an email action |
| [`create_email_domain`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_email_domain) | Add an email domain |
| [`create_folder`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_folder) | Create a folder |
| [`create_signature_request_event`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_signature_request_event) | Record a signature request event |
| [`create_signature_request_token`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_signature_request_token) | Create a signature request token |
| [`create_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_slack_notification) | Create a Slack notification |
| [`create_submission`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_submission) | Create a submission |
| [`create_submission_batch`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_submission_batch) | Create a submission batch |
| [`create_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_template) | Create a template |
| [`create_template_preview`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_template_preview) | Preview a template with data |
| [`create_webhook`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#create_webhook) | Create a webhook |
| [`decrypt_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#decrypt_pdf) | Decrypt a PDF |
| [`delete_account_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_account_email_action) | Delete an account email action |
| [`delete_account_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_account_slack_notification) | Delete an account Slack notification |
| [`delete_custom_file`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_custom_file) | Delete a custom file |
| [`delete_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_email_action) | Delete an email action |
| [`delete_email_action_customization`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_email_action_customization) | Reset an account email action's customization |
| [`delete_email_domain`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_email_domain) | Remove an email domain |
| [`delete_folder`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_folder) | Delete a folder |
| [`delete_job`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_job) | Delete a job |
| [`delete_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_slack_notification) | Delete a Slack notification |
| [`delete_slack_notification_customization`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_slack_notification_customization) | Reset an account Slack notification's customization |
| [`delete_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_template) | Delete a template |
| [`delete_webhook`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#delete_webhook) | Delete a webhook |
| [`encrypt_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#encrypt_pdf) | Encrypt a PDF |
| [`expire_combined_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#expire_combined_pdf) | Expire a combined PDF |
| [`expire_submission`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#expire_submission) | Expire a submission |
| [`extract_pages`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#extract_pages) | Extract pages from a PDF |
| [`flatten_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#flatten_pdf) | Flatten a PDF |
| [`generate_submission_files`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#generate_submission_files) | Generate more files |
| [`generate_submission_preview`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#generate_submission_preview) | Generate a preview PDF |
| [`get_account_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_account_email_action) | Get an account email action |
| [`get_account_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_account_slack_notification) | Get an account Slack notification |
| [`get_combined_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_combined_pdf) | Get a combined PDF |
| [`get_custom_file`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_custom_file) | Get a custom file |
| [`get_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_email_action) | Get an email action |
| [`get_email_domain`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_email_domain) | Get an email domain |
| [`get_folder`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_folder) | Get a folder |
| [`get_job`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_job) | Get a job |
| [`get_presign_url`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_presign_url) | Get a presigned URL to upload a file |
| [`get_signature_request`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_signature_request) | Get a signature request |
| [`get_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_slack_notification) | Get a Slack notification |
| [`get_submission`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_submission) | Get a submission |
| [`get_submission_batch`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_submission_batch) | Get a batch |
| [`get_support_help`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_support_help) | Get a help request |
| [`get_support_ticket`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_support_ticket) | Get a support ticket |
| [`get_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template) | Get a template |
| [`get_template_diff`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template_diff) | Compare a version of a template with the one before it |
| [`get_template_model_code`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template_model_code) | Generate typed code for a template's submission data |
| [`get_template_page_images`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template_page_images) | Get images of a template's pages |
| [`get_template_preview`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template_preview) | Get a template preview |
| [`get_template_schema`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_template_schema) | Get the JSON Schema of a template's submission data |
| [`get_webhook`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#get_webhook) | Get a webhook |
| [`html_to_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#html_to_pdf) | Convert HTML to a PDF |
| [`images_to_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#images_to_pdf) | Convert images to a PDF |
| [`list_account_email_actions`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_account_email_actions) | List account email actions |
| [`list_account_slack_notifications`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_account_slack_notifications) | List account Slack notifications |
| [`list_combined_pdfs`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_combined_pdfs) | List combined PDFs |
| [`list_custom_files`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_custom_files) | List custom files |
| [`list_email_actions`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_email_actions) | List email actions |
| [`list_email_domains`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_email_domains) | List email domains |
| [`list_folders`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_folders) | List folders |
| [`list_jobs`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_jobs) | List jobs |
| [`list_slack_notifications`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_slack_notifications) | List Slack notifications |
| [`list_submissions`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_submissions) | List submissions |
| [`list_support_tickets`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_support_tickets) | List support tickets |
| [`list_template_fields`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_template_fields) | List a template's fields |
| [`list_template_submissions`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_template_submissions) | List a template's submissions |
| [`list_templates`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_templates) | List templates |
| [`list_webhooks`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#list_webhooks) | List webhooks |
| [`markdown_to_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#markdown_to_pdf) | Convert Markdown to a PDF |
| [`move_folder`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#move_folder) | Move a folder |
| [`move_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#move_template) | Move a template to a folder |
| [`open_support_ticket`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#open_support_ticket) | Open a support ticket |
| [`pdf_to_images`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#pdf_to_images) | Render PDF pages as images |
| [`pdf_to_text`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#pdf_to_text) | Extract text from a PDF |
| [`publish_template_version`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#publish_template_version) | Publish a template version |
| [`remove_template_fields`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#remove_template_fields) | Remove fields from a template |
| [`rename_folder`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#rename_folder) | Rename a folder |
| [`reorder_template_fields`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#reorder_template_fields) | Reorder a template's fields |
| [`reply_to_support_ticket`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#reply_to_support_ticket) | Reply to a support ticket |
| [`restore_template_version`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#restore_template_version) | Restore a template version |
| [`rotate_pages`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#rotate_pages) | Rotate pages |
| [`send_account_email_action_test_email`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_account_email_action_test_email) | Send a test email for an account email action |
| [`send_account_slack_notification_test_message`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_account_slack_notification_test_message) | Send a test message for an account Slack notification |
| [`send_email_action_test_email`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_email_action_test_email) | Send a test email |
| [`send_signature_request`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_signature_request) | Send a signature request |
| [`send_slack_notification_test_message`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_slack_notification_test_message) | Send a test Slack message |
| [`send_support_feedback`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#send_support_feedback) | Send feedback |
| [`split_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#split_pdf) | Split a PDF |
| [`test_authentication`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#test_authentication) | Test authentication |
| [`update_account_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_account_email_action) | Update an account email action |
| [`update_account_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_account_slack_notification) | Update an account Slack notification |
| [`update_email_action`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_email_action) | Update an email action |
| [`update_email_action_customization`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_email_action_customization) | Customize an account email action for a template |
| [`update_signature_request`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_signature_request) | Update a signature request |
| [`update_slack_notification`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_slack_notification) | Update a Slack notification |
| [`update_slack_notification_customization`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_slack_notification_customization) | Customize an account Slack notification for a template |
| [`update_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_template) | Update a template |
| [`update_template_document`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_template_document) | Replace a template's document |
| [`update_template_fields`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_template_fields) | Update a template's fields |
| [`update_webhook`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#update_webhook) | Update a webhook |
| [`upload_template`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#upload_template) | Create a template from an uploaded PDF or Word document |
| [`upload_template_document`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#upload_template_document) | Replace a template's document with an uploaded file |
| [`validate_submission`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#validate_submission) | Check a submission without creating it |
| [`verify_email_domain`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#verify_email_domain) | Verify an email domain |
| [`watermark_pdf`](https://github.com/DocSpring/docspring-rust/blob/main/docs/Client.md#watermark_pdf) | Watermark a PDF |

## Errors

Methods return a `Result` whose error is a `docspring::Error`. For an error response it's `Error::ResponseError`, with the response's `status`, `headers` and body (`content`), and the decoded body in `entity`: the operation's error enum, whose variant is the status (`CreateSubmissionError::Status422(ErrorResponse)`).

The client checks each request against the API's request schemas before sending it. A request the API would reject fails with `Error::RequestValidation(docspring::ValidationError)` without being sent, whose `details` are `models::ErrorDetail`s with a `code`, a `message` and a `pointer` into the body (or a `parameter`). Turn the check off with `.validate_requests(false)` on the `ClientBuilder`.
The details are the ones the API's 422 response would have, so you get them without a round trip.

## API changes

DocSpring adds fields and enum values to API v2 without releasing a new API version. Changes that would break
existing code, such as removing or renaming a field, go in a new API version
([API changes](https://docspring.com/docs/api-guide/openapi-schema/#api-changes)). So this SDK keeps working with
responses that are newer than it is:

- The model keeps a response field added to the API after this release in its `additional_properties` map, as a `serde_json::Value`. The objects defined inside a model, such as a template's `document`, leave it out.
- An enum value added to the API after this release comes back as the API sent it: handle values you don't recognize.

Upgrade the SDK to read new fields and enum values. The [changelog](https://github.com/DocSpring/docspring-rust/blob/main/CHANGELOG.md) lists
what each release adds.

## About this SDK

This SDK is generated from DocSpring's [OpenAPI spec](https://docspring.com/api-docs/v2/openapi.json) with
[DocSpring's fork of OpenAPI Generator](https://github.com/DocSpring/openapi-generator/tree/docspring/all_patches) 7.26.0.
The fork changes the Rust generator:

- An enum value added to the API after this release comes back as the enum's `Unknown` variant, with the value as the API sent it, instead of failing the whole response. Enum types are `#[non_exhaustive]`, `as_str()` gives the value, `is_known()` says whether this release knows it, and `VALUES` lists the ones it knows.
- A response model keeps the fields this release doesn't know in `additional_properties`, where stock OpenAPI Generator drops them. Build a response model yourself (a mock's return value) with `..Default::default()` after the fields you set, so a field added later doesn't break your code. `new()` takes every required field, so a required field added later breaks a call to it.
- An error response's variant comes from its status. Stock OpenAPI Generator decodes the first variant the body fits, so a 404 came back as `Status422`. `ResponseContent` keeps the response's headers, such as a 429's `Retry-After`.
- Date-time query parameters are sent in RFC 3339 format, and the multipart operations (`upload_template`, `upload_template_document`) compile.

On top of the generated code, we add:

- A client constructor that reads your credentials, region and host from the environment.
- `docspring::Client::builder()` and `docspring::Client::from_env()`, which build a client from an API token and a host or region, or from the environment variables.
- `docspring::verify_webhook_signature(payload, signature_header, secret)` checks a webhook request's `X-DocSpring-Signature` header (`verify_webhook_signature_with_options` takes a `tolerance` and `now`).

Each release regenerates every file, so a change made only here would be lost in the next one. Issues and pull
requests are welcome all the same: [open an issue](https://github.com/DocSpring/docspring-rust/issues) or a pull request, or email
[support@docspring.com](mailto:support@docspring.com), and we'll make the fix in the generator so that every release
keeps it. [AGENTS.md](https://github.com/DocSpring/docspring-rust/blob/main/AGENTS.md) is a guide for AI coding agents that integrate this SDK.

## License

MIT. See [LICENSE](https://github.com/DocSpring/docspring-rust/blob/main/LICENSE).
