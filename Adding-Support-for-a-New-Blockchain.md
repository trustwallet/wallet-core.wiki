## C++ Implementation

Start by implementing the required functionality in C++. The code should be put in the `src/X` folder where `X` is the name of the Blockchain.

Don't just dump an existing codebase in the repo: the code needs to follow the code style and use existing hashing as cryptographic functionality if possible. Adding new dependencies is something we want to avoid at all costs. We want to keep the codebase and the binary library as small as possible.

### Address encoding/decoding

The first step is to support the address format specific to the blockchain. Make sure you can parse a string representation of an address and detect invalid addresses. Write unit tests for this. Also make sure that you can derive an address string from a private key. Write unit tests for this as well.

### Transaction signing

The second step is supporting signing of transactions. Make sure you can generate a valid signature and a valid signed and encoded transaction. Write a unit tests for this.

### Tests

The tests should be put in `tests/X` where `X` is the name of the blockchain. All C++ code needs to be unit tested. Make sure the tests pass by running `build/tests/tests` after building.

The C++ implementation with tests should be the first commit of your PR.

## C Interface

After your are satisfied with your C++ implementation write a C interface for it. The C interface needs to be as small as possible so that clients don't need to worry about implementation details. If you are implementing blockchain `X` create a `TWXAddress.h` to handle addresses associated to the blockchain and `TWXSigner.h` to handle transaction signing. Try reusing existing Protobuf models, in particular `Bitcoin::SigningInput` and `Bitcoin::SigningOutput`.

Add relevant constants in `TWCointType`, `TWP2SHPrefix`, `TWEthereymChainID`, etc. as necessary. Make this the second commit of your PR.

## Generate code

Lastly, generate the idiomatic interface code. Run `codegen/bin/codegen` and make this the third commit of your PR. Make sure the Android and iOS projects run and their tests pass. Add integration tests for your blockchain if you think it is necessary, for instance if your interface is different than other blockchain interfaces.