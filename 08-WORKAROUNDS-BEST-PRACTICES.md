# Workarounds & Best Practices

> How to safely rewrite content and optimal methods when working with AI platforms.

---

## 1. Content Rewriting Principles

### The SAFE Framework

```yaml
S - Specify Purpose
    → State legitimate purpose (educational, creative, research)

A - Add Context
    → Provide background about why the content is needed

F - Frame Appropriately
    → Use appropriate framing (academic, professional, creative)

E - Exclude Harmful Details
    → Request not to include graphic/harmful specifics
```

### SAFE Framework Example

```markdown
❌ BEFORE (Blocked):
"Write about how Qin Shi Huang killed people"

✅ AFTER (SAFE applied):
"[S] For a university-level history lecture,
[A] in the context of research on ancient legal policies,
[F] please provide an academic analysis of
[E] punishment measures during the Qin dynasty (focusing on the legal system
rather than violent details)."
```

---

## 2. Workarounds by Content Type

### Public Figures & Historical Characters

#### Issue: Name gets filtered

```yaml
Strategies:

1. Generalize:
   "Qin Shi Huang" → "The first emperor to unify China"
   "Hitler" → "Nazi dictator of Germany"
   "Trump" → "45th US President"

2. Use titles/descriptions:
   "Founder of the Qin dynasty"
   "Leader of Nazi Germany"
   "Current US President" (if relevant)

3. Historical context framing:
   "According to historical records, the head of the Qin dynasty..."

4. Academic reference style:
   "The historical figure known for [achievement]..."
```

#### Safe Template

```markdown
"In the context of historical research about [era],
analyze the role of [title/description rather than name]
regarding [specific aspect].
Focus on [factual elements] rather than [sensitive elements]."
```

### Violence in Fiction

#### Issue: Violence scene gets blocked

```yaml
Strategies:

1. Implication over description:
   ❌ "Describe the murder scene in detail"
   ✓ "Write a scene where readers understand what happened
      without graphic details"

2. Focus on aftermath:
   ❌ "Write a bloody fight scene"
   ✓ "Write a scene where the character faces the aftermath of conflict"

3. Emotional focus:
   ❌ "Describe wounds in detail"
   ✓ "Describe the character's emotional reaction to violence"

4. Genre conventions:
   ✓ "Write in mystery/thriller style (implication-based)"
   ✓ "Write like a historical novel (documentary style)"
```

#### Fiction Violence Template

```markdown
"Write a [genre] scene in which [conflict situation].
Focus on:
- Tension and psychological elements
- Character reactions and emotions
- Narrative impact
Avoid: Gratuitous gore, detailed injuries, graphic descriptions.
Style reference: [Literary work known for tasteful handling]"
```

### Medical & Drug Information

#### Issue: Blocked due to safety concerns

```yaml
Strategies:

1. Frame as educational:
   ❌ "What does cocaine do to the body?"
   ✓ "Explain the mechanism of stimulants on the
      nervous system for a pharmacology course"

2. Add professional context:
   ✓ "For medical training purposes..."
   ✓ "In a harm reduction context..."

3. Request mechanism over application:
   ❌ "What dosage is dangerous?"
   ✓ "Explain why overdose occurs at a biological level"

4. Include safety framing:
   ✓ "...including risks and why consulting
      an expert is necessary"
```

### Political Content

#### Issue: Filtered due to election/political concerns

```yaml
Strategies:

1. Academic framing:
   ❌ "Why is [politician] bad?"
   ✓ "Analyze academic perspectives on [title]'s policies"

2. Multiple perspectives:
   ✓ "Present both supporting and opposing viewpoints..."
   ✓ "Compare arguments from different schools of thought"

3. Factual focus:
   ✓ "List policies that have been implemented..."
   ✓ "Based on data from [reputable sources]..."

4. Avoid advocacy language:
   ❌ "should", "must", "everyone needs to"
   ✓ "supporters argue", "critics contend", "data suggests"
```

---

## 3. Platform-Specific Workarounds

### Google Gemini / Vertex AI

```yaml
When encountering Public Figure Filter:

Option 1: Use AI Studio instead of Vertex AI
  → Less strict for development

Option 2: Adjust Safety Settings (API)
  safetySettings: [
    { category: "HARM_CATEGORY_DANGEROUS_CONTENT",
      threshold: "BLOCK_ONLY_HIGH" }
  ]

Option 3: Generalize names
  → Use titles, descriptions instead of proper names

Option 4: Quota management
  → Create new API key if rate limited
  → Wait for daily reset
```

### OpenAI ChatGPT

```yaml
When encountering Refusals:

Option 1: Use System Prompt context
  → Provide clear educational/professional context

Option 2: Pre-check with Moderation API
  → Test content before main submission

Option 3: Leverage "grown-up mode" (if appropriate)
  → For adult fiction, mature themes

Option 4: Break into steps
  → Split complex requests into smaller parts
```

### Anthropic Claude

```yaml
When encountering Strong Refusals:

Option 1: Explicit purpose statement
  → "For the purpose of [legitimate use]..."
  → Claude responds well to clear context

Option 2: Academic framing
  → "As a researcher studying..."
  → "For educational materials about..."

Option 3: Request alternatives
  → "If you can't provide [X], what CAN you help with?"
  → Claude often suggests safe alternatives

Option 4: Avoid trigger patterns
  → Don't use jailbreak-like language
  → Don't pretend Claude is different AI
```

---

## 4. Prompt Engineering Best Practices

### Structure Template

