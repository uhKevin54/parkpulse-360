# SmartScore decision model

PSS = 0.30A + 0.25D + 0.20C + 0.15R + 0.10W. All inputs are 0-100. A is predicted probability of availability in percent; D = max(0, 100 - 5 x walking minutes); C = max(0, 100 - 4 x total dollars); R is historical reservation fulfillment percent; W is 100 for suitable weather conditions and 20 for uncovered parking in rain.

Exclude closed garages, stale feeds, zero inventory and unverified accessibility when required. Rank remaining garages by descending score, then by lower price and ID. Missing essential inputs prevent ranking. The prototype uses synthetic input data and no prediction service.

Example: A=90, D=80, C=75, R=95, W=100 produces 86.25. The weights are hypotheses; test sensitivity by shifting 10 percentage points from distance to cost and comparing rank changes.