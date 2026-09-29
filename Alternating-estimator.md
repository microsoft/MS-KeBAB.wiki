### Bilinear theory: 
Log-prob of a word under a model is a function of (ability of model)*(informativeness of the word)
* Similar to item-response theory
* This captures the underlying assumption behind LongPPL
* If a word has negative informativeness, then strong model ends up worse than a weak model (baseline)
* Under this assumption, the average log-prob over all words is (ability of model)*(average informativeness) which is a weak estimator - if average informativeness is negative then it puts models in the wrong order
* Words with small positive informativeness are also a problem since they contribute noise - they lower the SNR (the mean of the estimate divided by the standard error)
* Clipped perplexity can filter out negative-information words but leaves in a lot of noise
* LongPPL estimates the informativeness of words based on the evaluator model and the baseline, and then uses only the most informative words - this achieves high SNR but is biased
* We can improve upon LongPPL by directly estimating the two terms in the product, similar to a recommender system
  * This removes the bias of LongPPL
  * However we need to resolve the sign-flip ambiguity.  This can be done through LongPPL-like initialisation.

### Alternating estimator:
* Input is logprobs of all targets under all models, including the baseline.
* Guess model abilities.  
  * Clipped perplexity may not be reliable if there are models of lower quality than the baseline.  Such models will favor the negative-information words.
  * Brier score may not be reliable if there are many negative-information words.
  * The safest method is to assign -1 to the "bad models" and 1 to the "good models" and 0 to "don't know".  The bad models include the baseline and all models you think are similar in quality.  The good models can be all other models.  This approach is relatively robust to the split.  It requires knowing roughly which models are in the good group versus bad group, but there doesn't seem to be a way to avoid this. 
  * Another method is to assign -1 to the baseline and zero to the rest.  This makes the first iteration similar to Fair method. However the results can be sensitive to the choice of baseline.
  * Another method is to assign 1 to the evaluator model and zero to the rest.  This makes the first iteration similar to LongPPL. However the results can be sensitive to the choice of evaluator model.
* From model abilities, estimate word informativeness
  * For each word, compute average logprob across all models (can be precomputed since it is same on every iteration)
  * For each word, informativeness is dot product of (model ability) times (logprob[model] - average logprob across models)
  * This is similar to LongPPL keyword discovery, but uses all models
  * Shifting all abilities by a constant has no effect in this algorithm - neither does scaling abilities by a constant
* From word informativeness, estimate model abilities
  * For each model, ability is weighted average logprob of words, each word weighted by max(0, informativeness)
  * Unweighted version:
    * Select top half of the positively informative words
	* Automatic method: sort words in descending informativeness, keeping only positive informativeness.  Find the n that maximizes mean(informativeness[1:n])*sqrt(n).  This is when the next value in the array is less than half the mean so far.
	* For each model, ability is average logprob of the selected words (as in LongPPL)
* Repeat until results stop changing

This estimator doesn't naturally give error bars.  Those would have to be approximated by bootstrapping.
If there are only two models, then the algorithm becomes non-iterative because informativeness is always proportional to the difference in logprob between the two models.  You end up with a weighted version of clipped perplexity.

### Honesty
In its raw form above, the alternating estimator encourages dishonesty.  Because the alternating estimator code is public, and the competing systems are public, a system under evaluation could guess what the true words are and run the alternating estimator itself.  By doing so, it can roughly estimate how each possible word at a given position would be weighted by the alternating estimator if it were the true word (though not with perfect certainty).  For example, it could sample the list of true words from its own distribution and run the alternating estimator on each list, averaging over many such samples.  Once a system knows the weight that each possible word would receive in the evaluation, it has an incentive to report a word distribution different from its beliefs, just as with the clipped perplexity metric.  

Note that LongPPL has a worse version of the same problem: since the method for selecting keywords is public, any system under evaluation can run that algorithm to determine the weight on each possible word at a given position (those weights will be zero or one, similar to clipped perplexity).  With the alternating estimator, those weights can only be roughly estimated, but with LongPPL they can be known exactly.

Why this matters: a system under evaluation doesn't need to know that those exploits exist, or how to perform the exploit.  When we evaluate many systems with an exploitable metric, the systems that happen to perform the exploit (exactly or approximately) will be favoured.  The process of model selection will result in systems that perform the exploit.