# ragbench eval report

- Corpus: 654 chunks
- Queries: 18
- Embedding model: `all-MiniLM-L6-v2`

## Comparison

| retriever | recall@5 | recall@10 | prec@5 | prec@10 | mrr | p50 (ms) | p95 (ms) |
|---|---|---|---|---|---|---|---|
| dense | 0.278 | 0.278 | 0.078 | 0.039 | 0.241 | 12.2 | 29.9 |
| sparse | 0.306 | 0.417 | 0.078 | 0.061 | 0.255 | 2.1 | 2.7 |
| hybrid | 0.278 | 0.389 | 0.078 | 0.056 | 0.243 | 15.3 | 17.3 |
| hybrid+rerank | 0.389 | 0.389 | 0.111 | 0.056 | 0.349 | 157.7 | 229.7 |

## Per-query results

### dense

| query_id | query_text | retrieved | relevant | RR | latency (ms) |
|---|---|---|---|---|---|
| q01 | The famous opening line about a wealthy single man wanting a wife | [25, 27, 113, 554, 583, 498, 274, 582, 109, 263] | [25] | 1.000 | 25061.5 |
| q02 | Mrs. Bennet excitedly tells her husband that Netherfield has been rented | [30, 26, 475, 471, 145, 34, 50, 49, 510, 441] | [25, 26] | 0.500 | 29.9 |
| q03 | Darcy passionately declares his love and admiration despite his objections | [18, 203, 433, 126, 431, 596, 594, 335, 607, 605] | [599] | 0.000 | 11.4 |
| q04 | Darcy leaves abruptly after his marriage proposal is refused | [84, 114, 126, 150, 599, 77, 234, 534, 451, 587] | [38, 39] | 0.000 | 12.8 |
| q05 | Jane says she is the happiest person in the world after getting engaged | [200, 487, 498, 136, 388, 201, 108, 336, 516, 198] | [182, 183] | 0.000 | 13.5 |
| q06 | A description of Mr. Collins as lacking good sense | [13, 413, 164, 259, 15, 416, 587, 481, 582, 472] | [413] | 0.500 | 12.1 |
| q07 | Mrs. Bennet calls her daughter a stubborn, headstrong girl | [50, 472, 30, 96, 502, 421, 475, 145, 507, 298] | [150] | 0.000 | 12.0 |
| q08 | Elizabeth is mortified into silence during Mr. Collins's proposal | [472, 499, 474, 481, 497, 494, 501, 587, 164, 500] | [167, 168] | 0.000 | 11.6 |
| q09 | Elizabeth admires the woods surrounding the Pemberley estate | [308, 309, 225, 321, 307, 306, 356, 189, 375, 190] | [308] | 1.000 | 12.5 |
| q10 | Someone praised for being able to do things quickly and efficiently | [317, 559, 13, 400, 424, 342, 262, 226, 423, 45] | [232] | 0.000 | 12.2 |
| q11 | Her painful feelings became even more acute | [355, 533, 600, 601, 136, 165, 646, 598, 393, 300] | [632, 633] | 0.000 | 12.3 |
| q12 | A discussion of how vanity and pride differ from one another | [197, 247, 196, 342, 433, 513, 1, 64, 18, 650] | [196, 197] | 1.000 | 11.4 |
| q13 | Facing a distressing choice between two bad options | [603, 391, 405, 628, 627, 601, 281, 235, 590, 164] | [474] | 0.000 | 12.7 |
| q14 | A character is remembered as the wisest and best man someone knew | [424, 317, 416, 64, 402, 13, 141, 247, 626, 193] | [246] | 0.000 | 12.2 |
| q15 | Someone reflects that they will never truly know their own temper until tested | [247, 248, 430, 277, 513, 197, 174, 533, 431, 64] | [141] | 0.000 | 12.1 |
| q16 | Darcy admits he has behaved selfishly his entire life | [433, 590, 593, 605, 126, 18, 646, 282, 432, 431] | [172, 173] | 0.000 | 12.6 |
| q17 | Soldiers from the militia are stationed near Meryton | [303, 217, 66, 211, 386, 287, 67, 210, 416, 516] | [65, 407] | 0.000 | 13.2 |
| q18 | The Bennet family estate is entailed away to a male heir | [58, 507, 254, 30, 210, 531, 390, 263, 414, 99] | [253, 254] | 0.333 | 11.5 |

### sparse

