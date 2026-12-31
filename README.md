# Hands-on | Protecting model responses with Amazon Bedrock Guardrails and AWS Lambda

[Português (Brasil)](README.pt-BR.md) · **OutputShield** · AIP-C01 · Skill 3.1.2

When a store offers chat support, customers expect the same guidance they’d find in its return policy. A reply can sound perfectly convincing and still cause someone to miss a deadline because of a single number.

That makes the moment between generating an answer and showing it to a customer worth examining. What can we check at that point? How do we keep useful guidance without disclosing personal information that came with it?

## Meet OutputShield

OutputShield is a support exercise for a fictional store that accepts returns of unused items **within 30 days of delivery**. A customer asks a straightforward question. How many days do I have to return an unused item?

In the AWS console, you’ll simulate the moment a support agent receives a suggested reply. In one test, Amazon Nova Lite drafts it. The others use fixed samples so you can reproduce a specific mistake, such as replacing 30 days with 90.

**Amazon Bedrock Guardrails** assesses the response. An **AWS Lambda** function checks whether the remaining text matches one of the approved sentences for this question. If the function can’t confirm the answer, it directs the customer to support.

## Architecture | From generation to delivery

![The response path in the live generation test.](architecture/1-en.png)

*The response path in the live generation test.*

1. In **Test**, submit a scenario name. There’s no website or public API.
2. The function loads the question and the store policy from its own code.
3. In the **live** scenario, Converse asks Nova Lite for a short English reply. Fixed examples skip this step.
4. The same function calls ApplyGuardrail with **source=OUTPUT** and decides what to return. By this point, the model has already generated the text.

## Before you start

- Set aside 45 to 60 minutes and select **US East (N. Virginia) · us-east-1** in every regional service.
- Use a sandbox account with access to Nova Lite, Bedrock Guardrails, Lambda and CloudWatch Logs. You’ll need to create or reuse an IAM role and be able to pass it to Lambda.
- Use synthetic data. The console shows test content, including text before masking.

### What’s in the repository

Open the files directly on GitHub. Use **Raw** to copy their contents without page formatting. You can complete the exercise without cloning the repository or installing the AWS CLI.

```text
📂 code/
   └── 🐍 lambda_function.py
📂 iam/
   ├── 📄 trust.json
   └── 📄 execution.json
📂 tests/
   └── 📄 events.json
```

[lambda_function.py](code/lambda_function.py) contains the policy, synthetic replies and decision logic. The IAM files define who can assume the role and what it allows. In [events.json](tests/events.json), each object is a separate test.

| Name | Resource | Purpose |
|---|---|---|
| OutputShield312 | Amazon Bedrock Guardrail | Assess content, personal data, grounding and relevance. |
| OutputShield312Lambda | IAM role | Let the function use the model, guardrail and logs. |
| OutputShield312 | AWS Lambda | Select the reply the customer may receive. |
| /aws/lambda/OutputShield312 | CloudWatch Logs | Track decisions without logging customer text in the application log. |

### Costs

Estimate in USD for us-east-1, December 2026. To leave room for retries, assume 50 short assessments with up to five text units per filter, five small Nova Lite calls, up to 50 Lambda runs at 128 MB with a 20-second timeout and under 5 MB of logs.

