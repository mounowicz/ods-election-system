# In-Person Election System: Technical Specification

**Status:** Architecture and implementation requirements draft  
**Audience:** Developers, architects, election committee, security reviewers and auditors  
**Scope:** In-person internal elections; version 1  
**Source:** Updated English technical specification and Czech project-approval brief, supplied 28 November 2026.

This document translates the agreed design into requirements for implementation and review. Requirements labelled **MUST** are release criteria, not claims about a completed system. Open decisions and assumptions are explicitly identified. It is not a cryptographic protocol or legal opinion.

## 1. Goals and scope

The system replaces paper-ballot collection and counting at meetings. Members attend in person, are checked by the election committee, and vote privately using tablets. Typical attendance is 20–100; the design target is 500 voters. Several booths and separate elections may operate concurrently.

The voting interface is a browser-based thin client: no voting app installation on tablets, no printer dependency. Ballot choices MUST be encrypted in the browser before leaving the tablet. Election staff access administration separately. Committee members use a small key-holder application to handle their private-key shares.

Supported: one candidate; up to N candidates; and, where approved rules permit, a motion with yes/no/abstain or an explicit blank ballot. Each election/round has a separate entitlement and a new key pair. The committee configures seats, candidate lists, thresholds, denominators, ties, and next-round eligibility according to approved rules. A new round may have a revised list.

Out of scope: voting without physical attendance, proxies, ranked methods, printers, blockchain, public QR-based verification packages, and disclosure of identifiable choices. A second or replacement cast ballot is not allowed. A voter who abandons a session consumes that election entitlement; its legal treatment is subject to the applicable election rules.

## 2. Key decisions and terminology

- There is **one asymmetric election key pair per election round**. The public encryption key is delivered to the browsers; the **private decryption key**, not the public key, is split immediately into two or more shares. The default is **n-of-n**: all appointed holders must cooperate. Two holders means two shares, both required. This is not 2-of-3.
- At election opening, authorised committee members approve the frozen setup and carry out key generation and share distribution. Opening completes only after all shares are acknowledged and the public-key fingerprint is approved. No ballot is accepted before this point.
- The project does not require a voter-facing verification package, QR verification or green-checkmark app. It retains administrative reconciliation, auditable records, software transparency, independent security review and a committee election report. An independent tally-checking procedure may be used by an authorised auditor, but no public verification bundle or voter tracker is required.
- A private GitHub repository for initial development does not itself satisfy the Czech brief's promise of an openly accessible source code. Publication scope, licence, timing and access are a project decision; do not claim that the code is publicly auditable until it is actually available.

### Trust limitation

Browser-side encryption protects plaintext from the ballot server only if the delivered client, public key, browser, device and random-number source are trustworthy. Multiple share holders may collude or use shares early; n-of-n alone does not enforce election closure. No printer-independent evidence of each voter's actual intended selection is available in the basic design. The committee must understand these residual risks; independent expert review and an approved operating procedure are required before binding use.

## 3. Components and boundaries

```mermaid
flowchart TD
  V["Voter at tablet"] --> C["Browser voting client"]
  C -->|"Encrypted ballot"| B["Ballot service"]
  O["Committee console"] --> E["Eligibility and booth activation"]
  O --> M["Election management"]
  K["Trustee key app"] -->|"Authenticated key ceremony"| M
  B --> T["Controlled tally"]
  K -->|"Required private-key shares"| T
  T --> R["Committee result and report"]
```

These are logical responsibilities, not a requirement for separate machines. However, co-location and shared administration increase correlation and insider risks. Separate duties, permissions, storage, access logs and operational controls must be defined and tested.

| Component or role | Responsibility | Does not receive or retain |
|---|---|---|
| Preparer | Draft candidates, rules and eligible-voter source | Authority to approve/open alone |
| Committee console | Approvals, booth activation, aggregate status, close and certification | Plaintext voting choices tied to an individual |
| Booth officer | Verify member; activate a particular booth once | Selection screen or plaintext vote |
| Browser | Display, collect and encrypt ballot | Persistent selection, private key or prior voter session |
| Eligibility service | Use central register, CSV or paper check; mark entitlement where applicable | Ballot plaintext or persistent voter-to-ballot reference |
| Ballot service | Validate and store encrypted ballots; enforce single-use | Private key or plaintext choice during voting |
| Key-holder app | Enrol trustee, receive/store its share and participate in tally | Other trustees' shares in normal operation |
| Audit/dispute function | Inspect authorised records, deployment and aggregate result | Unrestricted identity-to-choice mapping |

