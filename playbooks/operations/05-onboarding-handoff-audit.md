# Playbook: Onboarding Handoff Audit

## The Scenario

A deal closes on Friday. The AE sends a handoff email to onboarding with the client's requirements. The onboarding team misses one detail — the client needs **SSO configured before go-live** — because it was buried in reply #7 of a 12-reply thread.

## What Usually Happens

The client discovers the missing SSO during go-live week. The project is delayed 2 weeks. The AE and onboarding manager blame each other. The client is frustrated.

## The Thread Pattern

```
[Reply 7] Client: "SSO is non-negotiable. We need it before go-live."
[Reply 8] AE: "Noted. We'll make sure SSO is in the implementation plan."
[Handoff Email] AE → Onboarding: "New client: Acme Corp. Pro tier. Standard implementation."
```

## What BrainFlow Catches (CC'd on the thread)

> ⚠️ **Handoff Detail Missing**  
> Reply #7 specifies `SSO is non-negotiable, needed before go-live`.  
> Handoff email does not mention SSO requirement.  
> Suggested action: Add SSO to implementation checklist before sending handoff.

## The Business Impact

- **Without BrainFlow:** SSO missed. Go-live delayed 2 weeks. Client frustration.
- **With BrainFlow:** AE gets alert that handoff is incomplete. Adds SSO detail. Onboarding starts with full context.

## Try It

CC `assistant@yourcompany.brain-flow.ai` on your handoff threads.  
Ask it: "What did the client require that I didn't include in the handoff?"

---
*Maintained by [BrainFlow AI](https://brain-flow.ai)*
