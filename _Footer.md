tip

The Diva Staking Smart Contract acts as a bridging mechanism. It deposits ETH into Ethereum [Consensus Layer validators](https://docs.divastaking.com/glossary#validator) while returning a [divETH receipt](https://docs.divastaking.com/lst) that can be used to later withdraw those ETH plus any staking rewards it might have generated.

## Liquid Stakers (or "Stakers")[](https://docs.divastaking.com/#liquid-stakers-or-stakers "Direct link to Liquid Stakers (or "Stakers")")

**Liquid Stakers deposit ETH to obtain divETH** which automatically generates [ETH Staking Rewards](https://docs.divastaking.com/staking-rewards) (if any).

Anyone can become a Liquid Staker with no minimum ETH requirement. Stakers depositing ETH to the Diva Smart Contract will instantly receive a transferable receipt token called divETH representing their staked ETH + any [staking rewards](https://docs.divastaking.com/staking-rewards) it generates.

Diva's staking is "liquid" because Stakers receive liquid divETH, meaning it is immediately transferable or tradable, as opposed to being locked.

Wallets holding divETH will see their balances update daily to reflect its Staking Rewards (or penalties, if any). This is accomplished via a [rebasing mechanism](https://docs.divastaking.com/lst).

The divETH token can:

-   Be redeemed for ETH at any time by requesting a withdrawal from the Diva Staking Smart Contract.
-   Be used in the DeFi ecosystem for lending, bridging, etc.

It is a standard ERC20 which enables composability with most DeFi apps. If needed, [divETH can be wrapped into wdivETH](https://docs.divastaking.com/lst), the static balance receipt token.

![stake](https://docs.divastaking.com/assets/images/stakers-and-operators-4ef60dcdd838975cd195d1be1be721e1.png)

<iframe width="560" height="315" src="https://www.youtube.com/embed/OBgAyhqck38?si=_bSB87ow9Uc8KYCA" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"></iframe>

## Operators[](https://docs.divastaking.com/#operators "Direct link to Operators")

**Operators running Diva nodes can lock some divETH as [collateral](https://docs.divastaking.com/glossary#collateral)** to secure Ethereum and generate additional divETH [Operator Rewards](https://docs.divastaking.com/economics).

An Operator performing their validation duties correctly will receive [divETH as Operator Rewards, in addition to divETH's own Staking Rewards](https://docs.divastaking.com/economics).

To incentivize good behavior, an Operator misbehaving or missing their validation duties might suffer penalties on their locked divETH.

Operators can only receive [Key Shares](https://docs.divastaking.com/glossary#key-share) once they provide enough [divETH collateral](https://docs.divastaking.com/glossary#collateral) to the Diva Smart Contracts. Should an Operator causes any losses, this collateral can be transferred to Stakers to compensate them:

-   Liquid Stakers receive [Staking Rewards](https://docs.divastaking.com/staking-rewards) protected by Operator collateral.
-   Operators receive the base [Staking Rewards](https://docs.divastaking.com/staking-rewards) for their divETH collateral + [Operator Rewards](https://docs.divastaking.com/economics).

The more divETH an Operator locks, the more Key Shares they may receive, increasing their ability to generate rewards.

### Non-custodial validation[](https://docs.divastaking.com/#non-custodial-validation "Direct link to Non-custodial validation")

Unlike other solutions, Operators are completely non-custodial. They never have access to the funds or private key of the [validators](https://docs.divastaking.com/glossary#validator).

The Diva Smart Contract acts as a bridge, depositing ETH into the Ethereum [Consensus Layer](https://docs.divastaking.com/glossary) where they are used to set up validators.

Each 32Ξ Ethereum validator is operated by 16 Diva [Key Shares](https://docs.divastaking.com/glossary#key-share), which are distributed to different Operators who have posted enough [collateral](https://docs.divastaking.com/glossary#collateral).

When a validator needs to sign its validation duties, at least 2/3rds of its Key Shares need to come to consensus on what to sign in order to perform any action.

This 66% consensus is the key to [Diva's own DVT](https://docs.divastaking.com/dvt), making the system more reliable and safe. Diva Staking creates keys using Distributed Key Generation (DKG) to sign duties using “Boneh–Lynn–Shacham” BLS threshold signatures.

![DVT architecture](https://docs.divastaking.com/assets/images/dvt-2-7863460cab57fe8af85a4d5775b343ae.png)

### Diva vs Ethereum staking[](https://docs.divastaking.com/#diva-vs-ethereum-staking "Direct link to Diva vs Ethereum staking")

Diva acts as an extension of Ethereum staking, providing additional functionalities without compromising on decentralization:

-   On Ethereum, stakers lock 32Ξ to create a validator, and must run a node to operate it.
-   With Diva,
    -   Liquid Stakers can deposit **any amount of ETH** and **receive liquid divETH** and generate [Staking Rewards](https://docs.divastaking.com/staking-rewards). No node running required!
    -   Operators can further engage by **locking divETH** and **[operating a node](https://docs.divastaking.com/operators)** to generate additional [Operator Rewards](https://docs.divastaking.com/economics).

Running a Diva node is [generally preferable to running solo validator](https://docs.divastaking.com/solo-staking) on Ethereum with 32Ξ, and requires only 1Ξ.

[Staking Rewards are aggregated from the entire network](https://docs.divastaking.com/staking-rewards) (EL + CL + MEV), making them smoother and more predictable.

**With Diva, operators can run nodes without advanced skills, greater flexibility, and from only 1Ξ.**