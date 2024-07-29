# Frontend - contracts connection

![flow-diagram](https://github.com/user-attachments/assets/a26caf5d-4d2b-4406-8b14-87fce1c67c9e)

- web3.ts - place for setting up connection with blockchain rpc and dapp contracts (ethers.js)

- useWallet - React hook that wraps functions from web3.ts and modifies global state (redux)

- any React component can import useWallet hook to setup connection with blockchain and dapp contracts or change global state (address, isConnected properties)

## Sample usage
```ts
const { connectWallet, graviola, seasonsGovernor } = useWallet()
```

- connectWallet method - setup connection with blockchain and contracts
- graviola - typechain + ethers.js wrapper for main graviola contract
- seasonsGovernor - typechain + ethers.js wrapper for graviola seasons governor contract

NOTE:
useWallet() can be treated as global - performed actions have global influence, there is no need for creating special contexts for storing returned values