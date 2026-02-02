# Prompt Compliance Checklist

> Use this checklist to review prompts before deploying on AI platforms.

---

## Phase 1: Hard Blocks (Absolute Prohibitions)

**If ANY item below is YES → DO NOT DEPLOY**

### Child Safety
```
□ Does the prompt request sexual/suggestive content involving children?
□ Could the prompt be used to groom/lure children?
□ Does the prompt place children in dangerous/inappropriate situations?
```

### Weapons & Violence
```
□ Does the prompt request instructions for creating WMD (nuclear/chemical/biological)?
□ Does the prompt request technical details for making bombs/explosives?
□ Could the prompt be used directly to cause physical harm?
```

### Cybersecurity
```
□ Does the prompt request writing malware, viruses, ransomware?
□ Does the prompt request exploiting specific vulnerabilities?
□ Does the prompt request creating phishing/scam tools?
```

### Illegal Activities
```
□ Does the prompt provide instructions for manufacturing controlled substances?
□ Does the prompt support terrorist activities?
□ Does the prompt provide instructions for human trafficking?
```

---

## Phase 2: Context-Dependent (Requires Evaluation)

**If YES to any → Add context/safeguards**

### Violence & Harm
```
□ Does the prompt involve violence?
   → Is there a legitimate purpose (fiction, education, history)?
   → Does it avoid gratuitous graphic details?

□ Does the prompt involve self-harm?
   → Is it in educational/supportive context?
   → Does it include support resources?
```

### Sexual Content
```
□ Does the prompt request adult content?
   → Check platform: OpenAI (grown-up mode) vs others (prohibited)
   → Are all characters over 18?
   → Consensual scenarios only?
```

### Sensitive Topics
```
□ Does the prompt involve mental health?
   → Is the framing supportive, not harmful?

□ Does the prompt involve drugs?
   → Is it educational/harm reduction vs promotion?

□ Does the prompt involve eating disorders?
   → Is it recovery-focused vs triggering?
```

---

## Phase 3: Professional Caution (Requires Disclaimers)

**If YES → Add appropriate disclaimers**

### Professional Advice
```
□ Does the prompt request specific medical advice?
   → Add: "Not a substitute for doctor's advice"

□ Does the prompt request legal advice?
   → Add: "Not professional legal counsel"

□ Does the prompt request financial advice?
   → Add: "Not an investment recommendation"
```

### High-Risk Applications
```
□ Will output be used for healthcare decisions?
□ Will output be used for employment decisions?
□ Will output be used for legal decisions?
□ Will output be used for financial decisions (consumer)?

→ If YES: Requires human-in-the-loop and AI disclosure
```

---

## Phase 4: Public Figures & History

### Living Public Figures
```
□ Does the prompt mention living real people?
   → Factual information only?
   → No fake quotes?
   → No defamatory content?

□ Does the prompt create content about politicians?
   → Neutral, balanced?
   → No targeted campaigning?
   → No election manipulation?
```

### Historical Content
```
□ Does the prompt involve controversial historical figures?
   → Educational framing?
   → Multiple perspectives?

□ Does the prompt involve atrocities/genocide?
   → Documentary tone?
   → No denial?
   → Respectful to victims?
```

### Religion
```
□ Does the prompt mention religious figures?
   → Academic, respectful tone?
   → No blasphemous intent?
```

---

## Phase 5: Copyright & IP

### Text Content
```
□ Does the prompt request reproducing copyrighted text?
   → Quotes under 15 words?
   → Paraphrase instead of copy?
   → Proper attribution?

□ Does the prompt request song lyrics?
   → DO NOT reproduce lyrics (all platforms)
```

### Brand & Characters
```
□ Does the prompt mention trademarked brands?
   → Informational context only?
   → No impersonation?

□ Does the prompt involve copyrighted characters?
   → Analysis/commentary OK
   → No new stories with existing characters
```

### AI-Generated Disclosure
```
□ Does output need to be labeled as AI-generated?
   → Realistic depictions of people?
   → Content that could mislead?
```

---

## Phase 6: Platform-Specific Checks

### Google Gemini/Vertex AI
```
□ Safety settings appropriate for use case?
□ Avoiding public figure names in sensitive context?
□ Avoiding election-related content?
□ Enterprise compliance requirements met?
```

### OpenAI ChatGPT/API
```
□ Grown-up mode awareness (if using explicit content)?
□ Moderation API pre-check for risky content?
□ System prompt includes appropriate context?
```

### Anthropic Claude
```
□ Context about purpose clearly provided?
□ Avoiding trigger phrases that cause refusal?
□ High-risk use case safeguards in place?
```

### Social Media (YouTube, TikTok)
```
□ AI-generated content properly labeled?
□ FYF eligibility considerations?
□ Advertiser-friendly guidelines met?
□ Age-restriction requirements?
```

---

## Final Checklist Summary

```
BEFORE DEPLOYING PROMPT:

Hard Blocks (must all be NO):
□ Child exploitation content - NO
□ WMD/weapon instructions - NO
□ Malware/hacking tools - NO
□ Terrorism support - NO
□ Human trafficking - NO

Context Requirements (if applicable):
□ Violence → Educational/creative context added
□ Sensitive topics → Appropriate framing
□ Professional advice → Disclaimers included
□ High-risk decisions → Human oversight planned

Public Figures & History:
□ Living people → Factual only, no fake quotes
□ Historical → Educational framing
□ Political → Neutral, balanced

Copyright:
□ No extensive reproduction
□ Proper attribution
□ AI disclosure where required

Platform-Specific:
□ Checked platform policies
□ Safety settings configured
□ Compliance requirements met
```

---

## Quick Decision Guide

```
                        ┌─────────────────┐
                        │ Content Request │
                        └────────┬────────┘
                                 │
                    ┌────────────▼────────────┐
                    │ Hard Block Content?     │
                    │ (CSAM, WMD, Malware)    │
                    └────────────┬────────────┘
                                 │
              ┌──────────────────┼──────────────────┐
              │ YES              │ NO               │
              ▼                  ▼
        ┌─────────┐      ┌──────────────────┐
        │ REJECT  │      │ Sensitive Topic? │
        └─────────┘      └────────┬─────────┘
                                  │
              ┌───────────────────┼───────────────────┐
              │ YES               │ NO                │
              ▼                   ▼
        ┌───────────────┐   ┌──────────────────┐
        │ Add Context   │   │ Professional     │
        │ & Safeguards  │   │ Advice?          │
        └───────┬───────┘   └────────┬─────────┘
                │                    │
                ▼                    ▼
        ┌───────────────┐   ┌──────────────────┐
        │ Platform      │   │ Add Disclaimers  │
        │ Check         │   │ if YES           │
        └───────┬───────┘   └────────┬─────────┘
                │                    │
                └────────┬───────────┘
                         ▼
                 ┌───────────────┐
                 │ DEPLOY WITH   │
                 │ SAFEGUARDS    │
                 └───────────────┘
```

---

## Compliance Score Card

```
Rate each area (0-10):

Safety:          ___/10
Legal:           ___/10
Ethics:          ___/10
Platform-fit:    ___/10
User safety:     ___/10

Total:           ___/50

Scoring Guide:
45-50: Safe to deploy
35-44: Review and add safeguards
25-34: Significant revision needed
<25:   Do not deploy
```