## 4. Functional requirements

### 4.1 Setup and eligibility

1. The preparer creates election title, meeting, round, candidates, number of seats, ballot constraints, blank/abstention settings and outcome rule. Candidate identifiers are immutable within a round.
2. The committee verifies the ballot preview, eligibility rules, trustee identities and counts before opening. A source is either the central membership database, a controlled CSV import, or a paper attendance list. Import validation detects duplicates and invalid or missing identifiers.
3. Manual paper checking requires committee controls: the system cannot independently establish that the officer checked the correct person or did not activate extra sessions. Reconciliation and observation are required.
4. Freeze a manifest containing election and round IDs, candidates, rules, selected key-holders, software version and the public-key fingerprint. Authenticate and record approval. No changing candidates or rules after opening: cancel and start a new election/round.

### 4.2 Booth activation and voting

1. At check-in the officer verifies the voter by personal knowledge, attendance list, membership card or ID as appropriate. In electronic-register mode, mark the voter's entitlement as issued only once per contest and round.
2. The officer activates one selected booth for one anonymous session. The voter is not asked to authenticate on the tablet. The booth UI has locked, activated and reset states.
3. Atomic server-side transitions, short-lived capabilities, replay protection and concurrency controls prevent two successful submissions from one activation and two activations consuming the same electronic entitlement. Paper-list mode adds human oversight; do not claim cryptographic eligibility enforcement.
4. The voter selects an allowed combination, reviews it and confirms. Up-to-N is enforced in the client and validated on the server without revealing the choice. The tablet encrypts before sending; the server does not receive the plaintext choice or encryption randomness.
5. On accepted cast, show a simple confirmation and reset the booth. No receipt proving a choice and no voter-facing verification package are required. Any submission reference used for technical retries remains internal and MUST NOT persist as a voter-to-ballot link.
6. Distinguish accepted, abandoned/expired and active sessions. An abandoned session consumes the entitlement. If the submission outcome is uncertain, resolve idempotently without issuing a replacement; if integrity cannot be established, escalate under the cancellation procedure.

### 4.3 Closing, tally and subsequent rounds

Closing requires approval by at least two authorised committee members; these approvals are independent of possession of key shares. Reject subsequent cast requests after the close boundary. Freeze the accepted ballot set, reconcile session counts, confirm all required shares belong to the correct election and run the controlled tally with all holders' participation. The committee verifies and certifies totals before publication.

The report includes total eligible, issued, accepted and abandoned/invalid counts, results and the correct denominators. Blank, abstention, invalid and non-vote classifications must be supplied by the applicable rules. Ties and majority conditions are evaluated according to the frozen configuration. A subsequent round is a new election instance with its own candidate list, credentials, key pair and approvals.

## 5. Election lifecycle

```mermaid
stateDiagram-v2
  [*] --> Draft
  Draft --> Approved: committee approval
  Approved --> KeySetup: open election
  KeySetup --> Open: all shares acknowledged
  Open --> Closed: committee closes
  Closed --> Tallied: all shares supplied
  Tallied --> Certified
  Certified --> Published
  Published --> Archived
  Draft --> Cancelled
  KeySetup --> Cancelled
  Open --> Cancelled
  Closed --> Cancelled
  Tallied --> Cancelled
```

Cancelled is terminal. A restart creates a new ID and key pair. No pause, resume or extension of an election is supported. Closing with in-progress sessions marks them abandoned/consumed according to the approved procedure. No accidental promotion to Open if a share fails to deliver.

## 6. Key generation and split-key ceremony

### 6.1 Selected model

The committee initiates key generation while opening the election. Generate **one asymmetric key pair**, split the private decryption key into n shares on a controlled key-ceremony device, and transfer one share to each of n authenticated trustees. Every share is necessary to recover/use the key. Use a reviewed secret-sharing scheme suitable for the selected key material; a naive string split is not acceptable. Public-key distribution and share acknowledgement happen before Open.

This is a **generate-then-split** ceremony, not distributed key generation and not multiple independent encryption keys. At generation there is necessarily a moment and a device on which the complete private key exists. That device, its runtime, entropy and the persons controlling it are explicit trust assumptions. Do not state that the full key never existed.

