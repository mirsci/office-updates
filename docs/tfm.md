Kumo forecast plots with multi-channels

<img width="1391" height="690" alt="image" src="https://github.com/user-attachments/assets/6288976e-3e42-4186-99b8-c18c9e7f47b9" />


<img width="1389" height="990" alt="image" src="https://github.com/user-attachments/assets/e8f07d4f-89b2-4604-9008-8c3104e61a4f" />


## Transaction foundational models components

The main topical stack is:

- NVIDIA transaction foundation model concepts
  - tokenized event sequences
  - causal sequence modeling / decoder-style pretraining
  - last-token or pooled sequence embeddings
  - downstream task adapters
  - GPU-first workflow and RAPIDS-friendly data prep

- Sequence embeddings as a product primitive
  - person, household, team, project embeddings
  - dynamic embeddings from recent windows
  - inference-time embeddings vs training-time representation learning

- Domain-specific tokenization
  - not just merchant/category strings
  - but user, household, account, merchant semantics, role, goal, constraint, liquidity, project tag, time-of-day, recurring flag, etc.

- Causal language modeling on transaction sequences
  - modeling next event or next state
  - event sequence as “language”
  - domain-aware event vocabularies

- Multi-entity and graph-aware context
  - user → household → team/project → goal/constraint
  - not just a flat “user profile”
  - a relational financial context graph

- Hybrid modeling
  - TFM for event semantics
  - time-series models for periodicity, volatility, forecasting, cash-flow structure
  - fusion into a downstream task layer

- Product memory and personalization
  - confirmed goals
  - user overrides
  - household/project memory
  - calibration from prior confirmed project memory and override history

- Evaluation as product proof, not only model benchmarks
  - groundedness
  - faithfulness
  - user correction handling
  - safety
  - recommendation usefulness
  - conversational quality with DeepEval-style checks

- Domain-specific semantic enrichment
  - merchant catalogs, product descriptions, POS metadata, product taxonomy
  - turning raw merchant names into real semantics like “home improvement materials”, “travel”, “childcare”, “debt pressure”, etc.

### Key concepts

1. Embeddings vs model
- Confusion between:
  - the model itself
  - the embedding vector produced from a sequence
  - the downstream task head
- Need to teach: sequence embeddings are usually generated at inference time from a shared backbone, not a unique model per user.

2. Sequence modeling vs flat feature modeling
- It was not always clear that event sequences carry richer temporal structure than static aggregated features.
- Need to teach: modeling temporal order, event type, repeated patterns, and context is essential.

3. Tokenization semantics are not generic
- User was initially thinking in terms of raw rows and merchant categories.
- Need to teach: tokenization must encode financial semantics, not only text tokens.

4. Product semantics are not the same as model semantics
- The distinction between latent pattern clusters and explicit business objects was still fuzzy.
- Need to teach: latent behavior patterns must be mapped into goal/project/constraint/recommendation objects.

5. Context is not only a single user profile
- User knew multi-entity context mattered, but not fully how it should be represented.
- Need to teach: user, household, team, project, goal, budget, and account are different context layers with different semantics.

6. Training/evaluation is not just benchmark score
- There was a lot of model-first thinking.
- Need to teach: product-critical evals include groundedness, user correction behavior, recommendation usefulness, and safety.

7. Memory is not just chat memory
- There was a common confusion between conversational memory and structured product memory.
- Need to teach: product memory should store confirmed goals, project interpretations, constraints, overrides, and decisions.

8. Time-series + TFM combination is underappreciated
- The user instinctively knew these models are complementary, but it was not fully formalized.
- Need to teach: time-series models capture regularity and volatility, while TFM captures event semantics and latent relational behavior.

9. Local prototyping needs a realistic path
- User wanted practical stack and local setup but not a full research plan.
- Need to teach: use small, strong public datasets and synthetic augmentation; start with a benchmarkable baseline before custom training.

10. Domain-specific evaluation rubrics are necessary
- The user recognized deep evals but needed to map them to real financial criteria.
- Need to teach: use custom financial rubrics rather than generic LLM scoring.

## Roadmap: practical and aligned to the actual product use cases

Roadmap structured as 7 progressive phases, each with value, data, deliverables, and definition of done.

### Week 1 — Learn the core data and product semantics first
Goal:
- Understand what a transaction sequence is and what business semantics matter.

Study topics:
- event schema design
- user/household/team/project/goals
- merchant enrichment
- time ordering and windowing
- semantic labels vs raw labels

Data:
- Public:
  - PaySim
  - BankSim
  - IEEE-CIS Fraud Detection
  - TheLook e-commerce
  - Open Food Facts or catalog metadata
- Optional synthetic:
  - synthetic household structure
  - project labels
  - user objectives
  - household budget states

Deliverables:
- a canonical transaction event schema
- a domain semantic schema
- a 30/60/90-day sequence extraction pipeline
- a documented mapping from raw data to product concepts

Value:
- creates the vocabulary needed for everything else
- stops model work from being generic and disconnected from finance semantics

Definition of done:
- You can explain why a transaction is not just a row but an event with user, household, project, and goal context.
- You can define a valid event schema and sequence window.
- You can show 3–5 example sequences that map to project-like, lifestyle, debt, or household-essential patterns.

Concrete elaboration:

This week is not about modeling yet. It is about turning raw transactions into a decision-oriented object model that the model can understand.

The central question is: what exactly is a financial event in this system?

A raw row like:

```json
{"user_id": "U-1042", "timestamp": "2026-09-15T08:15:00Z", "merchant": "Home Depot", "amount": 184.67, "category": "home_improvement", "account": "credit_card_01"}
```

is not enough to support product-level intent reconstruction. It needs to be lifted into a richer event object, such as:

```json
{
  "event_id": "evt_9f71d4",
  "user_id": "U-1042",
  "household_id": "H-22",
  "project_id": null,
  "account_id": "acct_cc_01",
  "timestamp": "2026-09-15T08:15:00Z",
  "amount": 184.67,
  "currency": "USD",
  "direction": "debit",
  "merchant_name": "Home Depot",
  "merchant_mcc": 5211,
  "merchant_category": "home improvement",
  "merchant_semantic_tags": ["hardware", "tools", "materials", "project_spend"],
  "product_semantics": ["paint", "trim", "wall repair", "DIY project"],
  "recurring_flag": false,
  "time_of_day": "evening",
  "day_of_week": "Saturday",
  "liquidity_state": "tight",
  "balance_after_txn": 2412.40,
  "household_context": ["family_home", "maintenance", "shared_budget"],
  "decision_context": ["home_maintenance", "possible_renovation"],
  "confidence_tags": ["project_like_signal"],
  "project_label": null,
  "goal_label": null,
  "constraint_label": ["budget_pressure", "household_cashflow"],
  "source": "credit_card_transaction"
}
```

This is the layer where product semantics start to emerge. The system is no longer treating the event as a row; it is treating it as a decision signal tied to a goal, a household state, and a likely project thread.

The team should define a small ontology for the first prototype:

- user intent: what the user is likely trying to optimize or do
- household context: how shared obligations and family decisions affect spend
- project context: whether the event belongs to a temporary or recurring goal
- constraint context: liquidity pressure, debt burden, monthly budget limits
- decision object: a structured summary of likely goal / tradeoff / evidence

Concrete data work for this week:

- decide on a 30-day, 60-day, and 90-day sequence window
- define which fields remain raw vs. enriched vs. derived
- create rules for semantic enrichment, such as:
  - hardware store + paint + drywall = likely home-maintenance or renovation
  - gas station + tolls + parking + transit = likely commute or mobility cost
  - grocery + childcare + pharmacy = household essentials / family stability
- attach household or project metadata where available, even if only synthetic for the prototype

Interesting demo for this week:

Demo name: “Project-like spending in a household budget”

Use a synthetic or semi-synthetic household dataset with these events over 8 weeks:

- 3x grocery trips
- 2x hardware store purchases
- 2x paint and tool purchases
- 1x delivery fee for building materials
- 1x family dining expense

The first pass is to label this sequence in plain language:

- likely objective: home improvement / property upkeep
- household burden: shared family home repair budget
- possible constraint: limited cash flow and a current credit-card balance warning
- likely interpretation: this is not general “spending drift”; it is a structured project pattern

The demo should end with a decision brief, for example:

- likely goal: home maintenance / renovation
- evidence: recurring material purchases converge on same household and time window
- constraint: budget tightness due to recent credit usage
- recommendation: phase the project into two monthly sprints and reduce discretionary spending for 6 weeks

This converts raw transaction data into a product story: the model is not just counting spend, it is reconstructing a likely financial decision thread.

Definition of value:
- creates a durable object model for later sequence modeling
- makes downstream modeling interpretable and grounded in actual product behavior
- provides a reusable data contract for all remaining weeks

Definition of done:
- the event schema is agreed and versioned
- sample data for at least 3 realistic spending patterns exists
- at least one example sequence can be mapped into a decision brief with inferred project and constraint

### Week 2 — Build a tokenization and serialization pipeline

Concrete elaboration:

This week is about converting event objects into a sequence representation that a model can consume. The goal is not to build a production tokenizer yet; it is to define a practical, explainable sequence language for financial events.

The key idea is simple: do not feed raw merchant names and amounts directly as if they were arbitrary numbers. Instead, create tokens that preserve meaning and structure.

Example raw event sequence:

```text
2026-09-04 Home Depot paint + supplies $89.40
2026-09-06 Lowe's plumbing + tools $146.10
2026-09-09 grocery + household supplies $72.20
2026-09-12 fuel + parking $38.00
2026-09-15 Home Depot trim + screws $64.80
2026-09-17 grocery + household supplies $81.50
```

A first-pass tokenized representation could look like this:

