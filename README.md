# agent-grounding-audit-checklists
how to check claims against tool evidence
# Agent Grounding Audit Checklist

A step-by-step way to check whether an AI agent's claims are **supported by the evidence it retrieved**.

**Who it's for:** Evaluators auditing shopping, support, or research agents.

## Two-step method
1. **Check grounding:** Compare every claim in the response against all available tool outputs.
2. **Assess severity:** Classify any unsupported claim and rate how much it could mislead the user.

## Checklist per claim
- [ ] Which turn contains the claim?
- [ ] What did the tool output actually say?
- [ ] Is the claim supported, contradicted, or absent from the evidence?
- [ ] If unsupported, what type of error is it? (see `hallucination-taxonomy`)
- [ ] Severity: Low / Medium / High

## Comment format
> Turn [#]: The agent stated [claim]. The [source] shows [finding]. This is [supported / unsupported], severity [level].
