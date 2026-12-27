# Glossary

Terms that NeoCRM already defines keep NeoCRM's meaning. Only what NeoMarketing adds or narrows is defined here.

- **Advertiser.** The organisation that pays for the ads and holds the duties that come with them. In the worked example, the fictional brokerage Orchard Desk.
- **Agency.** Any insurance agency or brokerage acting as advertiser. Used loosely for "the advertiser" in insurance examples.
- **Mandate.** What a responsible person approves before agents act: audience, spend limits, message library, dates and stop rules.
- **Grant.** A scoped, expiring permission for one agent to take one kind of action inside a mandate. Defined in RFC-0003.
- **Action gateway.** The only component that holds platform credentials and executes effects. It checks the grant and policy, executes through an adapter, verifies the result and writes a receipt.
- **Receipt.** The ledger record of an executed action: what was proposed, who approved it, what ran, and whether verification passed.
- **Ledger.** The append-only, hash-chained event record every stage writes to. It stores references, not personal data.
- **Privacy vault.** Where personal data lives, outside the ledger, so a person can be deleted without breaking the chain. Defined in RFC-0005.
- **Inquiry.** A person who clicked and started a conversation or form, with consent recorded.
- **Lead.** An inquiry that has been qualified and routed. Exclusive to one advertiser.
- **Hand-off.** Delivery of a lead, with its evidence, to a licensed person, who accepts or declines it. Defined in RFC-0002.
- **Producer.** A licensed person who receives leads. Insurance term for a licensed agent or broker.
- **Outcome.** What happened after the hand-off: contacted, quoted, won (bound, in insurance), lost or pending. Read back into the ledger.
- **Level 0 to 3.** NeoCRM's autonomy scale: 0 record and report, 1 summarise and recommend, 2 draft and plan, 3 bounded, reversible execution.
- **Idempotent.** Safe to repeat: a second identical call has no further effect.
- **Holdout.** A group deliberately not shown the change, so its effect can be measured.
- **Incrementality.** The difference a campaign made, compared with what would have happened without it.
- **Economic control point.** In the Market Map Method, the party whose decision or money controls whether a sale happens.
- **Account penetration planning.** The Market Map Method's last step: how to reach the decision-makers in priority accounts.
- **Canonical semantics.** One shared definition of each object, which every adapter maps to.
- **Compliance pack.** A versioned set of rules, checks and required evidence for a jurisdiction or a platform, attached to stages of the loop. Defined in RFC-0004.
- **Conversation theme.** The class of conversation an ad matched, such as "comparing home insurance". Never a transcript.
- **Diagnostic chain.** The stage-by-stage search for where a campaign broke, from delivery to outcome.
- **Clone and evolve.** Copying a winning campaign with one declared change, run as a challenger against its parent, with the lineage kept.
- **Simple mode.** The default interface for a small advertiser, where the owner holds every gate.
- **Settings drift.** A platform setting that changes approved copy or targeting after approval, such as automatic rewriting of ads.
