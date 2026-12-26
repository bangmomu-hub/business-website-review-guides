# Lead Form End-to-End Check

Use this guide to verify both halves of a website enquiry: the visitor can submit successfully, and the intended team receives the information needed to respond. Use clearly labelled test data and an agreed test inbox or CRM record.

## 1. Define a successful submission

Identify the form URL, the expected notification or CRM destination, and the team responsible for follow-up. Note which fields are required and which fields should appear in the receipt. If the same form is embedded on multiple pages, record the expected source page or campaign field where applicable.

## 2. Test the visitor experience

1. Open the published form on mobile and check that labels, field requirements, and input formats are clear.
2. Leave a required field blank and submit. Confirm the page identifies the field and preserves the other entries.
3. Correct the error and submit a labelled test enquiry. Check that the success message explains the next step.
4. Verify that the intended inbox or CRM receives the record. Compare the submitted values, destination, source page, and receipt time.
5. If several pages use the same form, repeat from another entry page and verify that it is attributed correctly.

## 3. Log the evidence

| Test | Expected outcome | Evidence to record |
| --- | --- | --- |
| Missing required field | The visitor gets a clear field-specific error. | Error text and the affected field. |
| Valid test enquiry | The visitor sees confirmation and the team receives the enquiry. | Confirmation text and receipt time. |
| Shared form on a second page | The enquiry is assigned to the expected source. | Source field in the received record. |

Treat a success message and delivery as separate checks. If the message appears but the record never arrives, log both observations and assign the issue to the team that manages the form integration. Retest from the same URL after the fix.

<!-- github-publisher:resources:start -->
## Related resources

- [Visit arionplusapp.com](https://arionplusapp.com/)
<!-- github-publisher:resources:end -->