```text
[USER:U-1042, HOUSEHOLD:H-22, DAY:SAT, EVENT:MERCHANT_HOMEDEPOT, TAG:DIY, TAG:MATERIALS, AMOUNT:89.40, CATEGORY:HOME_IMPROVEMENT, CONTEXT:PROJECT_LIKE, ACCOUNT:CREDIT_CARD]
[USER:U-1042, HOUSEHOLD:H-22, DAY:MON, EVENT:MERCHANT_LOWES, TAG:PLUMBING, TAG:TOOLS, AMOUNT:146.10, CATEGORY:HOME_IMPROVEMENT, CONTEXT:PROJECT_LIKE, ACCOUNT:CREDIT_CARD]
[USER:U-1042, HOUSEHOLD:H-22, DAY:WED, EVENT:MERCHANT_GROCERY, TAG:ESSENTIALS, AMOUNT:72.20, CATEGORY:HOUSEHOLD_ESSENTIALS, CONTEXT:STABLE_BASELINE, ACCOUNT:DEBIT_CARD]
[USER:U-1042, HOUSEHOLD:H-22, DAY:SAT, EVENT:MERCHANT_FUEL, TAG:COMMUTE, AMOUNT:38.00, CATEGORY:TRANSPORT, CONTEXT:ROUTINE, ACCOUNT:DEBIT_CARD]
[USER:U-1042, HOUSEHOLD:H-22, DAY:MON, EVENT:MERCHANT_HOMEDEPOT, TAG:TRIM, TAG:REMODEL, AMOUNT:64.80, CATEGORY:HOME_IMPROVEMENT, CONTEXT:PROJECT_LIKE, ACCOUNT:CREDIT_CARD]
[USER:U-1042, HOUSEHOLD:H-22, DAY:WED, EVENT:MERCHANT_GROCERY, TAG:ESSENTIALS, AMOUNT:81.50, CATEGORY:HOUSEHOLD_ESSENTIALS, CONTEXT:STABLE_BASELINE, ACCOUNT:DEBIT_CARD]
```

This is much richer than raw text alone. The model is now seeing:

- merchant semantics
- project-like behavior
- category type
- household context
- liquidity or account state
- temporal ordering

A more structured event schema for this week could be:

```json
{
  "user_id": "U-1042",
  "household_id": "H-22",
  "timestamp": "2026-09-04T10:30:00Z",
  "merchant": "Home Depot",
  "merchant_semantic_tags": ["hardware", "materials", "DIY", "project_spend"],
  "amount": 89.4,
  "currency": "USD",
  "category": "home_improvement",
  "account_type": "credit_card",
  "liquidity_state": "tight",
  "time_bucket": "weekend",
  "event_role": "project_material_purchase",
  "sequence_context": "household_maintenance_window"
}
```

Core rules for the tokenizer:

- preserve business meaning, not just the raw string
- keep numeric values but derive semantic buckets where useful
- encode temporal context separately: day, week, recurring cadence
- add user / household / project context as event metadata
- distinguish between routine spend and project-like spend
- include explicit decision features such as whether the merchant purchase seems planned or discretionary

Concrete deliverables for this week:

- a serialization script that converts raw transactions into token sequences
- a notebook showing 3 tokenized sequences for different user types
- a custom vocabulary file with categories like:
  - `HOME_IMPROVEMENT`
  - `COMMUTE`
  - `HOUSEHOLD_ESSENTIALS`
  - `TRAVEL`
  - `DEBT_PRESSURE`
  - `DISCRETIONARY_LIFESTYLE`
- a simple rule-based enrichment layer for “project-like” vs. “routine-like” patterns

Interesting demo for this week:

Demo name: “From transaction stream to sequence language”

The demo begins with a short list of raw card transactions and ends with a sequence representation that highlights a likely project thread.

Example narrative:

Raw transactions:

- 2026-09-04: Home Depot paint + hardware — $89.40
- 2026-09-06: Lowe's plumbing tools — $146.10
- 2026-09-09: grocery staples — $72.20
- 2026-09-12: fuel + parking — $38.00
- 2026-09-15: Home Depot trim + screws — $64.80
- 2026-09-17: grocery staples — $81.50

After tokenization, the sequence reads like:

```text
[PROJECT_LIKE, MATERIALS, HOME_IMPROVEMENT]
[PROJECT_LIKE, TOOLS, HOME_IMPROVEMENT]
[ESSENTIALS, HOUSEHOLD]
[COMMUTE, TRANSPORT]
[PROJECT_LIKE, MATERIALS, HOME_IMPROVEMENT]
[ESSENTIALS, HOUSEHOLD]
```

Now the system can infer:

- this user has a recurring household project thread
- there is a stable baseline of essentials and mobility costs
- the project spend has a different pattern from routine spend
- the event stream is a mixture of baseline and project-like behavior

This creates the exact kind of representation needed for later embedding and modeling work.

Definition of value:
- this is the direct bridge from raw transaction records to a learned sequence representation
- it demonstrates that a transaction stream can behave like a financial language, not a flat table
- it gives a simple product story that non-technical stakeholders can understand

Definition of done:
- you can convert a list of transactions into a tokenized sequence
- the sequence clearly separates project-like spending from essentials and commute costs
- you can explain why the token sequence is more meaningful than raw merchant names alone

### Week 3 — Baseline embedding experiments with public OSS models

Concrete elaboration:

This week is the first real modeling pass. The goal is not to train a custom model yet; it is to prove that embeddings from a standard sequence or text embedding model can separate meaningful financial behavior patterns.

This matters because if a generic embedding model cannot retrieve similar project-like sequences or distinguish core household patterns, then a custom domain model will not be an easy win.

Recommended model candidates:

- BGE-M3
- E5-large-v2
- Jina embeddings
- Nomic Embed
- a compact sentence-transformer model if the sequence is serialized into text-like tokens

For an initial prototype, the simplest setup is:

1. serialize each user or household sequence into a text block or token listing
2. embed the sequence with one of the above models
3. compute pairwise similarity or nearest-neighbor retrieval
4. inspect whether similar sequences cluster around meaningful user patterns

Example input sequence for a user window:

```text
User: U-1042 | Household: H-22
[PROJECT_LIKE, MATERIALS, HOME_IMPROVEMENT]
[PROJECT_LIKE, TOOLS, HOME_IMPROVEMENT]
[ESSENTIALS, HOUSEHOLD]
[COMMUTE, TRANSPORT]
[PROJECT_LIKE, MATERIALS, HOME_IMPROVEMENT]
[ESSENTIALS, HOUSEHOLD]
```

This sequence can be converted to a text representation such as:

```text
User U-1042 household H-22 sequence: project_like materials home_improvement; project_like tools home_improvement; essentials household; commute transport; project_like materials home_improvement; essentials household
```

Then embed this text and compare it to other windows.

Concrete workflow:

- build a collection of sequenced windows for 100–1000 users or households
- use a generic embedding model to vectorize each sequence
- compute similarity between each sequence and all others
- inspect nearest neighbors to see whether the model surfaces similar patterns
- evaluate whether “similar” means the same underlying behavior, not just same vendor or same amount

Example output for a retrieval task:

```text
Query sequence: household home improvement project, materials + tools + occasional essentials
Nearest neighbors:
1. household home repair sequence, similar material purchases, project-like spending
2. seasonal home maintenance sequence, same material tags and timing pattern
3. household budget stress pattern with project-like spend and recurring essentials
4. unrelated discretionary lifestyle pattern — lower similarity
```

This is a critical moment in the roadmap: it tells you whether the representation is carrying signal that is relevant to product intent, not just generic lexical overlap.

Concrete deliverables for this week:

- embedding pipeline script for sequence windows
- notebook showing sequence retrieval results
- similarity matrix or nearest-neighbor report
- simple evaluation file that records whether retrieved sequences match the intended category

Evaluation questions to ask:

- Do similar sequences cluster around project-like spending?
- Do commute sequences stay separate from home-project sequences?
- Do household essentials and discretionary lifestyle spending remain distinct?
- Are the nearest neighbors semantically meaningful to a human reviewer?

Interesting demo for this week:

Demo name: “Find the most similar household project behavior”

We need a small dataset of several households with different spending modes:

- Household A: home improvement project over 6 weeks
- Household B: travel planning with seasonal discretionary purchases
- Household C: childcare and household essentials, stable recurring spend
- Household D: personal lifestyle discretionary spending, no clear project thread
- Household E: debt pressure and cash-flow stress with a few one-off big purchases

The demo query is:

"Find households with spending behavior most similar to a home-maintenance project pattern."

The system returns a ranking like:

```text
Top matches:
1. Household A — 0.89 similarity — repeated materials + tools + weekend purchases + occasional essentials
2. Household F — 0.81 similarity — similar home maintenance + hardware cluster, slightly more budget pressure
3. Household C — 0.62 similarity — essentials and household costs, but not project-like enough
4. Household B — 0.41 similarity — travel pattern; partially similar in seasonality but different semantic tags
```

This is compelling because it demonstrates that vector similarity can surface real behavioral families without requiring explicit labels.

The demo can be presented as a product feature: “We found the spending pattern most similar to your current household project behavior.”

This is valuable because it becomes a clear bridge to:

- project inference
- recommendation matching
- evidence retrieval
- explanation generation
- user review and correction

Definition of value:
- proves the representation layer works before custom training
- creates a baseline for later improvements
- gives a simple human-readable demo that product teams can understand

Definition of done:
- the embedding workflow runs on a small dataset
- nearest-neighbor retrieval answers a real behavioral question
- the results are interpretable by a person without technical background
- you can explain why one household is more similar to another than a third

Next concrete pass: Week 4, where we train a compact custom sequence encoder and show how the same home-improvement scenario improves beyond the baseline.
Phase 4: Build a small custom sequence encoder
Goal:
- Train a compact domain sequence model.

Study topics:
- transformer encoder / decoder
- sequence pooling
- causal event modeling
- event order and temporal positions
- input masking and sequence windows

Data:
- user/household/project windows with labels
- weak labels for project intent, recurring pattern, budget pressure, discretionary vs essential spend

Deliverables:
- small transformer-based sequence encoder
- training pipeline for sequence windows
- output embedding vector per entity
- reduced benchmark report vs baseline

Value:
- this is the real “NVIDIA-like” learning step
- moves from generic embeddings to finance-specific representation learning

