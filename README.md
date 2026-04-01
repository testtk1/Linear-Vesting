# Linear-Vesting
Linear Vesting
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/IERC20.sol";

contract LinearVesting {
    IERC20 public token;
    address public beneficiary;
    uint256 public start;
    uint256 public duration;
    uint256 public released;

    constructor(address _token, address _beneficiary, uint256 _duration) {
        token = IERC20(_token);
        beneficiary = _beneficiary;
        start = block.timestamp;
        duration = _duration;
    }

    function release() public {
        uint256 total = token.balanceOf(address(this)) + released;
        uint256 vested = (total * (block.timestamp - start)) / duration;
        uint256 amount = vested - released;

        released += amount;
        token.transfer(beneficiary, amount);
    }
}
