# Getting Started
1. <a href="#setup">How to Set Up the Project</a>
2. <a href="#emulator">How to Run PowerUp on an Emulator</a>

<a name="setup" />

## How to Set Up the Project
1. Download Android Studio [here](https://developer.android.com/studio/index.html). If you are using Android Studio 3.0 use these resources (https://developer.android.com/studio/build/gradle-plugin-3-0-0-migration.html / https://developer.android.com/studio/releases/gradle-plugin.html).
2. Click on “Fork” in the top right corner of the PowerUp repository so that you have your own copy.
![Fork](https://c1.staticflickr.com/5/4560/24225024537_1e3b8bfb56_b.jpg)
3. Remember to use the code from the GSoC17 branch when you are running the app on an emulator or trying to contribute. Now, clone the repo to your desktop by typing `git clone https://github.com/YOUR_USERNAME/powerup-android.git` in your command line.
4. Initialize git. `git init`
5. In Android Studio, press “open an existing Android Studio project” and migrate to where you downloaded PowerUp. Open the “PowerUp” folder. You may now start contributing to the project!
![Android Studio](https://c1.staticflickr.com/5/4585/24225024597_458b03b2a6_b.jpg)
![PowerUp Folder](https://c1.staticflickr.com/5/4692/24225024667_c6dce09f4e_b.jpg)

For more instructions, see [the README](https://github.com/systers/powerup-android/blob/develop/README.md).

<a name="emulator" />

## How to Run PowerUp on an Emulator
1. Click the “Run” button near the top left of Android Studio.
![Run](https://c1.staticflickr.com/5/4591/24225024777_e7404f920a_b.jpg)
2. The “Select Deployment Target” Dialog appears. 
![deployment](https://developer.android.com/studio/images/run/device-chooser_2x.png)
3. If you receive an error or warning message at the top of the dialog, click the link to correct the problem or get more information.
4. The “No USB devices or running emulators detected” warning means that you don’t currently have any emulators running, or any detected hardware devices connected to your computer. If you don’t have hardware devices connected to your computer, or any emulators running, you can ignore the message.
5. Some errors you must fix before you can continue, such as certain Hardware Accelerated Execution Manager (Intel® HAXM) errors.
6. For Mac, if you see a “Warning: No DNS servers found” error when starting the emulator, check to see whether you have an /etc/resolv.conf file. If not, enter the following command in a terminal window: `ln -s /private/var/run/resolv.conf /etc/resolv.conf`
7. In the “Select Deployment Target” dialog, select an existing emulator definition, and then click OK.
8. If you don’t see a definition you want to use, click “Create New Virtual Device” to launch the AVD Manager. After you define a new AVD, in the “Select Deployment Target dialog”, click OK.
![Create New](https://c1.staticflickr.com/5/4686/24225024807_ca4b4d4397_b.jpg)
![Virtual Device Configuration](https://c1.staticflickr.com/5/4735/27308311299_4cfa31da74_b.jpg)
9. If you want to use this emulator definition as the default for your project, select “Use same selection for future launches”.