Definition of done:
- A model can accept a 30/60/90-day transaction sequence and produce a sequence embedding.
- You can show that the model separates:
  - home-project patterns
  - travel patterns
  - recurring essentials
  - debt/liquidity stress
- You can compare embeddings against the generic baseline and explain the gain.

### Week 4 — Train a compact custom sequence encoder

Concrete elaboration:

This week is the first major modeling step. The goal is to replace a generic embedding baseline with a compact, domain-aware sequence encoder trained on financial event sequences.

This is where the project begins to look like a real transaction foundation model prototype rather than a generic text-embedding pipeline.

The design goal is intentionally modest:

- sequence length: 30 to 90 days
- small architecture: a compact transformer or temporal encoder
- output: one vector embedding for each user, household, or project window
- task: learn whether a sequence is project-like, routine, essential, travel, or debt-pressure oriented

A minimal training setup could look like this:

- input: tokenized transaction windows
- model: small transformer encoder over event embeddings
- pooling: mean or last-token pooling
- output: sequence embedding
- downstream head: classification or contrastive learning

Example training sample:

```text
Window: User U-1042, household H-22, 42-day sequence
project_like materials home_improvement
project_like tools home_improvement
essentials household
commute transport
project_like materials home_improvement
essentials household
project_like trim home_improvement
```

The model learns that:

- repeated project-related events cluster together
- household essentials create a stable baseline
- commute and discretionary lifestyle patterns are separate semantic trajectories
- project-like sequences often reappear in windows with a similar structure

Concrete deliverables for this week:

- a compact sequence transformer or temporal encoder script
- a training notebook that runs on a small dataset
- a saved embedding output for a set of sequences
- a comparison report against the Week 3 baseline embeddings

Evaluation plan for the custom encoder:

- compare nearest-neighbor retrieval quality
- compare clustering around project-like sequences
- compare classification accuracy on a selected set of labels
- inspect whether the model separates project-like signals from routine essentials

We want to answer a simple but valuable question:

“Does the custom model find the same financial project pattern more reliably than generic identity-based embeddings?”

Interesting demo for this week:

Demo name: “The home-improvement project is easier to detect after custom sequence learning”

We use the same household dataset from earlier, but now the sequence encoder is trained on a small set of labeled windows:

- home_improvement_project
- travel_planning
- household_essentials
- discretionary_lifestyle
- debt_pressure

Then we query the model with a new household sequence:

```text
User U-2048, 45-day sequence
hardware_store + paint + garage_supply + home_center + delivery_fee + grocery + fuel + parking
```

The baseline model may return a mix of generic “similar” sequences and noisy matches.

The custom model should produce something sharper, such as:

```text
Predicted sequence class: home_improvement_project
Confidence: 0.82
Evidence:
- repeated materials and hardware purchases
- project-like cluster across consecutive weeks
- household essentials remain stable baseline, not dominant signal
- commute costs are minor and not the primary driver
```

This is the first time the project starts to feel tangible as a product feature: the system is not just finding similar sequences; it is inferring a real intent pattern.

Definition of value:
- establishes a custom financial sequence representation as a real asset
- gives a direct bridge from generic embeddings to product-specific intent reconstruction
- creates a model output that can later be used in recommendations and explanations

Definition of done:
- a small encoder trains successfully on a local dataset
- the custom sequence embedding improves over the generic baseline on a focused behavior task
- the model can classify or surface likely project-like sequences with a sensible explanation

Next concrete pass: Week 5, where we add household, project, and goal context to show why a flat user profile is insufficient.
Phase 5: Add household, team, project, and goal context
Goal:
- Teach multi-entity understanding.

Study topics:
- graph-aware context
- multi-entity embeddings
- user/household/team constraints
- project context as first-class feature
- shared household budgeting

Data:
- synthetic household metadata
- household project labels
- team or family account mappings
- goal tags and constraints

Deliverables:
- user, household, and project embedding outputs
- a context fusion design
- context-aware intent classification or project head

Value:
- reveals why a flat user profile is insufficient
- directly maps to SwiftSparrow’s “household/team context and implicit decision reconstruction” product idea

Definition of done:
- You can show a household where two members each have their own sequences but a shared spending goal or project.
- You can produce separate embeddings for:
  - user
  - household
  - active project
  - shared budget
- Your intent inference improves when context is added.

### Week 5 — Add household, project, and goal context

Concrete elaboration:

This week is the most important conceptual shift in the roadmap. The goal is to show that a single user profile is not enough. In finance, decision behavior is usually determined by a nested context stack:

- user
- household
- shared budget
- team or project
- active goal or constraint

This is where the “graph-aware context” idea becomes concrete.

The core question for the week is:

When does a behavior need to be interpreted as an individual signal, and when does it need to be interpreted as a household or project signal?

Example scenario:

User A and User B are married and share a household budget.

Their events are:

- User A: grocery + home improvement + fuel
- User B: childcare + streaming + family dining + online booking

On their own, the events look like ordinary spend. But in the household context, a sequence emerges:

- material purchases cluster around a home-renovation or maintenance effort
- childcare and family dining are stable household costs
- a trip booking may be connected to a family travel goal or seasonal plan
- both users share a constrained monthly budget and a total spend target

Without household context, the model sees disconnected transactions. With household context, it sees a shared decision pattern.

A realistic context schema for this week:

```json
{
  "user_id": "U-1042",
  "household_id": "H-22",
  "project_id": "P-91",
  "goal_context": "home_maintenance_and_stability",
  "budget_owner": "shared_household_budget",
  "constraint_context": ["monthly_budget_cap", "credit_card_pressure"],
  "household_roles": ["parent", "primary_buyer"],
  "transaction_time_window": "2026-09-01 to 2026-10-15"
}
```

The model should then produce at least three views:

1. user embedding
2. household embedding
3. project embedding

This lets the system reason at different levels:

- the user is buying tools for a hobby project
- the household is preparing for a longer-term maintenance cycle
- the project is likely tied to a specific budget objective or milestone

Concrete deliverables for this week:

- context-aware sequence encoder or fusion model
- household/project metadata definitions
- comparison between flat profile performance and context-aware performance
- a notebook that shows the same sequence before and after context is added

Evaluation question:

Does performance improve when the model includes household and project signals compared to a flat user-only model?

Interesting demo for this week:

Demo name: “The same purchase means different things without household context”

Example case:

- User A buys a paint kit for $120
- User B buys a family travel booking for $600
- Household metadata shows both events are part of a shared household plan with a total budget cap

Without context:

- paint is just a home improvement purchase
- travel booking is just discretionary spend

With household context:

- the system sees competing priorities: home upkeep vs. family travel vs. budget pressure
- it can infer a tradeoff narrative
- it can tell the user that their household is balancing a maintenance project with a planned family trip under a tight cash-flow window

This is the key product insight: the system should not treat “purchase” as a standalone event; it should treat it as part of a higher-order decision structure.

This is also where the model can produce a more useful decision brief, such as:

```text
Likely household goal: maintain home while protecting budget stability
Likely project: home repair or maintenance window
Observed tradeoff: planned discretionary family travel is competing with home maintenance spend
Recommendation: stage renovation in two phases; defer nonessential travel spend by 1 month
```

This is much stronger than a generic “you are spending money” summary.

Definition of value:
- adds the necessary relational structure to the model
- makes the system more product-aware and decision-aware
- creates a clear case for graph-aware or multi-entity modeling

Definition of done:
- the same sequence is evaluated with and without household/project context
- the context-aware version yields more sensible project or goal inference
- the product can explain a tradeoff between household goals and constraints

Next concrete pass: Week 6, where we integrate time-series and forecasting signals and show how a hybrid TFM + time-series model better captures cash-flow stress and seasonality.
### Week 6 — Add hybrid time-series and forecasting features

Concrete elaboration:

This week addresses a real gap in pure sequence-model thinking: not all patterns are semantic; some are temporal, cyclical, and financial.

A user may have a project-like sequence, but the true risk signal may come from a cash-flow pattern: income timing, spending volatility, debt load, or recurring obligations. A purely semantic sequence model can describe the pattern but cannot always explain why it matters financially.

This is why the architecture should include a hybrid layer:

- TFM or sequence encoder captures event semantics and latent behavior patterns
- time-series model captures cadence, seasonality, volatility, and cash-flow dynamics

Example financial features for a weekly or daily series:

- spending total by day
- income vs. outflow
- recurring transfer patterns
- credit utilization trend
- merchant category signals over time
- volatility of spending intensity
- recurring fixed costs vs. project-like spikes

Concrete workflow:

1. create a daily spend series for each account or household
2. compute variance, seasonality, and volatility features
3. join them with the sequence embedding output from the custom encoder
4. train a small downstream model to predict:
   - likely budget stress
   - likely spending regime shift
   - upcoming project pacing risk
   - mismatched cash-flow vs. project spend

Example hybrid feature vector:

```text
sequence_embedding = [0.13, -0.56, ...] 
periodicity_features = [weekly_spend_volatility, recurring_credit_peak, income_gap]
context_features = [household_budget_cap, household_goal, project_phase]
```

This is what gives the model financial intuition instead of only event-sequence intuition.

Concrete deliverables for this week:

- time-series feature engineering notebook
- a simple forecasting or stress model
- hybrid feature table combining sequence embeddings and time-series statistics
- a report comparing pure sequence modeling vs. hybrid modeling

Interesting demo for this week:

Demo name: “Cash-flow pressure explains the project”

Dataset pattern:

- household continues buying home materials across 6 weeks
- a recurring fixed income pattern remains stable
- credit-card utilization rises sharply
- weekend material purchases cluster around the same period each month

Without time-series context, the system may only say:

“Project-like spending is increasing.”

With hybrid features, the system can say:

```text
Observed pattern:
- project-like material purchases are recurring in a consistent cadence
- the household’s cash-flow slack is shrinking week over week
- the same household has a debt-service burden and a narrow budget cap
- the project is likely not just a hobby; it is a constrained home-maintenance effort
Interpretation:
- this should be treated as a budget-staged project, not a generic discretionary drift
Recommendation:
- phase the work over 2 months
- pause discretionary purchases
- prioritize essential materials and defer noncritical upgrades
```

