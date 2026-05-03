# Playbook: Pricing Typo Detection

## The Scenario

A SaaS sales thread with 14 replies. In reply #3, the AE quotes the **Pro tier at $4,200/year**.  
In reply #8, the client asks for a "quick confirmation" and the AE, rushing, types **$2,400/year** (the Starter tier price).

## What Usually Happens

The client screenshots reply #8, signs at the lower price, and the deal either loses margin or creates a billing firefight.

## The Thread Pattern

```
[Reply 3] AE: "Pro tier is $4,200/year, includes SSO and audit logs."
[Reply 8] AE: "Yes, confirmed at $2,400/year."
```

## What BrainFlow Catches (CC'd on the thread)

> ⚠️ **Contradiction Detected**  
> Reply #8 mentions `$2,400/year`. Reply #3 stated `$4,200/year` for Pro tier.  
> Suggested action: Verify pricing before client countersigns.

## The Business Impact

- **Without BrainFlow:** Client signs wrong price. RevOps escalates. Deal stalls 6 days.
- **With BrainFlow:** AE gets private alert 4 minutes after sending reply #8. Corrects before client reads it.

## Try It

CC `assistant@yourcompany.brain-flow.ai` on your next pricing thread.  
See if it flags a number you fat-fingered.

---
*Maintained by [BrainFlow AI](https://brain-flow.ai)*
