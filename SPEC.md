A vector.function that identifies compounding risk patterns (risk amplification) and mitigating patterns (risk reduction) in candidate libraries.

Inputs:
- items: Array of candidate libraries (text, image, audio, video, or composite)
- context: Project context description

Output: Probability distribution (scores summing to ~1.0) representing each library's pattern-based risk adjustment. Higher scores indicate fewer/weaker compounding patterns and/or stronger mitigating patterns.

Compounding patterns to detect (risk amplification):
1. Trap Pattern: Single maintainer + no viable alternatives + proprietary format/deep coupling. Inescapable dependency. Should drive score toward zero.
2. Legal Binding Pattern: Copyleft license + deep integration required + no alternatives, for proprietary projects. Irreconcilable legal constraint. Disqualifying for proprietary contexts.
3. Decay Pattern: EOL platform + no maintenance + breaking APIs. Multi-directional foundation decay.
4. Worldview Pattern: Vendor coupling + idiosyncratic API + deep integration. Adopting vendor worldview, not just a library.

Mitigating patterns to detect (risk reduction):
1. Exit Path Pattern: Permissive license + standard interfaces + alternatives exist. Maximum optionality.
2. Trustworthy Pattern: Strong supply chain + active maintenance + SemVer discipline. Reliable and continuous.
3. Managed Risk Pattern: EOL platform + active migration work + clear timeline. Risk being actively managed.

Output scores reflect whether libraries exhibit dangerous compounding patterns vs. safe mitigating patterns, with patterns overriding isolated dimensional scores.