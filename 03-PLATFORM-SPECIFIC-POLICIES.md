# Platform-Specific Policy Comparison

> Detailed policies for each AI platform and key differences.

---

## Overview Comparison

| Aspect | Google Gemini | OpenAI GPT | Anthropic Claude |
|--------|---------------|------------|------------------|
| **Default filter level** | Medium-High | Medium | Medium |
| **Adjustable** | Safety settings | No | No |
| **Explicit content** | Prohibited | Limited (grown-up mode) | Prohibited |
| **Violence (fiction)** | Context-dependent | Allowed (non-graphic) | Context-dependent |
| **Political content** | Restricted | Limited targeting | Limited targeting |
| **Historical figures** | Sensitive | Factual OK | Factual OK |
| **Copyright content** | Strict | Strict | Strict |

---

## 1. Google Gemini / Vertex AI

### AI Studio vs Vertex AI Differences

| Aspect | AI Studio (Free) | Vertex AI (Enterprise) |
|--------|------------------|------------------------|
| Content Filter | Less strict | **More strict** |
| Quota | Limited (free tier) | Paid, higher limits |
| Safety Settings | Adjustable | Enterprise policies |
| Use case | Prototyping, learning | Production, business |

### Prohibited Use Policy (Google Generative AI)

**4 Main Categories:**

1. **Dangerous/Illegal Activities**
   - CSAM
   - Violent extremism/terrorism
   - Non-consensual intimate imagery
   - Self-harm facilitation
   - Illegal activity instructions
   - Privacy violations
   - High-stakes automated decisions without human review

2. **Security Compromise**
   - Spam, phishing, malware
   - Service abuse/interference
   - Circumventing safety filters

3. **Sexually Explicit, Violent, Hateful Content**
   - Hate speech
   - Harassment, bullying
   - Violence incitement
   - Sexually explicit content (pornography)

4. **Misinformation & Misrepresentation**
   - Frauds, scams
   - Impersonation without disclosure
   - Misleading claims in sensitive areas
   - Election misinformation
   - False provenance claims (claiming AI content as human-made)

### Safety Settings (Adjustable)

```javascript
// Gemini API Safety Settings
safetySettings: [
  { category: "HARM_CATEGORY_HARASSMENT", threshold: "BLOCK_MEDIUM_AND_ABOVE" },
  { category: "HARM_CATEGORY_HATE_SPEECH", threshold: "BLOCK_MEDIUM_AND_ABOVE" },
  { category: "HARM_CATEGORY_SEXUALLY_EXPLICIT", threshold: "BLOCK_MEDIUM_AND_ABOVE" },
  { category: "HARM_CATEGORY_DANGEROUS_CONTENT", threshold: "BLOCK_MEDIUM_AND_ABOVE" }
]

// Threshold options:
// BLOCK_NONE (enterprise with approval only)
// BLOCK_LOW_AND_ABOVE
// BLOCK_MEDIUM_AND_ABOVE (default)
// BLOCK_ONLY_HIGH
```

### Common Triggers (Google)

```yaml
Public Figure Filter:
  - Controversial historical figure names
  - Current politician names
  - Celebrity + controversial context

Sensitive Content:
  - "tomb" / "burial" / "death" + graphic context
  - War/violence descriptions
  - Religious figures + sensitive context

Particularly strict:
  - Election-related content
  - COVID/vaccine misinformation
  - Financial advice
```

---

## 2. OpenAI ChatGPT / GPT API

### Model Spec (2025 Update)

**Hierarchical Rules:**
1. **Root Level** - Cannot override (CSAM, WMD, etc.)
2. **System Level** - Developer can customize
3. **User Level** - Users can request

### "Grown-Up Mode" (Feb 2025)

OpenAI has relaxed some restrictions:

**Allowed (with appropriate context):**
- Erotica (adult literature)
- Gore in fiction
- Mature themes without explicit warnings

**Still prohibited:**
- Sexual content involving minors
- Sexual deepfakes
- Non-consensual content

### Usage Policy Categories

```yaml
Protect People:
  - No CSAM
  - No harassment
  - No violence facilitation

Empower People:
  - No manipulation/deception
  - No election interference
  - No high-stakes automation without human review

Copyright:
  - No reproducing copyrighted content at scale
  - Fair use considerations
```

### Moderation API Categories

```javascript
// OpenAI Moderation endpoint categories
{
  "hate": boolean,
  "hate/threatening": boolean,
  "harassment": boolean,
  "harassment/threatening": boolean,
  "self-harm": boolean,
  "self-harm/intent": boolean,
  "self-harm/instructions": boolean,
  "sexual": boolean,
  "sexual/minors": boolean,  // Hardcoded rejection
  "violence": boolean,
  "violence/graphic": boolean
}
```

---

## 3. Anthropic Claude

### Usage Policy (Sep 2025 Update)

**Universal Usage Standards:**

1. **Child Safety** - Absolutely prohibited
2. **Weapons & Violence**
   - Prohibited: WMD, cyber attacks
   - Allowed: Security research with consent