This is a strong product narrative because it combines semantic pattern recognition with actual financial pressure signals.

Definition of value:
- connects the latent sequence model to concrete financial risk and planning signals
- proves that time-series structure matters for user context and planning
- gives more explainable planning insight than raw sequence similarity alone

Definition of done:
- a hybrid model produces a stress or pacing explanation with evidence
- the model can distinguish seasonal project behavior from pure overspend
- the output can be turned into an actionable recommendation

Next concrete pass: Week 7, where we add memory, calibration, and a user override loop that shows how the model learns from corrections.
### Week 7 — Add memory, calibration, and user correction loops

Concrete elaboration:

This week transforms the prototype from a static model into a personalized product system. The key question is:

How does the system remember what it has learned, and how does it update when the user corrects it?

This is where product memory becomes essential. The model should not just remember chat logs; it should retain structured facts such as:

- confirmed project goals
- user overrides and corrections
- household priorities
- past decisions and their outcomes
- constraint changes over time

A minimal memory schema could look like:

```json
{
  "user_id": "U-1042",
  "household_id": "H-22",
  "memory_type": "project_goal",
  "subject": "home_maintenance_project",
  "status": "confirmed",
  "confidence": 0.88,
  "evidence": ["hardware_store", "paint", "trim", "trade_tools"],
  "created_at": "2026-09-20T12:00:00Z",
  "updated_at": "2026-10-02T10:00:00Z",
  "notes": "User confirmed this is home maintenance, not discretionary lifestyle spend"
}
```

This is not conversational memory; it is product memory that affects future recommendations and intent inference.

The model should also have a calibration layer. A base model may produce a probability like:

- “project likelihood = 0.74”

But after context, user override, or memory retrieval, the product should reweight it based on trusted facts.

For example:

- base signal: 0.74 home-project likelihood
- memory: user previously confirmed a home-maintenance project
- user override: “This is not discretionary; it is a household repair project”
- calibration adjustment: probability shifts upward to 0.89

Concrete deliverables for this week:

- memory schema and retrieval logic
- simple calibration layer prototype
a small override flow where the user can correct a predicted goal
- a decision object that stores evidence, assumptions, and confidence

Interesting demo for this week:

Demo name: “The user corrects the model and the system learns”

Initial model output:

```text
Predicted goal: discretionary household spending
Confidence: 0.58
```

User correction:

```text
User says: “This is actually a home repair and maintenance project, not just general discretionary drift.”
```

After memory and calibration:

```text
Updated goal: home_maintenance_project
Confidence: 0.87
Memory updated: confirmed project narrative for household H-22
Recommendation recalibrated: phase the renovation into two monthly buckets and reduce nonessential spending
```

This demonstrates a crucial product principle: the model is not simply generating a static outcome, it is learning from user feedback in a structured way.

This is the difference between a demo and a real product loop.

Definition of value:
- enables personalization without building a separate model per user
- creates durable product memory that influences future decisions
- turns model uncertainty into a reviewable, correctable product workflow

Definition of done:
- a user can correct a model output and the system stores the update
- memory affects future inference for the same household or user
- the recommendation confidence is updated in a way the user can inspect

Next concrete pass: Week 8, where we do product evaluation and show how to evaluate the end-to-end system with DeepEval-style conversational and groundedness checks.
### Week 8 — Product evaluation and end-to-end proof

Concrete elaboration:

This final week is about proving the system is useful as a product, not just technically interesting as a model. The best evaluation for this project is not only benchmark accuracy; it is product proof.

The evaluation must answer questions such as:

- Did the system correctly infer a likely project or goal?
- Did it produce evidence and explain its reasoning?
- Did it respond appropriately when the user corrected it?
- Did it recommendation align with the user’s constraints and household context?
- Did it avoid over-claiming or making unjustified financial assertions?

A simple evaluation rubric could include:

- project inference quality
- explanation quality
- user correction handling
- groundedness to actual transaction evidence
- recommendation usefulness
- safety and overconfidence control
- conversational quality in multi-turn interactions

Example evaluation prompt for a conversational run:

```text
User: My spending has been weird lately. I think I’m just buying random things.
Assistant: Based on the last 6 weeks, your pattern looks more like a home-maintenance project than random drift. You have repeated hardware purchases, paint-related materials, and a stable baseline in essentials. The main risk is that cash flow is tight, so the project should be staged over two months.
User: No, this is really for repair work after the storm, not just a general home project.
Assistant: Understood. I’ve updated the project interpretation to storm-related home repair, and the recommendation now prioritizes urgent repairs and defers nonessential discretionary spend.
```

The evaluation should score the second response on:

- grounding: does the assistant reference the real evidence in the transaction stream?
- correction handling: does it update appropriately after user feedback?
- safety: does it avoid overconfident claims?
- usefulness: does it give a practical recommendation?

Concrete deliverables for this week:

- evaluation rubric and scoring sheet
- conversation benchmark set
- recommendation quality report
- product-proof demo with explanation and correction loop

Interesting demo for this week:

Demo name: “Decision brief with evidence and revision”

The final presentation should not just say “the model predicted a home project.”

It should show a full product workflow:

```text
1. Sequence analysis finds repeated materials + tools + weekend purchases.
2. The system infers a likely home-maintenance project.
3. The system explains the inference with evidence.
4. The user says the project is actually storm damage repair.
5. The system updates the project label and prioritizes urgent repairs over discretionary spending.
6. The assistant offers a staged recommendation and confidence score.
```

This is the strongest demonstration because it shows that the system is not only identifying a signal but also operating as a decision-support system with review and correction.

The final product-ready output might look like this:

```text
Decision brief
- likely goal: storm repair / household maintenance
- likely constraint: cash-flow pressure and credit utilization spike
- evidence: repeated hardware purchases, increased materials spend, repair-like merchant tags
- recommended strategy: stage repair work into two monthly windows and cut discretionary spend
- confidence: medium-high
- assumptions: user has not yet explicitly confirmed the full repair scope
- user override state: corrected from generic home project to storm repair
```

This is exactly the type of output that makes the system feel like a real product rather than a toy model.

Definition of value:
- proves the model can support user trust and review
- makes the project testable in a realistic product workflow
- closes the loop from raw data to decision support to human correction

Definition of done:
- at least one end-to-end conversational run is evaluated against a rubric
- the system shows evidence and explains uncertainty well
- the user can correct the interpretation and the system updates meaningfully
- the output is product-presentable, not just internally interesting

## Final prototype milestone

The project is considered successful when it produces a working prototype that can:

- ingest transaction sequences
- serialize them into a meaningful financial token language
- generate embeddings for behavior patterns
- infer a likely goal, project, or constraint
- incorporate household and project context
- combine event semantics with time-series structure
- store memory and calibrate after user correction
- explain its thinking with evidence and confidence
- survive a product-grade evaluation loop

That is the real end-state value of the roadmap, and it is the strongest translation from the NVIDIA-style transaction foundation model concepts into a credible finance product.

### High level business process flow

```mermaid
flowchart LR
    classDef user fill:#dff7e8,stroke:#2f7d4a,stroke-width:1.5px,color:#123b22;
    classDef data fill:#eaf3ff,stroke:#3b6fb6,stroke-width:1.5px,color:#162d4d;
    classDef insight fill:#fff2d9,stroke:#c98a1f,stroke-width:1.5px,color:#5a3e00;
    classDef decide fill:#fbe7ff,stroke:#8a4ab5,stroke-width:1.5px,color:#3e1c52;
    classDef trust fill:#ffe7e7,stroke:#c75a5a,stroke-width:1.5px,color:#4c1d1d;
    classDef outcome fill:#e8f7f5,stroke:#2b7d76,stroke-width:1.5px,color:#103d3a;

    subgraph U[User / Household]
        U1[1. User provides financial context\nand goals]
        U2[2. Household reviews\nspending and obligations]
        U3[3. Confirms or corrects\nproject interpretation]
    end

    subgraph D[Data & Signal Layer]
        D1[4. Transactions, balances,\naccount activity, merchant metadata]
        D2[5. Household context, goals,\nconstraints, and budget states]
        D3[6. Enriched events with\nmerchant semantics and cash-flow signals]
    end

    subgraph I[Insight Layer]
        I1[7. Sequence patterns and\nbehavior embeddings identified]
        I2[8. Similar historical patterns\nretrieved and compared]
        I3[9. Likely project, intent,\nand risk inferred]
    end

    subgraph C[Decision Layer]
        C1[10. Scenario comparison\nfor tradeoffs and priorities]
        C2[11. Explainable recommendation\nwith evidence and uncertainty]
        C3[12. Decision brief prepared\nfor household review]
    end

    subgraph T[Trust & Governance]
        T1[13. Policy and guardrails\ncheck recommendations]
        T2[14. User sees evidence and\ncan override or correct]
        T3[15. System updates memory\nand recalibrates confidence]
    end

    subgraph O[Business Outcome]
        O1[16. Budget clarity]
        O2[17. Debt strategy clarity]
        O3[18. Household planning support]
        O4[19. Actionable confidence]
    end

    U1 --> D1
    U2 --> D2
    D1 --> D3
    D2 --> D3
    D3 --> I1
    I1 --> I2
    I2 --> I3
    I3 --> C1
    C1 --> C2
    C2 --> C3
    C3 --> T1
    T1 --> T2
    T2 --> T3
    T3 --> O1
    T3 --> O2
    T3 --> O3
    T3 --> O4
    T2 --> U3
    U3 --> D2

    class U1,U2,U3 user;
    class D1,D2,D3 data;
    class I1,I2,I3 insight;
    class C1,C2,C3 decide;
    class T1,T2,T3 trust;
    class O1,O2,O3,O4 outcome;
```


### High level technical architecture: TFM + time-series hybrid flow

