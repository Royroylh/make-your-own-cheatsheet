# Worked examples

Use these examples to judge how much detail to give a step. Choose problems for the actual sheet from the student's course.

## Choose a representation that answers the question

- **Connect words to notation.** For “two integers have the same remainder modulo $n$,” write $a\equiv b\pmod n \Rightarrow n\mid(a-b)$. In a divisibility proof, that implication gives the student their next line.
- **Make the units visible.** If 100 characters use 224 bits, the average code length is **224 bits ÷ 100 characters = 2.24 bits per character**. If the question asks how to obtain the code for a character, draw the tree, label the edges, and trace a path from the root to its leaf.
- **Show who chooses.** In a game tree, label decision nodes with the player to move, edges with moves, and leaves with outcomes. Add the direction of evaluation when students must work backward. If the question only asks what a given score means, put that interpretation beside the score.

## Trace a change of state in a computer system

**Question.** A cache starts empty, holds three pages, and receives the requests A, B, C, A, D, B. When do first-in, first-out (FIFO) and least recently used (LRU) first evict different pages? How does this affect the final request?

**Answer.** Read each row from left to right. The leftmost page is next for eviction. FIFO orders pages by arrival time. LRU orders them by time of last access, with the least recently used first.

| Requests processed | FIFO state and result | LRU state and result |
| --- | --- | --- |
| A, B, C | A B C | A B C |
| A again | A B C. Hit. | B C A. Hit. A moves to the right. |
| D | B C D. Evict A. | C A D. Evict B. |
| B again | B C D. Hit. | A D B. Miss. Evict C. |

Keep the second request for A in the trace. Both methods record a hit, but only LRU moves A. That change determines which page leaves when D arrives and whether the final B is a hit.

## Statistical inference with Gamma, chi-square, and F distributions

Course example adapted from AMA3640 Assignment 3, Question 4.

**When to use this method.** Look for two independent samples, Gamma populations with known shapes, and a question about the ratio of their rates. The ratio of independent chi-square variables, each divided by its own degrees of freedom, has an F distribution. Start by turning each sample sum into a chi-square variable.

**Question.** Two independent samples contain $n$ and $m$ independent, identically distributed observations, respectively. Each observation has Gamma shape $2$. The first population has rate $\theta_X$ and the second has rate $\theta_Y$. Find the distribution of $\theta_X\bar X/(\theta_Y\bar Y)$ and a confidence interval for $\theta_X/\theta_Y$.

**Answer**

1. **Write the distribution of the sum.** Within each sample the observations are independent with a common rate, so their Gamma shapes add and their rate stays the same. For the first sample,

   $$
   S_X=\sum_{i=1}^{n}X_i=n\bar X
   \sim\mathrm{Gamma}(2n,\mathrm{rate}=\theta_X).
   $$

2. **Identify the target.** A chi-square distribution with $\nu$ degrees of freedom is $\mathrm{Gamma}(\nu/2,\mathrm{rate}=1/2)$. Our sum has shape $2n$ and rate $\theta_X$. Choose a multiplier that changes its rate to $1/2$, then match the shapes.

3. **Find the multiplier.** Suppose $S\sim\mathrm{Gamma}(k,\mathrm{rate}=\lambda)$ and $Y=cS$ for $c>0$. Substituting $s=y/c$ into the density gives

   $$
   f_Y(y)=\frac{1}{c}f_S\left(\frac{y}{c}\right)
   =\frac{(\lambda/c)^k}{\Gamma(k)}\,y^{k-1}e^{-(\lambda/c)y},
   \qquad y>0.
   $$

   The power of $y$ gives the same shape $k$. The exponent gives the new rate $\lambda/c$. For the first sample, solve $\theta_X/c=1/2$ to get $c=2\theta_X$. If the problem gives a scale $b$, substitute $\lambda=1/b$ first. The multiplier is then $2/b$.

4. **Read off the degrees of freedom.** Matching shapes gives $\nu/2=2n$, so $\nu=4n$. Applying the same reasoning to the second sample gives

   $$
   U=2\theta_X S_X\sim\chi^2_{4n},\qquad
   V=2\theta_Y(m\bar Y)\sim\chi^2_{4m}.
   $$

5. **Form the ratio and solve for the parameter.** The samples are independent, so $U$ and $V$ are independent. Divide each by its own degrees of freedom.

   $$
   W=\frac{U/(4n)}{V/(4m)}
   =\frac{\theta_X}{\theta_Y}\frac{\bar X}{\bar Y}
   \sim F_{4n,4m}.
   $$

   Use the course's upper-tail convention $\Pr(F_{4n,4m}>f(p))=p$. A smaller upper-tail probability gives a larger critical value, so the lower endpoint for $W$ uses $f(1-\alpha/2)$. Place $W$ between the two critical values and multiply through by the positive ratio $\bar Y/\bar X$. The resulting equal-tailed confidence interval for $\theta_X/\theta_Y$ has confidence level $1-\alpha$.

   $$
   \left[
   \frac{\bar Y}{\bar X}\,f\left(1-\frac{\alpha}{2}\right),\quad
   \frac{\bar Y}{\bar X}\,f\left(\frac{\alpha}{2}\right)
   \right].
   $$