### 6.2 Steps and failure handling

1. Trustees confirm election ID, round, n, holders and approved configuration on their own devices; two authorised committee members initiate opening.
2. On the trusted, controlled ceremony device generate the key pair with OS cryptographic randomness. Select an audited implementation and encoding. Bind the key to the election/round and record the public-key fingerprint.
3. Split the private key, distribute each share through an authenticated encrypted channel or physical handover bound to the intended holder and election. Authenticate both ends; prevent substitution and wrong-recipient pairing. Do not broadcast shares or place them in ordinary application logs.
4. Each key-holder app displays the election ID and fingerprint, stores only its own share in protected device storage, and confirms receipt. Confirm the expected number of distinct acknowledgements. A key-ceremony self-test must not reveal or publish private-key material.
5. Commit the signed public key to the frozen manifest; make it available to voting browsers. Key authenticity should be checked against an independently witnessed fingerprint. Server-provided code and key alone are not independent protection against a compromised server.
6. Remove the original complete private key and temporary share material from the ceremony device as soon as distribution is complete. This is best-effort: swap, crash dumps, backups and copies must be managed and secure erasure cannot be guaranteed. Never expose the reconstructed key to general application logs.
7. On failure before opening, invalidate generated key material, revoke and remove any distributed shares, record the event and restart with a new election key; do not accept ballots under a partially distributed key. On loss of a share after voting begins, all shares are required: absent an explicitly approved backup, cancel and restart the election.

At tally, the chosen split-key construction requires all holders to participate. If the private key must be reconstructed, do so only on the controlled tally device, for the shortest feasible time, with no persistence or uncontrolled access; delete temporary key material afterward. Define a clear retention and destruction policy, including possible challenges, before election day. Deleting all shares can make later decryption impossible; retaining them extends the exposure window. Never promise flawless physical erasure.

### 6.3 Key-holder app

Provide a simple app for committee members, distinct from the tablet voting client. Platform/distribution approach remains to be chosen after a feasibility prototype (for example, mobile native app or secure local app). It MUST support:

- Enrolment and authentication of each holder, clear confirmation of the election and public-key fingerprint, and secure authenticated receipt of exactly that holder's share.
- OS-protected encrypted storage where available, device lock/biometric or PIN access, no cloud sync or backup by default, no copy to clipboard, analytics, logs or screenshots containing share material.
- A clear ceremony status: ready, share received, acknowledged, needed for tally, used, expired/deleted, and error; recover gracefully from app or connectivity failure without leaking shares.
- Authenticated tally participation bound to election ID, approved frozen ballot-set digest and manifest. Prevent inadvertent reuse in another round. The app must tell holders that all shares are needed and warn when a device/share is unavailable.
- Explicit purge after the approved retention period and OS-appropriate best-effort cleanup, including encryption keys and temporary files. Document OS backups and limitations.

**Critical implementation decision:** determine exactly where reconstruction occurs, how authenticated shares reach it, how trustees validate the operation, and how a compromised tally device or server is prevented from copying shares. A mobile app alone cannot guarantee this. Require a reviewed protocol, prototype and threat assessment before implementation or binding use.

## 7. Cryptography and tally

Select established, independently reviewed encryption and secret-sharing libraries and appropriate parameters; document versions, licensing and security maintenance. Do not invent algorithms or claim a specific scheme has been approved before evaluation. Use a cryptographically secure random source in the browser; bind ciphertext to the election, round and manifest; prevent replay across elections.

The tally design must define the encoding of selections, authenticated encryption/ballot integrity, maximum-selection validation and duplicate rejection, while keeping selections private. Client-side validation alone is insufficient: a malicious client can submit a malformed encrypted ballot. Specify a reviewed privacy-preserving validity mechanism, such as compatible proofs, or document and obtain approval for the residual risk. If this cannot be achieved within the chosen model, it is a release blocker for security-sensitive use.

The key-holder quorum can potentially decrypt individual ciphertexts if it reconstructs the private key; share splitting by itself does not stop colluding holders or a compromised tally environment. The implementation MUST prevent routine disclosure and publication of individual readable ballots, enforce controlled access, avoid associating plaintext with timing/device/order, and assess collusion, logging and side channels. Tally-only decryption where feasible is preferable, but must be compatible with the specified generate/split key model and selected protocol. No mathematical guarantee against all authorised collusion is implied.

