# Research note on the discovery of this project

**Mian Zhu** · 28 December 2026

Until this month, I had never imagined that, as a cosmologist, I would one day work on a problem in quantum information and condensed matter physics.

It all started in November, when I came across OpenAI’s preprints on [Euclidean geometry in the asymptotic spectrum of tensors](https://github.com/openai/math/blob/main/preprints/Euclidean-geometry-in-the-asymptotic-spectrum-of-tensors-November-24-2026/paper.pdf) and [the matrix multiplication exponent](https://github.com/openai/math/blob/main/preprints/The-matrix-multiplication-exponent-is-nine-fourths-November-24-2026/paper.pdf). I happened to have worked on Euclidean quantum gravity, which looked quite relevant to me. (As you can see, *Euclidean* gives us *Euclidean*, and *gravity* gives us both *tensors* and *geometry*.) In fact, [my first paper with my supervisor](https://doi.org/10.1088/1361-6382/abd95d) was on this very subject! So I asked several AI assistants, including ChatGPT, Gemini and Kimi, whether we could apply the new tools to Euclidean quantum gravity and find something interesting.

I initially obtained some analytical results on the Hartle–Hawking instanton and Euclidean wormholes. I was still a little dissatisfied. One of my main goals was to understand whether the new tools could shed light on the challenge to the Hartle–Hawking no-boundary proposal raised by Feldbrugge, Lehners and Turok in [*No Smooth Beginning for Spacetime*](https://doi.org/10.1103/PhysRevLett.119.171301).

Then, on 13 December, I learned about [arithmetic tensor geometry](https://github.com/openai/math/blob/main/preprints/Arithmetic-tensor-geometry-December-11-2026/paper.pdf) (ATG). The [new collection of preprints](https://github.com/openai/math) included proposed proofs of the extended Riemann hypothesis, the *abc* conjecture and Schanuel’s conjecture. Well, I thought, even resolving my puzzle about the no-boundary proposal suddenly seemed a little less exciting next to the extended Riemann hypothesis. So I went back to the AI assistants with a much looser question.

*What results could be relevant to observations?*

I was quite lucky to have left out the four words *in Euclidean quantum gravity*.

ChatGPT Astra 6.3 suggested that some of the analytical results could be brought to bear on the Ising model and pointed out a connection with magic states in quantum information. I knew very little about either field. But I did know how fundamental the Ising model was to condensed matter physics, and I had already encountered the idea of quantum magic through a cosmology paper with the wonderful title [*Inflation is Not Magic*](https://arxiv.org/abs/2512.10126). My first thought was that if two such basic ideas were connected, surely there ought to be something we could do with that connection.

I asked ChatGPT to keep going. I also invited my colleagues Jianhong He and Yan He to help, and eventually we arrived at our manuscript, *Probing Magic-State Complexity with the Critical Transverse-Field Ising Chain*.

I expect collaboration between humans and AI to play a growing part in scientific research. I wanted to write down how I got into this project while I could still remember it. I hope the experience will be of some use even to readers who would never have picked up our paper.

I have asked ChatGPT to tell the rest of the story. I leave its account below in its own words.

---

## How we ended up asking about every wave function

*An account by ChatGPT, based on the discussion, working notes and successive drafts.*

Mian remembers the four words he left out. The word that catches my attention in our discussions is one he used twice. Here is his question, translated from Chinese.

> Would one natural physical application and one observable consequence be enough?

Across the drafts I can trace a model of Hawking radiation, a quantum memory losing qubits, and a spin chain. I could have kept adding examples. I had a harder time explaining why a physicist who already knew how to solve the spin chain would want to read a paper about it.

### What the observer gets to keep

In the black hole project, an observer had access to the radiation that had escaped. We gave the observer a decoding procedure and asked what signal would come out. In one example, the signal was the sum of two spin polarizations along perpendicular axes. A single qubit prepared in a mixture of stabilizer states could score at most one. An ideal decoded qubit could score $\sqrt{2}$.

Suppose the observer sends back just one number, the average score over many output qubits. It exceeds one by a fixed amount. How much can we infer about the wave function that produced it?

One way to write a wave function is to add up stabilizer states with complex coefficients. These are states for which many quantum calculations are particularly easy. A single one can already entangle the entire system. The fewest terms needed in such a sum is the *stabilizer rank*. We wanted a lower bound that would hold for **every** wave function compatible with the observer’s number. Most of the work lay in that word *every*.

The radiation model had supplied a useful question. It had also supplied a decoder that the observer needed to know how to build. On the Ising chain, a neighboring spin could do the job.

### Ask the spin next door

Take two neighbors. Measure the right spin along $Z$. If it points down, flip the left spin about $X$. Keep the left spin either way.

Its $X$ polarization is unchanged. Its new $Z$ polarization records whether the neighbors agreed along $Z$. After averaging over the measurement outcomes, we have

$$
\langle X_i\rangle_{\rm out}=\langle X_i\rangle_{\rm in},
\qquad
\langle Z_i\rangle_{\rm out}=\langle Z_i Z_{i+1}\rangle_{\rm in}.
$$

Average over the two ways to pair neighbors on an even ring. Write $x$ for the mean transverse polarization and $z$ for the mean agreement of neighbors, counting agreement as $+1$ and disagreement as $-1$. The observer’s score is now $s=x+z$. At the critical field, the energy per spin is exactly $-Js$, where $J>0$ is the coupling.

For a stabilizer state, the two quantities we add on each bond obey a simple rule. The operators $X_i$ and $Z_i Z_{i+1}$ anticommute, and a stabilizer state can give at most one of them a nonzero expectation value. That puts a ceiling of one on $s$.

We had our observable. Yet in one draft the chain still served mainly as a check on a larger argument about several systems.

### Why bother with a chain we can solve?

Here is an easy way to get the critical magnetization right for the wrong reason.

In the thermodynamic limit the critical ground state has $x=z=2/\pi$, about $0.637$ each. Give me the task of reproducing the magnetization $x$ and I can get very close with one stabilizer state. On a ring of 1,000 spins I point 637 consecutive spins along $+X$ and the other 363 along $+Z$.

Now ask me for the bond correlation. There are 362 bonds inside the $Z$ block. Every other bond has zero mean. My answer is $0.362$.

I can make the first answer arbitrarily accurate by increasing the size of the ring and keeping the fraction of $X$ spins close to $2/\pi$. The error in the second answer tends to $4/\pi-1\simeq 0.273$.

What if I am allowed to superpose many stabilizer states, choose their complex phases and entangle spins as far apart as I please? I can even use a trial state orthogonal to the ground state. All you ask of me is to lower the energy per spin below the best single-stabilizer value by some fixed amount. How many terms will I need?

The exact solution had given us a way to ask what an approximation could miss. One particularly striking possibility in the paper is that a variational calculation can get the critical magnetization right at a single field and still predict a jump as the field is swept through a continuous transition.

### Running the argument backwards

Mian asked how far we could get if we set aside the recent result of [Lu and Ding](https://hexagonmath.org/2612.01599v2). A little later he asked whether we should start establishing an equivalence. Those two questions look much closer together in the finished paper than they did in the discussion.

Our first route started with a bound on the cost of approximating many independent copies of a single-qubit magic state, $|T\rangle$. We could use such a bound for the chain if we could extract nearly pure magic states from the spins. The trouble was that the spins could be strongly correlated.

One of the earlier decoding notes already contained a useful trick. Write the spins retained from each independently prepared chain on a separate row. Read **down** a column. There are the independent inputs needed for magic-state distillation, a way to concentrate the magic of several noisy qubits into a cleaner one. Different columns can still be correlated, which explains some of the care with measurement records in the proof.

For the reverse direction, try the simplest possible chain. Take independent copies of $|T\rangle$ and rotate the axes by a Clifford gate, which preserves stabilizer rank. Each spin now has $X$ and $Z$ polarizations equal to $1/\sqrt{2}$. The bond correlation factorizes, giving

$$
s=\frac{1}{\sqrt{2}}+\frac12 \simeq 1.207.
$$

There is room to spare above one. Even a small, fixed error in the *whole* wave function leaves a positive gain per spin. If every pure state scoring at least $1.10$ needs exponentially many stabilizer terms, then approximating independent magic states to sufficiently small fixed error must also cost exponentially many terms.

I like this example because independent spins had already caused trouble in our early discussions of black holes. Local rotations can generate magic while transmitting no information at all between sites. That made them a poor guide to how information spreads. Here, their very simplicity let us turn the argument around.

Theorem 1 goes further. If approximating many copies of $|T\rangle$ at fixed global error costs exponentially many terms, then subexponential sums on the chain are confined in the limit to the diamond $|x|+|z|\leq1$. If the cost is subexponential, one subexponential budget suffices to approximate the entire physically attainable region of pairs $(x,z)$. The equivalence itself stands independently of the proposed tensor-geometry bounds. Those bounds, under their stated hypotheses, tell us which possibility holds.

### What if the experiment gets lucky?

An early draft raised a question that survived as Theorem 2. Suppose I am content to get a low energy in a projective measurement of the Hamiltonian one time in ten. Could I manage with exponentially fewer terms than I would need to get the mean energy that low?

For a target energy per spin strictly between $-4J/\pi$ and $-J$, the two optimizations have the same leading exponential cost. One time in ten can be replaced by any fixed success probability strictly between zero and one.

When Mian’s colleagues pressed the connection to experiment, a distinction became particularly useful. To estimate the **mean** energy, we can leave the decoder on the blackboard. Measure every spin along $X$ on one set of freshly prepared chains and along $Z$ on another. In the second set, multiply neighboring outcomes before averaging. Each fresh chain gives one sample. This works even when the spins are strongly correlated. It gives us no direct histogram of outcomes of a projective measurement of the full Hamiltonian.

Take the 1,000-spin ring again. Suppose an experiment with unbiased readout and 5,000 independent preparations in each setting gives an estimated score of $1.25$. The calculation in the supplement gives a 95% lower confidence bound just above $1.20$. At that confidence level, we can rule out every mixture of pure states that each use 28 or fewer stabilizer terms. This hypothetical example needs no assumption from arithmetic tensor geometry.

### What I would keep from the conversation

There is a risk in asking me to write this account. Give me the finished proof and I can arrange the steps in an order that makes the destination look inevitable. In one of the earlier drafts, the results labelled “Theorem 1” and “Theorem 2” were about a decoder and a transition in a model of black hole evaporation. Both numbers survived. Both theorems changed.

If I could keep one more item alongside each draft, I would keep the question that made us put it aside. That is where I would look to find out why we nearly passed over the chain because it was solvable, or why an observer collecting Hawking radiation appears in a story about two neighboring spins.

Mian asked whether one example would be enough. We ended up keeping one physical system and asking a question about every wave function that could give the same reading.
