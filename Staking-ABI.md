## Contract Address

Truechain staking contract is deployed at address:

```
0x000000000000000000747275657374616b696E67
```

## Contract json ABI

Staking contract ABI:

```javascript
[
  {
    "name": "Deposit",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "bytes",
        "name": "pubkey",
        "indexed": false
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      },
      {
        "type": "uint256",
        "name": "fee",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "Delegate",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "address",
        "name": "holder",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "Undelegate",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "address",
        "name": "holder",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "WithdrawDelegate",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "address",
        "name": "holder",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "Cancel",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "Withdraw",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "Append",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "value",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "SetFee",
    "inputs": [
      {
        "type": "address",
        "name": "from",
        "indexed": true
      },
      {
        "type": "uint256",
        "name": "fee",
        "indexed": false
      }
    ],
    "anonymous": false,
    "type": "event"
  },
  {
    "name": "deposit",
    "outputs": [],
    "inputs": [
      {
        "type": "bytes",
        "name": "pubkey"
      },
      {
        "type": "uint256",
        "name": "fee"
      }
    ],
    "constant": false,
    "payable": true,
    "type": "function"
  },
  {
    "name": "setFee",
    "outputs": [],
    "inputs": [
      {
        "type": "uint256",
        "name": "fee"
      }
    ],
    "constant": false,
    "payable": false,
    "type": "function"
  },
  {
    "name": "append",
    "outputs": [],
    "inputs": [],
    "constant": false,
    "payable": true,
    "type": "function"
  },
  {
    "name": "delegate",
    "outputs": [],
    "inputs": [
      {
        "type": "address",
        "name": "holder"
      }
    ],
    "constant": false,
    "payable": true,
    "type": "function"
  },
  {
    "name": "undelegate",
    "outputs": [],
    "inputs": [
      {
        "type": "address",
        "name": "holder"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "value"
      }
    ],
    "constant": false,
    "payable": false,
    "type": "function"
  },
  {
    "name": "getDeposit",
    "outputs": [
      {
        "type": "uint256",
        "unit": "wei",
        "name": "staked"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "locked"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "unlocked"
      }
    ],
    "inputs": [
      {
        "type": "address",
        "name": "owner"
      }
    ],
    "constant": true,
    "payable": false,
    "type": "function"
  },
  {
    "name": "getDelegate",
    "outputs": [
      {
        "type": "uint256",
        "unit": "wei",
        "name": "delegated"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "locked"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "unlocked"
      }
    ],
    "inputs": [
      {
        "type": "address",
        "name": "owner"
      },
      {
        "type": "address",
        "name": "holder"
      }
    ],
    "constant": true,
    "payable": false,
    "type": "function"
  },
  {
    "name": "cancel",
    "outputs": [],
    "inputs": [
      {
        "type": "uint256",
        "unit": "wei",
        "name": "value"
      }
    ],
    "constant": false,
    "payable": false,
    "type": "function"
  },
  {
    "name": "withdraw",
    "outputs": [],
    "inputs": [
      {
        "type": "uint256",
        "unit": "wei",
        "name": "value"
      }
    ],
    "constant": false,
    "payable": false,
    "type": "function"
  },
  {
    "name": "withdrawDelegate",
    "outputs": [],
    "inputs": [
      {
        "type": "address",
        "name": "holder"
      },
      {
        "type": "uint256",
        "unit": "wei",
        "name": "value"
      }
    ],
    "constant": false,
    "payable": false,
    "type": "function"
  }
]
```

## Contract interface specs

### deposit

The `deposit` function register public key as a validator

#### Parameters

| parameter | type    | comment                                                      |
| --------- | ------- | ------------------------------------------------------------ |
| pubkey    | bytes   | BFT public key of 65 bytes                                   |
| fee       | uint256 | percent of reward charged for delegate, the rate = fee / 10000 |
| value     | wei     | `true` coin transfered to the deposit contract               |

### cancel

| parameter | type    | comment                                        |
| :-------- | ------- | ---------------------------------------------- |
| value     | uint256 | unlock a portion of deposit, the unit is `wei` |

### append

| parameter | type | comment                                         |
| --------- | ---- | ----------------------------------------------- |
| value     | wei  | amout of coin transfered to the deposit account |

### withdraw

| parameter | type         | comment                                 |
| --------- | ------------ | --------------------------------------- |
| value     | uint256(wei) | amount of value withdrawed to the owner |

### getDeposit

| parameter | type    | comment                      |
| --------- | ------- | ---------------------------- |
| owner     | address | address of deposit validator |

`getDeposit` function outputs  `uint256` tuple of 3 items:

| parameter | type    | comment                                               |
| --------- | ------- | ----------------------------------------------------- |
| staked    | uint256 | amount which is staked in deposit                     |
| locked    | uint256 | amount which is cancelled but still is in lock period |
| unlocked  | uint256 | amount which validator can withdraw                   |

### delegate

| parameter | type    | comment                                           |
| --------- | ------- | ------------------------------------------------- |
| holder    | address | address of the delegator                          |
| value     | wei     | amout of coin transfered to the delegator account |

### undelegate

| parameter | type    | comment                            |
| --------- | ------- | ---------------------------------- |
| holder    | address | address of the delegator           |
| value     | uint256 | unlock a portion of delegated coin |

### withdrawDelegate

| parameter | type    | comment                                |
| --------- | ------- | -------------------------------------- |
| holder    | address | address of the delegator               |
| value     | uint256 | amount of coin withdrawed to the owner |

### getDelegate

| parameter | type    | comment                             |
| --------- | ------- | ----------------------------------- |
| owner     | address | owner address of the delegated coin |
| holder    | address | address of the delegator            |

`getDelegate` function outputs  `uint256` tuple of 3 items:

| parameter | type    | comment                                               |
| --------- | ------- | ----------------------------------------------------- |
| staked    | uint256 | amount which is staked in deposit                     |
| locked    | uint256 | amount which is cancelled but still is in lock period |
| unlocked  | uint256 | amount which coin owner can withdraw                  |
