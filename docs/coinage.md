# Coinage

------------------------------------------------------------------------

## Overview

Money in Aldamaria is not one thing. It is three things in uneasy coexistence: the Imperial coin that arrived with the legions and insists on being the only real currency; the provincial tessera that the Governor issues when Imperial coin runs short and pretends is only temporary; and the native value system that predates both and will likely outlast them. Each reflects the culture that produced it. Each tells you something about the world's current state simply by how much of it is circulating.

Players transact in all three, knowingly or not. Understanding the difference is the beginning of economic literacy in the province. The Magistrate's Hall economic board makes that understanding accessible to anyone who looks.

------------------------------------------------------------------------

## Part I — Imperial Coinage

### The Denominations

Imperial coin is minted exclusively at the Imperial Mint in the capital. Aldamaria has no Imperial mint. Every denarius and as in the province arrived by ship, either as garrison payroll or in the strongboxes of merchants and officials.

| Coin | Material | Value | Common Name | Notes |
|----|----|----|----|----|
| *Aureus* | Gold | 25 denarii | "Gold" | Rarely seen in Aldamaria; officers and rich merchants only |
| *Denarius* | Silver | 1 (base unit) | "Silver", "a coin" | Standard unit for significant transactions |
| *Sestertius* | Bronze/brass | ¼ denarius | "Quarter" | Common mid-range transactions |
| *As* | Bronze | 1/16 denarius | "Copper", "a bit" | Daily commerce, tavern prices, small trades |
| *Quadrans* | Bronze | 1/64 denarius | "Quarter-bit" | Smallest denomination; rarely used in Aldamaria |

The quadrans is almost absent from Aldamarian circulation — the logistics of shipping the smallest denomination to the frontier are not worth the effort, and its purchasing power in a province where everything costs more anyway is negligible. In practice, the *as* functions as the smallest everyday coin.

### Physical Description

Imperial coins bear the Emperor's profile on the obverse and an image of one of the eight gods on the reverse, rotating by year of minting. The inscription names the Emperor in Lingua Alta with his full titles, which are lengthy enough that later coins abbreviate them down to initials most literate Imperials can no longer fully decode.

The quality of Imperial coin reaching Aldamaria varies. Freshly minted coin arrives occasionally with high-ranking officials or large shipments. Most coin in circulation has been in use for years or decades — worn smooth at the edges, the Emperor's profile reduced to a vague oval. Clipping (shaving small amounts of silver from coin edges) is a known fraud; merchants with scales check for it on transactions above a few denarii. The economy daemon tracks average coin quality per settlement as a subtle modifier on silver-coin transaction trust.

### Coin as Cultural Signal

To the Tyrian garrison and Imperial merchants, coin is simply money. To native Aldamarians, Imperial coin carries a specific cultural weight — it is the occupation made tangible. Paying in Imperial coin is a Tyrian act. Accepting it is a negotiation with the occupation. Refusing it is a political statement.

Most native NPCs in Stánford will accept Imperial coin because they have to. Native NPCs in the highlands increasingly will not, preferring native exchange or demanding goods. Far north, Imperial coin is useless except as silver bullion — the faces on it mean nothing, but the metal has value by weight.

------------------------------------------------------------------------

## Part II — The Provincial Tessera

### What It Is

The *tessera* (plural *tesserae*) is an emergency token currency issued by the Provincial Governor when Imperial coin supply falls below the settlement's operational needs. It is made of low-quality bronze with a lead core, stamped with the Governor's seal and a nominal value.

It is not Imperial coin. It is an IOU backed by the Governor's authority and the province's future coin supply. Everyone who uses it knows this. That knowledge is priced in — tesserae trade at a discount to equivalent Imperial coin, and that discount fluctuates with provincial financial confidence.

### Historical Basis and Legitimacy

Issuing tesserae is legally permissible under Tyrian provincial law in conditions of demonstrated necessity, provided the Governor reports the issue to the Senate within one shipping season, documents the quantity and nominal value, and commits to retiring the tesserae when Imperial coin supply is restored. Governors who issue tesserae without genuine necessity, or who fail to retire them, face inquiry. The law exists because the problem is real — remote provinces regularly run short of coin — but the Senate views it with suspicion, knowing it is also a mechanism for a desperate or corrupt Governor to paper over problems he should have managed better.

In Aldamaria, tesserae have been issued by at least three previous Governors. Some are still in circulation. Tesserae from a recalled Governor are a particular problem: the Senate does not formally guarantee their retirement, and each new Governor inherits the political decision of whether to honour his predecessor's paper.

### Physical Description

Tesserae are slightly smaller than an *as* and noticeably lighter — the bronze is thinner and the lead core gives them a dull sound when dropped. The Governor's seal is distinct from Imperial iconography: no Emperor's face, no divine imagery, just the provincial seal (*Sigillum Provinciae Aldamariae*), the Governor's name in abbreviated form, and the nominal value. They are not beautiful. They are not meant to be. They are meant to keep the garrison paid while the next ship is overdue.

