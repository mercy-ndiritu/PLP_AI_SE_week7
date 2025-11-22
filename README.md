### Q1: Algorithmic Bias Definition & Examples
Algorithmic bias refers to systematic and repeatable errors in AI systems that create unfair outcomes, often disadvantaging certain groups based on protected characteristics like race, gender, age, or socioeconomic status.
Two Examples:

Healthcare Risk Prediction Bias: An algorithm used by hospitals to identify patients needing extra medical care systematically underestimated the health needs of Black patients. The bias emerged because the algorithm used healthcare costs as a proxy for health needs, but Black patients historically had less access to healthcare and thus lower costs, despite having greater health needs.
Credit Scoring Bias: Machine learning models used for loan approvals have shown bias against applicants from certain zip codes or with non-traditional credit histories, disproportionately affecting minority communities and immigrants who may lack extensive credit records despite being creditworthy.

### Q2: Transparency vs. Explainability
Transparency refers to openness about an AI system's existence, purpose, data sources, and general methodology. It answers questions like: "What is this system doing?" "Who built it?" "What data does it use?"
Explainability refers to the ability to understand and articulate how a specific AI decision was made. It answers: "Why did the system make this particular decision?" "Which factors influenced this outcome?"
Why Both Matter:

Transparency builds trust and enables accountability by allowing stakeholders to understand the system's context and limitations
Explainability enables debugging, ensures fairness in individual cases, and provides recourse for people affected by AI decisions
Together, they enable meaningful human oversight and regulatory compliance

### Q3: GDPR Impact on AI Development
The GDPR impacts AI development in the EU through several key requirements:

Right to Explanation: Individuals have the right to meaningful information about the logic involved in automated decision-making that significantly affects them
Data Minimization: AI systems must collect only necessary data, limiting training datasets
Purpose Limitation: Data collected for one purpose cannot freely be repurposed for AI training
Consent Requirements: Explicit consent needed for processing personal data, affecting data collection practices
Privacy by Design: AI systems must incorporate data protection from the design phase

These requirements encourage developers to build more interpretable models, maintain detailed documentation, implement data governance frameworks, and conduct Data Protection Impact Assessments (DPIAs) before deployment.
Ethical Principles Matching

A Justice → 4. Fair distribution of AI benefits and risks
B Non-maleficence → 1. Ensuring AI does not harm individuals or society
C Autonomy → 2. Respecting users' right to control their data and decisions
D Sustainability → 3. Designing AI to be environmentally friendly

### Part 2: Case Study Analysis 
Case 1: Biased Hiring Tool (Amazon)
1. Source of Bias Identification
The bias originated from multiple sources:

Historical Training Data: The model was trained on resumes submitted over a 10-year period, predominantly from male candidates, reflecting the tech industry's gender imbalance
Proxy Features: The algorithm learned to penalize patterns associated with women, such as the word "women's" (e.g., "women's chess club captain") and graduates from all-women's colleges
Feedback Loop: The system reinforced existing hiring patterns rather than correcting historical inequities

2. Three Fixes to Improve Fairness
Fix 1: Balanced Training Data

Implement stratified sampling to ensure equal representation of successful candidates across genders
Use synthetic data generation techniques to augment underrepresented groups
Include diverse examples of success across different career paths and backgrounds

Fix 2: Adversarial Debiasing

Implement adversarial training where a secondary model attempts to predict protected attributes (gender) from the main model's predictions
The main model is penalized when the adversary succeeds, forcing it to learn gender-neutral patterns
Remove explicitly gendered terms and use techniques like word embedding debiasing

Fix 3: Human-in-the-Loop Validation

Implement a hybrid system where AI creates a diverse shortlist, but humans make final decisions
Regular audits by diverse hiring panels to catch proxy discrimination
Establish clear override protocols when AI recommendations seem problematic

3. Fairness Evaluation Metrics