| query_id | query_text | retrieved | relevant | RR | latency (ms) |
|---|---|---|---|---|---|
| q01 | The famous opening line about a wealthy single man wanting a wife | [26, 27, 299, 25, 401, 254, 366, 417, 416, 253] | [25] | 0.250 | 3.0 |
| q02 | Mrs. Bennet excitedly tells her husband that Netherfield has been rented | [488, 34, 96, 504, 59, 116, 134, 186, 100, 49] | [25, 26] | 0.000 | 2.7 |
| q03 | Darcy passionately declares his love and admiration despite his objections | [607, 596, 474, 5, 595, 586, 632, 209, 111, 36] | [599] | 0.000 | 2.0 |
| q04 | Darcy leaves abruptly after his marriage proposal is refused | [114, 474, 594, 531, 67, 232, 59, 56, 229, 595] | [38, 39] | 0.000 | 1.7 |
| q05 | Jane says she is the happiest person in the world after getting engaged | [135, 119, 257, 562, 284, 182, 61, 183, 388, 50] | [182, 183] | 0.167 | 2.6 |
| q06 | A description of Mr. Collins as lacking good sense | [422, 14, 19, 537, 305, 596, 11, 640, 9, 13] | [413] | 0.000 | 1.8 |
| q07 | Mrs. Bennet calls her daughter a stubborn, headstrong girl | [472, 473, 150, 48, 138, 374, 375, 62, 39, 553] | [150] | 0.333 | 1.7 |
| q08 | Elizabeth is mortified into silence during Mr. Collins's proposal | [144, 164, 55, 114, 327, 20, 49, 443, 349, 561] | [167, 168] | 0.000 | 2.2 |
| q09 | Elizabeth admires the woods surrounding the Pemberley estate | [308, 321, 306, 307, 191, 322, 521, 186, 343, 225] | [308] | 1.000 | 1.7 |
| q10 | Someone praised for being able to do things quickly and efficiently | [260, 323, 91, 49, 467, 653, 576, 60, 609, 322] | [232] | 0.000 | 2.3 |
| q11 | Her painful feelings became even more acute | [333, 602, 334, 90, 91, 633, 505, 646, 104, 169] | [632, 633] | 0.167 | 1.6 |
| q12 | A discussion of how vanity and pride differ from one another | [197, 196, 247, 639, 595, 433, 90, 481, 596, 482] | [196, 197] | 1.000 | 2.3 |
| q13 | Facing a distressing choice between two bad options | [280, 279, 124, 499, 366, 365, 194, 440, 123, 1] | [474] | 0.000 | 1.4 |
| q14 | A character is remembered as the wisest and best man someone knew | [246, 540, 626, 316, 317, 46, 363, 395, 637, 248] | [246] | 1.000 | 2.5 |
| q15 | Someone reflects that they will never truly know their own temper until tested | [622, 91, 422, 247, 369, 423, 45, 163, 356, 125] | [141] | 0.000 | 2.3 |
| q16 | Darcy admits he has behaved selfishly his entire life | [330, 384, 329, 628, 581, 421, 451, 408, 116, 590] | [172, 173] | 0.000 | 2.4 |
| q17 | Soldiers from the militia are stationed near Meryton | [610, 210, 575, 360, 359, 407, 211, 225, 385, 66] | [65, 407] | 0.167 | 1.7 |
| q18 | The Bennet family estate is entailed away to a male heir | [210, 254, 531, 525, 286, 524, 260, 259, 507, 426] | [253, 254] | 0.500 | 2.1 |

### hybrid

| query_id | query_text | retrieved | relevant | RR | latency (ms) |
|---|---|---|---|---|---|
| q01 | The famous opening line about a wealthy single man wanting a wife | [27, 25, 253, 113, 413, 195, 210, 463, 530, 26] | [25] | 0.500 | 15.8 |
| q02 | Mrs. Bennet excitedly tells her husband that Netherfield has been rented | [34, 49, 475, 510, 96, 121, 26, 186, 504, 50] | [25, 26] | 0.143 | 16.1 |
| q03 | Darcy passionately declares his love and admiration despite his objections | [596, 607, 18, 335, 5, 632, 595, 112, 593, 278] | [599] | 0.000 | 14.0 |
| q04 | Darcy leaves abruptly after his marriage proposal is refused | [114, 534, 150, 84, 594, 595, 593, 149, 153, 338] | [38, 39] | 0.000 | 14.2 |
| q05 | Jane says she is the happiest person in the world after getting engaged | [388, 284, 61, 183, 119, 136, 135, 108, 71, 383] | [182, 183] | 0.250 | 16.1 |
| q06 | A description of Mr. Collins as lacking good sense | [13, 422, 582, 413, 15, 497, 12, 649, 468, 415] | [413] | 0.250 | 18.9 |
| q07 | Mrs. Bennet calls her daughter a stubborn, headstrong girl | [472, 48, 502, 473, 96, 62, 133, 30, 421, 144] | [150] | 0.000 | 14.3 |
| q08 | Elizabeth is mortified into silence during Mr. Collins's proposal | [164, 481, 123, 145, 501, 524, 499, 567, 443, 534] | [167, 168] | 0.000 | 14.3 |
| q09 | Elizabeth admires the woods surrounding the Pemberley estate | [308, 321, 306, 307, 225, 322, 343, 190, 309, 191] | [308] | 1.000 | 15.7 |
| q10 | Someone praised for being able to do things quickly and efficiently | [467, 60, 91, 259, 260, 317, 323, 559, 13, 49] | [232] | 0.000 | 15.0 |
| q11 | Her painful feelings became even more acute | [646, 601, 91, 104, 465, 169, 600, 633, 168, 376] | [632, 633] | 0.125 | 14.4 |
| q12 | A discussion of how vanity and pride differ from one another | [197, 196, 247, 433, 639, 18, 437, 173, 638, 342] | [196, 197] | 1.000 | 15.7 |
| q13 | Facing a distressing choice between two bad options | [628, 366, 405, 489, 582, 369, 235, 354, 431, 280] | [474] | 0.000 | 14.7 |
| q14 | A character is remembered as the wisest and best man someone knew | [317, 626, 248, 91, 429, 141, 330, 384, 315, 246] | [246] | 0.100 | 16.3 |
| q15 | Someone reflects that they will never truly know their own temper until tested | [247, 64, 512, 44, 430, 511, 450, 509, 173, 622] | [141] | 0.000 | 15.3 |
| q16 | Darcy admits he has behaved selfishly his entire life | [590, 605, 384, 451, 433, 432, 126, 431, 635, 606] | [172, 173] | 0.000 | 15.3 |
| q17 | Soldiers from the militia are stationed near Meryton | [210, 211, 66, 386, 303, 385, 193, 360, 214, 416] | [65, 407] | 0.000 | 15.6 |
| q18 | The Bennet family estate is entailed away to a male heir | [254, 210, 531, 507, 525, 263, 260, 414, 186, 106] | [253, 254] | 1.000 | 17.3 |

