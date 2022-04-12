In the future there may be a need to create a new version of the MPL token contract, and allow bearers of the old token to migrate to the new one. In order to make this process smoother, the `xMPL` contract comes equipped with a migration mechanism that allows the underlying staking asset to be replaced with another one. This effectively allows the protocol to update the version of the MPL token that is being distributed as a reward to stakers, without the users having to perform the change explicitly on their own.

More information on this migration mechanism can be found [here](https://github.com/maple-labs/xMPL) and [here](https://github.com/maple-labs/mpl-migration).

### Timelock
A migration cannot be performed immediately, but must first be scheduled for execution by the protocol with the use of the `scheduleMigration()` function. After this has been done the migration can be accepted only after a waiting period of at least 10 days has passed and the `acceptMigration()` function is called. This allows stakers some time to become aware of the migration process and react accordingly.

