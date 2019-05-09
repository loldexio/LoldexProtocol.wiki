LOLDex sidechain live tether connection to Ethereum Mainnet details to safeguard transactions authenticity
* If there is a centralized exchange liquidity trade will require authentication of centralized wallet to prove KYC i.e. BNB

Contract ID 0x077e7a976c4C95D2CC32bbcd489F35321364593b
Wallet ID https://etherscan.io/address/0x476e155a76fdf7eb569bdf5b4c93f11fb6a418d0
Funded with 0.009 ETH


### Tether smart contract code https://api.kaleido.io/#tag/Ledger/paths/~1ledger~1{consortia_id}~1{environment_id}~1compile/post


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

### Node information

NAME
MasterEdit Name
CREATED
Apr 25, 2019
NODE ID
a0deud7sao
Copy
ENODE ID
74244730ea556e1955be28f1fe8db9a15f3652faa0611b8e6627f6fe9fc784e438912ca5b41455acf4021f0bafecf6c800c852179d3869233bb3e0766fc63095
Copy
RPC ENDPOINT
https://a0fjr4chcz-a0deud7sao-rpc.au0-aws.kaleido.io
Copy
WS ENDPOINT
wss://a0fjr4chcz-a0deud7sao-wss.au0-aws.kaleido.io
Copy
OWNER
LOLDEX
CONSENSUS ROLE
signer
LAST UPDATED
May 7, 2019
CONSENSUS IDENTITY
0xa7a636272fc19c4A77cF43c9B5F2e4194Dc6ab0e
Copy
WEBHOOKS
https://a0fjr4chcz-a0deud7sao-connect.au0-aws.kaleido.io
Copy
USER ACCOUNTS
0xa7a636272fc19c4A77cF43c9B5F2e4194Dc6ab0e
Copy
RELEASE VERSION
1.0.10
NETWORK ACCESS
