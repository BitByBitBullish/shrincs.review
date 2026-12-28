---
id: FND-192361
reason_code: wrong-assumption
authors: [299872886]
created: "2026-12-28"
note: "Reviewers REV-034061, REV-034070 and REV-034396 are right that FND-192361 is invalid. Its claim of no differential Item test at 520, 521 and 6000 under 0xc2 is false: pinned src/test/large_stack_item_tests.cpp L25-26 VerifyScript 0xc2 shared items vs EvalScript vectors compare the two; Spend L57-68, Reference L70-80, Compare L96-116; repeated_hashes sizes 1/520/521/6000 L125, truth_values 0/1/520/521/6000 L144, random_scripts incl. 520/521/6000 L173. Two valid reviews missed this file. Reviews: https://github.com/shrincsnet/shrincs.review/blob/main/findings/FND-192361/reviews/REV-034061.md https://github.com/shrincsnet/shrincs.review/blob/main/findings/FND-192361/reviews/REV-034070.md https://github.com/shrincsnet/shrincs.review/blob/main/findings/FND-192361/reviews/REV-034396.md"
---

FND-192361 is withdrawn (wrong-assumption). Reviewers REV-034061, REV-034070 and REV-034396 are right: the claimed absence of a differential Item test at 520, 521 and 6000 under 0xc2 is false. Pinned src/test/large_stack_item_tests.cpp L25-26 VerifyScript 0xc2 shared items vs EvalScript vectors "compare the two"; Spend L57-68, Reference L70-80, Compare L96-116; repeated_hashes sizes 1/520/521/6000 L125, truth_values 0/1/520/521/6000 L144, random_scripts incl. 520/521/6000 L173. Two valid reviews missed this file.