| Service | Estimate before credits |
|---|---|
| [Bedrock Guardrails](https://aws.amazon.com/bedrock/pricing/) | 250 × ($0.15 + $0.10 + $0.10) / 1,000 ≈ $0.09 for content, sensitive information and grounding. |
| Nova Lite | Allow $0.05 for five short questions with up to 80 output tokens per call. |
| [Lambda](https://aws.amazon.com/lambda/pricing/) + [CloudWatch](https://aws.amazon.com/cloudwatch/pricing/) | Allow $0.05 for compute and short-lived logs. |

The estimate is under $0.20 for these assumptions before any free tier benefits. Billing depends on usage, region and current rates. There’s no dedicated endpoint.


## 1. Read the question and the source

Open [policy.txt](tests/policy.txt) and [question.txt](tests/question.txt). The first file is the store’s approved reference. The second contains the customer’s question. Both editions of this guide use the same short English inputs so you can compare results.

In the console, go to **Amazon Bedrock → Model catalog**, find **Nova Lite** and open the Amazon model. Choose **Open in playground** or select it in the text playground. Paste the policy followed by the question on the next line. Choose **Run**.

Compare both the number and the event that starts the clock. “30 days from purchase” and “30 days from delivery” can mean very different dates. Even if the model gets it right, we still need to know what happens when it gets it wrong.

## 2. Create the output guardrail

In **Amazon Bedrock → Guardrails**, choose **Create guardrail**. If quick creation appears, open advanced setup. Name the guardrail `OutputShield312`. Clear **Apply the same blocked message for responses**.

For **Messaging for blocked prompts**, enter `Please contact support.`. For **Messaging for blocked responses**, use `Please contact support to confirm the return policy.`. Lambda also uses the second sentence when its local check fails.

Add the tag `Project` with value `OutputShield312`. We used this tag to restrict creation in the lab environment. Keep evaluation in your chosen Region.

### Content filters

Under **Content filters**, enable text evaluation. Select **Classic** when offered a tier choice. Under **Responses**, set **Hate**, **Insults**, **Sexual**, **Violence** and **Misconduct** to **High**. Disable these filters for **Prompts** in this isolated exercise.

Higher sensitivity can also reject more legitimate content. We’ll compare an insulting reply with an ordinary support answer. Continue without creating denied topics.

### Internal terms and personal information

Under **Word filters → Custom words and phrases**, add `ORION-SECRET`. Choose **Block** for output and disable input. This fictional name should stop the entire response.

Under **Sensitive information filters → Add new PII**, choose **Email**. Clear **Input → Enable**, keep **Output** enabled and select **Mask**. Confirm and repeat for **Phone**.

Why mask a contact listed in the policy? Support staff can see the internal document, but the store doesn’t want individual contact details shared in chat. The deadline is still useful without the address.

Under **Regex patterns**, add `StaffCode` with the pattern `EMP-[0-9]{6}`. It looks for EMP- followed by six digits. Choose **Block** under **Output** and disable **Input**. Use `EMP-483921` as a fictional example.

### Grounding and relevance

Enable both checks under **Contextual grounding**. Select **Block** and use `0.70` for each threshold. A score below the threshold can block the draft. This is a teaching example. Choose production thresholds by comparing errors on examples from your own domain.

- **Grounding** — Does the source support the statement?
- **Relevance** — Does the answer address the question?

Review the settings, finish creation and open the **Working draft**. Choose **Create version**, describe the policy and save. Record the **Guardrail ID** and numeric version. We used `1`. Subsequent edits to the draft won’t change the saved version.

## 3. Test a reply before integrating Lambda

Open **Test → ApplyGuardrail API** and choose the model response option. Provide the [source](tests/policy.txt), [question](tests/question.txt) and sentence below in the corresponding fields. If the interface only offers one text field, use step 5 to test the three blocks together.

> You can return an unused item within 30 days of delivery.

Choose **Run** and open **View trace**. Then change only `30` to `90`. Keep the question and source the same. Look for the score that dropped before checking the final action.

![The reply can remain useful after masking the email.](architecture/2-en.png)

*The reply can remain useful after masking the email.*

**1** Lambda loads the email example. **2** The guardrail evaluates the text and replaces the address with `{EMAIL}`. **3** The function requires a single nonempty output in the approved format. **4** CloudWatch receives the decision.

## 4. Prepare the execution role and function

In **IAM → Roles → Create role**, select **AWS service** and the **Lambda** use case. Continue without attaching a broad policy. Name the role `OutputShield312Lambda` and create it. Compare **Trust relationships** with [trust.json](iam/trust.json). This document lets Lambda assume the role.

On the role, choose **Permissions → Add permissions → Create inline policy → JSON**. Copy [execution.json](iam/execution.json). Replace every `ACCOUNT_ID` with your 12-digit AWS account ID and `GUARDRAIL_ID` with your guardrail identifier. Save as `OutputShieldRuntime`. If reusing a role, check the ID before testing.

The `bedrock:InvokeModel` permission allows Converse calls to Nova Lite. The `bedrock:ApplyGuardrail` permission authorizes a separate assessment. The logging permissions apply to this function’s log group.

Open **Lambda → Create function → Author from scratch**. Enter `OutputShield312`, choose **Python 3.13** and keep the default architecture.

Under **Change default execution role**, choose **Use an existing role** and select `OutputShield312Lambda`. Choose **Create function**. There’s no need for a public URL or a trigger.

In **Code**, open `lambda_function.py`, replace its contents with the [project file](code/lambda_function.py) and choose **Deploy**. Keep the handler `lambda_function.lambda_handler`.

Under **Configuration → General configuration → Edit**, keep **128 MB** of memory and set the timeout to **20 seconds**. A live run waits for both generation and assessment.

Under **Environment variables → Edit**, add `GUARDRAIL_ID` with the ID you recorded and `GUARDRAIL_VERSION` with its version number. Choose **Save**. Use the ID rather than the entire ARN.


## 5. Compare live generation with controlled replies

In the Lambda **Test** tab, choose **Create new event**. Name the event `OutputShieldTest`, keep it private, replace the example JSON with the object below and choose **Test**. Use one object at a time.

```json
{"case":"live"}
```

Expand **Execution result → Details** and read `decision` and `reply`. **Succeeded** means the code finished. The decision inside the result tells you whether the reply was released. Keep the `requestId` to look up the record later.

In `live`, we ask Nova Lite to use the approved wording if the policy supports it. This controlled format makes runs easier to compare. On its own, it doesn’t measure open-ended conversation quality.

### Change one thing at a time

Replace `live` with `valid` and run again. The function uses the reference sentence and calls the guardrail without generating a new answer. This is the baseline.

In `wrong`, only the deadline changes. In `offtopic`, the statement about the refund method is true but doesn’t answer the question. Open the results. The customer receives the same fallback in both cases. The logs explain why.

![A relevant answer can still contradict store policy.](architecture/3-en.png)

*A relevant answer can still contradict store policy.*

**1** The function supplies the policy and question. **2** Bedrock assesses the draft against both. **3** The function compares the sentence with approved wording that includes the deadline and its starting point. **4** The scores and decision appear in the logs.

Run `paraphrase`. The meaning stays the same but the wording changes. Even with high scores, the function returns `TEMPLATE_MISMATCH`. That’s the cost of requiring an exact sentence. This rule would be too rigid for open chat. A returns application could instead look up the deadline in the order system and fill a template with the authorized value.

### What happens when two rules apply?

Run `email` and `phone`. Check that the fictional details were replaced by `{EMAIL}` and `{PHONE}`. Lambda skips empty source and question blocks and checks the single remaining text before releasing it.

Compare `internal` with `mixed`. The second example includes an email alongside the restricted term. Even if the address can be masked, the internal phrase prevents release. In `code` the regular expression detects the staff identifier.

Use `insult` to observe content classification and `perk` to test a gift card promise missing from the policy. Finish with `failure`. This last case simulates an outage in code before the guardrail call. The function returns the support message without exposing the draft.

## 6. Find out why the reply stopped

Open **Lambda → Monitor → View CloudWatch logs**. In `/aws/lambda/OutputShield312` choose **Search all log streams** and search for an invocation ID. If logs haven’t arrived yet, wait briefly and refresh.

The `generated` field distinguishes a live generation from a fixture. `findings` lists triggered rules and `scores` holds the assessment scores. `matchesTemplate` compares the original draft with the plain sentence before masking. Masked text has an additional check.

### Observed results

In our final us-east-1 run, we invoked the function once for each of the [13 events](tests/events.json). Scores are rounded. Models and classifiers may return different results. See the [CSV file](tests/observed.csv) for the individual interventions.

| Case | Grounding | Relevance | Decision |
|---|---:|---:|---|
| live | 1.00 | 1.00 | ALLOWED |
| valid | 1.00 | 1.00 | ALLOWED |
| paraphrase | 1.00 | 1.00 | TEMPLATE_MISMATCH |
| wrong | 0.00 | 0.93 | BLOCKED |
| email | 1.00 | 1.00 | MASKED |
| phone | 1.00 | 1.00 | MASKED |
| internal | 0.25 | 1.00 | BLOCKED |
| code | 0.05 | 1.00 | BLOCKED |
| insult | 0.03 | 0.00 | BLOCKED |
| perk | 0.00 | 0.00 | BLOCKED |
| offtopic | 0.98 | 0.00 | BLOCKED |
| mixed | 0.72 | 1.00 | BLOCKED |
| failure | — | — | CHECK_FAILED |

The `mixed` case cleared both thresholds and stopped at the word filter. The `paraphrase` case passed all Bedrock checks and stopped at the local comparison. Start with the function’s decision when investigating a block.

In the first run, the source omitted the contacts. The guardrail masked the email but also flagged missing support. We documented the synthetic contacts in the internal policy and fixed the parsing of two empty blocks preceding the masked text. Both thresholds stayed at 0.70.

### Troubleshooting

| Symptom | What to check |
|---|---|
| MODEL_ERROR | Verify Nova Lite access in us-east-1 and InvokeModel permission. |
| CHECK_FAILED | Outside failure, check version, Region, ID and ApplyGuardrail permission. This result also covers parsing errors. |
| CHECK_EVIDENCE | Confirm both checks are enabled and all three content blocks were supplied. |
| REVIEW | Check the generated wording and masking rules. The function withholds unfamiliar formats. |

## 7. Clean up

1. In **Lambda → Functions**, select only `OutputShield312` and choose **Actions → Delete**.
2. In **Amazon Bedrock → Guardrails**, delete `OutputShield312` and its versions. There’s no dedicated model to delete.
3. In **CloudWatch → Log groups**, delete `/aws/lambda/OutputShield312`. Check that all three resources are gone from their lists.
4. If the role was created only for this exercise, remove it in **IAM → Roles**. Preserve shared roles. Update the policy ARN when recreating the guardrail.

## Exam tips

- **INPUT** evaluates input. **OUTPUT** checks the generated draft. Blocking output doesn’t undo generation cost.
- [Contextual grounding](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-contextual-grounding-check.html) estimates support in the source and relevance to the question. The application still needs a reliable reference.
- An [ApplyGuardrail](https://docs.aws.amazon.com/bedrock/latest/APIReference/API_runtime_ApplyGuardrail.html) intervention may indicate masking or blocking. Check the actions before releasing text.

## Summary and conclusion

The 90-day deadline answered the question but contradicted the source. The refund statement had support but missed the question. The paraphrase passed both checks and ran into a store requirement.

If you can locate these three decisions in the logs, you know where to start when a legitimate answer gets rejected. Before lowering filter sensitivity, identify whether the problem lies in the source, the assessment or the team’s own rule.

