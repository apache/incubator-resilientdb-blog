---
layout: article
title: "ResFinance: AI-Powered Intelligent Finance Built on ResilientDB"
author: haseeb_anish
tags: ResFinance ResilientDB ResWallet ResContract SmartContracts MSPCIFormer PersonalFinance BillSplitting CryptoAnalytics
mathjax: false
show_edit_on_github: false
aside:
  toc: true
article_header:
  type: overlay
  theme: dark
  background_color: "#203028"
  background_image:
    gradient: "linear-gradient(135deg, rgba(34, 139, 87 , .4), rgba(139, 34, 139, .4))"
    src: /assets/images/resauc/giphy.webp
---

AI-powered finance platform built on ResilientDB, integrating ResWallet and ResContract for personal finance management, secure bill splitting, and ML-driven cryptocurrency investment insights.

<!--more-->

## The Story Behind ResFinance

Keeping track of our money sounds simple until everyday life gets involved. There is rent to plan for, a grocery bill to split, a subscription we forgot about, and the question of how much we can actually save at the end of the month. We found ourselves moving between spreadsheets, expense trackers, messages, and market charts just to understand one financial picture. Knowing our balance was only part of the problem; we also wanted to understand what we owed, what others owed us, and which decisions that balance could realistically support. We created **ResFinance** to bring those pieces together: personal finance, shared expenses, and research-driven crypto insights, supported by verifiable records and explicit user approval.

## The Challenges We Set Out to Solve

Our motivation came from five gaps we wanted to address in a connected financial workflow:

1. **Fragmented financial management.** Income, budgets, shared expenses, and investment research often live in separate tools. Moving numbers between them makes it harder to maintain a consistent picture of available savings.
2. **Limited visibility into record history.** A balance alone does not explain how it was calculated. We wanted a history of changes, identifiable source records, and financial views that could be rebuilt and checked.
3. **Weak ownership of sensitive actions.** Logging in and approving an obligation should be deliberate decisions. We wanted users to control a cryptographic identity and see exactly what they were authorizing.
4. **Uncertainty around shared settlements.** A split is more than dividing a total: participants must agree on their shares, partial settlements must reconcile, and both sides need consistent outstanding balances.
5. **Financial insights disconnected from affordability and risk.** A price forecast is less useful when it ignores a user's savings, liquidity needs, or the model's own error. We wanted analysis that exposes these assumptions instead of hiding them.

## From Financial Challenges to an Integrated Solution - ResFinance

With these problems in mind, we designed **ResFinance** as an integrated financial platform built on four complementary technologies: **Apache ResilientDB, ResWallet, ResContract, and MSPCIFormer**. Together, these technologies enable users to manage their personal finances, create shared expenses, approve and settle obligations, and leverage their available savings to explore cryptocurrency investment scenarios.

Each technology serves a distinct purpose within the platform: **ResilientDB** provides a persistent and verifiable storage layer for financial and research records; **ResWallet** enables secure blockchain-based identity and cryptographic authorization; **ResContract** enforces shared expense obligations and settlement rules through smart contracts; and our **MSPCIFormer** adaptation generates 7-day cryptocurrency forecasts to support risk-aware investment insights. A unified user interface brings these capabilities together, while a **FastAPI** backend orchestrates interactions, validates requests, and maintains consistency across the system.

![Figure 1: The ResFinance technology ecosystem, illustrating how Apache ResilientDB, ResWallet, ResContract, and MSPCIFormer collectively power a unified, blockchain-enabled, and AI-driven financial platform.](/assets/images/ResFinance/1-ResFinance-Ecosystem.png)

***Figure 1:** The ResFinance technology ecosystem, illustrating how Apache ResilientDB, ResWallet, ResContract, and MSPCIFormer collectively power a unified, blockchain-enabled, and AI-driven financial platform.*

## Deep Dive into ResFinance

