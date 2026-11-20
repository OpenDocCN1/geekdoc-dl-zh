+   1. **Draft token cost**: The time it takes to generate a draft token.

+   2. **Draft sequence length**: The number of draft tokens that are generated per forward pass.

+   3. **Token acceptance rate**: The percentage of draft tokens that are accepted by the target model.

Token acceptance rate is high early in the draft sequence, but draft tokens get less reliable deeper in the sequence.

![](bbox=[0.192, 0.275, 0.845, 0.855])

**Figure 5.3:** Speculative decoding from draft token generation and validation to prefix acceptance with subsequent token generation.