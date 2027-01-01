# The Classwise Regret Spectrum of Ordinary Online List Prediction

Anonymous preprint, 1 January 2027.

[PDF](classwise_regret_spectrum_list_prediction.pdf) (8 pages).

Update, 1 January 2027: a second note, [Quantitative Bounds and Their Limits](quantitative_bounds_and_their_limits.pdf) (13 pages), is added below. The first file is unchanged.

## Abstract

At their minimum viable prediction width, different list-learning classes incur different regret rates. For ordinary online prediction on a finite alphabet, including fixed set-valued comparators, we characterize growth using the ordinary list dimension, a two-menu rank, and a contested-pattern rank. For positive finite list dimension, infinite paired depth gives square-root regret; at finite paired depth, infinite contested-pattern rank gives logarithmic regret and finite rank gives bounded regret. The upper uses a predictable reference and expected expert credit on comparator errors to pay for skipped restrictions. Two fixed ternary singleton classes with identical list and paired depths at minimum width attain the bounded and logarithmic orders. This is a growth-order characterization, not an exact finite-horizon value formula.

The question is the one asked by Moran, Sharon, Tsubari and Yosebashvili (List Online Classification, COLT 2023) after their agnostic theorem: the optimal regret of each class at its minimum learnable list size.

SHA-256 of the PDF: `16647e1c8eb540d5cc572aa4f03839f9dba2d351c9a0db562a60f9fd6bd05876`

## Second note: quantitative bounds and their limits

[PDF](quantitative_bounds_and_their_limits.pdf) (13 pages).

The growth-order characterization is strengthened with finite-horizon and actual-error bounds in the ordinary, paired and contested-pattern ranks and the pointwise alphabet size. The lower and upper envelopes are sharp at every feasible exact parameter tuple: one fixed class attains each end at all horizons. They need not coincide, and classes with identical ranks, alphabet size and horizon can have an unbounded ratio of regrets, so the ranks characterize growth orders but cannot in general estimate an individual finite-horizon value to constant factors. The strategies are existence results with conservative constants, not computational guarantees.

SHA-256 of the PDF: `71265cd89f7a849884cf656dcfb577355ec1e430b6ef55bb6e0b19e5314a955a`
