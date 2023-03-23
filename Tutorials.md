# Contents
* [Login](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#login)
* [Insert DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#insert-dna-data)
* [Insert smart contract parameters](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#insert-smart-contract-parameters)
* [Buy and Download Raw DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#buy-and-download-raw-dna-data)
* [Process DNA data](https://github.com/amazon-biobank/biobank/wiki/Tutorials/#process-dna-data)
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



# Insert DNA data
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


Now, this genetic data and the associated metadata are registered on the blockchain. You can see the details by visiting http://amazonbiobank.duckdns.org:8080 -> transactions, and looking at the details.

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227292705-74f0bf34-81fd-46da-aaf9-e91b3d0120cd.png" alt="Create raw DNA data page" width="600"/>
</p>
<p align = "center">
    Figure 3: Transaction details in Hyperledger Explorer. In read, there is the data written on the blockchain. 
</p>

# Insert smart contract parameters
1. After inserting raw DNA data, click on "create smart contract", in red.
2. Insert the selling conditions of DNA
2.1. Those include "raw data price", "processed data price", and the payment distribution
2.2. You can also include the royalty payment method that you accept. When buying access to your data, Buyers needs to accept one of those methods.
3. Click in "create" to save your parameters

<p align = "center">
<img src="https://user-images.githubusercontent.com/28439483/227302463-a509f53d-bc65-4554-a9f3-a41a04c1bf01.jpg" alt="Create a smart contract page" width="600"/>
</p>
<p align = "center">
    Figure 4: Creating smart contract for raw DNA data. Inserted parameters are: raw data price (1 biocoins); processed data price (3 biocoins); payment distribution (50% Collectors; 50% Processors); and royalt payment (fixed one time fee of 10 biocoins) 
</p>


# Buy raw DNA data
1. Login in Biobank-app (possibly using another account)
2. Before buying the data, note that you cannot access the data encryption key. Go to "list data", select the data you want to buy, and click in "see decryption key". You must get an error message. (Figure 5)

<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227327497-e9ff7407-8ec8-44b7-adcf-90e50e27638c.png" alt="Accessing decryption key: denied" width="600"/>
</p>
<p align = "center">
    Figure 5: Denied attempt to access data decryption key 
</p>



2. Now, let's buy a data. On home page, click on "buy data". Then, select the DNA data you want buy. (Figure 6)

<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227327736-67bbf297-935d-45c3-a500-05ff75a13cd2.png" alt="Create a smart contract page" width="600"/>
</p>
<p align = "center">
    Figure 6: List of DNA available for purchase 
</p>


3. After seeing the DNA data detail, click on "see Smart Contract"
4. After seeing the buying conditions (including the raw data price), click in "Buy DNA". 
5. Click "buy" in the confirmation screen. (Figure 7)

<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227327950-86fe2803-9ce0-4a7c-8fb4-4a8eb11641d7.png" alt="Buying raw DNA " width="600"/>
</p>
<p align = "center">
    Figure 7: Buying raw DNA data - confirmation screen
</p>



6. After the payment, you will see the "operation receipt", with your userID, the value in biocoins that were transferred, and the destination address. (Figure 8)

<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227328204-bccec4bd-030b-4247-b5fb-faac5b007d90.jpg" alt="Operation receipt screen" width="600"/>
</p>
<p align = "center">
    Figure 8: Details about the buying operation. Value that were transferred, destination userID, and DNA data ID
</p>

7. On the operation receipt, click on the hyperlink with DNA id. Alternatively, go to "list data" and click on the data you've just bought.
8. Note that on the "owner list", your userId have been included (Figure 9)


<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227328402-6c75279b-8cef-42f8-ad4c-cb4c0ffc60d4.png" alt="Updated list of owners" width="600"/>
</p>
<p align = "center">
    Figure 9: Updated list of owners. Note that your userID have been included
</p>



9. Click on "See decryption key". Since you are one of the DNA data owners, you have access to it. (Figure 10)

<p align = "center">
<img src="Captura de tela 2023-03-23 155854](https://user-images.githubusercontent.com/28439483/227328876-64d1a3f4-b053-437a-9dce-8899b05613b4.png" alt="DNA data decryption key" width="600"/>
</p>
<p align = "center">
    Figure 10: DNA data decryption key
</p>

![Captura de tela 2023-03-23 135337](https://user-images.githubusercontent.com/28439483/227328876-64d1a3f4-b053-437a-9dce-8899b05613b4.png)



# Process DNA
# Buying Processing Data