**[ResFinance](https://github.com/haseebshaik00/ResFinance) is an AI-powered finance platform built on ResilientDB, integrating ResWallet, a custom-built blockchain identity wallet, and ResContract-powered smart contracts to enable personal finance management, secure bill splitting, and ML-driven cryptocurrency investment insights.**

At the core of ResFinance are three interconnected dashboards: **Personal Finance, Friends & Groups (Bill Splitting), and Crypto Intelligence**, each addressing a distinct aspect of financial management while contributing to a unified financial workflow. The **Personal Finance** dashboard enables users to track income and expenses, manage budgets, schedule recurring transactions, and monitor their actual, projected, and available savings. It also incorporates **Smart Savings Insights**, which provides personalized explanations of financial activity and savings. The **Friends & Groups** dashboard extends this experience to collaborative financial management, allowing users to create groups, split shared expenses, approve obligations, and reconcile partial or complete settlements through **ResContract** smart contracts. Confirmed group obligations are reflected as receivables or payables within Personal Finance, ensuring that outstanding balances are incorporated into savings calculations. Building upon this financial foundation, the **Crypto Intelligence** dashboard combines the user's available savings, preferred risk profile, and seven-day cryptocurrency forecasts generated by our **MSPCIFormer** adaptation to construct risk-aware portfolio allocations across **Bitcoin (BTC), Ethereum (ETH), Solana (SOL), and USD cash**.

From an architectural standpoint, ResFinance is built using **React, TypeScript, and Vite** for the frontend, supported by a **FastAPI** backend organized as a modular monolith with dedicated domain, application, and infrastructure layers. **Apache ResilientDB** serves as the underlying distributed ledger, preserving encrypted financial records through an append-only, event-driven persistence model. **ResWallet** establishes user identity and enables cryptographic authentication and explicit authorization, while **ResContract** governs shared expense obligations and settlement state transitions. The **MSPCIFormer** forecasting model complements this blockchain infrastructure by providing research-driven cryptocurrency forecasts that inform risk-aware portfolio optimization.

![Figure 2: The ResFinance landing page, showcasing ResWallet-based authentication and three integrated financial dashboards: Personal Finance, Friends & Groups, and Crypto Intelligence, powered by Apache ResilientDB.](/assets/images/ResFinance/2-ResFinance-Landing-Page.png)

***Figure 2:** The ResFinance landing page, showcasing ResWallet-based authentication and three integrated financial dashboards: Personal Finance, Friends & Groups, and Crypto Intelligence, powered by Apache ResilientDB.*

***Financial Precision and Operational Boundaries:** Financial accuracy and data consistency are fundamental considerations throughout the implementation of ResFinance. All USD amounts are represented internally as integer cents, while cryptocurrency prices, returns, and portfolio allocation weights are exchanged across API boundaries as validated decimal strings. Numerical model fitting and portfolio optimization are performed in memory, with final monetary allocations reconciled to exact cents, ensuring financial precision while supporting the numerical computations required for machine learning and investment analysis. Shared expense settlements operate using internal credits with no monetary value, while cryptocurrency portfolio allocations are presented as hypothetical investment scenarios for informational purposes. The platform does not facilitate fiat or cryptocurrency transfers, hold exchange assets, or execute trades. Within these operational boundaries, ResFinance demonstrates how **distributed ledger technology, cryptographic identity, smart contracts, and machine learning** can work together to deliver a connected, verifiable, and intelligent financial management experience.*

### System Architecture and End-to-End Workflow

The architecture of ResFinance is designed around a clear separation of responsibilities between the client, application services, blockchain infrastructure, and machine learning pipelines. Each component operates within an explicitly defined boundary, ensuring that sensitive cryptographic operations remain client-side, business logic is centrally orchestrated, and financial state remains consistent across the platform.

![Figure 3: The ResFinance system architecture, illustrating component interactions, cryptographic authorization, backend orchestration, blockchain persistence, smart contract execution, and machine learning workflows.](/assets/images/ResFinance/3-ResFinance-Architecture.png)

***Figure 3:** The ResFinance system architecture, illustrating component interactions, cryptographic authorization, backend orchestration, blockchain persistence, smart contract execution, and machine learning workflows.*

- **Client Communication and Cryptographic Authorization:** The frontend communicates with FastAPI through an OpenAPI-generated typed REST client, with requests routed through `/api/v1`. ResWallet maintains an isolated cryptographic signing environment, storing the private seed in encrypted form and retaining unlocked signing keys in the extension's background memory. Authentication challenges and sensitive financial operations are explicitly approved and signed within ResWallet, ensuring that private signing keys never leave the wallet.

- **Backend Orchestration and State Management:** The FastAPI modular monolith separates responsibilities across four layers: the presentation layer handles REST endpoints, authentication, and request validation; the application layer orchestrates workflows, verifies signed intents, and enforces authorization; the domain layer defines business rules, events, reducers, and state transitions; and the infrastructure layer manages repositories, blockchain gateways, and ML services. Financial actions are persisted as append-only domain events, from which reducers reconstruct consistent and traceable financial projections.

- **Blockchain Persistence and Smart Contract Execution:** Apache ResilientDB operates with four key-value replicas, a client proxy, and LevelDB persistence, storing financial events, authentication hashes, market observations, and research artifacts through dedicated repositories with sensitive payload encryption. A separate ResContract deployment, comprising four contract replicas and a client proxy, executes the `ResFinanceSettlement.sol` smart contract through a private native CLI gateway. Confirmed contract receipts establish authoritative settlement state, while background reconciliation workers recover missing confirmation events to maintain consistency between contract state and financial projections.

- **Research and Inference Pipeline:** Offline experimentation and model training are separated from online inference. Daily market observations from Coin Metrics, research manifests, model checkpoints, and supporting artifacts are persisted in ResilientDB. During inference, the backend retrieves and verifies the selected MSPCIFormer checkpoint, generates cryptocurrency forecasts, and combines them with covariance estimates, the user's risk profile, and available savings through a downstream portfolio optimization service, eliminating the need for per-request model training.

- **End-to-End Financial Workflow:** Consider a user paying for a shared dinner through Friends & Groups. The payer authorizes the split through ResWallet, and each debtor approves or rejects their assigned obligation. Following ResContract confirmation, corresponding domain events are persisted in ResilientDB and reflected as receivables and payables in Personal Finance. Partial or complete settlements trigger subsequent financial updates, with reconciliation workers recovering missing confirmation events when necessary. The resulting available savings, accounting for outstanding obligations and recurring commitments, becomes the default scenario capital for Crypto Intelligence, where it is combined with cryptocurrency forecasts and the user's risk profile to construct a hypothetical portfolio allocation.

Together, these architectural components enable financial actions initiated within one dashboard to propagate across the platform through cryptographic authorization, smart contract execution, event persistence, state reconstruction, and machine learning inference, without requiring manual synchronization between independent financial tools.

### Apache ResilientDB: The Backbone of ResFinance's Data Architecture

<div style="display: flex; flex-direction: row; justify-content: center; align-items: center; column-gap: 70px; margin: 20px 0;">
  <a href="https://expolab.org/">
    <img src="/assets/images/ResFinance/4.1-ExpoLab-Logo.png" alt="ExpoLab" style="width: 280px; display: inline-block; vertical-align: middle; background: #0b1324; padding: 12px; border-radius: 12px;">
  </a>
  <a href="https://resilientdb.apache.org/">
    <img src="/assets/images/ResFinance/4.2-ResilientDB-Logo.png" alt="Apache ResilientDB" style="width: 280px; display: inline-block; vertical-align: middle;">
  </a>
</div>

<p align="center">
  <strong>Figure 4: ExpoLab & Apache ResilientDB: The Technological Foundation of ResFinance</strong>
</p>

> Source: [**ExpoLab, UC Davis**](https://expolab.org/) and [**Apache ResilientDB**](https://resilientdb.apache.org/).

[**Apache ResilientDB**](https://resilientdb.apache.org/) is a distributed-ledger platform developed from research in fault-tolerant consensus and distributed transaction processing, with roots in the [Exploratory Systems Lab at UC Davis](https://expolab.org/). It provides the replicated execution and storage foundation on which applications can build auditable records. The [Apache source repository](https://github.com/apache/incubator-resilientdb) and [Beacon documentation](https://beacon.expolab.org/docs/resilientdb) describe the wider ecosystem.

In ResFinance, ResilientDB is the **only persistent application and research database**. It stores authentication challenge and refresh-token hashes, revocation and nonce-use markers, Finance and Groups events, risk-profile events, market observations, research manifests, and encrypted model artifacts. We do not maintain a second persistent cache or a separate analytics database.

Our local KV topology consists of 4 replicas and a private client proxy, with LevelDB-backed durable volumes. We pinned the upstream source to commit [`4de5cb43686276ace4307f44839a1de920ab524a`](https://github.com/apache/incubator-resilientdb/commit/4de5cb43686276ace4307f44839a1de920ab524a) and built a narrow native-CLI adapter around its tested operations. This is the path used by the application, rather than a browser-to-GraphQL connection. The event design makes the database useful beyond storing a final balance. An event contains its schema and aggregate versions, UTC timestamp, pseudonymous identifiers, payload hash, source references, and an optional contract receipt. Sensitive payloads use `AES-256-GCM`; the event metadata is authenticated as additional data. A correction appends a compensating event rather than overwriting the original history. A reducer can replay the stream to recover the current financial view.

Writes also carry idempotency keys. Repeating the same command returns its original result; reusing that key for different content produces a conflict. Expected-version checks reject stale commands. This protects the application from ordinary retries and conflicting edits, while retaining the evidence used to calculate the displayed projection. For research, we use content-addressed storage. Large artifacts are compressed, encrypted, divided into `256 KiB` logical chunks and `48 KiB CLI-safe` transport segments, and verified by segment, chunk, and full-content hashes on restoration. Public provider observations retain source, retrieval, availability, response-hash, and terms metadata. The complete trained bundle stays in ResilientDB; Git stores source, configuration, and bounded evidence.

### ResWallet: Secure Identity & Cryptographic Authorization

<table style="border: none; width: 100%;">
<tr>
<td style="width: 220px; vertical-align: middle; border: none; padding-right: 25px; text-align: center;">
<a href="https://github.com/haseebshaik00/ResFinance/tree/main/reswallet">
<img src="/assets/images/ResFinance/5-reswallet-logo.png" alt="ResWallet logo" width="200" height="200">
</a>
<br>
<small><strong>Figure 5: ResWallet</strong></small>
</td>
<td style="vertical-align: middle; border: none;">
<strong><a href="https://github.com/haseebshaik00/ResFinance/tree/main/reswallet">ResWallet</a> is the custom-built browser identity and signing wallet for ResFinance</strong>, providing an <code>Ed25519</code> identity, isolated key management, and explicit approval of sensitive operations rather than cryptocurrency custody. Inspired by <strong><a href="https://github.com/apache/incubator-resilientdb-resvault">ResVault</a></strong>, we redesigned its storage, unlock, communication, and signing mechanisms after identifying private-key exposure through webpage messages, plaintext password persistence, an exportable encryption key stored alongside ciphertext, and broad origin access in the audited revision. Our <a href="https://github.com/haseebshaik00/ResFinance/blob/main/docs/adr/0001-reswallet-hardening-strategy.md">architecture decision</a> documents these findings and the resulting security design; they do not characterize subsequent ResVault releases or imply drop-in compatibility.
</td>
</tr>
</table>

![Figure 6: ResWallet's end-to-end architecture for identity creation, encrypted key storage, challenge-based authentication, and cryptographic authorization.](/assets/images/ResFinance/6-ResWallet-Flow.png)

***Figure 6:** ResWallet's end-to-end architecture for identity creation, encrypted key storage, challenge-based authentication, and cryptographic authorization.*

**Wallet Creation:** ResWallet generates or imports a 32-byte seed, derives an `Ed25519` keypair, and constructs the wallet address from the last 20 bytes of `SHA-256(public_key)`. Argon2id derives a 256-bit encryption key from the user's password and a random salt, enabling `AES-256-GCM` encryption of the seed before it is persisted alongside public metadata in Chrome extension storage. No plaintext passwords, seeds, or derived keys are persisted. Unlocked signing material remains exclusively in extension memory and is cleared when the wallet locks, including after five minutes without trusted activity in a visible ResFinance tab, logout, suspension, or restart.

**Wallet Connection:** The React frontend retrieves public wallet status through an allowlisted content bridge. Selecting **Connect Wallet** sends the public key and address to FastAPI through `POST /api/v1/auth/challenges`. After validating the key-address relationship, the backend generates a five-minute authentication challenge and records its hash and public security context in ResilientDB. If unlocking is required, ResWallet derives the encryption key again and decrypts the seed locally without exposing it to the webpage or backend.

**Authentication and Authorization:** ResWallet displays the `auth.login` intent in its own approval popup and signs its canonical JSON representation using `Ed25519` only after explicit user approval. FastAPI verifies the signature, identity, challenge, signed context, expiry, and nonce before issuing a wallet-scoped session with a memory-only opaque access token and an HttpOnly, SameSite=Strict refresh cookie. ResilientDB persists refresh-token hashes and append-only session markers; refresh rotates the token, logout revokes the session and locks the wallet, and application reload requires renewed approval. The same signing boundary protects `split.approve`, `credits.fund`, and `settlement.authorize`, while ordinary finance entries use the authenticated session.

### ResContract: Enforcing Shared Obligations & Settlement

[ResContract](https://beacon.resilientdb.com/docs/rescontract) provides smart contract tooling and execution within the ResilientDB ecosystem, enabling developers to compile, deploy, invoke, and query Solidity contracts. Our integration uses the [pinned Apache contract source](https://github.com/apache/incubator-resilientdb/tree/4de5cb43686276ace4307f44839a1de920ab524a/ecosystem/smart-contract/rescontract) and its direct native CLI.

We implemented [`ResFinanceSettlement.sol`](https://github.com/haseebshaik00/ResFinance/blob/main/blockchain/contracts/ResFinanceSettlement.sol) as the authoritative state machine for shared obligations and internal-credit settlements. The contract is compiled using Solidity 0.8.28 to produce Homestead-compatible bytecode and deployed through Apache's CLI. FastAPI obtains the contract address and gateway caller from a read-only deployment registry, while four private contract replicas and a client proxy operate on a network separate from the application's KV cluster.

![Figure 7: ResContract workflow illustrating shared expense creation, debtor approval, internal-credit settlement, receipt verification, and synchronization of financial projections.](/assets/images/ResFinance/7-ResContract-Flow.png)

***Figure 7:** ResContract workflow illustrating shared expense creation, debtor approval, internal-credit settlement, receipt verification, and synchronization of financial projections.*

- **Expense Creation and Obligation Approval:** The payer signs the exact expense split through ResWallet. FastAPI verifies the payer's identity, group membership, allocated shares, and current group version before invoking ResContract to create a `PENDING` obligation for each debtor. Each debtor independently approves or rejects their obligation, transitioning it to `OPEN` or `REJECTED`. Approved obligations appear as payables and receivables in the respective Finance projections, with the corresponding contract receipts attached.

- **Internal-Credit Settlement:** Debtors can fund internal credits and authorize partial or full settlements. ResContract validates the debtor's identity, settlement amount, obligation status, available credits, overpayment restrictions, and replay markers before updating balances. The contract supports six obligation states: `PENDING`, `OPEN`, `PARTIALLY_SETTLED`, `SETTLED`, `REJECTED`, and `CANCELLED`. Internal credits are non-redeemable accounting entries with no cash value.

- **Cryptographic Authorization and Trust Boundary:** FastAPI verifies `Ed25519` signatures before invoking ResContract. The Solidity contract receives verified actor identifiers and intent/nonce hashes rather than independently verifying wallet signatures. The private gateway and restricted contract network form part of this authorization boundary. Group creation and membership are authenticated application events, whereas contract-affecting operations require explicit cryptographic signatures.

- **Contract Persistence and Restart Durability:** A compatibility patch to the pinned contract service introduces LevelDB persistence for account membership, runtime code, and selector mappings. Credit balances are stored as `logical_balance + 1`, allowing logical zero balances to remain represented by nonzero storage slots across restarts.

- **Settlement Confirmation and Reconciliation:** Settlement follows a request-confirmation saga across ResilientDB and ResContract. The backend appends a settlement request, executes the contract, verifies the resulting receipt and obligation state, and appends the confirmation alongside both Finance updates. If execution is interrupted after the contract commits, reconciliation workers recover the missing events idempotently using the stored request and existing receipt. Our local acceptance testing validated this recovery mechanism across interruptions and full-stack restarts without duplicating confirmations.

### From Forecasting Research to a Usable Scenario

#### Base Paper: MSPCIFormer and its Architecture

Our forecasting foundation is [*MSPCIFormer: A Multi-Scale Patching Channel-Independent Transformer for Cryptocurrency Price Forecasting*](https://doi.org/10.1111/exsy.70343), by Huali Zhao, Martin Crane, and Marija Bezbradica, published in *Expert Systems* in 2026. The study investigates how a Transformer can capture cryptocurrency price patterns at multiple temporal scales while limiting the influence of unstable cross-asset relationships.

**Research Motivation and Architectural Design**

- **Multi-Scale Patching:** Historical observations are segmented using different patch lengths, allowing the model to learn temporal patterns at more than one resolution.
- **Channel-Independent Processing:** Each asset series is encoded separately using shared model parameters, rather than explicitly mixing all assets at each encoding step.
- **Transformer Encoding:** Each patch representation passes through an encoder with multi-head self-attention and a feed-forward network to produce a scale-specific forecast.
- **Learnable Aggregation:** Trainable scale weights combine the individual forecasts into a final output. Once trained, the same aggregation weights are reused during inference.

![Figure 8: MSPCIFormer architecture illustrating channel-independent multi-scale patching, Transformer encoding, and an aggregation layer with learnable weights.](/assets/images/ResFinance/8-MSPCIFormer.jpg)

***Figure 8:** MSPCIFormer architecture illustrating channel-independent multi-scale patching, Transformer encoding, and an aggregation layer with learnable weights.*

> Original architecture reproduced from **Figure 2** of [Zhao, Crane, and Bezbradica (2026)](https://doi.org/10.1111/exsy.70343). <br> Source: [MSPCIFormer Architecture Diagram (Wiley)](https://onlinelibrary.wiley.com/cms/asset/3ab3c31d-2efc-4ace-89f3-74e810a8743e/exsy70343-fig-0002-m.jpg). All credit belongs to the original authors and publisher.

**Experimental Design and Findings**

- **Dataset:** 1,728 aligned daily observations from Yahoo Finance, covering April 10, 2020 through January 1, 2025. The study uses eight cryptocurrency series (ADA, BNB, BTC, DOGE, ETH, SOL, TRX, and XRP), with BTC, ETH, and ADA as prediction targets.
- **Evaluation:** A five-day historical input setting is evaluated across 1, 3, 5, 7, and 15-day forecast horizons. The authors use a chronological 70/10/20 train/validation/test split and five expanding-window walk-forward folds.
- **Metrics:** The study evaluates statistical errors (`MAE`, `MSE`) alongside directional accuracy (`MDA`), Sharpe ratio, and maximum drawdown (`MDD`), distinguishing price accuracy from financial usefulness.
- **Findings:** The architecture is competitive at several shorter horizons, but performance varies across assets, horizons, and evaluation protocols. The authors identify adaptive scale selection as a direction for future research; their results do not establish consistently profitable trading.

**Our Adaptation of the Base Architecture**

We implemented a clean-room three-asset adaptation rather than an exact reproduction of the published model or a copy of the authors' code. Our implementation takes completed daily BTC, ETH, and SOL prices and directly predicts all seven future daily prices for each asset. The local configuration uses a five-day input window, patch sizes of four and five, stride two, a 16-dimensional encoder, two attention heads, one Transformer layer, and dropout of `0.2`.

#### Our Novelty: Volatility-Adaptive Scale Aggregation (VASA) MSPCIFormer

The original adaptation learns global scale weights during training and reuses them across assets and input samples. Cryptocurrency markets, however, can alternate between relatively stable periods and episodes of heightened volatility. This motivated our research question: **Can recent asset-specific volatility improve forecasting by dynamically adjusting the contribution of each temporal scale?**

> We proposed Volatility-Adaptive Scale Aggregation (`VASA`), an extension to the original MSPCIFormer adaptation that preserves the multi-scale patching and Transformer architecture while modifying the aggregation mechanism.

**How VASA works**

- **Volatility Estimation:** Calculate recent volatility separately for each asset using historical observations available at the forecast origin. Candidate lookback windows of 7, 14, and 30 days are evaluated using validation data.
- **Adaptive Scale Logits:** A small neural network maps the volatility features to adjustments of the learned scale logits.
- **Dynamic Aggregation:** A `softmax` transformation converts the adjusted logits into normalized scale weights, allowing their contributions to vary by asset and input sample.
- **Forecast Generation:** The adaptive weights combine the same scale-specific predictions to generate a direct seven-day price forecast. The forecasting target remains unchanged, enabling a controlled comparison with the original adaptation.

**Experimental Protocol and Comparative Evaluation**

Our active experiment used 2,409 aligned daily observations from April 10, 2020 through November 13, 2026. Both implementations were evaluated under a common chronological protocol with seven-day embargoes, three expanding walk-forward folds, and random seeds `2025`, `2026`, and `2027`. Preprocessing was fitted exclusively on the training data. Model selection used validation `MAPE`, while the final holdout remained untouched until reporting.

<table style="display: table !important; width: 100% !important; min-width: 100%; table-layout: fixed; border-collapse: collapse;">
  <thead>
    <tr>
      <th style="width: 40%; text-align: left;">Held-out measure</th>
      <th style="width: 30%; text-align: right;">Original MSPCIFormer adaptation</th>
      <th style="width: 30%; text-align: right;">VASA-MSPCIFormer</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>BTC Day-7 price MAE</td>
      <td style="text-align: right;">$3,582.00</td>
      <td style="text-align: right;">$3,596.83</td>
    </tr>
    <tr>
      <td>ETH Day-7 price MAE</td>
      <td style="text-align: right;">$173.89</td>
      <td style="text-align: right;">$174.64</td>
    </tr>
    <tr>
      <td>SOL Day-7 price MAE</td>
      <td style="text-align: right;">$9.0293</td>
      <td style="text-align: right;">$9.0792</td>
    </tr>
    <tr>
      <td>Seven-day return MAE</td>
      <td style="text-align: right;">5.8541%</td>
      <td style="text-align: right;">5.8824%</td>
    </tr>
    <tr>
      <td>Directional accuracy</td>
      <td style="text-align: right;">50.46%</td>
      <td style="text-align: right;">49.60%</td>
    </tr>
    <tr>
      <td>All-horizon MAPE</td>
      <td style="text-align: right;"><strong>4.4252%</strong></td>
      <td style="text-align: right;">4.4619%</td>
    </tr>
  </tbody>
</table>

*These are ResFinance's [November 14, 2026 research results](https://github.com/haseebshaik00/ResFinance/blob/main/docs/research/mspciformer-vasa-phase1-v2.md), not the original paper's results or a measure of live performance.*

VASA did not demonstrate an improvement on the untouched holdout, and validation `MAPE` independently selected the original adaptation. We therefore deployed the **Original MSPCIFormer checkpoint** for the Crypto Intelligence dashboard and retained VASA as our evaluated research contribution. The findings are specific to these two implementations and the experimental protocol; they do not establish superiority over other forecasting methods. Directional accuracy close to 50% further highlights the limitations of using this forecast as a standalone investment signal.

#### Our Implementation: Forecasts, Portfolio Policy, and Daily Automation

ResFinance translates the selected forecasting model into a read-only portfolio scenario through a reproducible research pipeline, a risk-aware allocation policy, and automated market-data ingestion. Training and model comparison are separated from daily application operation.

![Figure 9: ResFinance’s integrated research-to-portfolio allocation workflow, from offline model evaluation and ResilientDB-backed daily inference to risk-aware optimization, confidence-weighted blending, and final personalized portfolio allocation.](/assets/images/ResFinance/9-Research-Flow.png)

***Figure 9:** ResFinance’s integrated research-to-portfolio allocation workflow, from offline model evaluation and ResilientDB-backed daily inference to risk-aware optimization, confidence-weighted blending, and final personalized portfolio allocation.*

**Research Pipeline and Checkpoint Inference**

- **Data Acquisition and Preprocessing:** Fetch completed daily BTC, ETH, and SOL `PriceUSD` observations from Coin Metrics, align them on UTC market dates, and apply the saved log-price preprocessing configuration.
- **Offline Training and Evaluation:** Train the original and VASA adaptations using the same chronological protocol, embargoes, seeds, and expanding walk-forward folds. Use validation performance to select the checkpoint and report the untouched holdout separately.
- **Reproducible Artifact Persistence:** Record dataset, code, configuration, dependency, environment, model, and artifact hashes, as well as seeds and chronological splits. Store the run manifest and encrypted checkpoint, preprocessing parameters, predictions, metrics, and figures in ResilientDB's encrypted blob repository.
- **Daily Data Refresh:** Validate and archive newly completed market observations in ResilientDB without retraining, comparing, or promoting models.
- **Verified Inference:** Restore the selected checkpoint and its preprocessing parameters, then generate the next seven daily point forecasts from eligible observations. The API preserves the actual data cutoff and forecast dates rather than representing stale forecasts as current.
- **Forecast Visualization:** The dashboard's Historical Error Range applies empirical `P10/P50/P90` held-out residual quantiles to the point forecast path. These historical error bands are not a validated `80% prediction interval` and are not used as portfolio inputs.

***Note:** Our active forecasting experiment uses 2,409 aligned daily UTC closing-price observations for BTC, ETH, and SOL, spanning April 10, 2020, through November 13, 2026. Research data and experimental artifacts are persisted in ResilientDB with recorded provenance; raw provider payloads are not committed to GitHub. The linked research protocol documents the data preparation, training, evaluation, and reproduction procedure, subject to applicable provider licensing terms.*

**Risk-Aware Portfolio Allocation Workflow**

- **Price Prediction:** The selected MSPCIFormer checkpoint processes the five-day input window and generates seven daily price predictions for each of BTC, ETH, and SOL.
- **Expected Returns:** Convert each asset's Day-7 point forecast into an expected seven-day return using `μ = P₇ / P₀ − 1`, where `P₀` is the latest eligible observed price and `P₇` is the predicted Day-7 price.
- **Historical Market Risk:** Estimate Ledoit–Wolf covariance from 365 aligned daily returns and scale it by seven (`Σ₇ = 7 × CovLW`). This captures asset volatility and joint movement.
- **Mean–Variance Optimization:** Solve the long-only crypto-sleeve objective `maximize μᵀm − 5(mᵀΣ₇m)`, subject to nonnegative weights that sum to one. CVXPY tries `CLARABEL` first, then `SCS` on the same objective; solver failure produces an explicit error.
- **Model Confidence:** Derive a blending coefficient `c = √(D × E)` from held-out directional skill (`D`) and the predicted-signal-to-error component (`E`). The coefficient controls the forecast's influence on allocation; it is not a probability of accuracy or profit.
- **User Risk Profile:** Combine investment horizon, risk tolerance, and inverted liquidity needs to determine the saved risk profile. Each profile specifies a strategic allocation across BTC, ETH, SOL, and USD cash.
- **Weighted Blending:** Let `q` denote total crypto exposure, `s` the strategic weights normalized within the crypto sleeve, and `m` the optimizer's crypto-only weights. Compute `w_crypto = q × [(1 − c)s + cm]`. The cash weight remains fixed at `1 − q`.
- **Final Allocation:** Apply the blended weights to the entered capital and reconcile fractional cents using the largest-remainder method. The BTC, ETH, SOL, and USD amounts sum exactly to the entered capital. The dashboard presents a hypothetical scenario and does not execute trades.

The strategic targets associated with the saved risk questionnaire are:

<table style="display: table !important; width: 100% !important; min-width: 100%; table-layout: fixed; border-collapse: collapse;">
  <thead>
    <tr>
      <th style="width: 28%; text-align: center;">Risk profile</th>
      <th style="width: 18%; text-align: center;">BTC</th>
      <th style="width: 18%; text-align: center;">ETH</th>
      <th style="width: 18%; text-align: center;">SOL</th>
      <th style="width: 18%; text-align: center;">USD Cash</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: center;">Conservative</td>
      <td style="text-align: center;">20%</td>
      <td style="text-align: center;">15%</td>
      <td style="text-align: center;">5%</td>
      <td style="text-align: center;">60%</td>
    </tr>
    <tr>
      <td style="text-align: center;">Balanced</td>
      <td style="text-align: center;">25%</td>
      <td style="text-align: center;">40%</td>
      <td style="text-align: center;">15%</td>
      <td style="text-align: center;">20%</td>
    </tr>
    <tr>
      <td style="text-align: center;">Growth</td>
      <td style="text-align: center;">30%</td>
      <td style="text-align: center;">35%</td>
      <td style="text-align: center;">25%</td>
      <td style="text-align: center;">10%</td>
    </tr>
  </tbody>
</table>

The strategic profile determines total crypto exposure and the USD cash reserve. Optimization and confidence-weighted blending refine only the BTC, ETH, and SOL composition within that exposure, preserving the user's selected risk profile.

**Daily Automation and Operational Safeguards**

- **Scheduled Ingestion:** GitHub Actions schedules a local macOS ARM64 self-hosted runner at **6:00 AM fixed PST**. The wrapper uses the previous PST calendar date as its cutoff and verifies that it corresponds to a completed UTC market day. Fixed PST does not shift with daylight saving time.
- **Immutable Observation archive:** Fetch and validate BTC, ETH, and SOL history through the cutoff, persist the observations in ResilientDB, and commit only a bounded dated ingestion receipt to the repository. Public market observations retain provider attribution and documented non-commercial research terms.
- **Inference-Only Operation:** The next forecast read restores the verified model and saved preprocessing parameters to generate forecasts from newer eligible observations; it does not perform training or model selection.
- **Catch-up and Failure Handling:** An optional macOS dispatcher checks same-day evidence and workflow runs before dispatching a missed ingestion. If data coverage is stale, the API reports the actual forecast dates and the reason for staleness.

The automation depends on runner availability, Docker services, provider access, and repository permissions. By separating offline research from daily market-data ingestion and inference, ResFinance maintains a traceable path from the selected research checkpoint to the final portfolio scenario without treating a statistical forecast as a guaranteed financial outcome.

***Bringing the Ecosystem Together:** ResFinance integrates these technologies through FastAPI's application layer, establishing a unified yet modular architecture in which each component retains a distinct responsibility. ResWallet provides cryptographic identity and transaction authorization, ResContract governs obligation and settlement state, MSPCIFormer delivers cryptocurrency price forecasts, and Apache ResilientDB serves as the common persistent foundation across application and research workflows. Together, these technologies enable ResFinance to combine secure financial management, verifiable social transactions, and AI-driven financial intelligence within a single integrated platform.*

## ResFinance in Action: An End-to-End Product Demonstration

The best way to understand the product is to follow the three dashboards in order. This demonstration uses **December 2026** as the sample reporting and savings month across Personal Finance and Crypto Intelligence. The captured screens show representative financial records, approved group obligations that remain outstanding from earlier months, and a market forecast based on completed observations through December 8, 2026. All financial records shown are for demonstration purposes. The market forecast uses the latest available completed observations independently of the selected savings month.

### Personal Finance: Understand The Savings Behind the Number

![Figure 10: Personal Finance Dashboard for December 2026, showcasing the current balance, monthly income, expenses, available savings, and management of transactions, monthly budgets, and recurring commitments.](/assets/images/ResFinance/10-Personal-Finance.png)

***Figure 10:** Personal Finance Dashboard for December 2026, showcasing the current balance, monthly income, expenses, available savings, and management of transactions, monthly budgets, and recurring commitments.*

The top summary cards distinguish the all-time recorded current balance from the selected month's income, expenses, and available savings. In our December demonstration, the user has a current balance of **$16,950**, with **$7,000 in monthly income**, **$400 in recorded expenses**, and **$6,125 in available savings** after accounting for recurring commitments and outstanding obligations. Expand **Add A Finance Record (Update Your Ledger)** to record income or expenses, establish category-specific monthly budgets, or define recurring income and expense items. A recorded transaction can reference its corresponding recurring entry, preventing the same financial commitment from being counted twice in the savings calculation. Every saved change appends an encrypted, auditable event to ResilientDB, preserving the underlying financial history.

![Figure 11: Financial activity and Trends for December 2026, illustrating monthly cash flow, transaction history, budget utilization, recurring commitments, category-wise spending, running daily balance, and six-month cash-flow patterns.](/assets/images/ResFinance/11-Personal-Finance.png)

***Figure 11:** Financial activity and Trends for December 2026, illustrating monthly cash flow, transaction history, budget utilization, recurring commitments, category-wise spending, running daily balance, and six-month cash-flow patterns.*

The **Cash Flow** panel provides a visual breakdown of monthly income, expenses, and projected savings while explicitly identifying the components used in the savings calculation. **Recent Transactions** presents the recorded financial ledger, while **Budgets & Commitments** compares actual spending against category-specific monthly limits and lists recurring financial commitments and obligations. For instance, the December demonstration shows **$150 spent against a $300 Food & Groceries budget**, leaving $150 available within that category, while Utilities has used $150 of its $250 monthly limit. A recurring apartment rent commitment of $500 is also accounted for in the projected savings calculation.

>Archive-style correction controls append void or deactivation events instead of erasing historical records. Budget limits serve as planning guardrails and are not automatically treated as spent money.

The savings calculation is explicit and incorporates both recorded financial activity and outstanding commitments:

```text
• Actual savings    = Recorded income − Recorded expenses
• Projected savings = Actual savings + Unmatched recurring income − Unmatched recurring expenses + Confirmed receivables − Confirmed payables
• Available savings = max(0, Projected savings)
```

For December 2026, the demonstration yields:

```text
• Actual savings    = $7,000 − $400 = $6,600
• Projected savings = $6,600 − $500 + $425 − $400 = $6,125
• Available savings = max(0, $6,125) = $6,125
```

Confirmed receivables and payables remain in each later month's projection while they are outstanding, even when their due dates were in an earlier month.
The December calculation therefore includes **$425 in outstanding receivables** and **$400 in outstanding payables** carried from approved group obligations; the network view shows $225 and $200 after counterparty offsets.
Partial settlement reduces only the remaining balance; confirmed full settlement removes that obligation from subsequent monthly projections.
An obligation due in a future month is excluded until its due month, and pending obligations are excluded until approved.

The **Your Financial Trends** section provides three complementary visualizations:

- **Spending By Category:** Illustrates the distribution of recorded monthly expenses across financial categories.
- **Balance Through The Month:** Tracks the running daily ledger balance throughout the selected reporting month.
- **Cash Flow Over Time:** Compares income, expenses, and available savings across exactly six reporting months, enabling users to identify broader financial trends.

Together, these visualizations transform individual ledger entries into an interpretable picture of the user's financial activity, spending behavior, and savings capacity.

![Figure 12: Smart Savings Insights for December 2026, showcasing natural-language financial queries, evidence-grounded explanations, verified savings calculations, deterministic template fallback, and transparent data freshness and provenance.](/assets/images/ResFinance/12-Personal-Finance.png)

***Figure 12:** Smart Savings Insights for December 2026, showcasing natural-language financial queries, evidence-grounded explanations, verified savings calculations, deterministic template fallback, and transparent data freshness and provenance.*

The **Smart Savings Insights** section introduces a read-only, AI-assisted interface through which users can ask natural-language questions about their recorded savings, budgets, recurring commitments, shared obligations, and cryptocurrency analysis. In our demonstration, the user asks, *"How can I improve my savings?"* The assistant retrieves authorized financial evidence and presents three verified findings based on 12 source records:

- **Actual savings:** $6,600 after deducting recorded expenses from recorded income.
- **Projected savings:** $6,125 after accounting for recurring items and outstanding approved obligations.
- **Available savings:** $6,125 available for subsequent portfolio scenario analysis.

Behind the scenes, the backend assembles an authorized fact bundle from Personal Finance, Friends & Groups, and the user's saved risk profile. The optional pinned `Qwen/Qwen2.5-1.5B-Instruct` model selects relevant fact IDs rather than independently generating financial figures. The server validates these selections and renders the final statements exclusively from verified evidence.

>When the model is unavailable or returns an invalid selection, the system falls back to deterministic templates, as illustrated by the **Verified template fallback** indicator in our demonstration.

The **Data Freshness and Provenance** panel further exposes the projection version, savings calculation identifier, calculation methodology version, source event IDs, fact bundle identifier, and model revision. This provides transparency into how each explanation was derived and which underlying records support it. Importantly, Smart Savings Insights operates within a strictly read-only execution boundary. It cannot modify financial records, approve obligations, invoke ResWallet, execute ResContract operations, access ResilientDB directly, or perform trades. The calculated available savings of **$6,125** subsequently serves as the financial input to the **Crypto Intelligence** dashboard, connecting personal financial management with personalized cryptocurrency portfolio scenario analysis.

### Friends & Groups: Turn A Bill Split Into An Agreed Obligation

![Figure 13: Friends & Groups dashboard showcasing the group network, individual net balances, effective payables and receivables, funded internal credits, and active group obligations.](/assets/images/ResFinance/13-Bill-Split.png)

***Figure 13:** Friends & Groups dashboard showcasing the group network, individual net balances, effective payables and receivables, funded internal credits, and active group obligations.*

The **Friends & Groups** dashboard extends personal financial management to collaborative expense sharing, enabling users to create groups, split expenses, track outstanding obligations, and settle approved debts through ResContract. Start by creating a group using **New Group**, assigning yourself a display name, and adding friends through their wallet addresses. The group owner controls membership, while each participant is associated with their cryptographically authenticated wallet identity. The **Your Groups Network** panel aggregates approved obligations across all groups. In our December demonstration, the user participates in **2 groups with 7 connections**, holds **$125 in funded internal credits**, and has **$200 in effective payables** and **$225 in effective receivables**.

The **Net Balances** panel provides a counterparty-level breakdown of these obligations:

- **Haseeb:** −$150.00 (net payable)
- **Dev:** +$125.00 (net receivable)
- **Haseeb R:** +$75.00 (net receivable)
- **Anish:** −$50.00 (net payable)
- **Bismanpal:** +$25.00 (net receivable)

Selecting an active group provides a more granular view of its financial activity. In our demonstration, the **Tahoe Trip** group consists of 8 members, with $125 in available internal credits, $400 in approved outstanding payables, and $425 in approved outstanding receivables. Unlike the group-specific totals, the network-level effective balances account for offsetting approved obligations with individual counterparties.

![Figure 14: Group management interface illustrating wallet-based member addition, internal credit funding, and shared expense creation through equal or exact-amount splits with ResWallet authorization.](/assets/images/ResFinance/14-Bill-Split.png)

***Figure 14:** Group management interface illustrating wallet-based member addition, internal credit funding, and shared expense creation through equal or exact-amount splits with ResWallet authorization.*

Expand **Update the Group - Add Member, Expense & Fund Credits** to access three core group management operations:

- **Add Member:** Add a participant using their wallet address and display name.
- **Fund Internal Credits:** Allocate non-redeemable internal settlement credits through explicit approval in ResWallet.
- **Add an Expense:** Record a shared expense with its description, total amount, expense date, due date, and participating members.

The connected wallet is treated as the payer when creating an expense. Users can distribute the expense using either of two supported splitting mechanisms:

- **Split Equally:** Divide the total expense equally among the selected participants.
- **Exact Amounts:** Assign individual amounts to participants, provided their combined shares reconcile with the original expense total in cents.

The payer's own share does not create a debt. Once the split is configured, select **Approve split in ResWallet** to review and cryptographically authorize the proposed expense. The resulting obligations are presented to the respective participants, who can independently approve or reject their own shares. This ensures that a proposed expense does not automatically become an agreed financial obligation without the debtor's authorization. ResWallet provides the cryptographic authorization layer, while ResContract enforces the obligation lifecycle and settlement rules. Internal credits are strictly non-redeemable, non-monetary ledger units denominated in USD for accounting purposes. Funding credits does not charge a bank account, transfer fiat currency, or purchase cryptocurrency.

![Figure 15: Group activity and contract history displaying pending, open, and settled obligations, partial and full settlement controls, expense and notification tabs, and encrypted source-event provenance.](/assets/images/ResFinance/15-Bill-Split.png)

***Figure 15:** Group activity and contract history displaying pending, open, and settled obligations, partial and full settlement controls, expense and notification tabs, and encrypted source-event provenance.*

The **Group Activity** section provides a consolidated view of the group's contract state and historical activity through three dedicated tabs:

- **Obligations:** Review proposed, approved, outstanding, and settled obligations, with filters for items requiring attention.
- **Expenses:** Review original shared expenses and their corresponding participant allocations.
- **Notifications:** Track group updates, approval requests, and settlement-related activity.

In our demonstration, the obligations ledger contains 14 obligations, 11 expenses, and 9 notifications. The displayed obligations illustrate three different lifecycle states:

- **Settled:** Anish's original $25 obligation for Food has been fully settled, leaving $0 outstanding.
- **Open:** The user owes Anish $250 for Hotel, with the approved obligation awaiting settlement.
- **Pending:** Bismanpal's proposed $100 obligation for Party is awaiting approval.

Once an obligation has been approved, the debtor can enter a partial or full settlement amount and select **Settle with credits**. The settlement is authorized through ResWallet and enforced by ResContract, which validates the available credit balance and outstanding obligation amount before updating the contract state. For example, the user currently holds $125 in internal credits against the $250 Hotel obligation. The user can either settle $125 partially or fund an additional $125 in credits to settle the obligation in full. Partial settlement preserves the original obligation amount, cumulative settled amount, and remaining outstanding balance, maintaining an auditable record of the obligation throughout its lifecycle. The backend waits for contract confirmation before updating the corresponding financial projections. Confirmed receivables and payables are subsequently incorporated into the projected savings calculation within the Personal Finance dashboard, while pending obligations are excluded until approved.

Finally, the **Data Freshness and Provenance** panel exposes the group projection version, latest projection rebuild timestamp, and encrypted source-event identifiers. In our demonstration, projection version 31 is derived from 31 encrypted source events, providing traceability between the displayed group balances and their underlying recorded history. Together, ResWallet, ResContract, and ResilientDB transform conventional expense splitting into a cryptographically authorized, contract-enforced, and auditable shared financial management workflow.

### Crypto Intelligence: Translate Savings Into Portfolio Scenarios

![Figure 16: Crypto Intelligence dashboard showcasing BTC, ETH, and SOL market observations, AI-powered seven-day price forecasts, predicted returns, and historical forecast-error ranges.](/assets/images/ResFinance/16-Crypto-Intelligence.png)

***Figure 16:** Crypto Intelligence dashboard showcasing BTC, ETH, and SOL market observations, AI-powered seven-day price forecasts, predicted returns, and historical forecast-error ranges.*

The **Crypto Market Overview** displays each asset's observed cutoff price, predicted Day-7 price, and cumulative predicted return. In our captured December 9 demonstration, BTC, ETH, and SOL show predicted seven-day returns of **+0.51%, +0.90%, and +1.12%**, respectively. The model-selection research dataset ends on November 13, 2026. The saved forecasting model was subsequently used to run inference on newly ingested market observations; this screenshot shows a completed market cutoff of December 8, 2026, with forecasts for December 9–15, 2026. Switch between BTC, ETH, and SOL to explore their seven-day price forecasts, including the `P10 lower, P50 median, and P90 upper` trajectories. The **Historical Error Range** visualizes uncertainty derived from held-out model errors. Regardless of the selected reporting or savings month, the application generates the market forecast from its latest available completed market observations, rather than the selected month's historical market data. This provides a forward-looking, hypothetical investment scenario that answers the question: **What could happen over the next seven days if we invested our available savings at the captured cutoff?**

![Figure 17: Personalized portfolio allocation showcasing savings-based investment capital, risk profiling, model-adjusted asset allocations, predicted portfolio performance, historical model accuracy, and forecast provenance.](/assets/images/ResFinance/17-Crypto-Intelligence.png)

***Figure 17:** Personalized portfolio allocation showcasing savings-based investment capital, risk profiling, model-adjusted asset allocations, predicted portfolio performance, historical model accuracy, and forecast provenance.*

The **Savings from Personal Finance** automatically retrieves the available savings of **$6,125** for December 2026. Complete the **Risk Questionnaire** by specifying your investment horizon, risk tolerance, and liquidity needs. In our demonstration, the resulting **Balanced Profile (Risk Score: 67)** generates the following model-adjusted portfolio allocation:

- **BTC:** 27.08% - $1,658.67
- **ETH:** 38.32% - $2,347.04
- **SOL:** 14.60% - $894.29
- **USD Cash Reserve:** 20.00% - $1,225.00

The resulting scenario estimates a seven-day portfolio return of **+0.65%** and volatility of **6.03%**, while maintaining the fixed 20% cash reserve. Users can explore alternative investment amounts through **Analyze Scenario** without modifying their underlying financial records. Finally, **Historical Model Accuracy and Provenance** presents the held-out performance metrics of both Original MSPCIFormer and VASA-MSPCIFormer, alongside the forecast snapshot, inference run, model version, and December 8 market cutoff.

> All portfolio scenarios are read-only and model-informed; they neither execute trades nor guarantee future returns.

## Our Future Take

The current implementation of ResFinance establishes a foundation for further innovation. Looking ahead, we envision three key directions for extending the platform:

1. **Explore Token-Based Settlements:** We aim to explore extending our existing internal-credit settlement mechanism toward token-based financial workflows. This could enable wallet-authorized token transfers and smart contract-enforced settlements between group members, subject to a clearly defined token model, security review, and migration strategy.

2. **Strengthen Forecasting, Explainability & Traceability:** We plan to further refine VASA-MSPCIFormer through extended prospective evaluation, stronger baseline comparisons, market regime-specific analysis, and calibrated uncertainty estimation. Alongside improving forecasting reliability, we aim to make portfolio scenarios more interpretable by connecting allocation decisions to risk profiles, covariance assumptions, model predictions, and underlying market observations.

3. **Enhance User Experience & Move Toward Production Deployment:** We envision making ResFinance more accessible through simplified wallet onboarding and recovery, mobile-friendly interfaces, intuitive expense-sharing workflows, and automated obligation reminders. We also aim to transition from our local implementation toward a secure, scalable production deployment, supported by robust cloud infrastructure, persistence, fault tolerance, key management, and disaster recovery mechanisms.

## Conclusion

Building ResFinance taught us that a useful finance application needs more than a dashboard of numbers. It needs a way to explain those numbers, maintain agreement between participants, and keep consequential actions tied to the person approving them. The most valuable part of the project is the connection: a shared expense becomes a verified obligation, a confirmed settlement updates the financial view, and available savings becomes the starting point for transparent research scenarios.

ResilientDB gave us a common persistent foundation, ResWallet gave us an explicit identity and approval boundary, ResContract gave us deterministic settlement rules, and MSPCIFormer gave us a research model we could evaluate and connect to the product. We also learned to retain inconvenient results: VASA was our proposed extension, but the measured comparison selected the original adaptation. That evidence-first approach is the standard we want to carry into ResFinance's next stage.

## Authorship, Team Contributions & Academic Integrity

<table style="width: 100%; border: none !important; border-collapse: collapse; background: transparent;">
  <tbody style="border: none !important;">
    <tr style="border: none !important; background: transparent;">
      <td style="width: 25%; vertical-align: middle; border: none !important; padding-right: 25px; text-align: center;">
        <a href="https://github.com/haseebshaik00/ResFinance">
          <img src="/assets/images/ResFinance/0-ResFinance-Logo.png"
               alt="ResFinance Logo"
               width="180"
               style="background-color: #082B53;
                      border-radius: 40px;
                      padding: 20px;
                      box-sizing: border-box;
                      aspect-ratio: 1 / 1;
                      object-fit: contain;">
        </a>
      </td>
      <td style="width: 75%; vertical-align: middle; border: none !important; text-align: left;">
        <a href="https://github.com/haseebshaik00/ResFinance"><strong>ResFinance</strong></a> is the result of our collaborative research and engineering efforts as part of our Master's project in Computer Science at the University of California, Davis. We, <strong>Shaik Haseeb Ur Rahman and Anish Kataria</strong>, affirm the originality of our project-specific contributions, take responsibility for the work presented in this article, and commit to upholding academic and research integrity throughout the project. Both authors approve the content of this article. Existing research, open-source technologies, external datasets, and third-party resources are acknowledged and attributed to their respective sources.
      </td>
    </tr>
  </tbody>
</table>

Our primary individual contributions are outlined below:

- **Shaik Haseeb Ur Rahman ([GitHub](https://github.com/haseebshaik00) · [LinkedIn](https://www.linkedin.com/in/haseebshaik00/)):** Contributed to the ResilientDB integration, encrypted event persistence, and financial data projections; led the design and development of ResWallet, including wallet identity, cryptographic authentication, secure key management, and signed authorization workflows; and contributed to machine learning research, cryptocurrency forecasting, model experimentation, and evaluation.

- **Anish Kataria ([GitHub](https://github.com/AnishK10) · [LinkedIn](https://www.linkedin.com/in/anish-kataria/)):** Contributed to the ResilientDB integration and blockchain-backed data persistence; led the ResContract integration and development of smart-contract workflows for shared financial obligations, approvals, and internal-credit settlements; and contributed to machine learning research, cryptocurrency forecasting, model experimentation, and evaluation.

> *Together, we collaborated on the overall system architecture, cross-dashboard integration, end-to-end validation, research analysis, and project documentation.*

### Code & Data Availability

The ResFinance source code, implementation details, experimental configurations, and supporting documentation are available in our [**ResFinance GitHub Repository**](https://github.com/haseebshaik00/ResFinance). To facilitate transparency and reproducibility, we provide the following resources:

- **Project Source Code:** [ResFinance on GitHub](https://github.com/haseebshaik00/ResFinance).
- **Local Setup & Demonstration:** [Local Demo Runbook](https://github.com/haseebshaik00/ResFinance/blob/main/docs/local-demo-runbook.md).

- **Experimental Methodology & Results:** [Active MSPCIFormer–VASA Research Protocol](https://github.com/haseebshaik00/ResFinance/blob/main/docs/research/mspciformer-vasa-phase1-v2.md).

- **Research Data:** [Coin Metrics Community Dataset](https://github.com/coinmetrics/data), under the [CC BY-NC 4.0 License](https://creativecommons.org/licenses/by-nc/4.0/), and our [Provider Coverage and Terms Review](https://github.com/haseebshaik00/ResFinance/blob/main/docs/provider-terms-review.md).

- **Foundational Research:** [MSPCIFormer — Zhao, Crane, and Bezbradica (2026)](https://onlinelibrary.wiley.com/doi/10.1111/exsy.70343).

- **ResilientDB Ecosystem:** [Apache ResilientDB](https://resilientdb.apache.org/), [ResilientDB Source Code](https://github.com/apache/incubator-resilientdb), [Developer Documentation](https://beacon.expolab.org/docs/resilientdb), [ResilientDB GraphQL](https://github.com/apache/incubator-resilientdb-graphql), [ResVault](https://github.com/apache/incubator-resilientdb-resvault), and [ResContract](https://beacon.resilientdb.com/docs/rescontract).

- **Research Community:** [ExpoLab, UC Davis](https://expolab.org/) and the [ExpoLab Blog](https://blog.expolab.org/).

> **Visual Credits:** The [Apache ResilientDB](https://resilientdb.apache.org/) and [ExpoLab](https://expolab.org/) logos are sourced from their official websites. The [ResFinance](https://github.com/haseebshaik00/ResFinance) and [ResWallet](https://github.com/haseebshaik00/ResFinance/tree/main/reswallet) branding, project diagrams, and demonstration screenshots are project assets. **Figure 8** is reproduced from the original [MSPCIFormer paper (Wiley)](https://onlinelibrary.wiley.com/doi/10.1111/exsy.70343), with credit to its authors and publisher.

---

We invite readers to explore the [ResFinance Repository](https://github.com/haseebshaik00/ResFinance), follow the [Local Operator Guide](https://github.com/haseebshaik00/ResFinance/blob/main/docs/local-operator-guide.md), and review our [Active Research Protocol](https://github.com/haseebshaik00/ResFinance/blob/main/docs/research/mspciformer-vasa-phase1-v2.md). We hope ResFinance contributes a practical example of how blockchain-backed financial workflows and machine learning research can coexist within the ResilientDB ecosystem, with transparency, accountability, and reproducibility at their core.

Thank you for reading!
