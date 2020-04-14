Here's a list of all internet connections ScreenToGif is capable of opening:

> ⚠️ This section of the wiki is currently under construction. ⚠️

* ### Update checks

    * #### What: 
        The app downloads a JSON first from GitHub, then from FossHub if the first call failed. This JSON contains the information about the latest release available.
    * #### Conditional:
        If set to check for updates in `Options > Application > Check for updates on startup`.
    * #### When:
        The call is made during the startup of the app.  
    * #### Why:
        In order to warn the user that a new update is available, this check needs to be made.  
    * #### Addresses:
        _https://api.github.com/repos/NickeManarin/ScreenToGif/releases/latest_  
        _https://www.fosshub.com/feed/5bfc6fce8c9fe8186f809d24.json_
    * #### Code:
        [ApplicationViewModel.CheckOnGithub()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Model/ApplicationViewModel.cs#L853)  
        [ApplicationViewModel.CheckOnFosshub()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Model/ApplicationViewModel.cs#L918) 
 
------------------
* ### Update download

    * #### What: 
        The app downloads a MSI (Microsoft Installer) file from GitHub. This file is the installer of ScreenToGif.
    * #### Conditional:
        If set to download updates automatically in `Options > Application > Automatically install updates after closing the app`.  
        _OR_  
        If the user clicks to install the update in the Updater window.  
    * #### When:
        The call is made during the startup of the app.  
        _OR_  
        The call is made on demand, triggered by the user.
    * #### Why:
        In order to improve the experience of installing a new update, this downloads needs to happen. Meaning that the user doesn't need to open the browser to download the update.    
    * #### Address:
        _https://github.com/NickeManarin/ScreenToGif/releases/download/{version}/ScreenToGif.{version}.Setup.msi_  
    * #### Code:
        [ApplicationViewModel.DownloadUpdate()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Model/ApplicationViewModel.cs#L853)  

-------------------
* ### Translation update check  

    * #### What: 
        The app will download a JSON from GitHub containing the details of the localization of the current culture set on `Options > Language`. If the current localization has an update available, it will download a XAML file (which is the localization).
    * #### Conditional:
        If set to check for translation updates in `Options > Application > Check for translation updates`.
    * #### Why:
        In order to have an always up to date localization, this checks needs to be made.  
    * #### Addresses:
        _https://api.github.com/repos/NickeManarin/ScreenToGif/commits?path=ScreenToGif/Resources/Localization/StringResources.{culture}.xaml&page=1&per_page=1_  
        _https://api.github.com/repos/NickeManarin/ScreenToGif/contents/ScreenToGif/Resources/Localization/StringResources.{culture}.xaml_
    * #### Code:
        [LocalizationHelper.GetWhenResourceWasUpdated()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Util/LocalizationHelper.cs#L209)  
        [LocalizationHelper.DownloadLatest()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Util/LocalizationHelper.cs#L246)  

-------------------
* ### ImgUr auth  

    * #### What: 
        The app will make calls to the ImgUr server to get the access and refresh tokens, along with the list of albums of the user.
    * #### Conditional:
        The call is made on demand, triggered by the user.  
    * #### Why:
        In order to upload gifs to ImgUr, the app needs to be authorized.  
    * #### Addresses:
        _https://api.imgur.com/oauth2/token_  
        _https://api.imgur.com/3/account/me/albums_
    * #### Code:
        [Imgur.GetAccessToken()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Cloud/Imgur/Imgur.cs#L125)  
        [Imgur.RefreshToken()](https://github.com/NickeManarin/ScreenToGif/blob/137335f2e3a525298ed9c0de6ccc262fa2484a7b/ScreenToGif/Cloud/Imgur/Imgur.cs#L163) 

-------------------
* ### Download of extra tools   

-------------------
* ### Net Framework 4.8 download  

-------------------
* ### Sending feedbacks  

-------------------
* ### Upload gifs via ImgUr

-------------------
* ### Upload gifs via Gfycat

-------------------
* ### Upload gifs via Yandex  

-------------------
* ### Executing post-encoding commands