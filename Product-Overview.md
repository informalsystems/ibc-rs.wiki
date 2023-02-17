## Why are we building IBC-rs?

At IBC-rs, we are committed to bringing Informal's Vision to life by developing secure, sustainable, and scalable Interchain services. Our goal is to enable a wider range of blockchain ecosystems to integrate cross-chain applications and seamlessly exchange any kind of value through the IBC protocol.

## **What functionality is currently implemented in IBC-rs?**

IBC-rs as a Rust implementation of the Inter-Blockchain Communication (IBC) protocol is designed to serve the complete suite of IBC protocol standards and it already supports ICS07 (Tendermint light client) and ICS20 (Fungible Token Transfer) with a few [divergences](https://github.com/cosmos/ibc-rs/tree/main/crates/ibc#divergence-from-the-interchain-standards-ics) from the interchain standards (ICS).

## **How is IBC-rs implemented?**

- **Architecture:** we use Architecture Decision Records (ADRs) to track major decisions on how the IBC-rs software is evolving. See [here](https://github.com/cosmos/ibc-rs/tree/main/docs/architecture#table-of-contents) all our ADRs.
- **Security:** There are no established security practices specifically for IBC-rs. Please direct your security reports to the [IBC-go repository](https://github.com/cosmos/ibc-go/security/policy).
    - Note: The [disclosure log](https://github.com/informalsystems/hermes/blob/master/docs/disclosure-log.md) documents problems we have uncovered while specifying and implementing IBC-rs. Some of the cases recorded there might have been fixed.

## **Planned work**

- For internal use only: [https://github.com/informalsystems/strategy/blob/main/2023/interchain-ibc.md](https://github.com/informalsystems/strategy/blob/main/2023/interchain-ibc.md)
- [Project board](https://github.com/orgs/cosmos/projects/27)

## **Tech debt**

- Specification issues labeled by: [`I: specs`](https://github.com/cosmos/ibc-rs/labels/I%3A%20specs)
- Architecture issues labeled: [`I: logic`](https://github.com/cosmos/ibc-rs/labels/I%3A%20logic)
- Implementation issues labeled by: [`A: bug`](https://github.com/cosmos/ibc-rs/labels/A%3A%20bug),

## **Onboarding material**

- If you are an external contributor seeking to develop the IBC-rs feature or fork, see these excellent [tutorials on IBC](https://tutorials.cosmos.network/academy/3-ibc/).
- If you are an Informal employee, check out [here](https://www.notion.so/a897298ccb454aac8e714ee058b9ed51).
- **Contributor guideline:** [contributing.md](https://github.com/cosmos/ibc-rs/blob/main/CONTRIBUTING.md)

## **Contact information**

If you are an IBC-rs user, please find a community of IBC-rs on the [**IBC Gang** Discord](https://discord.gg/FqPe6nDS7w) server 

For general inquiries with Informal, please get in touch with us at [hello@informal.systems](mailto:hello@informal.systems)