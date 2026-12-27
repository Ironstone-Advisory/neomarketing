# Core objects

Where NeoCRM already defines an object, NeoMarketing uses it unchanged. New objects are defined here and get schemas in [RFC-0001](../../rfcs/RFC-0001-core-objects-ledger-and-adapter-contract.md).

| Object | From | Notes |
|---|---|---|
| Party, Audience, Consent, Campaign | NeoCRM | Consent is per advertiser, purpose, channel and time window, checked at use |
| TreatmentExperiment, TreatmentVariant, TreatmentAssignment, TreatmentExposure | NeoCRM | The backbone of optimisation and holdouts |
| AttributionClaim, MetricDefinition | NeoCRM | Attribution is a claim with a method, never a bare number |
| ActionProposal, ActionExecution, ActionVerification, AuditEvent | NeoCRM | Every launch, spend change and send |
| Outcome | NeoCRM | Extended with marketing states: contacted, quoted, won (bound, in insurance), lost, pending |
| Mandate | New | What a responsible person approved: audience, spend limits, message library, dates, stop rules |
| Grant | New | One agent, one kind of action, a cap and an expiry, inside a mandate (RFC-0003) |
| AdPlatformAccount, PlatformCampaign | New | Maps a campaign to each platform's own IDs |
| CreativeVersion | New | Approved copy fingerprint, approver, jurisdiction scope, platform policy version |
| PolicySnapshot | New | The platform's ad policy version and key settings at each change |
| ConversationTheme | New | The class of conversation an ad matched; never a transcript |
| Inquiry | New | A consented click-through, before qualification |
| Lead, Qualification, HandOff | New | Exclusive to one advertiser: enrichment with sources, a score with reasons, the consent reference, the routing reason (RFC-0002) |
| ProducerLicence | New | Person, jurisdictions, lines, expiry; drives routing |
| PackRule | New | One versioned rule in a compliance pack (RFC-0004) |
| VaultRecord | New | Personal data held outside the ledger, by token (RFC-0005) |
| MarketMap, MarketingBrief | Marketing Mapper | Produced by the [Marketing Mapper](../../components/marketing-mapper/README.md) component and read at Plan |

NeoCRM object names were checked against its specification at commit b6a688e on 2026-12-27.
