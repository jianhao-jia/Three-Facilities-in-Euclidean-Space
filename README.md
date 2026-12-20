# Three-facility location in Euclidean space

Jianhao Jia, Mengfan Ma, and Bo Peng

- [A Strategyproof 5.065-Approximation for Three Facilities in Euclidean Space](three-facilities-5.065.pdf) · 47 pages
- [A Conjectured Strategyproof 5-Approximation for Three Facilities in Euclidean Space](three-facilities-5.pdf) · 28 pages

## Main results

We study how to locate three facilities in Euclidean space without monetary transfers. Each agent wants to be close to the nearest facility. Our goal is to minimize the sum of these distances while making truthful reporting optimal in expectation.

**A strategyproof approximation below 5.065.** We choose one agent to host the first facility and sample the other two facilities jointly. A uniformly random host gives a tight ratio of 6. Keeping the same pair lottery, we choose the host uniformly with probability 6/11 and use a three-sample rule with probability 5/11. The resulting mechanism is strategyproof in expectation and achieves a ratio strictly below 5.065 in every Euclidean dimension.

**Conjecture — a strategyproof 5-approximation.** We conjecture that the pure three-sample mechanism is strategyproof in expectation for any number of agents in every Euclidean dimension. We prove that its worst-case approximation ratio at truthful reports is exactly 5 and that any positive weight on the uniform host makes this ratio strictly larger. We establish strategyproofness in expectation for at most five agents and under additional distance conditions for larger populations. Strategyproofness for arbitrary profiles remains open.

## Research process and use of AI

We began working on three-facility location in Euclidean space in August 2026. With earlier versions of GPT, we ruled out a family of direct extensions of the Product-Gap and anchored mechanisms that we had been exploring.

We shared our earlier ideas with GPT-6.3. Through those discussions, we arrived at the uniform-host mechanism and its tight factor of 6. A key observation helped us go further. On the very instances where the uniform host approaches its worst-case ratio of 6, the three-sample rule achieves a ratio of at most $3 + o(1)$. Mixing the two rules brought the guarantee below 5.065 and led us to conjecture that the three-sample rule alone gives a strategyproof 5-approximation.
