The `RevenueDistributionToken` contract (commonly referred to as `RDT`) is Maple's implementation of the Tokenized Vault Standard, which is described in [EIP-4626](https://eips.ethereum.org/EIPS/eip-4626). It features a linear revenue issuance mechanism, intended to distribute protocol revenue to users that have staked their MPL tokens.

The linear revenue issuance mechanism solves the issue of stakers entering and exiting at favorable times when large discrete revenue distributions are expected, getting an unfair portion of the revenue earned. This issuance mechanism accrues value continuously over time instead, so that this exploit vector is no longer possible.

The code and and an example on how the mechanism works can be found [here](https://github.com/maple-labs/revenue-distribution-token).

Implementing the standard also allows the contract to conform to a new set of tokens that are used to represent shares of an underlying asset, commonly seen in yield optimization vaults, and in Maple's case, interest and/or revenue bearing tokens. Implementing the standard will improve RDT's composability within DeFi and make it easier for projects and developers familiar with the standard to integrate with RDT.

### Ownership
Only the owner of the contract (presumably the Maple treasury) is permitted to distribute protocol revenue. This is because the vesting algorithm is time-sensitive, and using very large periods of time when issuing new revenue can cause the vesting schedule to become diluted.
The owner can also be changed to a different address in case this is needed, and this is performed through a 2-way handshake using the `setPendingOwner()` and `acceptOwnership()` functions.

### Gasless Deposits
When depositing assets into the contract, the `depositWithPermit()` and `mintWithPermit()` functions can be used. These allow the user to perform only one transaction to deposit their assets instead of having to manually approve the transfer of the assets beforehand. This functionality is implemented in accordance with [EIP-2612](https://eips.ethereum.org/EIPS/eip-2612).