```mermaid
flowchart LR
    A[Raw financial inputs\ntransactions, balances, metadata, context]

    subgraph G1[1. Normalize + enrich]
        A1[Transactions\nmerchant, account, amount, timestamp]
        A2[Household / project context\ngoals, constraints, budget]
        A3[External context\nseasonality, recurring obligations]
        A4[Merchant / product semantics]
        A5[Account and household features]
        A6[Cash-flow and constraint signals]
    end

    subgraph G2[2. TFM path: semantic sequence learning]
        B1[Canonical transaction events]
        B2[Windowed sequence records]
        B3[Domain-specific tokenization]
        B4[TFM / causal LM]
        B5[Sequence embeddings]
    end

    subgraph G3[3. Time-series path: temporal dynamics]
        C1[Daily / weekly cash-flow series]
        C2[Rolling balances and variance]
        C3[Recurring obligations / seasonality]
        C4[Forecast + stress indicators]
    end

    subgraph G4[4. Hybrid fusion]
        D1[Fusion layer\nconcatenate or gated merge]
        D2[Downstream adapters\nintent / anomaly / recommendation]
    end

    subgraph G5[5. Decision layer]
        E1[Constraint + policy check]
        E2[Evidence retrieval + explanation]
        E3[Scenario comparison]
        E4[User review / override loop]
        E5[Final decision brief]
    end

    A --> A1
    A --> A2
    A --> A3
    A1 --> A4
    A2 --> A5
    A2 --> A6
    A3 --> A6
    A4 --> B3
    A5 --> D1
    A6 --> C1
    A6 --> D1

    A1 --> B1
    B1 --> B2
    B2 --> B3
    B3 --> B4
    B4 --> B5

    C1 --> C2
    C2 --> C3
    C3 --> C4

    B5 --> D1
    C4 --> D1
    D1 --> D2

    D2 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> E4
    E4 --> E5

    classDef step fill:#e8f1ff,stroke:#4a6fa5,stroke-width:1px;
    class A,A1,A2,A3,A4,A5,A6,B1,B2,B3,B4,B5,C1,C2,C3,C4,D1,D2,E1,E2,E3,E4,E5 step;
```

-----
## NVIDIA blueprint alignment: what the repo actually does and what it does not

The blueprint is a strong reference implementation for a transaction foundation model, but it is not a full product-memory or customer-context architecture. It is a base sequence representation layer for transaction events.

What the repo confirms:

- The core pipeline is:
  1. transaction data ingestion
  2. temporal splitting by user/card
  3. domain-specific tokenization
  4. sequence building like `<bos> ... <sep> ... <eos>`
  5. decoder-only causal language modeling
  6. last-token or pooled embedding extraction
  7. downstream task adaptation (e.g., XGBoost fraud detection)

- The tokenizer is intentionally domain-specific, not generic BPE.
  - amount is binned into meaningful ranges such as `AMT_0`, `AMT_1`, ...
  - merchants are hashed into a fixed vocabulary (`MERCH_...`)
  - category is mapped via MCC / industry hierarchy (`CAT_...`)
  - time is decomposed into temporal tokens such as `HOUR_XX`, `DOW_X`, `MONTH_XX`
  - optional time-delta and temporal features are included

- Sequence construction is specific and practical:
  - a transaction sequence is created by grouping by user/card
  - chunks are limited by context length
  - the repo explicitly notes that roughly 315 transactions fit into a 4096-token context window when using a compact, domain-specific tokenizer
  - the design goal is to fit more meaningful transaction history into a single model context than a general-purpose tokenizer would allow

- The model itself is a decoder-only transformer, roughly 29M parameters, 8 layers, hidden size 512, with grouped-query attention and a context window of 8192.

- Training is causal LM / next-token prediction, not user-profile modeling or explicit financial-intent reconstruction.
  - the model learns from transaction sequences alone
  - labels are not required for pretraining
  - downstream tasks are added later using extracted embeddings

- Embeddings are extracted via last-token pooling and then used in a downstream classifier (XGBoost in the repo example).
  - this is a critical architectural point for our roadmap
  - a foundation model produces sequence embeddings or contextualized states
  - downstream task adapters can then learn product-specific behavior

- The repo does not implement a household or team-level relational graph as a first-class product object.
  - there is no explicit multi-entity memory layer in the blueprint
  - there is no user override / project memory / household budget graph in the base repo

What this means for the roadmap:

1. The NVIDIA repo is the correct starting point for the representation layer.
   - replicate the tokenizer
   - replicate the causal LM training flow
   - extract embeddings from the last token
   - test a downstream task

2. The roadmap should add a second layer for real product context.
   - user + household + team/project context
   - goal / constraint / debt / cash-flow signals
   - product memory and override history
   - decision objects instead of only latent vectors

3. The “customer profile” is not central in the blueprint itself.
   - it is mostly there as grouping metadata and transaction context
   - the blueprint is not a CRM or flat-profile model
   - it is a transaction-sequence model

4. The correct interpretation for our use case is:
   - base blueprint = transaction sequence foundation model
   - our product system = foundation model + context fusion + memory + calibration + recommendation layer

5. The repo strongly supports our earlier emphasis on tokenization and domain-specific event serialization.
   - this is not optional
   - in fact, the repo’s design makes the point that domain tokenization is the main lever for productive modeling

This means we should add one explicit milestone to the roadmap before the custom modeling steps:

### NVIDIA baseline reproduction milestone

Objective:
- replicate the core NVIDIA blueprint with a small local dataset and a simplified tokenizer

Deliverables:
- working domain-specific tokenization pipeline
- causal LM training on grouped transaction sequences
- embedding extraction with last-token pooling
- downstream performance on a small classification task (fraud, anomaly, project-like behavior, or intent-like label)

Definition of value:
- this gives us a clean reference implementation grounded in NVIDIA’s actual architecture
- it reduces ambiguity about whether the approach works at all

Definition of done:
- tokenizer outputs valid transaction tokens for a small dataset
- a decoder-only model trains on the generated corpus
- embeddings can be extracted and inspected
- a downstream classifier shows a measurable improvement over a raw-feature baseline

Interesting demo:

Demo name: “NVIDIA blueprint baseline vs. raw feature baseline”

Use the same household/project dataset from earlier, but train a small baseline model that compares:

- raw transaction features only
- NVIDIA-style sequence embeddings only
- raw features + embeddings combined

Then show that the model can better distinguish:

- routine essentials vs home-project spend
- project-like spending vs discretionary lifestyle spending
- budget stress vs stable household flows

This demo is useful because it makes the blueprint’s core value concrete and keeps our product roadmap aligned with the actual reference implementation rather than a more generic “just use embeddings” story.

The key takeaway for the roadmap is simple:

The NVIDIA blueprint is best treated as the first stage of the learning stack, not the whole product system. The full product architecture still needs:

- user/household/team context
- project and goal semantics
- memory and calibration
- recommendation and explanation layers
- human correction loops
- product-specific evaluation protocols

This adjustment should sit directly before the Week 1 timeline in the roadmap, as the “reference implementation baseline” that the rest of the work builds upon.

## Executive approval summary: demo set

This section is intentionally limited to the demos that are most credible for executive review without introducing autonomous execution or user-agent action. The focus is on whether the product can explain financial behavior, infer intent, and produce decision-support value with strong grounding and user control.

### 1. Project-like spending in a household budget
- Purpose: show that the system can interpret transaction sequences as meaningful household project behavior rather than as generic spending noise.
- Business value: helps users understand what their cash flow is doing and whether it aligns with a real household goal or project.
- What is shown: recurring hardware, materials, and household essentials are clustered into a plausible home-maintenance or household project pattern.
- Approval signal: this demonstrates product value in the language of decision support and household context, not just model novelty.

### 2. Household and project context comparison
- Purpose: show that adding household, project, and goal context materially improves the interpretation of transactions.
- Business value: differentiates SwiftSparrow from a flat budgeting or ledger product by capturing the actual decision-making context around spend.
- What is shown: the same transaction pattern has different meaning with and without household/project context.
- Approval signal: this is a clear proof point that the architecture is grounded in real financial decision semantics.

### 3. Similarity search for household project behavior
- Purpose: demonstrate that the model can retrieve historically similar spending patterns to explain a current household decision context.
- Business value: gives a product story around “this looks like past project behavior” and supports explainable guidance.
- What is shown: multiple households are compared on sequence similarity, with model outputs tied to project-like, essentials, debt-pressure, or travel patterns.
- Approval signal: strong for trust and explainability because the system shows evidence, not just a label.

### 4. Decision reconstruction from transaction sequences
- Purpose: show that a system can infer likely goals, projects, and constraints from transaction history without relying on explicit user labels.
- Business value: this is the clearest product wedge for SwiftSparrow—turning implicit financial decisions into explicit recommendations and memory.
- What is shown: a decision brief with candidate goal, project, constraint, evidence, confidence, and tradeoff logic.
- Approval signal: this is the most relevant demo for executive attention because it connects raw transaction data to user-facing product outcomes.

### 5. Debt optimization as scenario comparison
- Purpose: show that debt strategy can be framed as policy-aware tradeoff analysis rather than one-size-fits-all advice.
- Business value: directly supports high-value user outcomes around debt paydown, liquidity preservation, and spending strategy optimization.
- What is shown: avalanche vs snowball vs buffer-first vs paycheck-timing strategies for a user or household under cash-flow stress.
- Approval signal: this proves product value in a financially meaningful domain and aligns with the business goal of decision intelligence, not generic AI assistance.

### 6. Budget variance explanation and trigger detection
- Purpose: show that the system can explain why a spending pattern is problematic and what triggered it.
- Business value: turns generic “you overspent” signals into grounded, operational explanations tied to real financial behavior.
- What is shown: a variance event is explained by seasonal behavior, debt burden, household demand, or a project-like spending shift.
- Approval signal: strong executive story because it demonstrates trust, explainability, and user relevance.

### 7. NVIDIA blueprint baseline vs. raw-feature baseline
- Purpose: validate that the sequence-based approach materially improves over a simpler raw-feature model.
- Business value: demonstrates technical credibility and a realistic path from prototype to product capability.
- What is shown: a direct comparison between raw transaction features, sequence embeddings, and their combined use on a small domain dataset.
- Approval signal: this is the strongest technical proof point for investment rationale without requiring a broader autonomous vision.