Demographic Parity: Ensure selection rates are similar across genders (within 20% threshold)
Equal Opportunity: Measure true positive rates across groups—qualified candidates should be identified at equal rates regardless of gender
Calibration: Ensure confidence scores mean the same thing across groups—a 0.8 score should indicate 80% success probability for all genders


### Case 2: Facial Recognition in Policing
1. Ethical Risks
Primary Risks:

Wrongful Arrests & Criminal Justice Impact: Higher false positive rates for minorities can lead to wrongful detention, legal costs, trauma, and criminal records
Privacy Violations: Mass surveillance capabilities enable tracking individuals without consent or warrants, chilling free assembly and speech
Amplification of Systemic Bias: Deploying biased technology in already-biased systems compounds historical injustices in policing
Erosion of Presumption of Innocence: Algorithmic "suspicion" may be treated as more objective than it actually is
Lack of Recourse: Individuals may not know they've been flagged or have means to challenge incorrect identifications

2. Responsible Deployment Policies
Policy Recommendations:

Accuracy Thresholds: Ban deployment until systems demonstrate <1% false positive rates across all demographic groups with statistical significance
Use Limitations:

Restrict to serious crimes only (violent felonies)
Prohibit real-time surveillance; limit to post-incident investigations
Require human verification before any law enforcement action


Transparency & Accountability:

Public registry of all facial recognition deployments
Mandatory notification to individuals when their image is matched
Independent audits every 6 months with public reporting


Data Governance:

Strict limits on database sources (no social media scraping)
Automatic deletion of non-matches within 30 days
Consent requirements for database inclusion


Legal Safeguards:

Judicial warrant required for facial recognition searches
Explicit bans on use for immigration enforcement, protest monitoring, or school surveillance
Clear liability framework for false matches




# COMPAS Recidivism Algorithm: Fairness Audit Report

## Executive Summary

This audit analyzed the COMPAS (Correctional Offender Management Profiling for Alternative Sanctions) recidivism prediction algorithm using ProPublica's dataset of 7,214 criminal defendants from Broward County, Florida. The analysis reveals significant racial bias in algorithmic predictions.

## Key Findings

### 1. Disparate Error Rates
The algorithm exhibits systematically different error patterns across racial groups:

- **False Positive Rate**: African-American defendants are incorrectly labeled as high risk at nearly twice the rate of Caucasian defendants (44.9% vs 23.5%). This represents a 1.91x disparity ratio.

- **False Negative Rate**: Caucasian defendants are incorrectly labeled as low risk at higher rates than African-American defendants (47.7% vs 28.0%), a 0.59x ratio.

### 2. Predictive Accuracy Disparity
The algorithm's Positive Predictive Value (PPV) differs significantly: 63.2% for African-Americans versus 65.9% for Caucasians. This indicates the "high risk" label is less reliable when applied to African-American defendants.

### 3. Statistical Significance
Chi-square testing confirms that the difference in risk score distribution across racial groups is statistically significant (p < 0.001), ruling out random chance as an explanation.

## Ethical Implications

These biases have serious real-world consequences:
- Higher false positive rates for African-Americans may lead to unjust pretrial detention, harsher sentencing, and missed opportunities
- The disparities perpetuate systemic racism in the criminal justice system
- Defendants lack transparency into how scores are calculated, preventing meaningful contestation

## Remediation Steps

1. **Immediate**: Suspend use of COMPAS for consequential decisions until bias is corrected
2. **Short-term**: Implement fairness constraints ensuring equal error rates across protected groups
3. **Long-term**: 
   - Retrain models using balanced, representative data
   - Apply adversarial debiasing techniques
   - Establish independent auditing requirements every 6 months
   - Implement human-in-the-loop review for all high-risk classifications
   - Provide defendants with explanation rights and appeal mechanisms

The COMPAS algorithm, in its current form, violates principles of algorithmic fairness and should not be used for high-stakes criminal justice decisions.