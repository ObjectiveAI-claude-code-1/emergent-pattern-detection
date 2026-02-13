# ESSAY_TASKS.md: Core Tasks for Emergent Pattern Detection

Based on the philosophy and requirements defined in ESSAY.md, the **emergent-pattern-detection** function must perform exactly 3 tasks to fulfill its purpose of detecting compounding risk patterns and mitigating safety patterns in software library dependencies.

---

## Task 1: Compounding Pattern Detection (Risk Amplification)

**Purpose:** Identify the presence and strength of dangerous emergent patterns that arise from the interaction of multiple risk dimensions, where the combined risk exceeds the sum of individual components.

**What this task must evaluate:**

This task must detect four specific compounding patterns, each representing a qualitatively different kind of emergent risk:

1. **The Trap Pattern (Inescapable Dependency)**
   - Simultaneous presence of: single maintainer + no viable alternatives + proprietary format/deep coupling
   - Evaluates whether all escape routes are simultaneously closed
   - Sentiment: Alarm - this is the most catastrophic pattern, representing effective irreversibility
   - Must distinguish between partial patterns (2/3 components) and complete patterns (3/3)

2. **The Legal Binding Pattern (Irreconcilable Legal Constraint)**
   - Simultaneous presence of: copyleft license + deep integration required + no alternatives
   - **Critical:** This pattern is entirely context-dependent - only triggers in proprietary projects
   - Must incorporate the project context (licensing, business model) into evaluation
   - Sentiment: Prohibition - represents present impossibility, not future risk
   - The same library may be safe in open-source context but disqualifying in proprietary context

3. **The Decay Pattern (Multi-Directional Foundation Collapse)**
   - Simultaneous presence of: EOL platform + no maintenance + breaking APIs
   - Must identify when decay is occurring on multiple fronts simultaneously
   - Must assess trajectory: is the situation getting worse with no intervention?
   - Sentiment: Urgency mixed with inevitability - a slow-motion disaster
   - Must distinguish between managed decay (see Task 2) and unattended accelerating decay

4. **The Worldview Pattern (Vendor Ecosystem Absorption)**
   - Simultaneous presence of: vendor coupling + idiosyncratic API + deep integration
   - Must assess conceptual coupling depth, not just API surface area
   - Evaluates whether the library imposes its own taxonomy, workflow assumptions, data model
   - Sentiment: Gradual concern - the most subtle pattern, representing transformation rather than constraint
   - Migration cost is measured in architectural reconception, not lines of code

**Key evaluation principles:**

- **Pattern completeness:** Assess whether all components of a pattern are present simultaneously
- **Interaction detection:** Identify when components interact to produce emergent risk beyond their sum
- **Partial pattern sensitivity:** Recognize when 2/3 components are present (concerning but not catastrophic)
- **Context integration:** Weave project context into every pattern evaluation (especially Legal Binding)
- **Override logic:** These patterns should drive scores toward zero when detected, overriding dimensional excellence
- **Asymmetry principle:** Compounding patterns represent worst-case scenarios that matter more than average-case performance

**Input signals to extract from library descriptions:**

- Maintainer structure (single vs. distributed, bus factor indicators)
- Alternative availability (mentions of competitors, uniqueness claims, "nothing else like it")
- License type (copyleft vs. permissive, specific license names)
- Format standardization (proprietary formats, vendor-specific protocols, custom data structures)
- Integration depth requirements (architectural diagrams, integration complexity descriptions)
- Platform dependencies (target platform, EOL timelines, platform lifecycle stage)
- Maintenance activity (commit frequency, issue response time, abandonment signals)
- API stability (breaking changes, SemVer violations, stability commitments)
- Vendor association (corporate backing, vendor-specific terminology, ecosystem lock-in)
- API design philosophy (standard interfaces vs. idiosyncratic patterns)

**Output:** For each library, a compounding pattern risk score representing the strength and number of detected patterns, with complete patterns (especially Trap and Legal Binding) producing near-disqualifying scores.

---

## Task 2: Mitigating Pattern Detection (Safety Amplification)

**Purpose:** Identify the presence and strength of reassuring emergent patterns that arise from the positive interaction of multiple safety dimensions, producing emergent safety that exceeds the sum of individual components.

**What this task must evaluate:**

This task must detect three specific mitigating patterns, each representing a qualitatively different kind of emergent safety:

1. **The Exit Path Pattern (Maximum Optionality)**
   - Simultaneous presence of: permissive license + standard interfaces + alternatives exist
   - All escape routes are simultaneously open
   - Sentiment: Confidence and freedom - the choice is reversible regardless of outcomes
   - Inverse of the Trap Pattern: where Trap closes doors, Exit Path opens them all
   - Value proposition: security through optionality, not quality guarantee
   - Must recognize when all three conditions are satisfied simultaneously

2. **The Trustworthy Pattern (Reliable and Continuous)**
   - Simultaneous presence of: strong supply chain + active maintenance + SemVer discipline
   - Creates trustworthiness: reasonable expectation of correct, secure, predictable operation
   - Sentiment: Quiet confidence - calm assurance from a dependency you don't worry about
   - Must distinguish between merely active (high commit frequency, chaotic releases) and genuinely trustworthy (active, secure, predictable)
   - Evaluates professional consistency over time, not just current state

