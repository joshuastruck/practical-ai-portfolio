# Joshua Struck | Practical AI Workflows

I'm a cloud engineer and adjunct instructor in Albuquerque, New Mexico. I use AI to build tools that cut repetitive work, and I teach people how to use those tools without giving up control of the result.

## Small-business demo: Follow up on a missed HVAC inquiry

**Scenario:** A small HVAC shop gets a voicemail while everyone is out on jobs. The owner needs a quick reply without promising an appointment or quoting a price they haven't checked.

**Fictional voicemail note:** “Customer in ZIP 87111. AC runs but blows warm air. Asked if someone could come Friday afternoon. Text preferred.”

**Example draft for the owner to review:**

> Hi, thanks for reaching out. I saw your note that your AC is running but blowing warm air. You mentioned Friday afternoon works for you. I’ll check our schedule and get back to you before confirming a time. Is there another window that works if Friday is full?

The draft preserves the customer’s preference without inventing a diagnosis, price, or appointment. The owner checks the details and decides whether to send it. Nothing is sent automatically. This is a workshop demo using fictional data, not client work.

[Try the prompt and workshop exercise](workshop-demo.md)

## Tested prototype: Keep identifying details out of review screenshots

**Problem:** A screenshot can show useful evidence alongside details that shouldn't leave the instructor's computer. Checking every line by hand is easy to get wrong.

**What I built with AI assistance:** A local Python tool renders PDF pages, uses Tesseract OCR to locate likely identifiers, and blacks out matches in a new image. It stages the output for manual review before export. Originals and any ID-to-name mapping stay local.

**What I verified:** In the fictional test below, the tool masked the example email address, account ID, and local user path while leaving the MFA status readable. OCR can miss details, so a person still checks each image. The test used no actual student data and does not establish a time savings or a compliance guarantee.

![Before and after: the redacted image masks the fictional email, account ID, and local path while keeping the MFA status visible.](redaction-example.png)
