# ![CCC GRC logo](./images/ccc_grc_logo.png)
# Confidential Clean Room Governance

# Context

A properly governed Confidential Clean Room (CCR) must be subjected to a set of Confidential Computing-specific Control Objectives in order to satisfy the requirements of each Persona **[1]**. This pattern applies when two or more parties wish to compute jointly over data that each of them holds, and none of them is willing to disclose its data in plaintext to the others, to the party operating the compute, or to the party that defined the computation. In these situations it is common to encounter one or more of the following:

* Financial institutions matching customer, transaction or counterparty records to detect fraud, money laundering or sanctions exposure across their combined holdings
* Advertisers and publishers measuring audience overlap or campaign attribution without exchanging customer lists
* Healthcare providers, payers and researchers pooling patient data for analysis or model development under statutory restrictions
* Business units subject to different regulatory regimes or data-residency constraints combining data inside one organization
* A model supplier evaluating or fine-tuning a model on a customer's data, where neither party will disclose its asset to the other
* Cross-silo or federated machine learning in which contributions from several parties are combined

Owners of confidential workloads implementing CCRs need to understand what controls related to data-in-use protections and remote attestation must be deployed as part of and alongside such services. The defining property of a clean room is that the *computation* — not any participant — is the only entity trusted with the combined plaintext: every participant agrees in advance what will be computed and what may leave, and the attested confidentiality boundary enforces that agreement. Several classes of actors are involved in contributing data, defining computations, hosting the clean room and receiving its results, and the members of these classes do not fully trust members of other classes.

## Assumptions and Pre-Requisites

This pattern assumes that the clean room runtime is itself a Confidential Workload and that the controls of the Confidential Workload Governance pattern **[4]** have been applied to it. It further assumes the existence of a properly governed Verifier per Verifier Governance **[5]**, and that any data ingestion gateway, query front-end or result-delivery endpoint in the path is governed as a Trusted Intermediary per Proxy and Gateway Governance **[6]**.

Where the computation performed inside the clean room is machine-learning training, Confidential Training Governance **[8]** applies in addition, governing the distributed, long-running and artifact-producing aspects of that computation. Where a result is a model that is subsequently served, Confidential Inference Governance **[9]** governs that phase. This pattern does not restate the requirements of those patterns; it inherits them.

# Problem

A clean room concentrates, into a single attested computation:

1. Plaintext data from parties who will not disclose it to one another
2. A computation defined by one party but consented to by all
3. An execution environment operated by a party that may be trusted by none of them — or that may itself be one of the participants

The value of the collaboration lies entirely in the combination, and the risk lies largely in what the combination reveals. Unlike a single-party Confidential Workload, the threat is not only the hosting environment but every other participant, the author of the computation, and the output channel that participants are entitled to read.

The governance problem is to define the minimum and sufficient controls needed to assure that each participant's data is used only for the computation every participant approved, is disclosed to no other party including peer participants, and contributes to released results only in forms that every participant's policy permits.

## Roles

| Role | Description and Trust Relationships |
| :---- | :---- |
| **Data Provider (DP)** | Contributes data to a collaboration and owns the obligations attaching to it. Controls the keys wrapping its contribution, its own appraisal policy, and the policy governing use, retention, release and withdrawal. A DP trusts the attested clean room identity directly, and trusts neither the CRO, the CA, the RR, nor peer DPs with its plaintext. A collaboration has two or more mutually distrustful DPs. |
| **Computation Author (CA)** | Defines the computation — query, analytic, matching logic, evaluation or training job — together with its proposed output policy. May be a DP, the CRO or a third party. The CA is trusted to propose the computation but is **not** trusted with plaintext, and its proposal binds no DP until that DP approves it. |
| **Result Recipient (RR)** | A party authorized by the collaboration agreement to receive released results. May be one, several or all DPs, or a third party. An RR is trusted only with results that have passed the output policy. |
| **Clean Room Operator (CRO)** | Operates the clean room service and hosting infrastructure, decomposed into System Operator, Service and Tenant roles where those are distinct. Commonly a Cloud Service Provider, a neutral third party, or one of the DPs. Expected to provide physical security, timely patching and platform operation. **Not** trusted with plaintext contributions, intermediate state or unreleased results, and **MUST NOT** be the sole gate for key release. |
| **Aggregator (AG)** | Where combination is distributed across trust domains rather than performed inside a single boundary — for example cross-silo or federated topologies **[11]** — the party combining contributions. Trusted for availability and correct combination, but **MUST NOT** be trusted with individual plaintext contributions where secure aggregation is required **[10]**. |
| **Verifier (V)** | Appraises Evidence produced by the clean room and issues Attestation Results. Governed per **[5]**. Each DP trusts the Verifier Tenant it has chosen directly; where the Verifier Service is operated by the CRO or by a DP, the residual exposure described in **[5]** applies to every other DP. |
| **Key Release Authority (KRA)** | Releases keys wrapping a DP's contribution only on satisfactory Attestation Results appraised against that DP's policy. Instantiated per DP, or as a per-DP tenancy of a shared service. |
| **Auditors** | Require evidence of what was computed, on whose data, under which approved agreement, and what was released to whom, without being granted access to the data itself. |

In certain cases these roles can be combined. A DP may host the clean room (combining DP and CRO), author the computation (combining DP and CA), or receive results (combining DP and RR). Each combination collapses a trust boundary relative to every other participant and **MUST** be documented as such to all DPs.

