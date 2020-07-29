The initial deployment of the application has been released.  Please provide any feedback to make it better.

![EDMScreen](https://nakh2q.dm.files.1drv.com/y4marf50XYWGMh2wa8HaUyUbbRpi5Bw3ZKO9On2y6sWc313FHpk0Xs2JBIWhY_vgztTO5T4vA2y94AH51_PCOMFd7jSPy69ykEqJnn_rMmHuttQtc8143s8tBzBagX4bXi1Tz6fEqhVJ4UCChDVkHNbnleTW5G17SSxApg_MeTILXJ82ahYjkwziER33tEIAK_dOu3XRcYT10wnXxTwOi1akw?width=960&height=640&cropmode=none)

1. Provide the credentials used to login to Security and Compliance Center.  They should also be a member of the "EDM_DataUploaders" group.
2. Browse to a CSV file containing your data.  This must include row headers.
3. The name of the DataStore in Security and Compliance center that will hold the configuration and data.
4. A description of the Data Store.  Can be anything you want.
5. Who the publisher of the DataStore is.  Can be anything you want.
6. The name of the pre-configured Sensitive Information Type in Security and Compliance center.  Best to have it the same name as the DataStore to keep things straight.
7. The grid will populate with the CSV row headers.  Determine which one is Searchable and which ones should be the match.  Searchable is generally a unique identifier.
8.  Set the rules options.  The defaults should work for most scenarios.
9.  Clicking the Create EDM Schema button will:  Create the EDMSchema and EDM Rules Schema xml files and upload them to Security and Compliance center.  It will also load the data in the CSV file.  NOTE:  you will be prompted to enter in your credentials again during the data upload process.
10.  If you want to perform each of these actions separately, select the appropriate option from the Actions menu.

Further documentation can be located on [Microsoft Docs](https://docs.microsoft.com/en-us/microsoft-365/compliance/create-custom-sensitive-information-types-with-exact-data-match-based-classification?view=o365-worldwide#set-up-a-rule-package) or step by step using this [blog post.](https://techcommunity.microsoft.com/t5/microsoft-security-and/implementing-microsoft-exact-data-match-edm-part-1/ba-p/1345360).
