Our software was designed to be highly scalable, by using as underlying consensus a lightweight RAFT protocol. (See [Wang 2020]( https://doi.org/10.1109/ICDCS47774.2020.00165))
*  Takes less than 1 second to add a new block
*  Can support a throughput of at least 200 transactions per second

In addition, DNA data is distributed using BitTorrent protocol. So, only BitTorrent magnet links are registered on the blockchain. (See [Torrente](https://doi.org/10.5753/sbseg_estendido.2021.17343))
* Size of a BitTorrent magnet link: 20 bytes
* Time to generate a magnet link from a 1 GB file: 18 seconds
* Time to download 1 GB using Torrente and micropayments (2MB/s network): 9 minutes
   - For reference: Time to download 1 GB in a conventional BitTorrent without micropayments (2MB/s network): 8.5 minutes

Below are preliminary numbers about some operations of the system. Note that it was measured using a remote private server, contacted via VPN rather than using the public Internet. Also, we used a Hyperledger Fabric test network, instead of a production-ready one.
* Time taken to read details about a DNA data: 367 millisecond
* Time taken to register a DNA on the system: 3.5 seconds
* Time taken to buy a DNA: 7.7 seconds (note that it requires 3 writing transactions to the blockchain)