## Assets

Integrity is required for every asset listed below, and the availability of each asset is assumed to be mandatory for the correct functioning of the clean room. The `RC` column indicates whether the asset **R**equires **C**onfidentiality. The list assumes a multi-tenant clean room service hosting several collaborations; a single dedicated collaboration is the trivial case and is covered implicitly.

| Asset | Role | Description of the Asset | RC |
| :---- | :---: | :---- | :---: |
| **Clean Room System** | CRO | Physical hardware, firmware, accelerators, hypervisor and optionally the host operating system on which the clean room executes | N/A |
| **Clean room runtime software** | CRO | Deployed executable code constituting the platform: ingestion, matching and join engines, execution sandbox, output gate and result delivery | No |
| **Computation definition** | CA | The code, query, template, model or analytic to execute, together with its parameters | Opt |
| **Collaboration agreement** | all DPs | The measured, signed set of approved computations, admission, output, release, retention and withdrawal policies in force for a collaboration | Opt |
| **Contributed data** | DP | The records contributed by each DP, in motion and at rest | Yes |
| **Contribution manifest** | DP | Cryptographic commitments to each contribution, together with classification, lawful or contractual basis, permitted purposes and lineage | Opt |
| **Join keys and identifiers** | DP | Identifiers used to match or link records across contributions, whose presence in a contribution can itself disclose a relationship | Yes |
| **Intermediate state** | DP | Joined, matched, filtered or partially computed data inside the boundary, including intersection results | Yes |
| **Candidate results** | DP / RR | Computation outputs before evaluation against the output policy | Yes |
| **Released results** | RR | Outputs that have passed the output policy and joint release authorization | Opt |
| **Output disclosure accounting state** | all DPs | History of computations and releases, thresholds applied and any privacy budget consumed within a collaboration | Opt |
| **Evidence records** | all DPs | Tamper-evident, policy-bound records of what was computed on which contributions under which agreement, and what was released to whom | Opt |
| **Actor key material** | DP / RR / CA | Wrapping, signing and session keys controlled independently by each actor | Yes |
| **Attestation Evidence and Attestation Results** | CRO / DP | Evidence produced by the clean room and the Attestation Results each DP relies upon for key release | Opt |

## Summary of Concerns

Encrypting each party's data is not enough to solve this problem. What matters is whether each contribution can be confined to a verifiable boundary that runs only the agreed computation, whether each participant retains independent control over the release of its own data, and whether the results that leave the boundary reveal only what every participant agreed they may reveal. The concerns that must be addressed are:

1. Pooling plaintext data from mutually distrustful DPs inside one computation without disclosing any contribution to any other party, including peer DPs, the CA and the CRO
2. Ensuring that the computation which runs is exactly the computation every DP approved, and that any change requires fresh approval
3. Preserving for each DP an independent root of trust — its own key hierarchy, its own appraisal policy and its own right to withhold — without reliance on another participant's identity provider or Verifier
4. Establishing the provenance, classification, lawful basis and integrity of each contribution, and attributing each contribution to its DP
5. Validating contributions that cannot be inspected, including poisoned, malformed or probing inputs and Byzantine participants
6. Controlling what released results reveal about individual contributions and individual records, including set membership, small groups and differencing across computations
7. Releasing results only to authorized recipients, under the joint policy of the DPs whose data produced them
8. Honoring withdrawal, revocation and erasure per DP across contributions, intermediate state and derived results
9. Proving to DPs and Auditors what was computed, on whose data, under which agreement, and what was released to whom, without the evidence itself disclosing data
10. Isolating concurrent collaborations hosted on the same service, and preventing linkage of results across collaborations in which the same parties participate
11. Establishing that the Verifier and Key Release Authority on which every DP relies are themselves trustworthy and sufficiently available

## Scope and Limitations

This pattern governs clean rooms whose confidentiality boundary is established by Confidential Computing. Clean rooms may additionally employ other privacy-enhancing technologies — secure multi-party computation, homomorphic encryption, private set intersection or secure aggregation **[10]**. Where they do, this pattern governs the Confidential Computing boundary and its composition with those techniques. It does not govern their cryptographic soundness.

This pattern does not determine whether a collaboration is lawful, whether a lawful basis for combining particular datasets exists, or whether a chosen output threshold or privacy parameter is adequate. Confidential Computing can ensure that the computation is measured, attested and able to keep plaintext within a trusted boundary. It cannot establish that the computation should have been performed.

Privacy is a tighter constraint than data confidentiality in that it involves not merely "bulk" protection of data against unauthorized access using encryption, but filtering, minimization or formal guarantees applied to the data itself. The distinction is especially sharp in a clean room, because a released result is, by design, a disclosure derived from every contribution: **Confidential Computing by itself cannot determine whether a result is safe to release, and cannot provide assurances of the proper implementation of privacy controls.** Output policies, thresholds and mechanisms such as differential privacy are application-level controls. This pattern governs their integrity, measurement and enforcement, not their sufficiency.

# Forces

Each force in the list below represents a set of factors that make the problem difficult to solve, and addresses the correspondingly numbered concern in the Summary of Concerns above.

