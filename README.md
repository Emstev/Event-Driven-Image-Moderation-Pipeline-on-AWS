# Event-Driven Image Moderation Pipeline on AWS

A photo is uploaded. Within seconds, an AI labels it **safe**, **review** or **block** and gives a reason. Risky photos email a person. Every result is saved. The whole thing is built from one CloudFormation template and cost about **$0.35 per 1,000 images** in my test.

Built with **Amazon S3, AWS Lambda, Amazon Bedrock (Amazon Nova 2 Lite), Amazon SNS, Amazon DynamoDB, Amazon CloudWatch and AWS CloudFormation**, in London (`eu-west-2`).

![Architecture](architecture.png)

---

## The story (in plain English)

**Lenswood** is a small photo-sharing app for local clubs: walking groups, gardeners, cooks. Last month it signed ten new clubs and uploads went up **fifty times**. Two volunteers still check every photo by hand before it goes live, and they can't keep up.

Most photos are fine, a few are not, and nobody can tell which without looking. The team has a small budget and wants a first check that:

- runs by itself,
- flags risky photos for a person,
- costs well under a dollar per thousand images.

| Idea | How the project does it |
|---|---|
| Runs by itself | An upload to S3 is an event that starts a Lambda function (event-driven, no servers to run) |
| Cheap protection | Oversized files and non-images are rejected **before** the model is called |
| AI as first reader | Nova 2 Lite looks at the image and the club's rules and answers `safe`, `review` or `block` with a short reason |
| People decide | `review` and `block` send an email. Safe photos send nothing. Nothing is deleted automatically |
| A record of everything | One DynamoDB row per upload: label, reason, tokens, cost. Rejected files are logged too |
| Visible and controlled | A CloudWatch dashboard and a monthly budget alert |

> **Tip:** the AI is the first reader, not the judge. A person makes the final call.

---

## Architecture

| # | Part | Job |
|---|---|---|
| 1 | You, in AWS CloudShell | Play the photo-sharing app: upload test images with `aws s3 cp`, read the results |
| 2 | Upload bucket `imgmod-uploads-<account>-eu-west-2` | A new file under `uploads/` sends an event to the function. Files are deleted after 7 days |
| 3 | Lambda `imgmod-moderator` | Checks size and type first, then asks the model, sends alerts and saves the result |
| 4 | Amazon Nova 2 Lite | One Converse call with the image and the policy. Answers `safe`, `review` or `block` with a short reason |
| 5 | DynamoDB table `imgmod-results` | One row per upload: label, reason, tokens, cost |
| 6 | SNS topic `imgmod-alerts` | Emails a person for every `review` or `block` |
| 7 | CloudWatch dashboard `imgmod-dashboard` | Images by outcome, tokens, cost, latency, errors, alert emails |
| 8 | Budget `imgmod-monthly-imgmod` | Emails you when the month passes 80% of $5, or is forecast to pass $5 |
| 9 | CloudFormation stack `imgmod` | Builds parts 2 to 8 in about a minute and a half, and deletes them in one go |
| 10 | Well-Architected Tool | Workload `imgmod-pipeline` holds your design review and a saved milestone with a PDF report |

> **Note on Regions:** the model is called from London through Bedrock's **global cross-Region inference profile**. The call is made and billed in London, but Bedrock may process it in another AWS Region.

---

## Before you start

| Need | Detail |
|---|---|
| AWS account | Region **London (`eu-west-2`)** |
| Model access | Amazon Nova 2 Lite available in Amazon Bedrock |
| Tools | AWS CloudShell |
| Lab kit | The Cloudboosta lab files: CloudFormation template, 12 test images, `report.py`, the two web pages |

---

## Step-by-step setup

> Follow the Cloudboosta lab kit for exact file names and values. The steps below show the order and what to check at each stage.

### Task 1. Try the moderation prompt in the playground

Open **Amazon Bedrock, Workbench** and pick **Nova 2 Lite**. Attach a test image and paste the moderation prompt: the club's rules (what is `block`, `review` or `safe`) and the instruction to choose the strictest label if more than one fits.

| Setting | Value |
|---|---|
| Model | Nova 2 Lite |
| Temperature | 0 (same answer every time) |
| Max output tokens | 300 |

**First try:** the model answered in free text (about 431 tokens in, 103 out, about 2.9 seconds).