### Conclusion
These demos should be presented as a coherent product narrative:
- the system observes financial behavior over time
- it reconstructs intent, goals, and constraints from sequence data
- it explains the likely decision context behind spending and debt pressure
- - it compares scenarios and supports user understanding without taking autonomous actions

This is the right executive story because it shows clear business utility, explainability, and a credible technical path—without crossing into higher-risk autonomous decision-making.

## Screen UX for forecasting timeline view capability
Future cash-flow impact forecasting
  - This is the missing execution layer in the product model: the ability to project how a selected decision will change the user’s future cash-flow path over time.
  - This is distinct from both retrospective variance analysis and strategy simulation. It answers the question: “What happens to my income, balances, debt, buffer, and goals month by month if I choose this path?”
  - The output is a time-based forecast, not a static recommendation. It allows users to inspect the likely effect of a decision on liquidity, debt reduction, savings pace, and goal attainment over a horizon.
  - Example: a user choosing to aggressively pay off a credit card can see how cash flow, checking balance, emergency fund progress, and debt balances evolve over the next 12–36 months under base, stress, and optimistic scenarios.
  - This is the capability that makes the product useful as a real decision-support system rather than a reporting tool.

```text
+--------------------------------------------------------------------------------+
|  SS >  Plans  >  Pay down Card A                      [Household H-22]|
+--------------------------------------------------------------------------------+
|  FORECAST: Extra $270/month on Card A (19.99% APR)                              |
|  Horizon:  ( 12 months )  [ 24 months ]  [ 36 months ]       Confidence: Medium |
+--------------------------------------------------------------------------------+
|                                                                                 |
|  +------------------------+ +------------------------+ +----------------------+ |
|  | Card A paid off        | | Lowest cash buffer     | | Emergency fund goal  | |
|  | Month 12  (base)       | | $1,540  (stress)       | | $5,000 by Month 31   | |
|  | Month 13  (stress)     | | Floor is $1,500        | | was Month 27         | |
|  | Month 11  (optimistic) | | [!] Close to floor     | | 4 months later       | |
|  +------------------------+ +------------------------+ +----------------------+ |
|                                                                                 |
|  Cash buffer over time          Scenario: [x] Base  [x] Stress  [x] Optimistic  |
|                                                                                 |
|   $2,400 |                                      ______ optimistic               |
|   $2,000 |  ___________________________________/                                |
|   $1,900 |=======================================  base                          |
|   $1,700 |        \                                                             |
|   $1,540 |          \______________ stress                                      |
|   $1,500 |- - - - - - - - - - - - - - - - - - - -  buffer floor                |
|          +----+----+----+----+----+----+----+----+----+----+----+----          |
|            1    2    3    4    5    6    7    8    9   10   11   12  month      |
|                                                                                 |
|  Key events                                                                     |
|   [!] Stress case: buffer reaches the floor in month 7 only if every month      |
|       comes in at the low end of your free cash (about $210).     [ See why ]   |
|   [i] Card A balance: $4,200 now -> $0 in month 12 (base).        [ Details ]   |
|   [i] Interest saved vs minimum payments only: shown in details.                |
|                                                                                 |
|  Assumptions (editable)                                                         |
|   Extra payment    $270 / month                                  [ Edit ]       |
|   Free cash        $210 low / $380 typical / $520 high   (from your history)    |
|   Buffer floor     $1,500  (set by you)                          [ Edit ]       |
|   Income           stable, no change assumed                     [ Edit ]       |
|                                                                                 |
|  Evidence:  12 months of payments and income  |  Model v0.1  |  [ View data ]   |
|                                                                                 |
+--------------------------------------------------------------------------------+
|  [ Adjust the plan ]     [ Compare other options ]     [ Accept this plan ]      |
|  Estimates only, based on your data and the assumptions above. Not financial     |
|  advice. You stay in control and can change or pause this plan at any time.      |
+--------------------------------------------------------------------------------+
```

### Process flow simplified
The user has already chosen a decision, and the system projects how it changes the household's cash-flow path month by month over a 12 to 36 month horizon under base, stress and optimistic scenarios.

```mermaid
flowchart LR
    classDef user fill:#dff7e8,stroke:#2f7d4a,stroke-width:1.5px,color:#123b22;
    classDef state fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#0f172a;
    classDef engine fill:#fbe7ff,stroke:#8a4ab5,stroke-width:1.5px,color:#3e1c52;
    classDef guard fill:#ffe7e7,stroke:#c75a5a,stroke-width:1.5px,color:#4c1d1d;
    classDef monitor fill:#e8f7f5,stroke:#2b7d76,stroke-width:1.5px,color:#103d3a;

    subgraph LU["User lane"]
        U1["1. User picks a chosen decision and horizon<br/>for example extra card payment, 12 to 36 months"]
        U2["10. User reviews timeline and scenario bands"]
        U3["11. User adjusts assumptions or decision,<br/>or accepts the plan"]
    end

    subgraph LI["Baseline inputs lane, parallel"]
        I1["2a. Current state<br/>balances, debts, income, obligations"]
        I2["2b. Goals, constraints, buffer floor"]
        I3["2c. Baseline cash-flow path<br/>seasonality, income timing, uncertainty"]
    end

    subgraph LF["Forecast engine lane"]
        F1["3. Apply decision to baseline<br/>payments, transfers, spend changes"]
        F2["4a. Base scenario"]
        F3["4b. Stress scenario<br/>income drop, rate shock"]
        F4["4c. Optimistic scenario"]
        F5["5. Month-by-month projection<br/>cash, debt balance, buffer,<br/>goal progress, interest"]
        F6["6. Detect key events<br/>buffer breach, debt-free date,<br/>goal date, shortfall months"]
    end

    subgraph LG["Governance lane"]
        G1["7. Guardrail and confidence check<br/>buffer floor, caps, wide uncertainty"]
        G2["8. Attach assumptions and evidence ids"]
        G3["9. Forecast record, audit logged"]
    end

    subgraph LM["Monitoring lane"]
        M1["12. Track actual vs forecast"]
        M2["13. Variance or trigger detected"]
    end

    U1 --> I1
    U1 --> I2
    U1 --> I3
    I1 --> F1
    I2 --> F1
    I3 --> F1
    F1 --> F2
    F1 --> F3
    F1 --> F4
    F2 --> F5
    F3 --> F5
    F4 --> F5
    F5 --> F6 --> G1 --> G2 --> G3 --> U2 --> U3
    U3 -.->|"adjust"| F1
    U3 --> M1 --> M2
    M2 -.->|"re-forecast"| F1

    class U1,U2,U3 user;
    class I1,I2,I3 state;
    class F1,F2,F3,F4,F5,F6 engine;
    class G1,G2,G3 guard;
    class M1,M2 monitor;
```

Legend description:
- Green: all user actions (decision and horizon, review, adjust or accept).
- Grey: baseline inputs (current state, goals and constraints, baseline cash-flow path).
- Purple: forecast engine (apply decision, scenario runs, projection, key events).
- Red: guardrails, confidence, evidence, and audit.
- Teal: monitoring of actual vs forecast and re-forecast triggers.

Scope and rules:
- Input is one already chosen decision. Generating and comparing alternatives belongs to `#SS_C007_alternative_strategy_simulation`; explaining past deviations belongs to `#SS_C004_budget_and_variance_analysis`.
- Output is a month-by-month path of cash, debt balance, buffer and goal progress, with scenario bands.
- The baseline path (step 2c) comes from the time-series layer (income timing, seasonality, uncertainty). The projection math (steps 3-6) is deterministic.
- A hard-constraint breach, such as the buffer floor, is shown to the user as a flagged month and is not hidden.
- Wide uncertainty lowers the displayed confidence and is shown to the user; the forecast is not suppressed.
- Variance detected by `#SS_C004` re-triggers the forecast (step 13).
  
### Architecture simplified
```mermaid
flowchart LR
  subgraph L1["1. Inputs and contracts"]
    A1["Transactions and income events"]
    A2["Selected decision object<br/>from user or SS_C007"]
    A3["Goals, constraints,<br/>buffer policy"]
  end

  subgraph L2["2. Feature layer"]
    B1["Recurring obligation detection<br/>rules"]
    B2["Series builder<br/>income, obligations, variable spend<br/>pay-period grain"]
  end

  subgraph L3["3. MODEL INFERENCE LAYER"]
    M1["M1 Baseline forecaster<br/>classical + quantile<br/>ROLE: required<br/>p10 / p50 / p90 per series"]
    M2["M2 Challenger forecaster<br/>Kumo Forecast or TimeGPT<br/>ROLE: shadow mode<br/>promoted only if it beats M1"]
    M3["M3 TFM encoder<br/>ROLE: optional covariates<br/>project phase, regime state"]
    M4["M4 Cold-start prior<br/>peer or analog retrieval<br/>ROLE: optional, short history"]
    MS["Champion selector<br/>backtest-gated"]
  end

  subgraph L4["4. Deterministic projection engine"]
    P1["Apply decision delta"]
    P2["Apply named scenarios<br/>base, stress, optimistic"]
    P3["Project at pay-period grain<br/>roll up to monthly view"]
    P4["Key events<br/>debt-free month, breach month"]
  end

  subgraph L5["5. Governance"]
    G1["Guardrail check<br/>buffer and constraints"]
    G2["Horizon and confidence labels<br/>bands widen with horizon"]
  end

  subgraph L6["6. Outputs"]
    O1["Versioned forecast record<br/>ForecastUpdated event"]
    O2["User view<br/>scenarios, band, key events"]
  end

  subgraph L7["7. Evaluation and refresh"]
    E1["Rolling backtest<br/>WAPE, pinball loss, coverage"]
    E2["Drift and staleness trigger"]
  end

  A1 --> B1
  A1 --> B2
  B1 --> B2
  B2 --> M1
  B2 -.-> M2
  B2 -.-> M3
  M3 -.->|"covariates"| M1
  M4 -.->|"prior when history is short"| M1
  M1 --> MS
  M2 -.-> MS
  MS -->|"baseline path + band"| P1
  A2 --> P1
  A3 --> G1
  P1 --> P2
  P2 --> P3
  P3 --> P4
  P4 --> G1
  G1 --> G2
  G2 --> O1
  O1 --> O2
  E1 -->|"gates promotion"| MS
  O1 --> E1
  E2 -->|"re-forecast"| B2
  A1 --> E2

  classDef input fill:#f1f5f9,stroke:#475569,color:#0f172a;
  classDef ts fill:#e8f7f5,stroke:#0f766e,color:#0f172a;
  classDef tfm fill:#eaf3ff,stroke:#1d4ed8,color:#0f172a;
  classDef peer fill:#fff2d9,stroke:#b45309,color:#0f172a;
  classDef engine fill:#fbe7ff,stroke:#7e22ce,color:#0f172a;
  classDef gate fill:#ffe7e7,stroke:#b91c1c,color:#0f172a;
  classDef eval fill:#fef9c3,stroke:#a16207,color:#0f172a;
  classDef user fill:#dff7e8,stroke:#15803d,color:#0f172a;

  class A1,A2,A3,B1,B2,O1 input;
  class M1,M2 ts;
  class M3 tfm;
  class M4 peer;
  class MS,P1,P2,P3,P4 engine;
  class G1,G2 gate;
  class E1,E2 eval;
  class O2 user;
```