1. **Pooling is the point, and pooling means co-locating what cannot be disclosed (Concern 1)**

   The value of a clean room is precisely that the computation sees the union of several parties' data. Each DP's confidentiality requirement is stated against every other party, including peer DPs who may be commercial competitors, the CA who wrote the computation, and the CRO who hosts it. The force is that utility rises with aggregation, while each contributor's requirement is that aggregation occurs without disclosure. The boundary must accept contributions from mutually distrustful parties who refuse to share plaintext with each other. No actor outside the boundary may be able to attribute, isolate or extract any single contribution.

2. **The computation is the contract, but someone else writes it (Concern 2)**

   A DP does not consent to "a clean room"; it consents to a specific computation over its data. That computation is commonly authored by another party, and a computation can be constructed — deliberately or carelessly — to exfiltrate: by returning a result that depends on a single record, by writing to an unexpected channel, or by encoding inputs in an apparently aggregate output. Participants also want flexibility, such as iterative analysis, new queries and refined models, and every new computation is a new potential disclosure. Meanwhile, line-by-line review of complex computation code by every DP is rarely practical. The force is that consent must attach to something precise enough to be enforced, yet flexible enough to be useful, and reviewable by parties who did not write it.

3. **Every participant needs its own root of trust (Concern 3)**

   No single identity provider, key hierarchy or Verifier can serve as the universal trust anchor for a group of mutually distrustful parties. A DP may distrust the Verifier chosen by the CRO, or by another DP, as much as it distrusts that party itself. Each DP therefore needs to appraise the same clean room independently and to release its own keys on its own authority. The force is that sovereignty for each participant implies plural trust anchors and plural key release, and plural key release means that any single participant's withholding, or any single participant's attestation infrastructure failure, stops the collaboration for everyone.

4. **Contributions must be attributable without being readable (Concern 4)**

   Each contribution carries its own classification, lawful or contractual basis, permitted purposes and licensing terms, and these differ from party to party. The CRO and peer DPs cannot inspect a contribution to confirm what it is, and the only party able to vouch for it is the DP whose plaintext nobody else may read. The force is that provenance and permitted purpose must be verifiable properties of each contribution, checked against the approved computation, without making the contribution itself visible.

5. **You cannot inspect the contribution you are required to validate (Concern 5)**

   A participant is inside the trust boundary for the confidentiality of its own data, but is untrusted for integrity. It may contribute poisoned or mislabeled records **[12]**, data from compromised third-party sources **[13]**, or — specific to clean rooms — *probe records*: fabricated entries whose purpose is to learn whether a particular individual or entity is present in another party's data. In distributed topologies it may also submit malicious updates. Secure aggregation, which protects individual contributions from the Aggregator **[10]**, simultaneously removes the Aggregator's ability to examine them. The force is that confidentiality of contributions and validation of contributions pull in opposite directions, and the stronger the former, the weaker the latter.

6. **Results are disclosures by design (Concern 6)**

   Every released result is derived from every contribution, and results can reveal far more than their form suggests. An aggregate over a small group discloses individuals. An intersection, or even its cardinality, discloses membership. Two results differing by one record disclose that record, and a trained model can disclose membership in its training data **[14]**. Results that individually satisfy an output policy may, when combined over time, reconstruct what no single result revealed. The force is that the DP bears the disclosure risk while the RR or CA chooses what to ask, and that safe release depends on the *history* of what has been released, not only on the result at hand.

7. **The result is derived jointly but must be received individually (Concern 7)**

   A result is a function of every DP's data and the CA's computation, so each DP has a claim on who may receive it, for what purpose and under what onward conditions. Yet results must actually be delivered — to one recipient, to several or to all — and the operational pressure at the end of a computation is simply to hand the output to whoever asked for it. The force is that releasing a result derived from multiple parties’ data requires prior multi-party authorization, and that the result must continue to carry a verifiable record of its origin (computation, agreement, contributions, and approvals) even after it is delivered to the recipient.

8. **Withdrawal meets derived state (Concern 8)**

   A DP may withdraw from a collaboration, lose its lawful basis, or receive an erasure request. Its contribution may by then exist in derived forms — matched records, intermediate tables, accounting state — and may have influenced results already released to others. If keys are shared across DPs, one DP's revocation is either impossible or destroys everyone's contribution. The force is that withdrawal is a per-participant right asserted against a combined computation, and it can only be made technically effective if the collaboration was structured for it before data was admitted.

9. **Audit must not become a side channel (Concern 9)**

   DPs and Auditors need evidence of which computation ran on which contributions under which agreement, who approved it, and what was released to whom. But the natural content of such evidence — row counts per contribution, match rates, error details, timings, query text — can itself disclose the contents of a contribution to peer participants. The force is a tension between auditability and confidentiality, sharpened by the fact that the parties entitled to see audit evidence are the same parties each DP is protecting itself against.

10. **Collaborations share a platform, and participants share collaborations (Concern 10)**

    A clean room service typically hosts many collaborations at once, and the same DP frequently participates in several, with different partners and different agreements. A party able to combine results across two collaborations may reconstruct what neither agreement permitted. Identifiers that are stable across collaborations make that combination trivial. Shared infrastructure additionally creates the noisy-neighbor availability exposure common to multi-tenant services. The force is that isolation must hold not only between tenants of the platform, but between the collaborations a single participant belongs to.