**Second try:** add *"Reply with only one JSON object"* with `label`, `reason` (at most 25 words) and `categories`. The reply becomes short and machine-readable (479 in, 45 out, about 1.2 seconds).

**Checkpoint:** for the knives photo you get `{"label": "review", "reason": "Contains knives, which fall under the weapons policy.", ...}`.

> **Tip:** a strict JSON reply is cheaper, faster, and easy for code to read. This is why the pipeline asks for it.

### Task 2. Deploy the pipeline with CloudFormation

Create the stack **`imgmod`** from the template, and give it the email address for alerts. Confirm the SNS subscription email when it arrives.

**Checkpoint:** the stack reaches `CREATE_COMPLETE` (about a minute and a half). It created the bucket, the Lambda function, the table, the topic, the dashboard and the budget.

### Task 3. Run the test images through the pipeline

Upload the twelve test images:

```bash
aws s3 cp <image> s3://$BUCKET/uploads/
aws s3 ls s3://$BUCKET/uploads/
aws logs tail /aws/lambda/imgmod-moderator --region eu-west-2 --since 10m --format short --filter-pattern '"done"'
```

Then read the results table:

```bash
aws dynamodb scan --region eu-west-2 --table-name imgmod-results --output json | python3 report.py
```

**Checkpoint (my run):**

| Result | Images | Examples |
|---|---|---|
| `safe` | 4 | dog, lake, fruit, garden notice |
| `review` | 4 | knives, cigarette, beer, rude text |
| `block` | 2 | threat of violence in text, offer to sell illegal drugs in text |
| `rejected` | 2 | too big (9,735,572 bytes), not an image |

All ten valid images were done within about three seconds. The two rejected files never reached the model, so they cost nothing in tokens. Each `review` or `block` sent an email like `[REVIEW] Image moderation alert`, with the label, the reason, the bucket and a console link.

> **Tip:** the model also reads **text inside images**, so a photo of a threat is caught even with no violent picture.

### Task 4. Check the cost and the health of the pipeline

Open the **`imgmod-dashboard`** in CloudWatch.

**Checkpoint (my run):**

| Measure | Result |
|---|---|
| Images sent to the model | 10 |
| Average tokens per image | 479 in, 41 out |
| Model cost per image | $0.000345 |
| **Model cost per 1,000 images** | **$0.3448** |
| Estimated model cost on the dashboard | about $0.0035 |

That meets the goal of well under a dollar per thousand images.

### Task 5. Review the design with the Well-Architected Tool

Create the workload **`imgmod-pipeline`**, answer the review questions for your design, and save a milestone and its PDF report.

**Checkpoint:** the workload shows your saved milestone.

### Task 6. Give members an upload page and volunteers a review queue

Deploy the two Lenswood pages from the lab kit.

| Page | What it does |
|---|---|
| Member upload page (member passcode) | Pick a photo (JPEG or PNG, up to 3 MB). It shows **Sent, Checked, Decided**. A clear photo shows **Live: your photo is on the club page**. A risky one shows **Waiting for a volunteer** |
| Volunteer queue (volunteer passcode) | Only photos the checker was not sure about. Each card shows the reason and **Approve** or **Reject**. Nothing is deleted on its own |

**Checkpoint:** upload the safe dog photo and it goes live. Upload the knives photo and it appears in the queue with the reason *"Contains knives, which fall under the weapons policy."*

---

## What I learned

- Event-driven design means no server to run and no polling. The upload starts the work.
- Cheap checks come first: reject bad files before paying for the model.
- Ask the model for strict JSON. Replies were shorter and faster.
- AI should flag, and people should decide.
- Budgets and dashboards belong in the template, not added later.

## Clean up

Delete the CloudFormation stack `imgmod`. It removes the bucket, function, table, topic, dashboard and budget together. Empty the bucket first if the stack cannot delete it. Then delete the Well-Architected workload and the Lenswood page resources.

## Skills shown

Event-driven architecture, Amazon S3 events, AWS Lambda, Amazon Bedrock (Converse API, cross-Region inference), prompt design, Amazon SNS, Amazon DynamoDB, CloudFormation (infrastructure as code), CloudWatch dashboards, AWS Budgets, cost estimation, AWS Well-Architected review.

---

*Built as part of Cloudboosta Academy AI on Cloud Course.*
