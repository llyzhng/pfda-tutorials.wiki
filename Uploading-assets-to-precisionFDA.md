To upload assets to precisionFDA, we need to download and unpack the precisionFDA command-line interface (CLI), generate an authorization key, and run the precisionFDA CLI. 

The precisionFDA website provides documentation on how to upload assets, and links to download the CLI and generate an authorization key. The address for this page is https://precision.fda.gov/assets/new. 

To navigate to this page on precisionFDA, you can go to `My Home`, select `Assets` from the side bar, and click the button `? How to create assets`. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/assets-page.png]]

This will bring you to the documentation page pictured below for `Steps to upload your Assets` (https://precision.fda.gov/assets/new). 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/upload-assets-page-1.png]]


### Downloading and unpacking the precisionFDA command-line interface (CLI)

From the `Steps to upload your Assets` page, copy the link for the Linux download. At the time of writing this tutorial the link is `https://precision.fda.gov/pfda-linux-2.1.tar.gz`. 

Next, from your Workstation, use `wget` to download the the CLI and `tar` to unpack it:

```
wget https://precision.fda.gov/pfda-linux-2.1.tar.gz
tar -xvf pfda-linux-2.1.tar.gz
```

### Generate an authorization key and run the precisionFDA CLI

From the `Steps to upload your Assets` page, scroll down to `STEP 4 Get your Authorization Key` and click the button. This will open a new tab with your key. 

[[https://github.com/llyzhng/pfda-tutorials/blob/main/images/upload-assets-page-2.png]]


Finally, run the precisionFDA CLI from your Workstation, specifying the authorization KEY, a name for your asset (must end in `tar.gz`), the path to the fake root directory, and a readme file. 


```
KEY=asdfjkl;123 # fake example key
./pfda upload-asset --key $KEY --name purbayes.tar.gz --root fake-root --readme purbayes-readme.txt
```