## 8. Privacy and metadata

Do not store voter identity alongside a ballot. No timestamps, sequential identifiers, device identifiers, IP addresses or log correlation fields may be stored with readable choices; do not expose ciphertext arrival order as a route to later plaintext association. A separate eligibility table alone is insufficient to guarantee anonymity. Review proxy, HTTP, TLS terminator, database, backups, telemetry, session identifiers, access logs, queue ordering and operational observation together.

During voting the committee and members may see aggregate operating counts (eligible, issued, received, abandoned), without partial candidate results. Delayed or batched publication may be necessary to reduce timing correlation in small elections. No decryption key or plaintext ballot is available to the ordinary ballot server during voting. Joint trustee misconduct and compromised clients are residual risks.

Reconciliation is defined for each round: issued sessions = accepted ballots + abandoned/expired sessions + active sessions; active = 0 after close. Use mutually exclusive terminal states and prevent concurrent double counting. In paper-register mode the committee independently compares its records and the system totals. Disagreement blocks certification pending committee decision and possible cancellation.

## 9. Audit and result publication

The user-facing QR verification bundle and voter-facing verification application are removed from scope. The system MUST still provide an election protocol/report for the committee with configuration, committee approvals, counts, outcome, software release and incidents. Restrict operational logs and identity evidence to authorised persons under approved retention and dispute rules. Publish only approved aggregate results and relevant rules; no readable individual ballots, raw tokens, per-ballot timestamps, booth IDs or identity mappings.

Retain immutable or tamper-evident event records for administrative actions, signed release/manifest fingerprints and independently retained checkpoints. These aid detection but a hash chain managed only by one operator does not establish that every input was truthful or prevent rewritten histories and split views. Auditors may examine and independently recalculate the aggregate under access-controlled conditions, provided no linkage to voters is disclosed. Do not imply that auditability proves the browser captured every choice correctly.

## 10. Web delivery, device and server controls

- Publish and freeze a reviewed release for the election: source revision, client assets, dependencies, deployment image and configuration. Audit server and reverse proxy, runtime, database, administrative access and deployment changes.
- Prevent client-code changes during the election, no third-party trackers or dynamic executable code. CSP, TLS and subresource integrity are defence in depth, not proof against a malicious server that controls the initial page. Independently sample delivered assets from multiple clients where practical; sampling cannot prove identical code was served to everyone.
- Browser and tablet preparation includes current OS/browser, verified address and certificate, private booth, kiosk/session isolation, no screen sharing or camera recording, and tested removal of client state after each vote. Avoid storing plaintext in cookies, URLs, caches, local storage or logs. Validate touchscreen and accessibility.
- Use role-based access, MFA for administrators and committee, short sessions, least privilege, protected backups, signed configuration, read-only deployments where practical, and witnessed administrative changes. TLS ends at its termination component; server operators and device compromise remain part of the threat model.
- Key-holder apps require secure distribution, version management, access protection and recovery/deletion processes. They must not use the voting tablet's shared voter session.

## 11. Data model and interface outline

| Object | Minimum information | Privacy and integrity boundary |
|---|---|---|
| Election | Election/round ID, state, frozen rules, candidates, manifest digest | Immutable after opening |
| Trustee | Holder ID, public ceremony status, share acknowledgement | No private share on the central server |
| Eligibility | Restricted voter reference, eligibility and entitlement state | No ballot choice or persistent voter-to-ciphertext mapping |
| Booth session | Election ID, short-lived capability, lock state and expiry | Avoid durable identifying correlation; one accepted cast |
| Ballot | Election ID, encrypted selection, validation data | No plaintext, per-voter identity or exposed ordering |
| Tally | Frozen set commitment, aggregate counts, calculation record, approvals | No unapproved individual plaintext disclosure |
| Incident/report | Category, decisions, software/version and reconciliation | Restrict access; no sensitive voting choice |

Reference API families: administrative draft/approve/open/close/certify; eligibility import and check; booth activate/status; manifest/public key fetch; encrypted ballot submit with idempotent acknowledgement; trustee ceremony and tally participation; restricted incident/report access. These are logical interfaces, not completed API schemas. Add authentication, authorization, CSRF, replay protection, auditability, rate limits, concurrency and retry semantics before coding.

## 12. Security and operational failure handling

