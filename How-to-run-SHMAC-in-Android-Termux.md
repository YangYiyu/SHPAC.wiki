## Setting up mobile environment
1. Find an idle Android phone. This phone will serve as the "access proxy" in the SHMAC system, with all smart home apps installed on it. It will also function as the server for the SHMAC system, running Flask and Frida services.
2. Obtain root access for the phone. There are various methods to root a phone, but this article recommends using the [Magisk root](https://topjohnwu.github.io/Magisk/install.html) method.
3. Configure the Frida runtime environment on the phone. Follow the steps outlined [here](https://frida.re/docs/android/) to place the `frida-server-16.2.1-android-arm64` file on the phone and grant it "executable" permission.

## Install Termux
1. Install [Termux](https://termux.dev/en/) on your mobile phone. This app is a Linux terminal emulator that can run on the Android system. It provides a minimal version of the Linux system with commonly used Linux commands.
2. Termux uses `pkg` to manage software packages, with common commands such as:
   - Change repository mirror: `termux-change-repo`
   - Update and upgrade packages: `pkg update && pkg upgrade`
   - Install software: `pkg install <package-name>`
   - Uninstall software: `pkg uninstall <package-name>` or `pkg remove <package-name>`
   - List all installed packages: `pkg list-installed`
3. If your phone already has `root` access, you can switch to the root user by entering `su`.

## Set up Termux environment
1. Grant storage permission to Termux. Enter the following command in Termux:
```
termux-setup-storage
```
Click OK in the pop-up dialog box.

2. Install python.
- Entering `pkg install python` will automatically install the latest version of python, but it cannot install other versions because pkg only has one version of python in its own repository.
- If you want to install a specific version of python (such as python3.7), you need to use another software repository. You can enter the following commands:
```
pkg i tur-repo
pkg i python3.7
```
Where `tur-repo` is a user repository for Termux, containing many software packages created by Termux users, supplementing the shortcomings of pkg.
- After installing python3.7 for the first time, it can only be called using the command `python3.7`. To use the command `python`, you can create a symbolic link named python in `/usr/bin` pointing to python3.7, or use the command `pkg install python-is-python3.7`.

3. Install frida and frida-tools (refer to [Frida Installation and Use on Android Termux #2411](https://github.com/frida/frida/discussions/2411)).
- Using the command `pip install frida frida-tools` will result in an error and fail to install the frida package.
- You can install frida according to the following steps:
(1) Install dependency packages:
```
pkg install build-essential python python-pip git wget binutils openssl
```

(2) Download "Frida Core DevKit" from the [Frida repository](https://github.com/frida/frida/releases), ensuring that the device's architecture and Frida version match. If you do not specify a version during installation, it will install the latest version of Frida, so you can download the latest version of "Frida Core DevKit" from the repository. For example, if the current latest version is 16.2.1, then for a 64-bit Android device, it would be: frida-core-devkit-16.2.1-android-arm64.tar.xz (as shown in the image below).



(3) After downloading, there are four files (as shown in the image below). Transfer them to a fixed directory on your phone, such as: `/sdcard/frida/devkit/`

(4) Set the directory from the previous step as the frida environment variable `FRIDA_CORE_DEVKIT`:
```
export FRIDA_CORE_DEVKIT=/sdcard/frida/devkit/
```
Note that this environment variable must be set by a regular user and not by the root user.
(5) Now you can use the command `pip install frida frida-tools` to install without errors.
![](vx_images/584784022256229.png =443x)

- Install a specific version of frida:
(1) It is important to note that when installing frida via pip, there is a strict correspondence between frida and python versions in the pypi repository. Therefore, to install a specific version of frida, you need to first install the corresponding version of python. You can find the correspondence between frida and python versions [here](https://pypi.org/project/frida/). For example, to install frida 15.2.2, you need to first install python3.8, as you can see the corresponding relationship [here](https://pypi.org/project/frida/15.2.2/#files).

(2) After installing python, you can download the corresponding Frida version and "Frida Core DevKit" for your phone model, and install frida and frida-tools using the method mentioned above.

4. Install uiautomator2
- Using the command `pip install uiautomator2` directly will result in an error, mainly because the dependency package "lxml" needs to be compiled separately, and the compilation process requires specific parameters that are not included in the default installation of uiautomator2.
- First, install "lxml". Refer to the method mentioned in the [stackoverflow question](https://stackoverflow.com/questions/77594294/problem-installing-lxml-on-termux-on-android-10-with-python-3-11-6-and-pip-23-3), and enter the following commands:
```
pkg install python libxml2 libxslt pkg-config
pip install cython wheel
CFLAGS="-Wno-error=incompatible-function-pointer-types -O0" pip install lxml
```
The key is in the third command, which specifies the CFLAGS parameter.
- Now, use the command `pip install uiautomator2` to install.

## Configure and run SHMAC
1. Configure ADB remote debugging mode. Termux and the ADB service on the phone can only interact remotely. If the phone is running Android 11 or above, the "Wireless debugging" feature in the "Developer options" can be used directly. Otherwise, follow the steps below to enable ADB remote debugging:
(1) First, connect the phone to the PC with a USB cable, and on the PC enter `adb tcpip 5555` to start the ADB service on the phone on port 5555, the port number can be customized.
(2) Unplug the USB cable, and on the PC enter `adb connect phone_ip:5555`. If the connection is successful, it means that the ADB remote service on the phone has been successfully started.

2. Place the SHMAC source files into Termux.
(1) Copy "SHMAC_termux.zip" to the Termux home directory, usually: `/data/data/com.termux/files/home/`.
(2) Unzip "SHMAC_termux.zip" and grant executable permissions to all files.

3. Run the SHMAC service.
(1) Enter `adb connect 127.0.0.1:5555` in Termux, then enter `adb devices` to ensure that there is only one local ADB service.
![](vx_images/465514822264969.png =402x)
(2) In the "MainWebService.py" file, ensure that the attach_to_app method specifies the IP address and port number.
```
hookUtil.attach_to_app(device_ip_port="127.0.0.1:27042", external_js=external_script)
```
> If the frida service was started without specifying a port number, the default port number is 27042. The way to start with a specified port number is: `frida-server-16.2.1-android-arm64 -l 0.0.0.0:6666`

(3) Run the main project file: `python MainWebService.py`, if the following interface appears, it means it has run successfully.
```