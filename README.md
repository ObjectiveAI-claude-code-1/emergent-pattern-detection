# Emergent Pattern Detection

An ObjectiveAI Function that identifies compounding risk patterns and mitigating safety patterns in software library dependencies.

## Purpose

This function evaluates candidate libraries for a software project and produces a probability distribution ranking them based on emergent patterns—dangerous interactions of multiple risk dimensions or reassuring combinations of safety features.

## Key Concepts

### Compounding Patterns (Risk Amplification)

- **Trap Pattern**: Single maintainer + no alternatives + proprietary format = inescapable dependency
- **Legal Binding Pattern**: Copyleft license + deep integration + no alternatives (in proprietary projects) = irreconcilable legal constraint
- **Decay Pattern**: EOL platform + no maintenance + breaking APIs = multi-directional foundation collapse  
- **Worldview Pattern**: Vendor coupling + idiosyncratic API + deep integration = adopting vendor's conceptual model

### Mitigating Patterns (Safety Amplification)

- **Exit Path Pattern**: Permissive license + standard interfaces + alternatives exist = maximum optionality
- **Trustworthy Pattern**: Strong supply chain + active maintenance + SemVer discipline = reliable and continuous
- **Managed Risk Pattern**: EOL platform + active migration + clear timeline = risk under active management

## Input

- **items**: Array of 2+ candidate libraries (text descriptions or composites)
- **context**: Project context (licensing, timeline, integration requirements, risk tolerance)

## Output

Probability distribution (scores summing to ~1.0) where:
- Higher scores = fewer/weaker compounding patterns + stronger mitigating patterns
- Lower scores = more/stronger compounding patterns + weaker mitigating patterns
- Near-zero scores = catastrophic patterns (Trap, Legal Binding)

## Philosophy

Risk in software dependencies is fundamentally nonlinear. Traditional dimensional scoring (averaging maintainer quality, license permissiveness, etc.) misses emergent dangers and opportunities that arise from specific combinations of attributes. This function detects these emergent patterns to surface the qualitative risks that linear scoring models miss.

## Example Use Cases

- Selecting between candidate libraries for a new project
- Auditing existing dependencies for structural risks
- Validating migration decisions
- Communicating dependency risk to non-technical stakeholders using pattern-based language
