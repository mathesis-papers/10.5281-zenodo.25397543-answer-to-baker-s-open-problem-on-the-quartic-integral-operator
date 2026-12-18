# Answer to Baker's open problem on the quartic integral operator

Build with Tectonic 0.17.0 using `tectonic note.tex`, or run `pdflatex -halt-on-error note.tex` twice. The bibliography is included in `note.tex`.

Theorem 1 gives the exact threshold for Baker's normalized integral operator on complex Lebesgue L²(R). [BakerQuarticThreshold.result](https://github.com/the-omega-institute/trureturing/blob/41258a4eeedca2b6507da43721c88a83ce24de5e/D5/S3/HilbertOperators/BakerQuarticThreshold.lean#L920) proves that theorem. [BakerQuarticGramNegativity.exists_negative_gram](https://github.com/the-omega-institute/trureturing/blob/41258a4eeedca2b6507da43721c88a83ce24de5e/D5/S3/HilbertOperators/BakerQuarticGramNegativity.lean#L656) establishes a strictly negative finite real Gram form for a > 1. Corollaries 2 and 3 give written proofs of injectivity and strict quadratic-form positivity for 0 < a ≤ 1, and negative eigenvalues in both parity sectors for a > 1.

Haobo Ma and Wenlin Zhang. CC BY 4.0.
