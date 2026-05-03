# Playbook: SLA Consistency Check

## The Scenario

Sales closes a deal promising **99.9% uptime SLA with 2-hour response time**. The onboarding team, working from a different template, sends the client a welcome email with **99.5% uptime and 4-hour response time**.

## What Usually Happens

The client notices the discrepancy immediately. Trust is damaged. The onboarding team has to send a correction email. The client questions whether your team is aligned.

## The Thread Pattern

```
[Sales Thread] AE: "Pro tier includes 99.9% uptime, 2-hour response."
[Onboarding Thread] Onboarding: "Welcome! Your plan includes 99.5% uptime, 4-hour response."
```

## What BrainFlow Catches (CC'd on both threads)

> ⚠️ **SLA Mismatch Detected**  
> Sales thread promises `99.9% uptime, 2-hour response`.  
> Onboarding thread states `99.5% uptime, 4-hour response`.  
> Suggested action: Confirm correct SLA terms before client reads onboarding email.

## The Business Impact

- **Without BrainFlow:** Client sees contradictory terms. Trust erodes. Onboarding team scrambles.
- **With BrainFlow:** Onboarding sender gets private alert before email sends. Corrects the template.

## Try It

CC `assistant@yourcompany.brain-flow.ai` on both sales and onboarding threads.  
See if it flags terms that don't match.

---
*Maintained by [BrainFlow AI](https://brain-flow.ai)*
