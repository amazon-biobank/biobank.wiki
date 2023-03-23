# Contents
* [Login](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#login)
* [Insert DNA](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#insert-dna)
* [Buy and Download Raw DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#buy-and-download-raw-dna-data)
* [Process DNA](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#process-dna)
* [Buying Processing Data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#buying-processing-data)

# Login
1. Open the [biobank-app](https://github.com/amazon-biobank/biobank/wiki/Biobank-Application), and go to [http://127.0.0.1:3000](http://127.0.0.1:3000) in your browser
2. Insert the [certificate](https://github.com/amazon-biobank/biobank/wiki/Create-User-Account) and the password
3. Click in Sign in

<p align = "center">
    <img src="https://user-images.githubusercontent.com/28439483/226723742-e3b36830-9548-4595-bd9c-947a18d5b7fd.png" alt="Login page" width="600"/>
</p>
<p align = "center">
    Figure 1: Amazon Biobank - login page
</p>



# Insert DNA 
1. On Biobank-app homepage, click in "insert DNA", and then "Raw Data"
2. Fill the "name" and the "description" fields with information about the DNA data. 
2.1 In our case, we inserted `Açaí (Euterpe oleracea)` as name, and `Collected in 26/ago/2022. Have nutritional qualities, antinflamatory and antioxidant agent` as description.
3. Get the magnet link and the decryption key in Torrente, and copy+paste here
4. Click on "add" to save the data on blockchain

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227278106-98c46b97-cdda-4f2d-9a07-847431491b25.png" alt="Create raw DNA data page" width="600"/>
</p>
<p align = "center">
    Figure 2: Inserting raw DNA data
</p>


Now, this genetic data and the associated metadata are registered on the blockchain. You can the details by visiting http://amazonbiobank.duckdns.org:8080 -> transactions, and looking at the details about the most recent transaction.

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227292705-74f0bf34-81fd-46da-aaf9-e91b3d0120cd.png" alt="Create raw DNA data page" width="600"/>
</p>
<p align = "center">
    Figure 3: Transaction details in Hyperledger Explorer. In read, there is the data written on the blockchain. 
</p>



# Buy and Download Raw DNA data
# Process DNA
# Buying Processing Data