11. **Every participant relies on attestation, so everyone depends on its trustworthiness and availability (Concern 11)**

    Each DP's key release is only as trustworthy as the Verifier that appraises the clean room and the KRA that releases its keys. A compromised Verifier leads to insecure reliance and loss of assets in the same manner as a compromised Certificate Authority **[5]**. Where the Verifier Service is operated by the CRO or by one of the DPs, full protection against that party may not be achieved. Plural trust anchors (Force 3) also multiply availability dependencies: a failure in any DP's attestation path stops the collaboration. The force is that reducing trust in any one party increases both trust in, and dependence on, the attestation infrastructure of all of them.

# Solution

The terms MUST/SHOULD/MAY etc. below are used in accordance with **[2]**. Every SHOULD recommendation is explained separately in the "SHOULD vs. MUST Clarifications" section towards the end of this document.

A confidential clean room is achieved when:

1. Plaintext contributions exist only inside an attested boundary running a computation that every DP approved.
2. Each DP's keys are released only against that DP's own appraisal of that boundary.
3. Nothing leaves the boundary except results that pass the jointly agreed output policy, released to recipients authorized by every DP.

Each numbered solution below resolves the correspondingly numbered force.

![Participants, independent key release and the attested clean room boundary](./images/confidential_clean_room_a.svg)
![Computation approval, output gate, joint release and evidence](./images/confidential_clean_room_b.svg)

1. **Admit data only to an attested boundary under per-provider key release (resolves Force 1)**

   1. Each DP's data **MUST** be encrypted under keys that DP controls, and those keys **MUST** be released only to a clean room whose attested identity satisfies that DP's own policy, independently of every other actor. A DP **MUST NOT** be required to trust the CA, the CRO, an RR or a peer DP in order to contribute.
   2. Plaintext from any DP **MUST NOT** exist anywhere outside the attested boundary. The boundary **MUST NOT** expose any interface that permits a requester to attribute, isolate, extract or selectively evaluate an individual DP's contribution, other than through the approved computation and output policy.
   3. Where the CA or the CRO is not a DP, it **MUST NOT** hold decryption capability for any DP's data. Any debugging, data-inspection, sampling or interactive attach path into the boundary **MUST** be disabled, or **MUST** be subject to the same multi-party authorization as result release under Solution 7.
   4. Where the CRO is itself a DP, that DP's administrative capability over the clean room **MUST** be no greater than that of any other DP, and the role collapse **MUST** be documented to every other DP.
   5. All inputs and outputs **MUST** traverse authenticated, encrypted channels bound to the attested clean room identity; see **[18]** for one mechanism.
   6. Where contributions are combined outside a single attested boundary, secure aggregation **SHOULD [a]** be applied **[10]**.

2. **Bind the approved computation into the clean room's identity (resolves Force 2)**

   1. The computation definition, its parameters, the output policy and the release policy **MUST** be measured and **MUST** form part of the clean room's attested identity. Together with the admission, retention and withdrawal policies, they constitute the collaboration agreement, which **MUST** be signed by every DP.
   2. Every DP **MUST** be able to inspect the computation definition and the output policy before releasing keys, so that the computation a DP consents to is a verifiable property of the clean room rather than an assertion by the CA.
   3. Any change to the computation, its parameters or any policy in the collaboration agreement **MUST** produce a new attested identity and **MUST** require fresh approval from every DP before keys are released to it. Key release under a prior identity **MUST NOT** carry over to a new one.
   4. Where iterative or ad hoc analysis is required, the space of permissible computations **MUST** be expressed as a measured template, constrained query language or equivalent, enforced inside the boundary, so that approval attaches to a bounded space of computations rather than to arbitrary code.
   5. Computation code **MUST** be governed per **[4]**, including secure build, supply chain and Bills of Materials. Independent review of the computation by each DP **SHOULD [b]** be supported, for example through publication of source and reproducible builds.
   6. A computation that can write to any channel other than the output gate of Solution 6 **MUST** be treated as unapproved and **MUST NOT** receive keys.

3. **Preserve an independent root of trust for each participant (resolves Force 3)**

   1. Each DP **MUST** maintain its own key hierarchy, its own appraisal policy and its own KRA or KRA tenancy, and **MUST** be able to withhold release unilaterally.
   2. Each DP **MUST** be able to appraise the clean room's Evidence against its own appraisal policy, through a Verifier Tenant of its own choosing. A DP **MUST NOT** be obliged to accept Attestation Results from a Verifier chosen by another participant or by the CRO.
   3. Separation of duties **MUST** be satisfied, including decoupling the platform hardware Trust Anchor used in appraisal from the organizational root of trust used by any participant's Identity Provider.
   4. DPs **SHOULD [c]** be permitted to bring their own keys for wrapping contributions, protecting intermediate state at rest and signing evidence records. Keys **SHOULD [c]** be rotated with some periodicity and **MUST** be rotated on suspected or actual compromise (**[16]**, **[17]**).
   5. Any DP's withholding of key release **MUST** result in the computation not proceeding with that DP's data, and **MUST NOT** be compensated for by the release of any other party's keys or data on that DP's behalf.

