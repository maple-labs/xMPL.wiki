The `RevenueDistributionToken` contract (commonly referred to as `RDT`) is Maple's implementation of the Tokenized Vault Standard, which is described in [EIP-4626](https://eips.ethereum.org/EIPS/eip-4626). It features a linear revenue issuance mechanism, intended to distribute protocol revenue to users that have staked their MPL tokens. The code and details on how the implementation works can be found [here](https://github.com/maple-labs/revenue-distribution-token).

The linear revenue issuance mechanism solves the issue of stakers entering and exiting at favorable times when large discrete revenue distributions are expected, getting an unfair portion of the revenue earned. This issuance mechanism accrues value every block, so that this exploit vector is not possible.

The ERC-4626 standard also allows the contract to conform to a new set of tokens that are used to represent shares of an underlying asset, commonly seen in yield optimization vaults and in our case, interest/revenue bearing tokens. Implementing the standard will improve RDT's composability within DeFi and make it easier for projects and developers familiar with the standard to integrate with RDT.

**NOTE: RDT implements ERC2612 permit approvals for improved contract UX and gas savings.**
