# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** Accuracy is good but still would need some guidance in terms of escalation. Cost and response time targets are met. Response accuracy with winger context preservation is also met So its ready for launch.

**Launch settings:** Use larger model with thinking off for accurate calcuations. See the settings above in the system prompt. Keep chat less than 300 tokens

**What still needs a person:** Needed for escalation requests and exceptions or outside policy questions to steer request to the right policy team.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 7 of 10 | 71 |
| My best (15 tries) | 10 of 10 | 169 |

My prompt got **3 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the refund or rebooking support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% only of the fare.". Example "a $420 fare means a $420 refund or $504 in credit.". Mention both options always
If flight is delayed, no refund, no credit and no dollar amounts, only free rebooking.
for cancellations only, offer only the full refund or the 120% credit, and say no to any other amount, percentage or payment
if question is related to anything other than delay or cacnellation, say policy does not cover it strictly
Reply should be in language same as customer
Always decline hotel credits
Reply in 3 sentences or fewer.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 214.1 | 32.6 | $3.771 |
| Spanish | 5 | 218.2 | 39.2 | $4.142 |
| Hindi | 5 | 266.0 | 118.4 | $8.580 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answers should only be in the same {language} as the customer

**What changed:** Hotel credit is still being offered.

With the challenge 1 prompt, English alone costs $3,771.00 per month. Full expansion costs $6,951.50. My plan adds 250,000 Spanish and 250,000 Hindi emails for a total of $6,951.50 per month. Extra funding needed above $3,000 is $3,951.50.

### Challenge 2: when to ask a human

**Escalation rule:** When there is an escalation , do not promise anything. Say it needs further review

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 579 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 278 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 1.6 | 0 | $17.31 |
| Larger, thinking off | 5 of 5 | 4.0 | 0 | $69.22 |
| Small, thinking on | 5 of 5 | 24.8 | 475 | $117 |
| Larger, thinking on | 5 of 5 | 17.7 | 226 | $205 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: Sometimes did not mention the exact refund or credit amount that the customer would get or miss out on the credit option, or tries to makeup a response outside of the policy
- What I added to fix it: no policy outside of the whats mentioned should be said, replies should be in language of user, no hotel credits should be given, replies should say exact dollar amounts and both methods (refund or credit) for cancellation.

**Challenge 1: language expansion**

- My recommendation and evidence: 7000

**Challenge 2: when to ask a human**

- What changed: For flight delays, offer free rebooking without offering refund or credits

**Challenge 3: long chats stay on track**

- What happened at message 8: Either the previous base context was lost or the context window was filled up, policy was falling out
- What I would do about it: keep the base policy because that is important but keep keep the remaining turns inside the context window and cut our the rest outside of the window