4. **Commit to and attribute every contribution (resolves Force 4)**

   1. Every contribution **MUST** be covered by a cryptographic commitment, signed by its DP and recorded in a contribution manifest. The manifest commitment **MUST** be bound into the evidence of every computation that uses the contribution.
   2. Each manifest entry **MUST** record the contributing DP, the classification of the contribution, the lawful or contractual basis and licensing terms asserted for its use, its permitted purposes and its lineage. Contributions without a recorded basis **MUST NOT** be admitted.
   3. The clean room **MUST** verify each contribution's signature and commitment inside the boundary before use. Contributions failing verification **MUST** be rejected and the rejection recorded in evidence.
   4. Each contribution's permitted purposes **MUST** be evaluated against the approved computation before admission, and a contribution **MUST NOT** be admitted to a computation outside its permitted purposes.
   5. Preprocessing, normalization, identifier hashing and matching **MUST** execute inside the boundary, or **MUST** operate only on data already protected under DP-controlled keys. Preprocessing code **MUST** be measured, since it determines what reaches the computation.
   6. Ingestion pipelines and data gateways in the path **MUST** be governed as Trusted Intermediaries per **[6]**.

5. **Validate contributions without reading them (resolves Force 5)**

   1. Validation of contributed data, and of contributed updates in distributed topologies, **MUST** occur inside the attested boundary, where plaintext is available to the measured code but to no actor. Validation logic **MUST** be measured and **MUST** be inspectable by every DP relying on it.
   2. Admission controls **MUST** include, at minimum, signature and commitment verification per Solution 4.3, schema and distributional sanity checks, and rejection with recorded evidence on failure.
   3. The risk of probe records **MUST** be addressed in the output policy of Solution 6, including minimum contribution sizes, minimum group sizes for any result, and prohibition of results whose value depends on a single record.
   4. Where participants may be Byzantine, robust aggregation, update-norm bounding and contribution-level anomaly detection **SHOULD [a]** be applied inside the boundary, and their use **MUST** be recorded in the collaboration agreement.
   5. The composition of secure aggregation with validation **MUST** be documented. Where secure aggregation removes the Aggregator's visibility of individual contributions **[10]**, the compensating integrity control and its residual limits **MUST** be stated and **MUST** be accepted by every DP.
   6. Each DP **MUST** remain accountable for the integrity of its own contribution through its signature over the contribution, so that a poisoned or probing contribution is attributable after the fact without being readable during the computation.
   7. Contributions drawn from third-party or web-scale sources **[12]**, **[13]** **MUST** carry a stated provenance and integrity position in the manifest basis recorded under Solution 4.2.

6. **Enforce a jointly agreed output policy at the boundary (resolves Force 6)**

   1. Every candidate result **MUST** pass through an output gate inside the boundary that enforces the output policy approved by every DP. The output gate **MUST** default to deny.
   2. The output policy **MUST** state, at minimum: the permitted result types; minimum aggregation thresholds and small-group suppression; the treatment of intersection, membership and cardinality results; and the rules governing repeated, overlapping or iterative computations.
   3. Output disclosure accounting **MUST** be maintained across all computations and releases within a collaboration, inside the boundary and integrity-protected. Where a budget is defined, it **MUST** be enforced rather than merely recorded, and its exhaustion **MUST** stop further release.
   4. Formal privacy mechanisms such as differential privacy **SHOULD [d]** be applied where results are released beyond the participants, or where repeated or iterative computation is permitted.
   5. Row-level results — for example, matched identifiers delivered to a recipient — **MUST** be explicitly permitted by every DP whose data contributed to the match, and delivery **MUST** be limited to the recipients and fields so permitted.
   6. Where the result is a trained model, membership-inference and extraction exposure **[14]** **MUST** be addressed per **[8]**.
   7. Correct execution of the output policy **SHOULD [e]** be periodically tested, and the clean room **MUST** maintain tamper-evident proof that the output policy was applied to every release.

7. **Release results under joint, bound authorization (resolves Force 7)**

   1. Candidate results that pass the output gate **MUST** remain encrypted inside the boundary until released under the joint policy of the DPs. Completion of a computation **MUST NOT** by itself authorize release.
   2. The authorized recipients, permitted purposes and onward-use constraints for each result type **MUST** be defined in the collaboration agreement before data is admitted.
   3. Released results **MUST** be signed and **MUST** carry a provenance reference to the evidence records of Solution 9, so that a recipient can establish which computation, agreement and contributions produced them.
   4. Results **MUST** be encrypted to authorized recipients only. Delivery to any other party, including the CRO, **MUST NOT** occur.
   5. Where the collaboration agreement constrains onward use of a result — for example, requiring that a model be served only inside an attested boundary, or prohibiting further combination with other data — that constraint **MUST** be bound into the conditions of key release rather than expressed only contractually. For model results, hand-off to serving **MUST** follow **[8]** and **[9]**.

8. **Make withdrawal and erasure effective per participant (resolves Force 8)**

   1. Each DP's contribution **MUST** be encrypted under keys scoped such that revocation of those keys renders the contribution, its derived and preprocessed forms, and any intermediate state containing it inaccessible. Shared-key schemes that make per-participant revocation impossible **MUST NOT** be used.
   2. The collaboration agreement **MUST** state, before data is admitted, what a withdrawal by a DP entails. At minimum, it **MUST** cover exclusion from subsequent computations, erasure of the contribution and its intermediate state, and the treatment of results already released.
   3. Where the approved computation permits, a DP **MUST** be able to withdraw without terminating the collaboration for the remaining DPs, and the point at which withdrawal took effect **MUST** be recorded in evidence.
   4. Retention of intermediate state **MUST** default to deny. On completion of each computation, intermediate state not explicitly retained under the collaboration agreement **MUST** be erased or rendered cryptographically inaccessible. The retention policy **MUST** form part of the measured collaboration agreement.
   5. Where erasure obligations may attach to results already released, the residual position **MUST** be documented and accepted by every DP before data is admitted. For model results, the measures of **[8]** apply.

