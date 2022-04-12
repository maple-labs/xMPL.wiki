The xMPL contract inherits a lot of it's basic functionality from Maple's implementation of the [ERC-20](https://eips.ethereum.org/EIPS/eip-20) standard which can be found [here](https://github.com/maple-labs/erc20).  
This implementation has additional functionalities which are described below.

### Increase/Decrease Allowance
- Allows updating spending allowances through the use of `increaseAllowance()` and `decreaseAllowance()` functions.  
  These are included as a defense against an [exploit](https://docs.google.com/document/d/1YLPtQxZu1UAvO9cZ1O2RPXBbT0mooh4DYKjA_jp-RLM/edit#heading=h.m9fhqynw2xvt) inherent to the ERC-20 standard.

### Infinite Approvals
- Allows an `owner` to approve a `spender` for an arbitrary amount of tokens.  
  This type of approval can be set by using the largest integer (`type(uint256).max`) as the approval `amount`.

### Permit
- The `permit()` function enables gasless approvals, which can reduce the amount of transactions required when interacting with contracts.  
  This is implemented in accordance with [EIP-2612](https://eips.ethereum.org/EIPS/eip-2612).

**NOTE: This implementation does not perform any `address(0)` checks when transferring tokens.**