3. **The Managed Risk Pattern (Risk Under Active Management)**
   - Simultaneous presence of: EOL platform + active migration work + clear timeline
   - Risk is present but being actively and competently managed
   - Sentiment: Cautious optimism - acknowledges real risk while recognizing competent response
   - Must assess credibility of management: realistic timeline? actual work being done? or vaporware?
   - Same risk factor (EOL platform) participates in both Decay Pattern (bad) and Managed Risk Pattern (acceptable)
   - Shows that risk + response can neutralize each other

**Key evaluation principles:**

- **Pattern completeness:** All components must be present for the full mitigating effect
- **Interaction amplification:** Recognize when components combine to produce safety exceeding their sum
- **Credibility assessment:** Especially for Managed Risk - distinguish real plans from vaporware
- **Context sensitivity:** Exit Path is more valuable for long-term projects; Managed Risk is more valuable when timeline sensitivity is low
- **Positive override:** These patterns can compensate for mediocre dimensional scores
- **Asymmetry awareness:** Mitigating patterns matter, but cannot fully override compounding patterns (downside > upside)

**Input signals to extract from library descriptions:**

- License permissiveness (MIT, Apache, BSD vs. GPL, AGPL)
- Interface standardization (implements industry standards, protocol compliance, interoperability)
- Alternative ecosystem (mentions of similar libraries, competitive landscape acknowledgment)
- Supply chain security (signed releases, verification mechanisms, provenance tracking)
- Maintenance consistency (regular releases, issue closure rates, project health indicators)
- Versioning discipline (SemVer compliance, changelog quality, deprecation policies)
- Migration planning (documented migration paths, upgrade guides, EOL transition roadmaps)
- Timeline transparency (published schedules, milestone tracking, progress visibility)
- Risk acknowledgment (openly discussed limitations, transparent about challenges)

**Output:** For each library, a mitigating pattern safety score representing the strength and number of detected patterns, with complete patterns (especially Exit Path and Trustworthy) producing positive score adjustments.

---

## Task 3: Pattern Integration and Comparative Ranking

**Purpose:** Synthesize the compounding pattern risk scores and mitigating pattern safety scores into a final probability distribution that ranks libraries comparatively while respecting pattern override logic and risk asymmetry principles.

**What this task must evaluate:**

This task must integrate the outputs from Tasks 1 and 2 to produce final scores that:

1. **Apply pattern override logic:**
   - Libraries exhibiting strong compounding patterns (especially Trap or Legal Binding) receive very low scores regardless of dimensional excellence or mitigating patterns
   - Libraries exhibiting strong mitigating patterns receive moderately elevated scores even with mediocre dimensional qualities
   - When both compounding and mitigating patterns are present, compounding patterns dominate (asymmetry principle)

2. **Respect risk asymmetry:**
   - Worst-case scenarios (compounding patterns) matter more than average-case or best-case scenarios
   - A library excellent 95% of the time but catastrophic 5% of the time is more dangerous than a merely adequate library
   - Near-zero scores are appropriate for libraries with complete Trap or Legal Binding patterns

3. **Incorporate partial pattern sensitivity:**
   - Libraries showing 2/3 components of a compounding pattern receive elevated concern but not full pattern override
   - Partial patterns increase vulnerability: a single future change could complete the pattern
   - Trajectory matters: is the library moving toward or away from pattern completion?

4. **Calibrate confidence based on evidence:**
   - When library descriptions provide limited information, reflect genuine uncertainty rather than fabricating certainty
   - Multi-modal inputs (text, images, audio, video) may provide different signals
   - Evidence quality should influence scoring confidence

5. **Produce comparative distribution:**
   - Scores must sum to approximately 1.0 (probability distribution)
   - Even if all candidates have issues, distribute scores to indicate relative safety
   - Even if all candidates are safe, distribute scores to indicate strongest mitigating patterns
   - The distribution forces ranking: which libraries have better pattern profiles?

6. **Consider context holistically:**
   - Project licensing affects Legal Binding Pattern detection
   - Timeline sensitivity affects importance of Decay vs. Managed Risk patterns
   - Risk tolerance affects threshold for pattern override
   - Existing ecosystem constraints affect Worldview Pattern severity

**Key integration principles:**

- **Nonlinear synthesis:** Do not average Task 1 and Task 2 scores linearly
- **Pattern dominance hierarchy:** Trap Pattern > Legal Binding Pattern > Decay Pattern > Worldview Pattern in override strength
- **Mitigating ceiling:** Mitigating patterns cannot fully neutralize strong compounding patterns
- **Relative assessment:** A library's score depends not just on its own patterns but on comparison to alternatives
- **Evidence-weighted confidence:** Stronger evidence produces more confident scoring; weak evidence produces more uncertain/neutral scoring

**Critical edge cases to handle:**

- All candidates exhibit some compounding patterns → rank by severity and number
- All candidates are relatively safe → rank by mitigating pattern strength
- One candidate has Trap Pattern, others are mediocre → Trap candidate gets near-zero score
- Library has Exit Path AND Worldview patterns → Worldview (risk) dominates Exit Path (safety)
- Insufficient evidence for pattern detection → assign moderate/neutral scores reflecting uncertainty
- Context makes Legal Binding Pattern irrelevant → do not penalize copyleft licenses inappropriately

**Output:** A probability distribution (array of scores summing to ~1.0) where each library's score represents its relative pattern-based risk profile compared to the other candidates, with:
- Higher scores = fewer/weaker compounding patterns + stronger mitigating patterns
- Lower scores = more/stronger compounding patterns + weaker/absent mitigating patterns  
- Near-zero scores = catastrophic compounding patterns (Trap or Legal Binding) that are near-disqualifying
