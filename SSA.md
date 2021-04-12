Success-Story Algorithm was invented by Schmidhuber.<br />
<br />
**Success-Story criterion**<br/>
The success-story criterion ensures that the agent learns to improve it's performance over time.<br />
<br />
**Assumptions:**
* memory state can be restored with backtracking
* agent has a utility function that decides which self-modifications are good or bad
* success story criterion should be checked after a non-infinite time, else no self-improvement can take place (for example if the policy got completely rid of calls to SSC)
**What is not assumed:**
* no assumption is made of markov state
* application and functionality of controlled mechanisms aren't assumed at all

# Issues
* modifications can run into local minima from which it can't escape easily or at all<br />
  this happened in some personal experiments in different languages with different implementations and different tasks for simple problems

# References
[Shifting inductive bias with success-story algorithm, adaptive Levin search, and incremental self-improvement](https://link.springer.com/content/pdf/10.1023/A:1007383707642.pdf)