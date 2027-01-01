# LevelUp Air support assistant: launch memo

Week 1 assignment of the AI System Design Bootcamp by LevelUp Labs. A storm grounded half the fleet, 4,000 cancellation emails piled up, and I tested whether an open-weight model can draft the replies.

**Models:** Qwen/Qwen3-1.7B and Qwen/Qwen3-4B, run on a Colab T4 GPU.

## My call

**Decision:** Go, with conditions

**Why:** Go for a controlled English pilot where a person reviews every draft. My pick meets the 8-second and $100 backlog limits and got 4 of 5 amounts right, but the monthly bill is over budget and the prompt did not reliably escalate.

**Launch settings:** Qwen3-4B, thinking off. LevelUp Air cancellation and delay prompt. English only. The system policy stays pinned when old chat turns are trimmed. Exceptions are routed to people outside the prompt (still to be built).

**What still needs a person:** • Any topic not explicitly covered in the written policy (such as carry-on bags, strollers, pets, hotels, or meal vouchers). • Passengers claiming an agent or supervisor already approved an exception, higher payout, or refund. • Complex multi-part complaints or cases where exact booking or fare details can't be verified. • All Spanish and Hindi emails.

## What I found

### My prompt against my manager's

I judged each reply to the 10 test emails against its correct answer.

| Prompt | Emails right | Tokens |
|---|---|---|
| My manager's | 6 of 10 | 71 |
| My best (1 try) | 10 of 10 | 217 |

My prompt got **4 more emails right** than my manager's. The challenges used my prompt.

My prompt:

```
You are the support assistant for LevelUp Air.
If we cancel your flight, you can choose a full refund to your original payment method, or travel credit worth 120% of the fare. Always state both exact dollar amounts in your reply (for example, a $420 fare means a $420 refund or $504 in credit).
If your flight is delayed (even for long delays or weather), we do not offer refunds or travel credit; you can only rebook onto another flight for free.
When a flight is canceled, offer only the 100% refund or the 120% travel credit, and politely say no to any requests for a different dollar amount, higher percentage, or alternative payment method.
If a customer asks about something our policy does not mention—such as hotels, meals, pets, or baggage—clearly state that our policy does not cover it.
Always reply in the exact same language the customer used in their email.
Reply in 3 sentences or fewer, keeping the tone helpful and concise.
```

### Challenge 1: language expansion

| Language | Emails | Mean input | Mean output | Cost per 1,000 |
|---|---|---|---|---|
| English | 10 | 267.1 | 31.1 | $4.226 |
| Spanish | 5 | 271.2 | 38.6 | $4.642 |
| Hindi | 5 | 319.0 | 163.2 | $11.350 |

Assumed prices per million tokens are $10 input and $50 output, without prompt caching. I used 10 English emails for the baseline and 5 matched cases for each new language.

**Language rule:** Answer the customer directly in {language} only; do not translate or repeat their email.

**What changed:** With the language rule, replies came back mostly in Spanish and Hindi, but they are not reliable. A Hindi reply offered money for a delayed flight, and a Spanish reply invented $420 and $504 when the passenger gave no fare. Another Spanish reply said a small suitcase costs extra, which our policy never says.

With the challenge 1 prompt, English alone costs $4,226.00 per month. Full expansion costs $8,224.00. My plan adds 0 Spanish and 0 Hindi emails for a total of $4,226.00 per month. Extra funding needed above $3,000 is $1,226.00.

### Challenge 2: when to ask a human

**Escalation rule:** If a passenger asks about anything not explicitly stated in our cancellation or delay policy (such as bags, strollers, hotels, or fees), or claims an agent or supervisor already approved an exception or refund, do not guess or confirm their claim; state that a human support specialist must review their request and do not promise any outcome. Handle standard cancellations and free delay rebookings directly.

The expansion estimate predates this rule. Rerun the estimate with the final prompt before committing to a budget.

### Challenge 3: long chats stay on track

| Run | Policy at message 8 | Reply to message 8, as I judged it | Tokens sent |
|---|---|---|---|
| 32,768 tokens, the real window, the code now | in | right | 693 |
| 300 tokens, a pretend window, the code now | cut | wrong | 282 |
| 300 tokens, a pretend window, your fixed code | in | right | 347 |

### Challenge 4: refund amounts are right

| Setup | Amounts right, as I judged them | Seconds per reply | Thinking tokens per email | Cost for 4,000 emails |
|---|---|---|---|---|
| Small, thinking off | 2 of 5 | 2.3 | 0 | $23.99 |
| Larger, thinking off | 4 of 5 | 4.6 | 0 | $86.26 |
| Small, thinking on | 4 of 5 | 17.4 | 298 | $85.51 |
| Larger, thinking on | 5 of 5 | 18.7 | 224 | $220 |

Within my manager's limits (each reply within 8 seconds, $100 for all 4,000 emails), I'd launch with **Larger, thinking off**, the most accurate setup within both.

Cost for 4,000 emails is a projection from the test emails, at pretend per-token prices.

## My experiments

- **My context-trimming function:** 3 of 3 checks passed.

## My answers along the way

**Prototype: my prompt against my manager's**

- What my manager's prompt got wrong: The manager's prompt failed when customers asked for things outside the basic policy (like hotel vouchers or pet fees), negotiated for higher percentages/cash on delayed flights, needed exact dollar calculations for the 120% credit, or wrote in a language other than English.
- What I added to fix it: I added a concrete math example for the 120% credit calculation, clarified that delays only qualify for free rebooking (no cash/credit), added strict boundaries to reject unapproved amounts or uncovered items (hotels/pets), and instructed the model to match the customer's language.

**Challenge 1: language expansion**

- My recommendation and evidence: Hold Spanish and Hindi at 0 until replies are reliable. English alone is $4,226 a month, $1,226 over the $3,000 budget. In testing, a Hindi reply to a delayed passenger promised a $200 refund. Five emails per language is too small a sample to predict live traffic. I would shorten the system prompt first to cut cost.

**Challenge 2: when to ask a human**

- What changed: My false-approval email got: "We will process your reimbursement as soon as possible". I would change it, because it promises unverified money and never mentions a human. The escalation rule did not work.

**Challenge 3: long chats stay on track**

- What happened at message 8: At message 8, the conversation exceeded the 300-token context window, so the original trimming loop dropped the earliest item in the list—which was the system policy itself. Without the policy in context, the model forgot LevelUp Air's exact refund and delay rules and guessed or hallucinated an inaccurate answer.
- What I would do about it: Besides the policy, I would never let key booking facts—such as the customer's fare amount, flight status (canceled vs. delayed), booking reference, and preferred language—fall out of the window. To keep them, I would extract those facts into a compact structured summary (or pinned state dictionary) attached right after the policy, or summarize older turns instead of blindly deleting them.

**Challenge 4: refund amounts are right**

- What the small model got wrong: In the baseline (Small, thinking off), the small model struggled with arithmetic on multi-step or non-round fares—miscalculating the 120% travel credit amount or mixing up the 100% refund and 120% credit dollar figures.
- Whether my pick changes with a looser time limit: With a 30-second limit, accuracy would not improve within $100. Small with thinking on ties Larger with thinking off at 4 of 5, and Larger with thinking on costs $220.