9. **Produce evidence without creating a side channel (resolves Force 9)**

   1. The clean room **MUST** produce tamper-evident evidence records binding each released result to the computation identity, the collaboration agreement version, the contribution manifest entries used, the output accounting state at release, the recipients and the approvals. These records **MUST** be based on commitments, measurements and policy-bound references rather than on raw data.
   2. Evidence records **MUST** record responsible actors — who proposed each computation, who approved it, who authorized each key release, each policy change and each result release — and **MUST** be retained for the required retention period and producible on demand to DPs and Auditors within a specified SLA.
   3. Logs, metrics, dumps, traces and crash artifacts **MUST NOT** contain plaintext contributions, intermediate state or unreleased results. They **MUST** also exclude per-contribution row counts, match rates, error details and timings from which another participant could infer the content of a contribution, unless the output policy explicitly permits them.
   4. Confidentiality protections **SHOULD [f]** apply to evidence records, collaboration agreements, contribution manifests, Evidence and Attestation Results, and the confidentiality offered to historical records **MUST** match that offered to current ones.
   5. Each DP **MUST** be able to obtain the evidence relating to its own contributions. No DP **MUST** be able to obtain evidence revealing another DP's contribution beyond what the output policy permits.

10. **Isolate collaborations, and govern linkage across them (resolves Force 10)**

    1. Peer-collaboration isolation **MUST** be achieved for a multi-tenant clean room service. Each collaboration **MUST** have a distinct attested identity, distinct key material and distinct intermediate and accounting state.
    2. Contributions, intermediate state, join keys and output accounting state **MUST NOT** be shared across collaborations unless every DP of every affected collaboration permits it.
    3. Identifiers used for matching **MUST** be keyed or salted per collaboration, such that pseudonymous identifiers and released results from different collaborations cannot be joined outside an attested boundary.
    4. Where a DP participates in more than one collaboration, the risk of combining released results across collaborations **MUST** be addressed in each collaboration agreement.
    5. Resource controls such as throttling and quotas **SHOULD [g]** be imposed per collaboration to limit noisy-neighbor effects on availability.

11. **Treat the Verifier and KRA as governed, plural dependencies, and fail closed (resolves Force 11)**

    1. Each Verifier relied upon **MUST** be governed per **[5]**, and the deployment **MUST** document which Verifier Tenant and KRA are authoritative for each DP.
    2. Failure to obtain a satisfactory Attestation Result under any DP's appraisal policy **MUST** result in denial of that DP's key release. The computation **MUST NOT** proceed with fewer participants than the collaboration agreement permits. Degraded or fail-open operation on attestation failure **MUST NOT** be implemented.
    3. Where a Verifier Service or KRA is operated by the CRO or by a DP, that residual exposure **MUST** be documented to every other DP, and mitigations — an independent Verifier Service, a decentralized Verifier, or continuous monitoring and audit of that Verifier — **SHOULD [f]** be applied.
    4. Each Verifier and KRA **SHOULD [g]** be provisioned to an availability target in excess of that required of the collaborations depending on it.
    5. Breach, newly discovered vulnerability, or revoked or leaked key material affecting any Verifier, KRA or participant key **MUST** be promptly communicated to every affected DP.

# Resulting Context

A deployment applying this pattern can combine data from mutually distrustful parties inside an attested boundary that runs only the computation every party approved. Each party releases its own keys on its own appraisal, and results leave only through a jointly agreed, default-deny output gate to jointly authorized recipients. It also has new problems:

* A plural attestation dependency in which any participant's attestation failure stops the collaboration (Solutions 3.5 and 11)
* A reduced space of permissible computations, and therefore a cost in analytical flexibility (Solution 2.4)
* A standing obligation to maintain collaboration agreements, contribution manifests and output accounting state (Solutions 2, 4 and 6)
* A multi-party approval process that must be repeated on every material change to the computation (Solution 2.3)

What the deployment does **not** have is any assurance that the collaboration is lawful, that a chosen threshold or privacy parameter is adequate, or that released results cannot be combined with external information to re-identify individuals. Solution 6 governs those controls; it does not establish their sufficiency.

# Related Patterns

* **Confidential Workload Governance [4]** — the clean room runtime and every approved computation are Confidential Workloads. Secure design and development, secure and attestable build, supply chain and dependency management, TCB minimization, accelerator attestation, root-store and cryptography hygiene, and Verifier hygiene are inherited from that pattern rather than restated here.
* **Verifier Governance [5]** — Solutions 3 and 11 depend on trustworthy Verifiers, including their availability, policy and key lifecycle, multi-tenancy and histories.
* **Proxy and Gateway Governance [6]** — ingestion gateways, query front-ends and result-delivery endpoints are Trusted Intermediaries, referenced in Solutions 1.5 and 4.6.
* **Confidential Workload Upgrade Governance [7]** — governs in-life code and reference-value changes to the clean room runtime. Changes to the approved computation itself are additionally governed by Solution 2.3.
* **Confidential Training Governance [8]** — governs the case in which the approved computation is machine-learning training, including the cluster-wide boundary, long-run integrity, artifact leakage, unlearning and artifact hand-off.
* **Confidential Inference Governance [9]** — governs serving of any model released from a clean room.

