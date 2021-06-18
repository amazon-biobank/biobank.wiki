Blockchain module, that register all the transactions that happens in the system.

Is divided in two channels: biobank, that must register DNA transaction, like inserting and buying; and currency, that register all currency transferences.

Also includes the node client, that consults the blockchain so that the user can perform some operations there.

Finally, includes the hyperledger Explorer module, so that the blockchain transactions can be examined and audited, if needed

## Some operations flow
### Buying DNA
1. User choose a DNA, see the DNA smart contract, and click "buy the DNA"
2. Application request "execute contract" to biobank channel
3. Biobank channel creates a buying operation, with all the parameters of the DNA Smart Contract
4. Application request "transfer operation biocoins" to the currency channel, providing the buying operation ID
5. Currency channel query the buying operation, in the biobank channel. Transfer the user's biocoins. Creates an operation payment object, as a payment receipt. This payment receipt has the same id as buying operation.
6. Application request "execute operation" to biobank channel, providing the operation ID
7. Biobank channel query the payment receipt in currency channel. If successful, add the user in the DNA's owner list. 