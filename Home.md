Order Processor smart contract live tether connection to Ethereum Mainnet. 

Contract ID 0x077e7a976c4C95D2CC32bbcd489F35321364593b
Wallet ID https://etherscan.io/address/0x476e155a76fdf7eb569bdf5b4c93f11fb6a418d0

Funded with 0.009 ETH

Creating a smart trading contract 
https://api.kaleido.io/#tag/Ledger/paths/~1ledger~1{consortia_id}~1{environment_id}~1compile/post

headers:
    type: DeployContract
from: "0xa7a636272fc19c4A77cF43c9B5F2e4194Dc6ab0e"
params:
    - 12345
gas: 100000000
solidity: |-
    pragma solidity ^0.4.17;
    contract simplestorage {
        uint public storedData;
        function simplestorage(uint initVal) public {
            storedData = initVal;
        }
        function set(uint x) public {
            storedData = x;
        }
        function get() public constant returns (uint retVal) {
            return storedData;
        }
    }