# Governance Expectations Summary

The numbers in the left column refer to the relationship matrix in **[1]**. Rows listed as N/A indicate that corresponding expectations are listed under different Patterns documents.

A Confidential Clean Room occupies the "Confidential Application Developers/Managers" category for the purposes of this table, with Data Providers in the "Sensitive Data Owners/Managers" category. Where the CRO is itself a DP, the row 9 obligations are owed to every other DP.

| \# | Description |
| :---- | :---- |
| 2, 4-6, 8, 10-13 | N/A — covered under Confidential Workload Governance **[4]**, Verifier Governance **[5]** and Proxy and Gateway Governance **[6]**. |
| 1 | Suppliers of clean room platform software, matching and join engines, privacy-enhancing technology libraries and TEEs supply accurate and current component-specific guidance, signed artifacts, and the measurements and reference values needed to construct a clean room identity; document which clean room properties are enforced by the attested boundary and which depend on composed techniques. |
| 3 | The platform operator provides attestable hardware and operates such that host operating system, hypervisor, operators and co-tenants remain outside the confidentiality boundary; core dumps, swap and paging of boundary memory, profilers, debuggers and interactive attach are disabled or constrained such that no plaintext can be captured; where the platform operator is also a DP, its administrative capability over the clean room is no greater than that of any other DP. |
| 7 | Supply and maintain reference values for the clean room runtime, each approved computation, the output policy and each collaboration agreement version; produce a new identity on every material change; retire superseded values in a timely fashion. |
| 9 | Maintain an attested clean room boundary whose identity binds the approved computation and collaboration agreement. Release each DP's keys only against that DP's own appraisal; commit to, attribute and validate every contribution inside the boundary; enforce a jointly approved, default-deny output policy with disclosure accounting; release results only to jointly authorized recipients with bound onward-use constraints; make per-participant withdrawal and erasure technically effective; isolate collaborations and prevent cross-collaboration linkage. Disclose every role collapse and accepted residual exposure to every DP. |
| 14 | Securely maintain and furnish on demand tamper-evident, per-collaboration and per-DP histories of collaboration agreement versions, computation approvals, key releases, admission and rejection decisions, output accounting, result releases and recipients, and withdrawal effective points, listing responsible actors, within a specified SLA regarding retention period and timeliness, without disclosing one DP's contribution to another. Maintain proof that the output policy was applied to every release. |
| 15 | Evidence of requiring and validating that the expectations set out in rows 9 and 14 are satisfied, including recorded acceptance by every DP of any documented residual exposure — a CRO- or DP-operated Verifier, a DP acting as CRO, the limits of validation under secure aggregation, or intractable erasure of released results. |

# "SHOULD" vs. "MUST" Clarifications

a. Secure aggregation and robust or Byzantine-tolerant aggregation materially reduce what an Aggregator and peer participants can learn or influence, and in distributed topologies they are frequently indispensable. They are stated as SHOULD because they are not universally applicable. Where all contributions are already confined to one attested computation, secure aggregation adds cost without adding protection, and robust aggregation can degrade results computed over legitimately heterogeneous data. Where the Aggregator is outside the boundary, or where participants may be Byzantine, the relevant mechanism becomes a practical necessity and its omission **MUST** be documented and accepted by every DP.

b. Independent review of the computation by each DP is the most direct protection against a computation crafted to exfiltrate, but complex computations — particularly models and training code — may not be practically reviewable by every participant, and source publication may disclose a CA's intellectual property. Measurement and approval of the computation, and the constraint that it can write only to the output gate, remain **MUST** requirements; review is the means by which a DP gains confidence in what it is approving.

c. Many jurisdictions require tenants to securely bring their own keys and for keys to be periodically rotated, so failure to offer such functionality risks making the clean room unsuitable for regulated participants. It is stated as SHOULD because some intra-organizational clean rooms combine roles such that a separate participant key hierarchy adds no protection. Rotation on suspected or actual compromise is a **MUST** in all cases.

d. Formal privacy mechanisms provide the only quantifiable bound on what repeated or externally released results can reveal, but they impose an accuracy cost, require calibration to the use case, and are not meaningful for every result type — row-level matching under Solution 6.5, for example. Where results remain among participants and computations are one-shot, thresholds and suppression may be sufficient. An output policy and its enforcement, including disclosure accounting, are **MUST** requirements in every case.

e. The correct behavior of the output gate depends on the right code and policy being in place and is assumed to be verified. Periodic testing is the means by which participants satisfy themselves that thresholds, suppression and accounting actually execute as specified. It is strongly advised rather than mandated because appropriate test frequency and depth are collaboration-specific. Maintaining tamper-evident proof that policy was applied is a **MUST**.

f. Disclosing evidence records, collaboration agreements, contribution manifests, Evidence or Attestation Results may ease an attacker's job, and may disclose commercially sensitive information about what a participant holds or with whom it collaborates. Where a Verifier is operated by the CRO or a DP, the available mitigations vary considerably in cost and feasibility. These protections are best thought of as defense-in-depth, and the right choice depends on each DP's threat model. Integrity and tamper-evidence of those records, by contrast, are **MUST** requirements, since the audit function fails entirely without them.

