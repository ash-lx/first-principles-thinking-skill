# Worked Examples

Use these when the right move is not obvious.

## 1. Build vs Buy

Situation:
`The team assumes we need to build this internally because it feels strategic.`

Example output:

- `Decision`
  - Should we build this capability ourselves or buy the commodity layer and own only the differentiating part?

- `Known Truths`
  - the team is small
  - delivery speed matters
  - the capability is important, but not every layer is differentiating

- `Assumptions To Challenge`
  - "important" means "must build"
  - buying means surrendering strategic control

- `What Is Convention vs Constraint`
  - convention: strategic products build everything themselves
  - constraint: the team only has finite time and maintenance capacity

- `Options Rebuilt From Fundamentals`
  - build everything
  - buy the commodity layer and build the differentiating layer
  - buy now and revisit only if control pain becomes real

- `Kill Criteria`
  - reject the build-everything path if it delays delivery materially without clear strategic upside

- `Recommendation`
  - buy the commodity layer and build only the thin differentiated layer

- `Smallest Next Step`
  - map which pieces are true differentiators and estimate build-versus-buy cost this week

## 2. Roadmap Tradition vs Actual User Need

Situation:
`This feature is on the roadmap because competitors have it.`

Example output:

- `Decision`
  - Should we build the competitor-matching feature, or solve the underlying user problem another way?

- `Known Truths`
  - competitors have the feature
  - users may have the underlying need
  - feature parity is not the same as value parity

- `Assumptions To Challenge`
  - "competitors have it" means "we need it"
  - users want the same implementation rather than the same outcome

- `What Is Convention vs Constraint`
  - convention: mature products converge on the same feature set
  - constraint: users need the job done with acceptable effort

- `Options Rebuilt From Fundamentals`
  - copy the feature
  - solve the same user need with a simpler flow
  - do nothing if the need is weak or rare

- `Kill Criteria`
  - reject the copycat feature if user evidence is weak or a simpler path works

- `Recommendation`
  - validate the user need directly and prefer the simplest solution that solves it

- `Smallest Next Step`
  - interview recent users and map the actual job they are trying to complete

## 3. Architecture Habit vs Current Reality

Situation:
`We need this complex architecture because serious systems usually look like this.`

Example output:

- `Decision`
  - Should we add a more complex architecture now or keep the simpler design until a real constraint appears?

- `Known Truths`
  - the system has current scale and reliability requirements
  - complexity has maintenance cost
  - future scale is uncertain

- `Assumptions To Challenge`
  - serious systems must look complex early
  - rework later will definitely cost more than restraint now

- `What Is Convention vs Constraint`
  - convention: architecture should signal ambition
  - constraint: the system must meet today’s load, reliability, and team-capacity limits

- `Options Rebuilt From Fundamentals`
  - build the complex target architecture now
  - keep the simple design and patch the real bottlenecks
  - add only one abstraction around the proven hot path

- `Kill Criteria`
  - reject the heavier architecture if it solves no current bottleneck or creates more maintenance than value

- `Recommendation`
  - keep the simpler design until the load-bearing constraint is real

- `Smallest Next Step`
  - define the concrete threshold that would justify the heavier design

## 4. Process Scaling vs Process Theater

Situation:
`The team is growing quickly and assumes it needs more ceremonies, more approvals, and more documentation to stay aligned.`

Example output:

- `Decision`
  - Should the team add more process layers as it scales, or simplify and keep only the controls tied to real risk and coordination needs?

- `Known Truths`
  - more people create more coordination overhead
  - shipping speed is already slowing
  - ownership is blurry

- `Assumptions To Challenge`
  - mature teams need more ceremony by default
  - detailed status docs create alignment
  - more approvals reduce risk more than they add delay

- `What Is Convention vs Constraint`
  - convention: scaling means looking more like a big company
  - constraint: the team does need clear ownership and lightweight visibility

- `Options Rebuilt From Fundamentals`
  - add more ceremony and approvals
  - simplify to one owner per initiative and one lightweight review loop
  - split process by risk so only high-risk work gets extra control

- `Kill Criteria`
  - reject simplification if quality collapses or leaders lose visibility
  - reject added process if cycle time keeps rising without better control

- `Recommendation`
  - simplify by default and add heavier process only for clearly defined high-risk work

- `Smallest Next Step`
  - remove one approval layer for 2 weeks and replace detailed status docs with a single decision-oriented update

## 4. Pricing By Market Analogy vs Pricing By Value

Situation:
`The market usually charges X, so we should too.`

- Better first-principles move:
  - inspect contribution margin, value delivered, willingness to pay, and switching cost
- Common answer:
  - market analogy may matter, but it should not replace the underlying economics

## 5. Process Cargo Cult

Situation:
`We need this ceremony because mature teams do it.`

- Better first-principles move:
  - identify the actual coordination or risk problem the ceremony is supposed to solve
- Common answer:
  - keep only the process that solves a real problem at acceptable cost
