## The DAO V1.0

This wiki will show you how to verify the code for the [version 1.0 of the DAO](https://github.com/slockit/DAO/releases/tag/v1.0).

The source code of that version is set and frozen as the [contents](https://github.com/slockit/DAO/blob/982e3c242ee31dfed4c04db79ea9751ac3e98efb/DAO.sol) of the code of the commit tagged as v1.0.

## The JSON interface of the DAO

The JSON interface of the DAO is the interface you will be needing to interact with the contract from the Mist wallet or indeed any other Ethereum application.It can be generated in many ways but the most sure is to use the solidity compiler.

```
solc --abi DAO.sol
```

In [this](https://github.com/slockit/DAO/tree/master/deploy/interface) page you can find 3 different versions of that interface. The [full](https://raw.githubusercontent.com/slockit/DAO/master/deploy/interface/full.json) interface contains all the possible ways to interact with the DAO but there is also a [minimal](https://raw.githubusercontent.com/slockit/DAO/master/deploy/interface/minimal.json) version with only the minimum required functions someone may need to participate in the DAO sale and proposal voting.