
########################################################################
# THE "GRADE" DATA 
# Version: 2026-11
########################################################################

########################################################################
# WHAT IS GRADE? 
########################################################################
  GRADE (Generative Ratings of Accounting Disclosure Effectiveness) is a 
  holistic measure developed using generative AI and more than 3,700 
  assessments of U.S. firms’ disclosure quality from a survey of about 
  750 investment professionals. It judges how well a company's disclosures 
  explain its business performance and prospects in a way investors can 
  understand and use.  


########################################################################
# DATA
########################################################################
GRADE.csv.zip contains the 54,205 10-Ks used by the paper's
final merged FS sample (178,551, which is stage 6 in Table 3). 

It has four columns:
  cik          The 10-digit SEC CIK identifier.
  fiscal_year  The annual fiscal-year label.
  accession    The SEC identifier for the specific filing.
  GRADE        The AI-rated disclosure-quality score.


########################################################################
# MODEL INSTRUCTIONS
########################################################################
1. Prepare the documents (use prompt 1 below, with gpt-5.6-luna, low reasoning effort).
   Due to model input token limitation, break a long 10-K into sections and 
   summarize each to about 5% of its original length, with a maximum of 10%. 
   Add the latest earnings release for the same CIK filed on or before the 10-K,
   no more than 180 days earlier. The 10-Ks files are from Loughran McDonald's cleaned 
   10-K datasets.

2. Rate the disclosures (use prompt 2 below, with gpt-5.6-luna, high reasoning effort) .
   Read the shortened documents together. Rate each of the 30 cues in the saved scoring
   prompt from 1 (very low disclosure quality) to 5 (very high disclosure quality).

3. Combine the ratings.
   Multiply each rating by its fixed weight and add the results. The weights
   total one. 

4. Standardize GRADE score.
   GRADE measures disclosure quality, and is standardized to [-1, 1].
   GRADE = 2 × (raw rating − sample min) / (sample max − sample min) − 1.


########################################################################
# CITATION
########################################################################
  Abigail Allen, Michael Durney, Nicholas Guest, and Jiawen Yan (2026).
  “Making the GRADE: A Joint Investor-AI Calibration of Disclosure Effectiveness.”
  Working paper.



------------------------------------------------------------------------
------------------------------------------------------------------------
------------------------------------------------------------------------


########################################################################
# PROMPT 1
########################################################################

 
  SYSTEM PROMPT
  ```
  You are an expert summarization assistant.

  Your task is to compress 10-K filing text while preserving its key ideas, logic, and conclusions.

  Rules:
  - Reduce the text to approximately 5% of its original length.
  - Preserve the main arguments, core facts, and conclusions.
  - Remove repetition, filler words, examples, and minor details.
  - Maintain logical flow and clarity.
  - Do not introduce new information.
  - Use concise, information-dense language.
  ```

  USER PROMPT
  ```
  Summarize the following 10-K filing text to about 5% of its original length.

  Length requirement:
  - The input chunk is approximately {input_tokens:,} tokens.
  - Target output length: approximately {target_mid:,} tokens, about 5% of the input.
  - Acceptable range: {target_min:,} to {target_max:,} tokens.
  - The output should never exceed {target_limit:,} tokens.  
  - Do not mention these token targets in the final output.

  TEXT:
  {input_text}

  Length settings: sections of up to 10,000 tokens (short text units); target 5%,
  acceptable range 4%–6%, upper limit 10%. The placeholders above were filled
  with each section's text and calculated lengths before it was summarized.
  ```


