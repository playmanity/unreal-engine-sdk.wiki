
### Displaying Ads with PSDK using Playmanity API

This will guide through having a basic ads system with playmanity on your project.

### Index

• [Prerequisites](https://github.com/playmanity/unreal-engine-sdk/wiki/Displaying-Ads#Prerequisites)

• [Integration / Tutorial](https://github.com/playmanity/unreal-engine-sdk/wiki/Displaying-Ads#Integration)

• [Displaying an Ad after log-in](https://github.com/playmanity/unreal-engine-sdk/wiki/Displaying-Ads#Displaying-an-Ad-after-log-in)

### Prerequisites

You need the Unreal Engine 4.27.2 version. Support for Unreal Engine 5 may come soon.
  ```sh
  https://www.unrealengine.com/fr/download
  ```
You will also need VaRest plugin, its free:
  ```sh
  https://www.unrealengine.com/marketplace/en-US/product/varest-plugin
  ```

Finally, you will need the WebBrowser plugin enabled. It is packed with Unreal Engine, in the Widgets section at the bottom of the list.
![img](https://user-images.githubusercontent.com/53857450/198837735-3decf939-3ab5-4449-bfab-644256fa523b.png)
### IMPORTANT NOTICE!
It is recommended to have a basic login already in place. You can check how to do that [here](https://github.com/playmanity/unreal-engine-sdk/wiki/Basic-log-in). In this tutorial, we will use the previously created actor in the login tutorial. If you don't have one, check the first and second section in "Usage" [of this tutorial.](https://github.com/playmanity/unreal-engine-sdk/wiki/Basic-log-in#Usage)

### Integration

In this tutorial, we are going to do a simple obtainable perk by watching a ad. We will also explain how to display an ad after the log in.

1. Get your game UUID. It is very simple; just go to your playmanity game page and click on "Copy UUID".

![image](https://user-images.githubusercontent.com/53857450/198838081-f7dbeb6b-67b9-4544-b0c5-fa5574305a7b.png)
***
For this tutorial, we will make the ad appear when the user pressed the "E" key.

 2. Add the node "Create Widget" and set the class to Login to Playmanity. Then, Add to viewport and set the target to be the return value of the "create widget" node.
 ![image](https://user-images.githubusercontent.com/53857450/198838253-5e38909a-d686-4e1c-9a50-f5b5d9a73d4b.png)Set the "Game UUID" value to your game UUID (we copied it just before). Finally, make the boolean "Only Show Ads" true. Set the Ad Type to whatever you want, Video or Image.
 Don't forget to put the Self node on invoker.
Now, when we will press E an ad will appear. Although, when the ad is finished, nothing happens. Let's fix that!
![image](https://user-images.githubusercontent.com/53857450/198838445-535dcc98-1276-4c3c-847a-8aee98105ac6.png)

3. Go to your class settings > implemented interfaces. Then, add the Playmanity interface. Finally, compile the actor.
![image](https://user-images.githubusercontent.com/53857450/198838513-bede187f-d17e-440b-8a56-4324ad143b57.png)

***
4. When compiled, add a new event "Event Ads return to actor". Connect a branch on the "Is A Success" output. If it is true, then the ad displayed correctly and nothing was wrong. If it was false, the ad wasn't displayed because of an error. You can go further and add your own script after True or False!

### Example

https://user-images.githubusercontent.com/53857450/198838707-8ac031a0-62ae-4424-bbdf-1058f82daf56.mp4

Code:
![image](https://user-images.githubusercontent.com/53857450/198838764-5dba2a28-700e-4860-856c-f0878920e06c.png)

### Displaying an Ad after log-in
Just check the boolean "Show Ad After Login" to your existing login blueprint.
It is on the Create Login to Playmanity Widget.

# ### ![image](https://user-images.githubusercontent.com/53857450/198838861-5cfa4185-6652-462a-8278-facae6d94da6.png)



### Conclusion 

This wraps the basic ad displaying.