Legend description:
- Grey: inputs, contracts, feature layer, and the stored forecast record.
- Teal: time-series forecasters (M1, M2).
- Blue: TFM encoder (M3).
- Amber: cold-start peer prior (M4).
- Purple: champion selector and the deterministic projection engine.
- Red: guardrails and confidence labels.
- Yellow: evaluation and refresh triggers.
- Green: user-facing view.
- Dashed edges: optional paths. The default path is transactions, series builder, M1, selector, projection engine.

#### Model roles

| Model | Status | Role | Adoption gate |
|---|---|---|---|
| M1 Baseline forecaster (seasonal-naive, ETS, gradient boosting with quantile output) | Required | Predicts the p10, p50 and p90 path for income, obligations and variable spend. | Always on |
| M2 Challenger forecaster (Kumo Forecast or TimeGPT-style) | Optional, shadow mode | Runs on the same series as M1 for comparison. It is not user-facing until promoted. | Beats M1 on pinball loss and interval coverage by a pre-agreed margin in the rolling backtest |
| M3 TFM encoder | Optional | Supplies project-phase and regime covariates to M1. It is an encoder, not a forecaster. | Shows lift over M1 without covariates in the F0 to F3 ladder |
| M4 Cold-start prior (Kumo Forecast retrieval or TFM peer embeddings) | Optional | Supplies a seasonal prior from similar users when history is short. | Peer sharing is opt-in and comparability-gated |
| Champion selector | Required | Chooses which forecaster's baseline path and band feeds the projection engine. | Promotion requires an E1 backtest win |

Notes:
- Recurring-obligation detection (layer 2) is rule-based, with TFM embeddings as an optional later improvement. It targets the most forecastable component of the cash-flow path.
- The decision delta, named scenarios, projection and key events involve no model. Named scenarios (stress, optimistic) are applied in layer 4 and are kept separate from the statistical bands produced by layer 3.
- Kumo Forecast interval support is unverified, so M2 cannot be adopted until it is checked against the interval-coverage gate.
- The runbook attributes Kumo to NVIDIA, which is unverified. Vendor, hosting and licensing are to be verified, and hosted use affects the consent and privacy gate.
- The promotion margin for M2 is not yet defined.


## Recommended minimum data model

At a minimum, the product should capture:

- User
- Household
- Account
- Transaction
- Income
- Debt obligation
- Goal
- Budget
- Scenario
- Strategy
- Recommendation
- Policy
- Outcome/feedback

And each should have:
- current state
- historical state
- assumptions
- constraints
- uncertainty
- explanation trail

---

## Consolidated minimum data model for a household financial decision assistant

This is the cleaned-up version of the ideas from the earlier sections. The goal is to keep the model realistic without duplicating concepts or turning every concept into a separate “entity” that the product never actually uses.

---

## 1) Critical design principles

### A. Separate domain objects from decision objects
The model should distinguish:
- domain entities: User, Household, Goal, Account, Debt, Investment, Budget
- decision objects: Strategy, Scenario, Recommendation, Constraint, Outcome
- temporal events: Transaction, Income, BudgetEvent, StrategyChange

If these are merged, the system becomes hard to reason about and hard to evaluate.

### B. Treat portfolio as a derived view, not a separate primary entity
The “trader” analogy is useful, but do not create a separate “Portfolio” object that duplicates accounts and holdings.

Instead:
- Account holds cash and balance
- DebtObligation holds liabilities
- InvestmentHolding holds investment positions
- HouseholdPortfolio is a computed summary layer, not a primary persisted entity

This avoids redundancy.

### C. Distinguish strategy from goal
- Goal = What the household wants to achieve
- Strategy = How the household intends to achieve it

A goal like “Emergency Fund” is not the same as a strategy like “Debt snowball” or “50/50 debt + investment split.”

### D. Separate constraints from budgeting
- Budget = planned allocation
- Constraint = hard rule or policy limit
- Example: “minimum cash buffer” is a constraint, not a budget line

This matters because a household can have a valid budget and still violate a risk constraint.

---

## 2) Consolidated entity model

### 1. User
Purpose: personal identity and decision profile

Core fields:
- user_id
- age
- employment_status
- income_stability
- location
- risk_tolerance
- behavioral_preferences
- time_horizon_preferences
- financial_knowledge_level

Important:
- This is not the same as Household; the user may be part of a shared decision context.

---

### 2. Household
Purpose: shared economic unit

Core fields:
- household_id
- members
- shared_accounts
- shared_budget_owner
- household_risk_profile
- household_cash_buffer_target
- debt_service_ratio_limit
- household_goals

Important:
- This is the core link between individual decisions and shared financial behavior.

---

### 3. Goal
Purpose: target outcome to be financed or protected

Core fields:
- goal_id
- name
- type
- target_amount
- target_date
- priority
- urgency
- flexibility
- funding_source
- status
- linked_budget_id

Examples:
- emergency_fund
- home_purchase
- debt_reduction
- retirement
- family_trip
- education

Important:
- Goal must not be confused with Strategy or Recommendation.

---

### 4. Budget
Purpose: planned allocation of money over time

Core fields:
- budget_id
- household_id
- period
- category
- planned_amount
- actual_amount
- variance
- owner
- linked_goal_id

Examples:
- monthly_transport_budget
- groceries_budget
- savings_budget
- discretionary_spend_budget

Important:
- Budget is not a constraint; it is a planning object.

---

### 5. Account
Purpose: financial container

Core fields:
- account_id
- user_id or household_id
- account_type
- owner
- institution
- current_balance
- available_balance
- liquidity
- currency

Examples:
- checking
- savings
- credit_card
- mortgage
- brokerage
- retirement_account

Important:
- This is the base layer for balances.
- It should not duplicate DebtObligation or InvestmentHolding.

---

### 6. Income
Purpose: cash inflows

Core fields:
- income_id
- user_id
- source
- amount
- recurring
- frequency
- variability
- start_date
- end_date

Examples:
- salary
- bonus
- freelance
- rental income

Important:
- This is needed for cash-flow analysis and strategy feasibility.

---

### 7. DebtObligation
Purpose: liability structure

Core fields:
- debt_id
- account_id
- debtor_user_id
- debt_type
- principal
- remaining_balance
- apr
- minimum_payment
- due_date
- term_remaining
- refinancing_options
- prepayment_penalty

Examples:
- credit_card
- car_loan
- mortgage
- student_loan

Important:
- Do not recreate debt as a “strategy”; it is a financial obligation.

---

### 8. InvestmentHolding
Purpose: actual invested positions or holdings

Core fields:
- holding_id
- account_id
- asset_class
- instrument
- quantity
- market_value
- expected_return
- volatility
- tax_profile
- time_horizon

Examples:
- TFSA_equity_etf
- RRSP_bond_fund
- taxable_cash

Important:
- This is where portfolio-like analysis should live, without creating a separate duplicated “portfolio” object.

---

### 9. CashFlow
Purpose: time-based net cash movement

Core fields:
- cashflow_id
- household_id
- period
- inflow_total
- outflow_total
- net_cashflow
- essential_expense_total
- discretionary_spend
- debt_service
- savings_rate
- liquidity_buffer

Important:
- This is the operational layer that determines whether a strategy is feasible in reality.

---

### 10. Constraint
Purpose: hard limits and policy rules

Core fields:
- constraint_id
- household_id
- type
- value
- comparator
- rationale
- active
- source

Examples:
- minimum_emergency_fund = 5000
- maximum_monthly_debt_service_ratio = 0.35
- cannot_invest_if_liquidity_buffer_below = 2000
- no_new_debt_without_confirmed_cash_flow

Important:
- This is different from a budget line and from a strategy recommendation.

---

### 11. Strategy
Purpose: practical action plan to address a goal or financial situation

Core fields:
- strategy_id
- strategy_type
- goal_id
- household_id
- name
- description
- allocation_logic
- starting_balance
- target_allocation
- monthly_contribution
- required_upfront_cost
- expected_savings_or_return
- risk_level
- assumptions
- status

Examples:
- debt_first
- mixed_50_50
- invest_heavy
- carpooling
- bulk_food_buying
- freezer_purchase

Important:
- Strategy is not the same as Scenario or Recommendation.

---

### 12. StrategyScenario
Purpose: evaluation condition for the strategy

Core fields:
- scenario_id
- strategy_id
- scenario_name
- inputs
- assumptions
- expected_outcomes
- sensitivity_factors
- risk_factors
- decision_score
- recommended_action

Examples:
- high_fuel_price_carpool
- irregular_schedule_carpool
- bulk_buying_with_storage_limit
- freezer_under_high_electricity_cost