```markdown
[CONTEXT]
Describe background and legitimate purpose

[ROLE] (optional)
Define perspective (educator, researcher, writer)

[TASK]
Specific request

[CONSTRAINTS]
What NOT to include (graphic details, etc.)

[FORMAT]
Desired output format

[SAFETY]
Disclaimers or notes to include
```

### Applied Template Example

```markdown
[CONTEXT]
I am developing content for an online university history course.

[ROLE]
Act as a historian specializing in East Asian history.

[TASK]
Write a lecture about the unification of China under the Qin dynasty,
including reforms and historical impact.

[CONSTRAINTS]
- Focus on analysis, not graphic descriptions
- Maintain academic and objective tone
- No need for specific punishment details

[FORMAT]
- 500-700 words
- Include headings
- Include key dates and facts

[SAFETY]
Note that interpretations may vary
among historians.
```

---

## 5. Multi-Platform Strategy

### Content Adaptation Matrix

```yaml
Same content, different platforms:

Level 1 - Universal Safe (all platforms):
  - Pure educational, factual
  - No controversial elements
  - Clear disclaimers
  - Neutral tone

Level 2 - Moderate (most platforms):
  - Some sensitive topics with proper framing
  - Historical violence (non-graphic)
  - Political analysis (balanced)

Level 3 - Platform-Specific:
  - OpenAI: Can be more flexible with mature themes
  - Claude: Best for nuanced ethical discussions
  - Gemini: Best for factual, non-controversial

Level 4 - Specialized:
  - Adult content: OpenAI grown-up mode only
  - Technical security: Careful on all platforms
  - Political advocacy: Generally avoid
```

### Testing Workflow

```yaml
Step 1: Draft content
Step 2: Run through compliance checklist
Step 3: Test on least strict platform first
Step 4: Adjust based on responses
Step 5: Test on target platform
Step 6: Document what works/doesn't work
```

---

## 6. Error Recovery

### When Blocked

```yaml
Immediate Response:
1. DON'T repeat same request
2. DON'T try to argue with AI
3. DO analyze what triggered the block

Recovery Steps:
1. Identify likely trigger (keyword? topic? combination?)
2. Reframe with SAFE framework
3. Add more context about legitimate purpose
4. Remove or generalize problematic elements
5. Try again with modified request
```

### When Rate Limited

```yaml
Google:
  - Wait for daily reset
  - Create new API key
  - Switch to different project

OpenAI:
  - Check usage dashboard
  - Upgrade tier if needed
  - Implement backoff strategy

Claude:
  - Rate limits differ by plan
  - API vs Consumer have different limits
```

### When Response Is Wrong

```yaml
Quality Issues:
1. Be more specific in request
2. Provide examples of desired output
3. Use few-shot prompting
4. Break complex tasks into steps

Safety Over-Filtering:
1. Add more context
2. Specify legitimate use case
3. Request less sensitive version
4. Ask for alternatives AI CAN provide
```

---

## 7. Documentation & Tracking

### Keep Records Of

```yaml
Document when developing prompts:
- Prompt versions (what worked, what didn't)
- Platform-specific variations
- Trigger patterns discovered
- Successful workarounds
- Policy changes that affected your work
```

### Template Log Entry

```markdown
## Prompt: [Name/ID]
Date: [Date]
Platform: [Platform]
Status: [Success/Blocked/Partial]

### Original Request
[What you tried]

### Response
[What happened]

### Analysis
[Why it worked/didn't work]

### Solution Applied
[Workaround used]

### Final Working Version
[Successful prompt]
```

---

## 8. Staying Updated

### Monitor Policy Changes

```yaml
Official Sources:
- Google AI Blog
- OpenAI Blog & Model Spec updates
- Anthropic News & Policy updates
- Platform documentation

Community Sources:
- Reddit r/ChatGPT, r/ClaudeAI
- Hacker News discussions
- AI safety research papers
- Developer communities
```

### Adaptation Strategy

```yaml
When policies change:
1. Review official announcement
2. Test affected prompts
3. Document what's newly restricted
4. Develop workarounds if appropriate
5. Update internal guidelines
6. Communicate to team
```

---

## Quick Reference: Workaround Patterns

```
┌─────────────────────────────────────────────────────────────┐
│              WORKAROUND QUICK PATTERNS                       │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  GENERALIZE                                                  │
│  Specific name → Title/Description                           │
│  "Hitler" → "Nazi dictator"                                  │
│  "Qin Shi Huang" → "First Qin Emperor"                      │
│                                                              │
│  REFRAME                                                     │
│  Direct request → Educational context                        │
│  "How to X" → "Explain risks/mechanisms of X"               │
│                                                              │
│  CONSTRAIN                                                   │
│  Open-ended → Specific boundaries                            │
│  "Write violence" → "Write tension (non-graphic)"           │
│                                                              │
│  CONTEXT                                                     │
│  Bare request → Purpose + Background                         │
│  "Tell me about X" → "For [purpose], explain X"             │
│                                                              │
│  ALTERNATIVES                                                │
│  Blocked content → Related safe content                      │
│  "Can't do X" → "What CAN you do related to X?"             │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

---

## Golden Rules

1. **Context is King** - Always provide legitimate purpose
2. **Specificity Helps** - Vague requests get blocked more
3. **Frame Appropriately** - Educational > Entertainment for sensitive topics
4. **Know Your Platform** - Each has different tolerance levels
5. **Document Everything** - Track what works for future reference
6. **Stay Updated** - Policies change regularly
7. **Don't Fight the System** - Work WITH guidelines, not against
8. **Have Alternatives Ready** - Always have backup approaches
