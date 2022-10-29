![OldVerWarn](https://user-images.githubusercontent.com/53857450/198837426-adfbe361-d285-4eb4-9003-4e25fadec652.png)
### Basic login with PSDK

This will guide through having a basic authentication with playmanity on your project.

### Prerequisites

You need the Unreal Engine 4.27 version. Support for Unreal Engine 5 may come soon.
  ```sh
  https://www.unrealengine.com/fr/download
  ```
You will also need VaRest plugin, its free:
  ```sh
  https://www.unrealengine.com/marketplace/en-US/product/varest-plugin
  ```

### Installation

1. Download the latest release of PSDK.
2. Extract the folder "PSDK" into your Project Folder/Plugins
   ```sh
   Example: C:\MyCoolPProject\Plugins
   ```
3. Restart Unreal Engine and activate the PlaymanitySDK plugin.

### Usage

1. Using PSDK is very simple, in fact.
   Firstly, create a new actor that will handle log in.
   Name it whatever you want.
  ![image](https://user-images.githubusercontent.com/53857450/196787826-ac3bcb17-3007-4f40-b39a-f5a4d47c4201.png)

***

2. Place the actor in your world. You can place it where you want, it doesn't matter.

***

3. You now have 2 choices: 1 is to use BeginPlay to log in directly when the game starts. Or, you can log in when calling a function. You decide. When you chose (function or beginplay) create them and add those three nodes:
![image](https://user-images.githubusercontent.com/53857450/196788663-9a7004ea-d210-456b-b133-1a926f4125ec.png)
***

4. If you did everything correctly, when the game starts - or your function is triggered, you will see the login page.
![image](https://user-images.githubusercontent.com/53857450/196788867-97db701a-fecd-4abe-844b-be1ea1a6e126.png)But it is not done!
Yes. In fact, when the user will login the page will simply close, and if he presses "cancel" then you won't be able to check if he was successfully logged in.

***

5. Go to your actor > class settings then "Implemented Interfaces."
![image](https://user-images.githubusercontent.com/53857450/196789339-44f1e164-015c-4a55-92cd-6649f70072a5.png)Add the playmanity interface. Then compile.

***

6. Create a new event "Event Return To Actor".
![image](https://user-images.githubusercontent.com/53857450/196789684-b75c9912-d541-42c3-a0ea-7bd01575179e.png)
***

7. Now, when the login window is closed by any means, it will trigger the event we just created. Add a branch and link the condition to the "Is Success"
![image](https://user-images.githubusercontent.com/53857450/196789908-8db20f5f-3bf6-406a-b3cb-36e15bf50470.png)

***


8. You can now, for example if its true print a string "You are connected"! and if its false, "You are not connected!"


### Conclusion

This wraps the basic authentication. You can go further and add your own script after True or False!