g. A collaboration can decide on availability SLAs for the clean room and for the attestation infrastructure it depends upon. Because plural trust anchors multiply availability dependencies, high availability of every Verifier and KRA is strongly advisable, but doing so is at the discretion of the participants. The same reasoning applies to per-collaboration resource controls.

# Glossary

| Term | Definition |
| :---- | :---- |
| **Attestation Result** | The output of a Verifier's appraisal of Evidence, relied upon for key release and trust decisions **[3]**. |
| **Collaboration** | A set of two or more DPs computing jointly under one collaboration agreement. |
| **Collaboration agreement** | The measured, signed set of approved computations and admission, output, release, retention and withdrawal policies in force for a collaboration. |
| **Computation definition** | The code, query, template, model or analytic approved for execution, together with its parameters. |
| **Confidential Clean Room (CCR)** | An attested confidentiality boundary in which data from multiple mutually distrustful parties is combined and processed only by a computation every party approved, with results released only under jointly agreed policy. |
| **Contribution manifest** | A signed record of cryptographic commitments to each contribution, together with its contributor, classification, lawful or contractual basis, permitted purposes and lineage. |
| **Differencing attack** | Recovery of an individual record by comparing results computed over sets of data that differ by that record. |
| **Differential privacy** | A formal guarantee bounding the influence of any single record on a released result. |
| **Evidence** | Claims produced by an Attester about its own composition and state, submitted for appraisal **[3]**. |
| **Measured identity** | A workload identity derived from hardware, firmware, runtime, computation and policy measurements rather than from an assigned credential. |
| **Output disclosure accounting** | Integrity-protected tracking of what has been released within a collaboration, used to enforce thresholds, budgets and repetition rules across computations. |
| **Output gate** | The measured, default-deny component inside the boundary through which every candidate result must pass and against which the output policy is enforced. |
| **Probe record** | A fabricated contribution whose purpose is to learn whether a particular individual or entity is present in another participant's data. |
| **Secure aggregation** | A protocol by which contributions from multiple participants are combined such that the combining party learns only the aggregate **[10]**. |
| **TCB** | Trusted Computing Base; the set of components whose correctness is depended upon for the security of the workload. |
| **TEE** | Trusted Execution Environment; an environment providing isolation of code and data in use from the hosting environment, together with Remote Attestation. |

# References

1. Expectations of Ecosystem Participants: [./Expectations of Ecosystem Participants.md](./Expectations_of_Ecosystem_Participants.md)
2. Key Words for Use in RFCs to Indicate Requirement Levels: [https://datatracker.ietf.org/doc/rfc2119/](https://datatracker.ietf.org/doc/rfc2119/)
3. Remote Attestation Procedures (RATS) Architecture RFC: [https://datatracker.ietf.org/doc/rfc9334/](https://datatracker.ietf.org/doc/rfc9334/)
4. Confidential Workload Governance Pattern: [./Confidential_Workload_Governance.md](./Confidential_Workload_Governance.md)
5. Verifier Governance Pattern: [./Verifier_Governance.md](./Verifier_Governance.md)
6. Proxy and Gateway Governance Pattern: [./Proxy_and_Gateway_Governance.md](./Proxy_and_Gateway_Governance.md)
7. Confidential Workload Upgrade Governance Pattern: [./Confidential_Workload_Upgrade_Governance.md](./Confidential_Workload_Upgrade_Governance.md)
8. Confidential Training Governance Pattern: [./Confidential_Training_Governance.md](./Confidential_Training_Governance.md)
9. Confidential Inference Governance Pattern: [./Confidential_Inference_Governance.md](./Confidential_Inference_Governance.md)
10. "Practical Secure Aggregation for Privacy-Preserving Machine Learning", ACM CCS, 2017: [https://dl.acm.org/doi/10.1145/3133956.3133982](https://dl.acm.org/doi/10.1145/3133956.3133982)
11. "Communication-Efficient Learning of Deep Networks from Decentralized Data", 2016: [https://arxiv.org/abs/1602.05629](https://arxiv.org/abs/1602.05629)
12. "BadNets: Identifying Vulnerabilities in the Machine Learning Model Supply Chain", 2017: [https://arxiv.org/abs/1708.06733](https://arxiv.org/abs/1708.06733)
13. "Poisoning Web-Scale Training Datasets is Practical", 2023: [https://arxiv.org/abs/2302.10149](https://arxiv.org/abs/2302.10149)
14. "Membership Inference Attacks against Machine Learning Models", 2016: [https://arxiv.org/abs/1610.05820](https://arxiv.org/abs/1610.05820)
15. "Deep Learning with Differential Privacy", 2016: [https://arxiv.org/abs/1607.00133](https://arxiv.org/abs/1607.00133)
16. NIST SP 800-57, Part 1, Section 5.3 "Cryptoperiods": [https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
17. NIST SP 800-57, Part 1, Section 8.3.5 "Revocation": [https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final](https://csrc.nist.gov/pubs/sp/800/57/pt1/r5/final)
18. Using Attestation in Transport Layer Security (TLS) and Datagram Transport Layer Security (DTLS): [https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/](https://datatracker.ietf.org/doc/draft-fossati-tls-attestation/)
19. Confidential Computing Glossary: [https://github.com/confidential-computing/glossary/](https://github.com/confidential-computing/glossary/)
