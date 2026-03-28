# Rebase-Token-with-Oracle-Based-Adjustment.
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/access/Ownable.sol";
import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

contract OracleRebaseToken is ERC20, Ownable {
    AggregatorV3Interface public oracle;
    uint256 public lastRebase;

    event Rebase(uint256 oldSupply, uint256 newSupply);

    constructor(address _oracle, address initialOwner) ERC20("RebaseBase", "RBB") Ownable(initialOwner) {
        oracle = AggregatorV3Interface(_oracle);
        _mint(initialOwner, 1_000_000 * 10**decimals());
    }

    function rebase() external onlyOwner {
        require(block.timestamp > lastRebase + 1 days, "Too frequent");
        (, int256 price,,,) = oracle.latestRoundData();
        uint256 currentSupply = totalSupply();
        uint256 target = currentSupply * uint256(price) / 1e8; // Example logic

        if (target > currentSupply) {
            _mint(owner(), target - currentSupply);
        } else if (target < currentSupply) {
            // Burn from treasury or owner in production
        }
        lastRebase = block.timestamp;
        emit Rebase(currentSupply, totalSupply());
    }
}
