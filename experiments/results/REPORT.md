# Results

## ablation-llm-planner-haiku-full (`agents-llm`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.055 | 0.000 | 0.034 | 0.061 | – | 0.983 | 0.000 | 1 | 74 | 73 | 36 | 1,808,166 |
| swo | 0.005 | 0.136 | 0.107 | 0.176 | 0.000 | 1.000 | 0.143 | 1 | 66 | 93 | 41 | 2,118,041 |

## ablation-no-critic-haiku-full (`agents-group-nocritic`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.060 | 0.333 | 0.026 | 0.030 | 0.000 | 1.000 | 0.000 | 1 | 84 | 69 | 38 | 1,999,101 |
| swo | 0.004 | 0.182 | 0.112 | 0.235 | – | 1.000 | 0.190 | 1 | 58 | 105 | 36 | 2,064,566 |

## ablation-no-regression-haiku-full (`agents-group-noregr`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.055 | 0.167 | 0.016 | 0.000 | 0.000 | 0.966 | 0.000 | 1 | 76 | 72 | 31 | 1,685,093 |
| swo | 0.004 | 0.182 | 0.112 | 0.235 | – | 1.000 | 0.190 | 1 | 58 | 105 | 36 | 2,064,566 |

## ablation-no-repair-haiku-full (`agents-group-rep0`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.068 | 0.333 | 0.031 | 0.091 | 0.000 | 0.983 | 0.000 | 1 | 78 | 78 | 35 | 1,927,012 |
| swo | 0.004 | 0.182 | 0.112 | 0.235 | – | 1.000 | 0.190 | 1 | 58 | 105 | 36 | 2,064,566 |

## ablation-no-translator-haiku-full (`agents-group-notrans`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.055 | 0.167 | 0.031 | 0.061 | 0.000 | 1.000 | 0.000 | 1 | 74 | 75 | 14 | 845,898 |
| swo | 0.004 | 0.182 | 0.112 | 0.235 | – | 1.000 | 0.190 | 1 | 58 | 105 | 18 | 1,140,410 |

## agents-full (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| Odeuropa | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| Polifonia | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| awo | 0.383 | 1.000 | 0.364 | 1.000 | 0.800 | 1.000 | 1.000 | 1 | 17 | 17 | 6 | 266,969 |
| stuff | 0.303 | 0.889 | 0.043 | 0.333 | 1.000 | 1.000 | 0.889 | 1 | 21 | 9 | 6 | 184,711 |
| swo | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |

## agents-full-desc-haiku-full (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.070 | 0.167 | 0.049 | 0.091 | 0.000 | 1.000 | 0.000 | 1 | 71 | 69 | 43 | 2,192,682 |

## agents-full-haiku-full (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.055 | 0.167 | 0.016 | 0.000 | 0.000 | 0.966 | 0.000 | 1 | 76 | 72 | 31 | 1,685,093 |
| swo | 0.004 | 0.182 | 0.112 | 0.235 | – | 1.000 | 0.190 | 1 | 58 | 105 | 36 | 2,064,566 |

## baseline-ontogenia (`ontogenia`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| Odeuropa | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| Polifonia | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |
| awo | 0.316 | 1.000 | 0.308 | 1.000 | 0.833 | 1.000 | 1.000 | 1 | 27 | 21 | 14 | 514,299 |
| stuff | 0.245 | 0.778 | 0.067 | 0.000 | 0.750 | 1.000 | 0.667 | 1 | 20 | 23 | 11 | 546,983 |
| swo | ERROR: LLMError: claude CLI failed after 3 attempts: You've hit your session limit · re |

## baseline-ontogenia-desc-haiku-full (`ontogenia`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.034 | 0.000 | 0.003 | 0.000 | 0.000 | 0.069 | 0.000 | 0 | 17 | 6 | 58 | 6,407,548 |

## baseline-ontogenia-haiku-full (`ontogenia`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.040 | 0.000 | 0.027 | 0.030 | 0.000 | 0.259 | 0.000 | 1 | 38 | 43 | 58 | 4,886,369 |
| swo | 0.005 | 0.182 | 0.074 | 0.000 | – | 0.557 | 0.000 | 1 | 109 | 79 | 88 | 7,714,438 |

## baseline-single-pass-haiku-full (`ontogenia-single`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.075 | 0.000 | 0.043 | 0.030 | 0.333 | 0.724 | 0.000 | 1 | 24 | 40 | 1 | 76,345 |
| swo | 0.003 | 0.136 | 0.130 | 0.176 | – | 0.977 | 0.143 | 1 | 57 | 98 | 1 | 41,686 |

## Macro averages

| Experiment | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| ablation-llm-planner-haiku-full | 0.030 | 0.068 | 0.070 | 0.119 | 0.000 | 0.991 | 0.071 | 1.000 | 70 | 83 | 38 | 1,963,104 |
| ablation-no-critic-haiku-full | 0.032 | 0.258 | 0.069 | 0.133 | 0.000 | 1.000 | 0.095 | 1.000 | 71 | 87 | 37 | 2,031,834 |
| ablation-no-regression-haiku-full | 0.030 | 0.174 | 0.064 | 0.118 | 0.000 | 0.983 | 0.095 | 1.000 | 67 | 88 | 34 | 1,874,830 |
| ablation-no-repair-haiku-full | 0.036 | 0.258 | 0.071 | 0.163 | 0.000 | 0.991 | 0.095 | 1.000 | 68 | 92 | 36 | 1,995,789 |
| ablation-no-translator-haiku-full | 0.030 | 0.174 | 0.071 | 0.148 | 0.000 | 1.000 | 0.095 | 1.000 | 66 | 90 | 16 | 993,154 |
| agents-full | 0.343 | 0.944 | 0.204 | 0.667 | 0.900 | 1.000 | 0.944 | 1.000 | 19 | 13 | 6 | 225,840 |
| agents-full-desc-haiku-full | 0.070 | 0.167 | 0.049 | 0.091 | 0.000 | 1.000 | 0.000 | 1.000 | 71 | 69 | 43 | 2,192,682 |
| agents-full-haiku-full | 0.030 | 0.174 | 0.064 | 0.118 | 0.000 | 0.983 | 0.095 | 1.000 | 67 | 88 | 34 | 1,874,830 |
| baseline-ontogenia | 0.280 | 0.889 | 0.187 | 0.500 | 0.792 | 1.000 | 0.833 | 1.000 | 24 | 22 | 12 | 530,641 |
| baseline-ontogenia-desc-haiku-full | 0.034 | 0.000 | 0.003 | 0.000 | 0.000 | 0.069 | 0.000 | 0.000 | 17 | 6 | 58 | 6,407,548 |
| baseline-ontogenia-haiku-full | 0.022 | 0.091 | 0.050 | 0.015 | 0.000 | 0.408 | 0.000 | 1.000 | 74 | 61 | 73 | 6,300,404 |
| baseline-single-pass-haiku-full | 0.039 | 0.068 | 0.086 | 0.103 | 0.333 | 0.851 | 0.071 | 1.000 | 40 | 69 | 1.000 | 59,016 |

Macro averages are over ontologies where the metric applies (reference metrics skip SILKNOW).