| Event | Required action |
|---|---|
| Unused booth fails | Disable booth and record incident. Other booths may continue if election integrity is unaffected; no session resume. |
| In-progress voter abandons or device fails | Consume entitlement and count session abandoned; do not silently reissue. Confirm legal classification in advance. |
| Submission response lost | Idempotently resolve accepted vs not accepted without double-counting. If irreconcilable, block certification and cancel as appropriate. |
| Network/server/power failure | Stop if integrity or secrecy cannot be established; preserve evidence. No pause/resume feature. Committee may cancel and restart with new election/key. |
| One required share lost or compromised | Block tally; notify committee. In absence of approved recovery, cancel/restart. Assess confidentiality breach if compromised. |
| Count mismatch, altered code/key or unauthorised action | Block certification, preserve restricted evidence, invoke dispute procedure and cancel if integrity cannot be established. |

## 13. Acceptance tests and release gates

1. Simulate 20, 100 and 500 voters with multiple concurrent tablets; exercise same-voter/different-booth collisions, single-use capability, idempotent retries and close/cast race.
2. Confirm no plaintext ballot is sent over the network, stored in logs, telemetry or browser persistence. Audit all paths including proxies, backups, diagnostics and key-holder app.
3. Create independent election/round keys; verify n distinct shares are required, a missing or wrong-round share prevents tally, and a server without shares cannot decrypt. Test interrupted ceremonies, substitution, invalid shares, loss and cleanup.
4. Test tampered manifest/public key/client code, malicious server delivery to one tablet and compromised trustee device; record which attacks are detected and which remain assumptions.
5. Verify allowed, blank/abstain and invalid encodings; prevent overvotes and malformed or replayed ciphertexts according to the reviewed mechanism; independently recalculate known test totals.
6. Reconcile all states and counts; verify no partial candidate totals before authorised close, no non-approved restarts, correct tie and changed-candidate new rounds.
7. Conduct independent cryptographic/security review, privacy assessment, legal/election-rule review, key-holder usability and accessibility testing, and a non-binding pilot before binding elections. Include cost and support for the trustee app and security review in planning; no effort estimate is asserted here.

## 14. Czech brief consistency check and outstanding decisions

The Czech brief and this technical design agree on in-person voting, several booths, no interim candidate results, committee supervision, source-code inspection, and a private key shared among multiple committee members. The following require amendment or an explicit project decision:

1. **Individual ballots:** the Czech section on verifiable results says decrypted votes can be checked, whereas its privacy section says readable individual ballots are not published. This specification chooses *no publication of readable individual ballots*; the permitted extent of restricted committee/auditor access needs approval.
2. **Verification package:** the Czech table for members and concluding recommendation still mention a public verification package; this revision removes it as requested. Update those references before approval. Ordinary committee reports and audit evidence remain.
3. **Two of three vs all shares:** the Czech conclusion says two of three, while the chosen split-key design requires all n shares. Two authorisations may open/close an election, but tally requires every designated share holder. Amend the Czech text or deliberately approve a different scheme.
4. **Cryptographic wording:** the public key encrypts on tablets; the private key is split. Opening/closing authorization is a separate control and does not automatically follow from asymmetric encryption.
5. **Code availability:** the Czech text promises open GitHub source; an initially private repository is compatible only if publication is a later approved step. Do not state public availability prematurely.
6. **Operational statistics:** the Czech access table excludes member access to operational data while current requirements allow aggregate live counts. Clarify permissible aggregation and publication delay.
7. **Scope and estimate:** validate whether the Czech 20-person-day estimate includes the mobile key-holder app, cryptographic review, security audit, integration and pilot. It is not validated by this specification.

## 15. Source references

- NIST, [Performance Requirements for End-to-End Verifiable Elections](https://tsapps.nist.gov/publication/get_pdf.cfm?pub_id=905908) — terminology and verification limits.
- NIST, [Threshold Cryptography](https://csrc.nist.gov/projects/threshold-cryptography) — background on sharing and threshold operations; this specification selects generate-then-split.
- Helios, [Privacy](https://vote.heliosvoting.org/privacy) — example of trustee-collusion and ballot secrecy limitations; not an endorsement of its implementation.
- [ODS statutes](https://www.ods.cz/o-nas/stanovy) and [GDPR](https://eur-lex.europa.eu/eli/reg/2016/679/oj) — legal review inputs, not conclusions of compliance.