### hybrid+rerank

| query_id | query_text | retrieved | relevant | RR | latency (ms) |
|---|---|---|---|---|---|
| q01 | The famous opening line about a wealthy single man wanting a wife | [27, 463, 26, 473, 25, 191, 582, 554, 559, 253] | [25] | 0.200 | 1563.3 |
| q02 | Mrs. Bennet excitedly tells her husband that Netherfield has been rented | [26, 249, 504, 50, 510, 338, 49, 62, 530, 490] | [25, 26] | 1.000 | 142.4 |
| q03 | Darcy passionately declares his love and admiration despite his objections | [596, 607, 595, 335, 112, 18, 278, 433, 114, 632] | [599] | 0.000 | 131.6 |
| q04 | Darcy leaves abruptly after his marriage proposal is refused | [114, 149, 153, 84, 595, 155, 18, 150, 594, 534] | [38, 39] | 0.000 | 139.7 |
| q05 | Jane says she is the happiest person in the world after getting engaged | [119, 183, 71, 61, 108, 388, 415, 135, 136, 383] | [182, 183] | 0.500 | 145.0 |
| q06 | A description of Mr. Collins as lacking good sense | [413, 13, 259, 15, 649, 498, 468, 422, 582, 497] | [413] | 1.000 | 229.7 |
| q07 | Mrs. Bennet calls her daughter a stubborn, headstrong girl | [473, 472, 133, 352, 421, 62, 96, 49, 30, 479] | [150] | 0.000 | 186.6 |
| q08 | Elizabeth is mortified into silence during Mr. Collins's proposal | [481, 567, 499, 145, 491, 415, 478, 470, 498, 501] | [167, 168] | 0.000 | 157.7 |
| q09 | Elizabeth admires the woods surrounding the Pemberley estate | [308, 306, 321, 307, 309, 356, 332, 190, 341, 225] | [308] | 1.000 | 150.0 |
| q10 | Someone praised for being able to do things quickly and efficiently | [317, 323, 262, 260, 49, 467, 559, 653, 91, 60] | [232] | 0.000 | 157.5 |
| q11 | Her painful feelings became even more acute | [633, 333, 600, 91, 646, 548, 169, 601, 104, 69] | [632, 633] | 1.000 | 175.8 |
| q12 | A discussion of how vanity and pride differ from one another | [197, 196, 639, 247, 18, 90, 513, 433, 638, 6] | [196, 197] | 1.000 | 183.9 |
| q13 | Facing a distressing choice between two bad options | [124, 366, 280, 123, 499, 369, 405, 628, 279, 623] | [474] | 0.000 | 182.8 |
| q14 | A character is remembered as the wisest and best man someone knew | [315, 317, 330, 246, 435, 91, 396, 281, 626, 384] | [246] | 0.250 | 163.9 |
| q15 | Someone reflects that they will never truly know their own temper until tested | [247, 44, 509, 248, 473, 622, 512, 511, 430, 64] | [141] | 0.000 | 162.2 |
| q16 | Darcy admits he has behaved selfishly his entire life | [384, 605, 431, 635, 433, 606, 428, 451, 47, 126] | [172, 173] | 0.000 | 157.1 |
| q17 | Soldiers from the militia are stationed near Meryton | [211, 360, 386, 610, 210, 303, 416, 92, 217, 223] | [65, 407] | 0.000 | 157.1 |
| q18 | The Bennet family estate is entailed away to a male heir | [210, 260, 254, 525, 507, 414, 493, 186, 531, 401] | [253, 254] | 0.333 | 158.5 |