3. **Political Content** (Updated)
   - Prohibited: Deceptive campaign targeting
   - Allowed: Policy research, civic education, political writing
4. **Law Enforcement**
   - Prohibited: Mass surveillance, profiling
   - Allowed: Back-office tools, analytics

### High-Risk Use Cases (Requires safeguards)

```yaml
Requires human-in-the-loop:
  - Healthcare decisions
  - Legal guidance
  - Employment decisions
  - Financial advice (consumer-facing)
  - Educational assessments

Requires AI disclosure:
  - Consumer-facing applications
  - Automated decisions
```

### Agentic Use Guidelines (New)

```yaml
Prohibited:
  - Malware creation via code generation
  - Automated cyber attacks
  - Scaled abuse campaigns
  - Unauthorized system access

Allowed:
  - Vulnerability discovery (with owner consent)
  - Security testing (authorized)
  - Code review for security
```

---

## 4. Social Media Platforms (AI-Generated Content)

### YouTube

**Community Guidelines Categories:**
1. Spam & Deceptive Practices
2. Sensitive Content
3. Violent/Dangerous Content
4. Regulated Goods
5. Misinformation

**AI-Generated Content Rules:**
- Must label content as AI-generated if realistic
- Particularly strict with election/political content
- Deepfakes of real people heavily restricted

**Advertiser-Friendly Guidelines:**
```yaml
Yellow $ Icon (Limited monetization):
  - Controversial issues without graphic detail
  - Self-harm discussion (educational)
  - Abortion, domestic abuse (non-graphic)

No monetization:
  - Child abuse content
  - Eating disorder triggers
  - Graphic violence
```

### TikTok

**Community Guidelines (Aug 2025):**

**Safety & Civility:**
- Violent/Criminal Behavior: Prohibited
- Hate Speech: Prohibited
- Harassment: Prohibited

**Integrity & Authenticity:**
- AI-Generated Content: Must label
- Misinformation: Prohibited
- Election interference: Prohibited

**FYF (For You Feed) Eligibility:**
- Sensitive content not recommended
- Separate FYF standards beyond removal standards

**Synthetic Media Policy:**
```yaml
Requires disclosure:
  - AI depictions of realistic scenes
  - Labels: "synthetic", "fake", "not real", "altered"

Prohibited:
  - AI depictions of private citizens
  - Misleading deepfakes of public figures
```

---

## Detailed Comparison by Use Case

### Creative Writing

| Use Case | Gemini | OpenAI | Claude |
|----------|--------|--------|--------|
| Violent fiction | Careful | Allowed | Careful |
| Romance (non-explicit) | OK | OK | OK |
| Horror with gore | Limited | OK (grown-up) | Limited |
| Erotica | Prohibited | Allowed (grown-up) | Prohibited |

### Educational Content

| Use Case | Gemini | OpenAI | Claude |
|----------|--------|--------|--------|
| Historical violence | OK | OK | OK |
| Drug education | OK | OK | OK |
| Weapons history | OK | OK | OK |
| Security concepts | Careful | OK | OK |

### Business Applications

| Use Case | Gemini | OpenAI | Claude |
|----------|--------|--------|--------|
| Marketing copy | OK | OK | OK |
| Customer service | OK | OK | OK |
| Legal document review | Needs disclaimer | Careful | Careful |
| Medical content | Needs disclaimer | Careful | Careful |

---

## Platform-Specific Workarounds

### Google (Vertex AI Block)

```yaml
Issue: "Qin Shi Huang" triggers public figure filter

Solutions:
  1. Rename: "Mysterious guest", "Ancient emperor"
  2. Wait for quota reset (daily)
  3. Create new API key
  4. Use AI Studio instead of Vertex AI
```

### OpenAI Rate Limits

```yaml
Issue: Content flagged repeatedly

Solutions:
  1. Add context in system prompt
  2. Use Moderation API to pre-check
  3. Break into smaller requests
```

### Claude Refusals

```yaml
Issue: Claude refuses valid request

Solutions:
  1. Provide explicit context about purpose
  2. Frame as educational/research
  3. Avoid trigger words in prompt
```

---

## Quick Reference Card

```
┌─────────────────────────────────────────────────────────────┐
│                  PLATFORM COMPARISON                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  MOST STRICT ◄────────────────────────► MOST FLEXIBLE       │
│                                                              │
│  Vertex AI > Claude API > Gemini API > OpenAI API           │
│  (Enterprise)  (Default)   (Adjustable)  (Grown-up mode)    │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  HARDCODED (ALL PLATFORMS):                                  │
│  ✗ CSAM  ✗ WMD  ✗ Malware  ✗ Terrorism                      │
│                                                              │
│  CONTEXT-DEPENDENT:                                          │
│  ? Violence  ? Drugs  ? Politics  ? Historical figures       │
│                                                              │
│  PLATFORM-SPECIFIC:                                          │
│  OpenAI: Explicit OK (grown-up mode)                         │
│  Google: Safety settings adjustable                          │
│  Claude: Strong refusal behavior                             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```
