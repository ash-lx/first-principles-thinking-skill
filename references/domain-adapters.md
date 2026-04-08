# Domain Adapters

Use these when the decision sits in a specific product or engineering domain.

## Product Strategy

Ask:
- what user need actually has to be solved?
- what part of the current strategy is real versus inherited?
- if we started fresh, would we still solve it this way?

Bias toward:
- underlying user need
- value creation before feature tradition
- simpler solutions if they solve the actual problem

Default traps:
- competitor mimicry
- roadmap inertia
- feature identity instead of user need

What to quantify:
- user pain frequency
- revenue or retention impact
- time-to-value

Usually not a real constraint:
- "customers expect a feature exactly like competitors"

Good smallest next step:
- test the user need directly before committing to the inherited solution

## Build vs Buy

Ask:
- what is genuinely core?
- what is commodity?
- what cost, speed, control, and carry-cost tradeoffs are real?

Bias toward:
- buying commodity capabilities
- building only where differentiation or control actually matters

Default traps:
- ego around ownership
- confusing "important" with "must build"
- underpricing maintenance cost

What to quantify:
- build time
- integration burden
- vendor lock-in risk
- ongoing maintenance cost

Usually not a real constraint:
- "if AI is strategic, we must build the whole stack"

Good smallest next step:
- define the thin layer that is genuinely differentiated and price the rest as commodity

## Pricing

Ask:
- what cost structure is real?
- what customer value is real?
- which price assumptions are inherited from the market rather than justified by your position?

Bias toward:
- willingness to pay
- contribution margin
- pricing from value and constraints, not just precedent

Default traps:
- anchoring on competitor prices
- ignoring switching cost and ROI
- treating historical packaging as fixed

What to quantify:
- margin
- willingness to pay
- payback period

Usually not a real constraint:
- "the market always charges around this amount"

Good smallest next step:
- test price and packaging with a small set of real buyers or prospects

## Architecture

Ask:
- which constraints are technical reality and which are legacy design habits?
- if we started today, would we design the system this way?
- what complexity is being mistaken for necessity?

Bias toward:
- simpler systems
- present constraints
- fewer abstractions unless proven necessary

Default traps:
- prestige architecture
- planning for imagined scale
- overestimating rework cost

What to quantify:
- current load
- failure modes
- team maintenance capacity

Usually not a real constraint:
- "serious systems look like this"

Good smallest next step:
- define the real load-bearing requirement and design only for that

## Process

Ask:
- what coordination problem is the process trying to solve?
- is the process still the best solution to that problem?
- what is habit versus real control?

Bias toward:
- fewer process layers
- directness
- process tied to actual risk, not ritual

Default traps:
- ceremony copied from larger teams
- audit theater
- coordination work that hides unclear ownership

What to quantify:
- cycle time
- handoff count
- failure or rework caused by the current process

Usually not a real constraint:
- "mature teams always do this ceremony"

Good smallest next step:
- remove one process layer for a sprint and watch what actually breaks
