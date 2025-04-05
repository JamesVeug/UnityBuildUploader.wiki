<a href="https://imgur.com/CSyR6M4"><img src="https://i.imgur.com/CSyR6M4.png" alt="Screenshot-2025-01-03-213527" border="0"></a>

#### Preferences
- a. Go to `Edit->Preferences->Build Uploader`
  - Steamworks
    - Turn on Enabled
    - [Download SteamSDK](https://partner.steamgames.com/downloads/list) and extract it to your computer
      - Enter the path to the SteamSDK folder
    - Enter your Steamworks login details
  - Unity Cloud Build (Optional)
    - Turn on Enabled
    - Enter your Organization 
      - You use this to log into https://cloud.unity.com/home/login
    - Enter your Project ID
      - You can find this in the URL of your Unity Cloud Build page eg: xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
    - Enter the DevOps API Key
      - This is found in `DevOps->Settings->API Key`
      
<a href="https://imgur.com/QxMZ09b"><img src="https://imgur.com/QxMZ09b.png" alt="Screenshot-2025-01-03-212949" border="0"></a>

#### Project Settings
- b. Go to `Edit->ProjectSettings->Build Uploader`
  - Press `New`
  - Enter the name of your game
  - Enter the AppID of your game. (Found in the URL of your games store page. eg: `1141030`)
  - Press `+` to create a new depot for your game
    - Enter a name for the depot
    - Enter the depot ID (Found in the Steamworks website eg: `1141031`)
  - Add any branches that you need (`none` is also known as default on Steamworks)

#### Setting up Build Configs
- c. Go to `Window->Build Uploader`
  - Go to Upload Tab
  - Press `New` to create a Build Config
  - Choose where your build will come from (AKA: Source)
    - Choose `Folder` if you have already build game or DLC pack you want to upload
    - Choose `File` if you have a .zip file you want to upload
    - Choose `UnityCloud` if you want to Upload a build from Unity Cloud
  - Choose where your build will go (AKA: Destination)
    - Choose `Steamworks` if you want to upload to Steam
      - Choose which Game you want to upload it to
      - Choose Depot
      - Choose Branch
    - Choose `Nowhere` to test retrieving your Build and modifying it without uploading it anywhere
      - You can view where the modified build is in the Cache folder go going to `Edit->Preferences->Build Uploader`
  - Optional
    - Press `>` to see more details about what you're uploading and where from
    - Under Modifiers, you can make any additional changes
  - Press `Save`