Experienced traders can identify tesserae from a specific Governor's issue by the seal variant. Old tesserae from disgraced Governors trade at steeper discounts than new ones. A tessera from a Governor still in office and in good standing with the Senate trades much closer to face value than one from someone the mainland has already decided to recall.

### The Discount

The tessera discount is a live number tracked by the economy daemon and displayed on the Magistrate's Hall economic report board. It represents the market's collective assessment of provincial financial health.

| Discount | Reading |
|----|----|
| 0–5% | Province in good financial health; tesserae nearly equivalent to coin |
| 5–15% | Normal operational range; mild coin scarcity |
| 15–30% | Significant scarcity; trade route disruption or tribute shortfall |
| 30–50% | Crisis range; garrison payroll at risk; Senate likely aware |
| 50%+ | Near-collapse; tesserae approaching worthlessness; political crisis |

The discount applies to all tessera transactions automatically. A merchant selling goods priced at 10 *asses* who is paid in tesserae effectively receives 8.5 *asses* of value at a 15% discount. The merchant can refuse tesserae entirely — most Tyrian merchants will not, because refusing the Governor's paper is its own political problem — but they will price the discount into their next transaction.

### Issuing Conditions

The economy daemon triggers tessera issuance when coin supply in a settlement drops below `COIN_SCARCITY_THRESHOLD` (default 30% of nominal requirement). The Governor's `GovernorComponent` must authorise the issue — if his personal agenda is survival-focused, he may delay issue to avoid the political cost, accepting supply disruption instead. If his agenda is stability-focused, he issues quickly to keep the garrison functional.

The Senate notification flag fires when total tesserae in circulation exceed `TESSERA_CEILING` (default 50% of coin supply). A notification is not a recall — it is a formal demand for explanation that the Governor must answer in writing on the next available ship. Unanswered notifications accumulate into political vulnerability.

### Retiring Tesserae

When a coin supply shipment arrives, the Governor directs a portion toward tessera retirement — buying them back at face value with real Imperial coin and destroying them. This is tracked by the economy daemon. A Governor who receives coin and retires tesserae quickly demonstrates financial responsibility. One who receives coin and does not retire tesserae — because he needs the coin for tribute, or for his own purposes — is creating a problem for his successor.

Players can accelerate tessera retirement by depositing Imperial coin with the Magistrate's office. This is a significant act: it tightens the money supply, reduces the discount, improves the Governor's political position, and puts the depositing player in the Governor's personal debt in ways the `GovernorComponent` tracks explicitly.

------------------------------------------------------------------------

## Part III — Native Value

### Not a Currency

The Aldamarian economy does not use coined money. It never did. The native value system is based on obligation, relationship, and cattle-equivalence — a sophisticated framework that Tyrian administrators repeatedly mistake for primitivism and repeatedly fail to control as a result.

**Cattle-units** (*fécheadh*) are the native unit of account. Everything has a cattle-value established by the Féinechas (native law): a skilled craftworker's labour, a druidic service, a blood-debt, a marriage settlement, the fine for a given class of injury. These values are not negotiated fresh each time — they are customary, known, and enforced by druidic judgment when disputed.

Actual cattle change hands only for the largest transactions. More commonly, cattle-value is carried as obligation: A owes B the equivalent of three cows, which might be satisfied by three seasons of labour, or a specific quantity of goods, or a favour of comparable weight at a future date. The druidic order maintains the ledger of significant obligations across the clan network. Smaller obligations are maintained by personal honour and community knowledge.

### Conversion

Native value and Imperial coin do not naturally convert. The Money Changer profession exists specifically to bridge this gap — a skilled money changer maintains relationships in both economies, knows the current effective exchange rate (which fluctuates with political conditions), and charges a spread for the service.

The notional exchange rate is tracked by the economy daemon but is approximate — native value is relational, not fixed, and a cattle-unit of obligation owed by a powerful clan headman is worth more than the same obligation owed by a struggling farmer, in ways that Imperial accounting cannot capture.

<code>`Approximate baseline (fluctuates with world state):`\
`1 cattle-unit ≈ 4 denarii ≈ 64 asses`\
\
`Money changer spread: 10–20% depending on political conditions`\
`Shadow economy premium: additional 10–30% when conversion is`\
`  politically sensitive (e.g., converting during heightened`\
`  garrison surveillance)`</code>

### The Shadow Economy and Coin Refusal

As described in the Economy System document, native exchange runs in parallel with the official Imperial economy and is largely invisible to Tyrian administration. The degree to which native NPCs prefer native exchange over Imperial coin varies by location and political conditions:

| Zone Type | Native Coin Acceptance |
|----|----|
| Tyrian South | Full acceptance — coin is normal |
| Occupied Midlands | Acceptance with mild preference for goods |
| Stánford Mercatum | Mixed — depends on NPC and relationship |
| Highland Reaches | Preference for native exchange; coin accepted at premium |
| Far North | Coin refused or accepted only as silver by weight |

When native exchange is preferred and a player pays in Imperial coin, the transaction completes but the NPC's disposition registers a small negative — coin payment where obligation was expected is slightly rude, the way paying a friend in cash for a favour can be. It signals a relationship of market exchange rather than community membership. Over many transactions, it matters.

------------------------------------------------------------------------