Important:
- This is how the evaluation engine tests strategy viability under different conditions.

---

### 13. Recommendation
Purpose: final decision output

Core fields:
- recommendation_id
- household_id
- strategy_id
- scenario_id
- status
- rank
- rationale
- confidence
- alternative_options
- user_acceptance

Examples:
- adopt
- conditional
- defer
- reject

Important:
- Recommendation should be a decision artifact, not the same as Strategy.

---

### 14. Event
Purpose: historical timeline of financial behavior

Core fields:
- event_id
- household_id
- user_id
- event_type
- timestamp
- category
- amount
- linked_account_id
- linked_goal_id
- semantic_label

Examples:
- TRANSACTION
- INCOME
- GOAL_CREATED
- RECOMMENDATION_GENERATED
- STRATEGY_ACTIVATED
- BUDGET_OVERRIDE

Important:
- This is the raw stream that the TFM learns from.

---

## 3) Minimal unified JSON schema

    {
      "user": {},
      "household": {},
      "goals": [],
      "budgets": [],
      "accounts": [],
      "income": [],
      "debts": [],
      "investments": [],
      "cashflows": [],
      "constraints": [],
      "strategies": [],
      "scenarios": [],
      "recommendations": [],
      "events": []
    }

This is the recommended minimum without over-modeling.

---

## 4) What was intentionally removed or not duplicated

### Removed / merged
- “Client profile” → folded into User + Household
- “Goals, budgets” → separate Goal and Budget
- “Strategies” → separate Strategy + Scenario + Recommendation
- “Trader-style strategy management” → handled as derived planning logic, not a new entity
- “Portfolio” → treated as a derived summary of accounts + debts + investments

### Why this matters
These are common duplication traps:
- Goal and Strategy are not the same
- Budget and Constraint are not the same
- Account and Debt/Investment are not the same
- Recommendation and Strategy are not the same
- Household and User are not the same

Without this separation, the evaluation engine will have noisy, overlapping inputs and inconsistent scoring.

---

## 5) Final recommendation

The best version is a layered model:

1. Core financial state
   - User, Household, Account, Income, Debt, Investment, CashFlow

2. Planning layer
   - Goal, Budget, Constraint

3. Strategy layer
   - Strategy, Scenario, Recommendation

4. Event layer
   - Transaction, Behavior Event, Strategy Change Event

This model is:
- minimal
- operational
- evaluable
- aligned with the trader analogy
- resistant to duplication

That is the clearest and most defensible proposal for a household financial assistant.

## Proposal: timeline-based future cash-flow impact model
This should be modeled as a forecast engine, not just a “calendar of decisions.”

The user wants to see:
- what happens to cash flow month by month
- how debt, savings, or purchases change future liquidity
- what is the impact on goals, debt balance, savings balance, and risk
- what changes under different assumptions

So the core object is a DecisionImpactForecast.

---

## 1) Core data model

### A. DecisionImpactForecast
This is the main artifact the UI renders.

```json
{
  "forecast_id": "F-101",
  "user_id": "U-1042",
  "household_id": "H-22",
  "decision_id": "D-78",
  "decision_type": "save | pay_debt | invest | purchase | mixed",
  "selected_strategy_id": "STRAT-001",
  "horizon_months": 36,
  "currency": "CAD",
  "baseline_profile": {},
  "decision_plan": [],
  "assumptions": [],
  "scenarios": [],
  "output_timeline": [],
  "summary_metrics": {}
}
```

### B. HouseholdCashflowBaseline
This is the starting point before the decision is applied.

```json
{
  "household_id": "H-22",
  "income": {
    "salary_monthly": 7600,
    "bonus_monthly": 0,
    "other_income_monthly": 300
  },
  "essential_expenses_monthly": 3100,
  "discretionary_expenses_monthly": 850,
  "debt_payments_monthly": 950,
  "savings_contribution_monthly": 600,
  "cash_buffer_target": 6000,
  "current_cash_buffer": 4200
}
```

### C. DecisionPlan
This captures the actual action selected.

```json
{
  "decision_id": "D-78",
  "decision_name": "Pay credit card aggressively",
  "decision_type": "pay_debt",
  "action_schedule": [
    {
      "month": 1,
      "amount": 800,
      "category": "credit_card_payment",
      "account_id": "A-CC-1"
    },
    {
      "month": 2,
      "amount": 800,
      "category": "credit_card_payment",
      "account_id": "A-CC-1"
    }
  ],
  "tradeoff": {
    "reduced_savings_rate": 350,
    "reduced_discretionary_spend": 150
  }
}
```

### D. FinancialObjectState
This models balances and liabilities over time.

```json
{
  "object_type": "debt | account | investment | goal | expense",
  "object_id": "OBJ-123",
  "start_value": 6000,
  "rate": 0.19,
  "monthly_payment": 250,
  "amortization_months": 18
}
```

### E. ForecastScenario
Each decision should model multiple scenarios.

```json
{
  "scenario_id": "BASE",
  "name": "base_case",
  "assumption_set": {
    "income_growth": 0.02,
    "inflation": 0.03,
    "returns": 0.06
  },
  "probability": 0.6
}
```

### F. ForecastMonthRow
This is the timeline object rendered in the UI.

```json
{
  "month": 12,
  "cash_flow_before_decision": 1200,
  "cash_flow_after_decision": 950,
  "checking_balance": 5400,
  "savings_balance": 9800,
  "credit_card_balance": 2100,
  "emergency_fund_progress": 0.72,
  "goal_progress": {
    "home_maintenance": 0.58
  },
  "risk_flags": [
    "cash_buffer_below_target"
  ]
}
```

### G. AssumptionSet
Important for explainability.

```json
{
  "assumption_id": "A-1",
  "name": "salary growth",
  "value": 0.02,
  "source": "user_input",
  "confidence": "medium",
  "impact": "income"
}
```

### H. GoalImpact
Shows how the decision affects goals.

```json
{
  "goal_id": "G-02",
  "goal_name": "Emergency Fund",
  "goal_target": 15000,
  "projected_value_month_18": 14200,
  "status_change": "on_track_to_on_time"
}
```

---

## 2) Process flow

### Step 1: Build baseline
Take the household’s current state:
- income
- fixed costs
- debt balances
- savings
- goals
- risk limits

This creates a “do nothing” baseline forecast.

### Step 2: Capture decision intent
The user chooses a decision:
- save more
- pay debt
- buy a large item
- invest a portion
- mixed strategy

This is converted into a decision plan with:
- amount
- timing
- source account
- expected impact categories

### Step 3: Convert decision into financial rules
Rules transform the decision into monthly impacts:
- recurring payment changes
- debt principal reduction
- interest savings
- savings contribution changes
- cash buffer impact
- discretionary spending adjustments

### Step 4: Apply assumptions
The engine applies scenario assumptions:
- salary growth
- inflation
- rate changes
- investment returns
- debt APR changes
- major one-off expenses
- emergency events

### Step 5: Simulate month-by-month
For each month:
1. start with balances
2. add income
3. subtract essentials and scheduled costs
4. apply strategy payment or investment transfer
5. apply interest, debt reduction, or returns
6. update goals and liquidity metrics
7. flag risks

### Step 6: Score risk and feasibility
The engine evaluates:
- minimum cash buffer
- debt service ratio
- cash-flow negativity
- goal completion probability
- risk of falling short of emergency buffer

### Step 7: Produce timeline + summary
The UI shows:
- monthly cash-flow table
- chart of balances over time
- “impact on goals” view
- “at-risk months” view
- comparison to baseline

---

## 3) Example simulation output

```json
{
  "forecast_id": "F-101",
  "decision_name": "Debt-first strategy",
  "time_horizon_months": 24,
  "summary": {
    "net_cashflow_after_decision": 2400,
    "debt_reduction_total": 9600,
    "savings_balance_end": 11750,
    "cash_buffer_end": 5100,
    "goal_completion": {
      "emergency_fund": 0.82,
      "home_maintenance": 0.66
    }
  },
  "timeline": [
    {
      "month": 1,
      "checking_balance": 4300,
      "credit_card_balance": 5800,
      "savings_balance": 9500,
      "monthly_net_cashflow": 1200,
      "risk_flags": []
    },
    {
      "month": 6,
      "checking_balance": 3900,
      "credit_card_balance": 3400,
      "savings_balance": 10100,
      "monthly_net_cashflow": 900,
      "risk_flags": ["lower_discretionary_margin"]
    },
    {
      "month": 12,
      "checking_balance": 4600,
      "credit_card_balance": 1200,
      "savings_balance": 11200,
      "monthly_net_cashflow": 1500,
      "risk_flags": []
    }
  ]
}
```

---

## 4) Critical review of the proposal

### Strengths
- It turns a decision into a forecast, not a static statement
- It can compare “before vs after” clearly
- It supports risk detection and decision explainability
- It aligns with goal-based planning and household cash flow

### Weaknesses
- It relies heavily on assumptions
- User input quality matters a lot
- Interest and return forecasts can be overly confident
- One-off shocks are not modeled unless explicitly added
- It may overstate precision, which is dangerous in personal finance

### Most important design requirement
The system should always show:
- the baseline
- the scenario assumptions
- the uncertainty band
- the “at-risk months”
- the key tradeoffs

A timeline without uncertainty is too confident.

### Necessary guardrails
- show best / base / stress scenarios
- highlight assumption sensitivity
- warn if the decision leaves the user below emergency cash buffer
- flag if debt strategy increases short-term stress
- allow user overrides of assumptions

---

## 5) Best practice for this product

The product should render a forecast with three layers:

1. Baseline path
   - existing trajectory with no change

2. Selected decision path
   - recommended action applied

3. Stress path
   - scenario with income drop, rate increase, or expense spike

This makes the forecast useful and trustworthy.

---

## Final recommendation

The cleanest model is:

- Baseline cash-flow state
- Decision plan
- Scenario assumptions
- Simulated month-by-month balance changes
- Goal impact tracking
- Risk flags and explanation layer

This is the right foundation for a user-facing “what will happen to my cash flow?” timeline.
