**Guide: Tsunami Tool Proxy Section**
* Please note that proxies can take a couple minutes before working, they will not be active the second you create them
* You must delete the proxies from the provider (basically deleting the instances) or you will continue to be charged! I recommend you always double check that they are deleted after you delete them in the tool!!
- In order to scrape proxies in the Tsunami Tool, follow the steps below:
1. Navigate to the Proxy Tab (See image below):
![](https://cdn.discordapp.com/attachments/505667756675301406/600912582068535307/proxies.PNG)
2. Click the Scrape button, then select your region and the site you want to get your scraped proxies from
3. Use the slider bar at the top to select the number of proxies you wish.
4. Click the scrape button, it may take a minute or so to load in
5. Go to the proxies tab, then click the WiFi icon at the top right to load your proxies

- In order to test proxies in the Tsunami Tool, follow the steps below:
1. If you are testing scraped proxies, click the wifi button at the top right and the list will load in. See image below:
![](https://cdn.discordapp.com/attachments/505667756675301406/600913510666600458/scrape.PNG)
2. If you would like to import or copy a list, click the settings gear next to the wifi icon to do so
3. Proxies must be in user pass or IP auth format. If you are importing, import using a text file with each proxy listed on a different line
4. Next, you may test your list
5. After you do this, remove the dead proxies and export your new list!

- In order to generate proxies in the Tsunami Tool, follow the steps below:

* Follow the steps below to generate proxies with Amazon:
1. Make an AWS account if you do not have one already here: [Signup Link](https://portal.aws.amazon.com/billing/signup#/start)
2. Go to: [https://console.aws.amazon.com](https://console.aws.amazon.com)
3. Navigate to your username in the upper right, then select My Security Credentials
![](https://cdn.discordapp.com/attachments/449820739021832204/611011973659885577/AWS1.PNG)
4. Click the Access Keys dropdown
5. Click Create New Access Key
6. Click Show Access Key
7. Copy the Access ID and Secret Access Key and save it in a file
8. Go to the settings section of the Tsunami Tool
9. Click choose provider in the Proxy Tab
10. Choose Amazon Web Services and enter the requested information
11. Navigate to the Proxies Tab of the tool
12. Choose the Key you saved, Amazon Web Services, the region of your choice (I recommend the region where your server is located), and the type of instance (Choose one of the smallest instances as it is just for proxies)
12. You will now see proxies generated! Be sure to delete them when you are done!

* Follow the steps below to generate proxies with Linode:
1. Go to: https://cloud.linode.com/
2. Make an account if you do not have one already
3. Go to: https://cloud.linode.com/profile/tokens
4. Create a personal access token
5. Go to the settings section of the Tsunami Tool
6. Click choose provider in the Proxy Tab
7. Choose Linode and input your personal access token and key name

* Follow the steps below to generate proxies with Google:
1. Go to: https://console.cloud.google.com/ and make an account if you do not have one already
2. Go to: https://console.cloud.google.com/apis/credentials/serviceaccountkey
3. Create a service account key, make sure it is in JSON format
4. Click Choose Google Credention File and select the JSON file
5. Go to the settings section of the Tsunami Tool
6. Click choose provider in the Proxy Tab
7. Choose Google and input your key and name

* Follow the steps below to generate proxies with Vultr:
- Note: Vultr, similar to digital ocean, doesn't like when people use their services to generate lots of servers as proxies so they ban/limit your account, wouldnt recommend using a main account.
1. Go to: https://my.vultr.com/
2. Create an account if you do not have one already
3. Go to: https://my.vultr.com/settings/#settingsapi
4. Create a personal access token
5. I recommend u enable IPV4 and IPV6
6. Go to the settings section of the Tsunami Tool
7. Click choose provider in the Proxy Tab
8. Choose Vultr and input your key and name