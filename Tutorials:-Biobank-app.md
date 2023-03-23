
# Contents
* [Login](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#login)
* [Insert DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#insert-dna-data)
* [Insert smart contract parameters](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#insert-smart-contract-parameters)
* [Buy raw DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#buy-raw-dna-data)
* [Process DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#process-dna-data)

# 1- Login
1. Open the [biobank-app](https://github.com/amazon-biobank/biobank/wiki/Biobank-Application), and go to [http://127.0.0.1:3000](http://127.0.0.1:3000) in your browser
2. Insert the [certificate](https://github.com/amazon-biobank/biobank/wiki/Create-User-Account) and the password
3. Click in Sign in

<p align = "center">
    <img src="https://user-images.githubusercontent.com/28439483/226723742-e3b36830-9548-4595-bd9c-947a18d5b7fd.png" alt="Login page" width="600"/>
</p>
<p align = "center">
    Figure 1: Amazon Biobank - login page
</p>



# 2 - Insert DNA data
1. On Biobank-app homepage, click in "insert DNA", and then "Raw Data"
2. Fill in the "name" and the "description" fields with information about the DNA data
2.1 In our case, we inserted `Açaí (Euterpe oleracea)` as name, and `Collected in 26/ago/2022. Have nutritional qualities, antinflamatory and antioxidant agent` as description
3. Get the magnet link and the decryption key in [Torrente](https://github.com/amazon-biobank/biobank/wiki/Tutorials:-Torrente), and copy+paste here
4. Click on "add" to save the data on the blockchain

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227278106-98c46b97-cdda-4f2d-9a07-847431491b25.png" alt="Create raw DNA data page" width="600"/>
</p>
<p align = "center">
    Figure 2: Inserting raw DNA data
</p>


Now, this genetic data and the associated metadata are registered on the blockchain. You can see the details by visiting http://amazonbiobank.duckdns.org:8080 -> transactions, and looking at the details.

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227292705-74f0bf34-81fd-46da-aaf9-e91b3d0120cd.png" alt="Create raw DNA data page" width="600"/>
</p>
<p align = "center">
    Figure 3: Transaction details in Hyperledger Explorer. The data written on the blockchain is marked in red. </p>

# 3 - Insert smart contract parameters
1. After inserting raw DNA data, click on "create smart contract"
2. Insert the selling conditions of DNA
2.1. Those include "raw data price", "processed data price", and the payment distribution
2.2. You can also include the royalty payment method that you accept. This will be presented to Buyers when buying access to your data. 
3. Click in "create" to save your parameters

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227302463-a509f53d-bc65-4554-a9f3-a41a04c1bf01.jpg" alt="Create a smart contract page" width="600"/>
</p>
<p align = "center">
    Figure 4: Creating smart contract for raw DNA data. Inserted parameters are: raw data price (1 biocoins); processed data price (3 biocoins); payment distribution (50% Collectors; 50% Processors); and royalt payment (fixed one-time fee of 10 biocoins) 
</p>


# 4 - Buy raw DNA data
1. Login in Biobank-app (possibly using another account)
2. Before buying the data, we will test that you cannot access the data encryption key. Go to "list data", select the data you want to buy, and click on "see decryption key". You must get an error message. (Figure 5)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227327497-e9ff7407-8ec8-44b7-adcf-90e50e27638c.png" alt="Accessing decryption key: denied" width="600"/>
</p>
<p align = "center">
    Figure 5: Denied attempt to access the data decryption key 
</p>



3. Now, let's buy the DNA data. On the home page, click on "buy data". Then, select the DNA data you want buy (Figure 6)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227327736-67bbf297-935d-45c3-a500-05ff75a13cd2.png" alt="Create a smart contract page" width="600"/>
</p>
<p align = "center">
    Figure 6: List of DNA available for purchase 
</p>


4. After seeing the DNA data detail, click on "see Smart Contract"
5. After seeing the buying conditions (including the raw data price), click in "Buy DNA"
6. Click "buy" on the confirmation screen. (Figure 7)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227327950-86fe2803-9ce0-4a7c-8fb4-4a8eb11641d7.png" alt="Buying raw DNA " width="600"/>
</p>
<p align = "center">
    Figure 7: Buying raw DNA data - confirmation screen
</p>



7. After the payment, you will see the "operation receipt", which contains your userID, the value in biocoins that were transferred, and the destination address (Figure 8)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227328204-bccec4bd-030b-4247-b5fb-faac5b007d90.jpg" alt="Operation receipt screen" width="600"/>
</p>
<p align = "center">
    Figure 8: Details about the buying operation. Value that was transferred, destination userID, and DNA dataID
</p>

8. On the operation receipt, click on the link with DNA ID
9. In the DNA data detail page, note that your userID has been included on the "owner list" (Figure 9)


<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227328402-6c75279b-8cef-42f8-ad4c-cb4c0ffc60d4.png" alt="Updated list of owners" width="600"/>
</p>
<p align = "center">
    Figure 9: Updated list of owners. Note that your userID has been included
</p>


10. Click on "See decryption key". Since you are now one of the DNA data owners, you have received access to it. (Figure 10)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227333119-648aeab7-5a15-4a2c-ad40-8e794ae5a475.png" alt="DNA data decryption key" width="600"/>
</p>
<p align = "center">
    Figure 10: DNA data decryption key
</p>

You will use this decryption key to decrypt the DNA data in [Torrente application](https://github.com/amazon-biobank/biobank/wiki/Tutorials:-Torrente)




# 5 - Process DNA 
1. Login in biobank-app (possibly using another account)
2. On home page, click on "process DNA"
3. Choose the DNA data to process. Click on the "process icon"
4. After seeing the DNA data, click on next
5. After seeing the smart contract details (including the payment distribution reserved to Processors), click in "Process"
6. A process request will be created. This is a declaration that you intend to work on this specific raw DNA data (Figure 11)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227360691-422ebfac-e3f7-409b-bd2d-cc93682c84d8.jpg" alt="Process request details" width="600"/>
</p>
<p align = "center">
    Figure 11: Process request details. This process request proves that you intend to work on this data
</p>



DNA data processing is out of the scope of this work. To do this, interested users may employ third-party tools (e.g., [nanopore](https://nanoporetech.com/)). We will now describe how to insert the processing results

7. On the "processing request details", click on "insert processed DNA".
8. Insert details about the processed data on the form. DNA magnet link and the secret key can be obtained through [Torrente](torrente-tutorial) (Figure 12)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227360944-4aaa6cc9-8d27-474a-b205-73298d7a0b61.jpg" alt="Inserting a Process DNA data" width="600"/>
</p>
<p align = "center">
    Figure 12: Inserting a Process DNA data.
</p>


9. Click on "create", to create data on the blockchain (Figure 13)

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227361675-e1af26c1-49e2-48b8-b7d3-bf60e0c1118b.jpg" alt="Inserted Process DNA details" width="600"/>
</p>
<p align = "center">
    Figure 13: Details about an inserted process DNA data.
</p>





10. Click on endorse DNA. This operation submits this "processed data" to be accepted as the "official processed data". As a result, whenever this genetic data is bought, the Processor receives the payment share as described in "payment distribution". If another "processed data" is already accepted as "official", this endorsement will fail. 
11. If the endorsement is approved, your data will be included as "official". Note the "accepted processed data" field, which contains the processed data ID and other details.

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227361430-16a07c98-f399-42d6-9552-5e4fff11a880.jpg" alt="DNA data decryption key" width="600"/>
</p>
<p align = "center">
    Figure 14: Smart contract details, updated with the "accepted processed data"
</p>



