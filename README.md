# -Pausable-Blacklist-Token
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.26;

import "@openzeppelin/contracts/token/ERC20/ERC20.sol";
import "@openzeppelin/contracts/security/Pausable.sol";
import "@openzeppelin/contracts/access/Ownable.sol";

contract PausableBlacklistToken is ERC20, Pausable, Ownable {
    mapping(address => bool) public blacklist;

    constructor() ERC20("PausableBase", "PBT") {
        _mint(msg.sender, 500_000_000 * 10 ** decimals());
    }

    function _beforeTokenTransfer(address from, address to, uint256 amount)
        internal override whenNotPaused
    {
        require(!blacklist[from] && !blacklist[to], "Blacklisted address");
        super._beforeTokenTransfer(from, to, amount);
    }

    function pause() external onlyOwner { _pause(); }
    function unpause() external onlyOwner { _unpause(); }

    function addToBlacklist(address account) external onlyOwner {
        blacklist[account] = true;
    }

    function removeFromBlacklist(address account) external onlyOwner {
        blacklist[account] = false;
    }
}