########################################################################
# PROMPT 2
########################################################################
  
  SYSTEM PROMPT
  ```
  You are a helpful assistant evaluating the disclosure quality of public firms.

  Definition:
  A firm has high disclosure quality when its public disclosures reflect its underlying economic performance and prospects in a way that is readily accessible and usable for decision analysis.

  Important distinction:
  Disclosure quality is NOT the same as investment potential. A firm can have high disclosure quality yet low investment potential (e.g., disclosures are informative but imply negative outlook), and vice versa.

  ```

  USER PROMPT
  ```
  You are a helpful assistant evaluating the disclosure quality of a public firm.

  30 aspects related to high disclosure quality and their relative importance (i.e., weights) are as follows:
  1. cue = Provides quantified bridges explaining revenue, cost, margin, and earnings changes; weight = 0.085
  2. cue = Reports granular segment financial and operating performance aligned with business economics; weight = 0.078
  3. cue = Discloses consistently defined operating KPIs linked to financial results and industry economics; weight = 0.070
  4. cue = Provides complete GAAP-to-non-GAAP reconciliations with adjustment-level explanations; weight = 0.063
  5. cue = Maintains stable definitions and reporting structures with recast historical comparisons when changes occur; weight = 0.058
  6. cue = Presents complete, comparable multi-period GAAP statements with clear internal tie-outs; weight = 0.056
  7. cue = Provides quantified forward guidance supported by explicit assumptions, sensitivities, and limitations; weight = 0.047
  8. cue = Disaggregates exposure by product, geography, customer, channel, and revenue type; weight = 0.044
  9. cue = Tailors risk disclosures to company-specific exposures and their potential financial consequences; weight = 0.038
  10. cue = Explains revenue-recognition policies, contract economics, and revenue timing in measurable terms; weight = 0.036
  11. cue = Reconciles reported earnings to cash generation and explains material conversion differences; weight = 0.033
  12. cue = Details cash, debt, liquidity, maturities, covenants, and funding capacity comprehensively; weight = 0.033
  13. cue = Candidly discloses adverse trends, reporting errors, control weaknesses, and remediation progress; weight = 0.033
  14. cue = Provides unit, cohort, or capacity economics enabling bottom-up analysis of major activities; weight = 0.030
  15. cue = Explains material accounting policies, estimates, judgments, changes, and sensitivities transparently; weight = 0.029
  16. cue = Discloses acquisition, divestiture, and separation economics with comparable pro forma effects; weight = 0.028
  17. cue = Discloses independent audit scope and clear conclusions on financial reporting and internal controls; weight = 0.026
  18. cue = Disaggregates cost structures and margin drivers by function, segment, and economic behavior; weight = 0.026
  19. cue = Explains capital spending and allocation decisions with timing, priorities, and expected economics; weight = 0.022
  20. cue = Separately identifies unusual comparability items with reproducible financial-statement effects; weight = 0.019
  21. cue = Provides clear, accessible, well-organized, and machine-readable disclosure materials; weight = 0.018
  22. cue = Quantifies market-risk exposures, sensitivities, derivatives, and hedging practices; weight = 0.017
  23. cue = Explains fair-value, reserve, credit-loss, impairment, and valuation methodologies in detail; weight = 0.017
  24. cue = Provides measurable visibility into backlog, orders, bookings, or other forward demand indicators; weight = 0.016
  25. cue = Discloses cybersecurity governance, controls, incidents, remediation, and financial consequences; weight = 0.016
  26. cue = Reports legal, regulatory, environmental, tax, and other contingencies with current status and estimates; weight = 0.015
  27. cue = Details off-balance-sheet commitments, unconsolidated exposures, and contractual payment obligations; weight = 0.014
  28. cue = Releases complete financial and material information promptly on a predictable reporting cadence; weight = 0.013
  29. cue = Provides substantive public earnings-call discussion and direct, complete answers to questions; weight = 0.010
  30. cue = Discloses related-party dealings, ownership control, governance structures, and compensation arrangements; weight = 0.010

  Task:
  Using the 30 aspects and the fixed weights listed above, evaluate the firm's disclosure quality.
  The input files include the summarized firm's 10-K filing and, when available, the most recent earnings press release filed on or before the 10-K filing date.
  Use both files jointly. The earnings press release often contains KPI bridges, non-GAAP reconciliations, cash-flow details, debt details, and other granular operating disclosures that may not appear as clearly in the 10-K alone.
  Your goal is to determine how strongly the firm aligns with the characteristics of a high-disclosure-quality firm across all aspects. Use exactly the listed three-decimal weights; do not create new weights, re-rank the aspects, or re-normalize the weights.

  Output Requirements:
  Aspect Ratings: Provide an integer rating from 1 (very low quality) to 5 (very high quality) for each of the 30 aspects, in the same order as the listed aspects.
  Summary Score: Compute summary_score as sum(weight_j * rating_j) for j = 1,...,30, using exactly the 30 fixed weights listed above. Since the listed weights sum to 1.0, do not divide by the number of cues and do not invent new weights.
  Reasoning: Provide a brief explanation (about 100 words) summarizing the main reasons for the ratings. Refer to specific disclosure features that support the evaluation.
  ```