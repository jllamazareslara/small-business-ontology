# Small business automation

A project to automate the everyday decisions of small businesses with AI agents, without replacing the tools they already use. An operational ontology connects those tools, agents prepare the work and people approve it.

![Demo: two everyday decisions travelling through the ontology](docs/demo.gif)

**[Open the interactive demo](https://jllamazareslara.github.io/small-business-ontology/demo/)** or watch the [video version](docs/demo.mp4).

> **What this repository is.** A high level description and an illustrative demo, both made from scratch. The company, the products and every number are invented. The agents in the demo are simulated with a few simple rules, they do not call an AI model.

## The structure

![Systems at the bottom, the ontology on top of them, then agents, then people. Decisions and results flow back into memory](docs/overview.svg)

Read it from the bottom up.

- **Systems.** The ERP, the sales history, the factory plan, email and spreadsheets stay where they are.
- **Ontology.** It reads those systems and describes the business once, in the words the team uses.
- **Agents.** Each one has a narrow job. It reads the ontology and proposes, with its reasons.
- **People.** They approve, change or reject. Nothing important happens without them.

## Inside the ontology

| Part | What it holds | Example |
| --- | --- | --- |
| Objects and links | What the business works with, and how it connects | A promotion applies to a product, which has a forecast and stock |
| Actions | What someone is allowed to change | Add a production run, place an order |
| Rules | Limits every proposal has to respect | Only planning can approve a change to the plan |
| Memory | Past decisions and how they turned out | This supplier arrives three days later than announced |

Access by role, approvals and a full log apply to all of it.

Objects and links describe the business. Actions and rules let it operate. Memory lets it improve.

## Why it is efficient

- **Less to read.** An agent follows the links and reads the few objects that matter, instead of searching every system. Shorter, cleaner context is faster and cheaper.
- **Built once.** Each source is connected once, and every new agent reuses it.
- **Traceable.** Every figure points to the system it came from.

## How it improves

1. **Propose.** An agent suggests an action and explains why.
2. **Decide.** A person approves, changes or rejects it. The decision and its reason are saved.
3. **Compare.** Later, the proposal is checked against what really happened.
4. **Remember.** What worked is kept in memory, for every agent to use.

## Two examples

**Can we cover this promotion?** A retailer emails asking for a promotion in weeks 4 and 5. The stock agent goes from the promotion to the product, its forecast and its stock, finds that units would run short in week 5, and compares three plans by cost. Planning approves one. In the demo you can change the expected sales and see the recommendation change.

**The supplier says one thing, memory says another.** A supplier announces a one day delay, and on paper there is enough stock. Memory shows that the last three times it arrived three days later than announced. The purchasing agent expects two days without raw material and proposes a small order from a second supplier.

The first shows the links at work. The second shows the feedback.

## Where to start in a business

With one decision that is made every week and costs time. Model only what it needs, measure how it is made today, and add one agent that only proposes. The next decision reuses the same ontology.

## Author

Juan Llamazares Lara · [GitHub](https://github.com/jllamazareslara)
