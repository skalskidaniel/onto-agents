# Results

## agents-full-desc-haiku (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.037 | 0.000 | 0.032 | 0.030 | 0.000 | 0.900 | 0.000 | 1 | 55 | 49 | 30 | 1,408,583 |
| Polifonia | 0.137 | – | 0.041 | – | 0.000 | 0.300 | – | 1 | 45 | 46 | 16 | 752,259 |

## agents-full-haiku (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.038 | 0.000 | 0.035 | 0.061 | 0.000 | 0.967 | 0.000 | 1 | 50 | 47 | 24 | 1,311,743 |
| Odeuropa | 0.000 | 0.000 | 0.000 | 0.000 | – | 1.000 | 0.000 | 1 | 51 | 32 | 18 | 1,055,839 |
| Polifonia | 0.128 | – | 0.030 | – | 0.000 | 0.633 | – | 1 | 47 | 39 | 19 | 1,056,719 |
| swo | 0.002 | 0.182 | 0.122 | 0.176 | – | 0.967 | 0.071 | 1 | 34 | 42 | 12 | 720,447 |

## baseline-ontogenia-desc-haiku (`ontogenia`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.062 | 0.167 | 0.056 | 0.030 | 0.500 | 0.967 | 0.000 | 1 | 105 | 90 | 30 | 2,834,582 |
| Polifonia | 0.154 | – | 0.077 | – | 0.083 | 0.567 | – | 1 | 80 | 117 | 30 | 2,574,064 |

## baseline-ontogenia-haiku (`ontogenia`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| DOREMUS | 0.052 | 0.167 | 0.055 | 0.121 | 0.500 | 1.000 | 0.000 | 1 | 90 | 97 | 30 | 2,918,996 |
| Odeuropa | 0.000 | 0.000 | 0.000 | 0.000 | – | 0.967 | 0.000 | 1 | 47 | 97 | 30 | 2,403,773 |
| Polifonia | 0.127 | – | 0.085 | – | 0.000 | 0.633 | – | 1 | 82 | 146 | 30 | 2,665,531 |
| swo | 0.006 | 0.227 | 0.140 | 0.176 | 0.000 | 0.800 | 0.143 | 1 | 53 | 101 | 30 | 2,156,262 |

## dry-run (`agents-group`)

| Ontology | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| SILKNOW | – | – | – | – | – | 1.000 | – | 1 | 113 | 41 | 46 | 59,494 |
| awo | 0.255 | 0.833 | 0.235 | 1.000 | – | 1.000 | 1.000 | 1 | 17 | 12 | 6 | 4,976 |
| stuff | 0.103 | 0.556 | 0.044 | 0.000 | – | 1.000 | 0.667 | 1 | 19 | 8 | 6 | 4,692 |

## Macro averages

| Experiment | Class F1 | Class R (CQ-rel.) | Prop. F1 | Prop. R (CQ-rel.) | SubClass agr. | CQ coverage | Gold SPARQL | Consistent | #Cls | #Props | Calls | Tokens |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| agents-full-desc-haiku | 0.087 | 0.000 | 0.036 | 0.030 | 0.000 | 0.600 | 0.000 | 1.000 | 50 | 48 | 23 | 1,080,421 |
| agents-full-haiku | 0.042 | 0.061 | 0.047 | 0.079 | 0.000 | 0.892 | 0.024 | 1.000 | 46 | 40 | 18 | 1,036,187 |
| baseline-ontogenia-desc-haiku | 0.108 | 0.167 | 0.066 | 0.030 | 0.292 | 0.767 | 0.000 | 1.000 | 92 | 104 | 30 | 2,704,323 |
| baseline-ontogenia-haiku | 0.046 | 0.131 | 0.070 | 0.099 | 0.167 | 0.850 | 0.048 | 1.000 | 68 | 110 | 30 | 2,536,140 |
| dry-run | 0.179 | 0.694 | 0.140 | 0.500 | – | 1.000 | 0.833 | 1.000 | 50 | 20 | 19 | 23,054 |

Macro averages are over ontologies where the metric applies (reference metrics skip SILKNOW).
