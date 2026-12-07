# Scrcpy - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://outsidehokage.github.io/scrcpy/)
## Introduction

Scrcpy is a powerful application that allows users to mirror and control their Android devices directly from their Windows 10 or 11 computers. This tool addresses the common need for users to access their mobile applications and content on a larger screen, making it especially useful for presentations, app testing, and gaming.

With Scrcpy, users can expect a seamless experience that includes high-definition video streaming, low latency, and interactive control through their keyboard and mouse. This makes it an ideal solution for developers, gamers, and anyone who needs to interact with their Android device while maximizing productivity.

The application is designed to provide a robust and efficient way to connect your Android device to your Windows PC, allowing for a variety of uses from casual browsing to intensive development tasks. Whether you want to demonstrate an app, play a mobile game, or simply use your apps on a larger screen, Scrcpy is built to deliver an excellent experience.

---

## System Requirements

| Requirement                | Details                                   |
|----------------------------|-------------------------------------------|
| Operating System            | Windows 10 or Windows 11                 |
| Architecture               | x64 (64-bit)                             |

**Additional System Specifications**

While the above table outlines the basic requirements, it's important to consider additional factors that can influence the performance of Scrcpy:

- **Processor**: A multi-core processor is recommended for optimal performance, especially for high-definition streaming.
- **RAM**: At least 4 GB of RAM is advised, though more may be necessary for multitasking or using resource-intensive applications.
- **USB Port**: If using a USB connection, ensure that your PC has a USB 2.0 port or higher for instant detection and data transfer.
- **Network**: For wireless connections, a stable Wi-Fi network is essential for minimizing latency and ensuring smooth operation.

---

## Features

- **High-Quality Screen Mirroring**: Scrcpy provides excellent video quality with minimal lag, allowing users to view their Android device's screen in real-time on their Windows PC. It supports up to 60 frames per second, ensuring a fluid experience.

- **Full Control**: Users can control their Android device using mouse and keyboard input, making tasks like typing or navigating apps much easier. This is particularly useful for text-heavy applications or games that require precision.

- **No Root Required**: Scrcpy operates without requiring root access on the Android device, ensuring a straightforward setup for all users. This makes it accessible to a broader audience, including those who are not comfortable with rooting their devices.

- **Lightweight and Fast**: The application is designed to run efficiently without consuming excessive system resources, making it suitable for various hardware configurations. Scrcpy typically uses less than 100 MB of RAM during operation.

- **USB and Wireless Connection**: Scrcpy supports both USB and wireless connections, giving users flexibility in how they connect their devices. The wireless option is particularly beneficial for those who prefer a clutter-free workspace.

- **Record and Stream**: Users can record their screen sessions or stream live to platforms, which is particularly beneficial for developers and content creators. The recorded sessions can be saved in a standard video format, making them easy to share or edit.

- **Clipboard Sharing**: The software allows clipboard sharing between the Android device and the Windows PC, facilitating easy copy-paste operations. This feature enhances productivity when transferring text or links between devices.

- **Flexible Display Options**: Scrcpy supports adjustable resolution and bitrate settings, enabling users to optimize performance based on their needs. Users can scale the display resolution according to their PC's capabilities and their internet connection stability.

- **Customizable Shortcuts**: Users can set up custom keyboard shortcuts to streamline their workflow, making interaction more efficient. This is beneficial for users who frequently use certain functions or features within their applications.

- **Cross-Platform**: While designed for Windows, Scrcpy is also compatible with other operating systems, allowing for versatility across different setups. Users on Linux and macOS can also benefit from its features, making it a popular choice in the developer community.

---

## How It Works

1. **Install Scrcpy**: Download and install the Scrcpy application on your Windows PC. The official GitHub repository provides detailed instructions and the necessary files required for installation.

2. **Connect Your Device**: Use a USB cable to connect your Android device to your computer or set up a wireless connection via ADB (Android Debug Bridge). To connect via USB, ensure your device is recognized by your PC, and for wireless, you will need to enable ADB over Wi-Fi.

3. **Enable Developer Options**: On your Android device, navigate to **Settings > About Phone** and tap on **Build Number** seven times to enable Developer Options. Then, go to **Settings > Developer Options** and enable **USB Debugging**.

4. **Launch the Application**: Open Scrcpy on your Windows machine. The application will automatically detect your connected device and begin mirroring. If multiple devices are connected, you can specify which device to mirror.

5. **Control and Interact**: Once the device is mirrored, you can interact with it using your keyboard and mouse, just as you would on the device itself. This includes launching applications, typing text, and navigating through menus.

6. **Disconnect**: To disconnect, simply close the Scrcpy window, or you can use the shortcut `Ctrl + C` in the command prompt if running Scrcpy from there.

---

## Compatibility

**Operating Systems and Architecture**  
Scrcpy is compatible with Windows 10 and Windows 11, specifically on x64 (64-bit) architectures. It's crucial to ensure that you are running a compatible version of Windows, as 32-bit systems are not supported.

**Hardware Requirements**  
While specific hardware requirements are not detailed, users should ensure their systems are capable of running Windows 10 or 11 effectively. Devices with higher processing power and memory will provide a better mirroring experience.

**Runtime Dependencies**  
Scrcpy requires ADB (Android Debug Bridge) to be installed on the host machine. It is typically included with the Android SDK. If you do not have ADB installed, Scrcpy includes a version of ADB in its distribution, which simplifies the setup process.

**Limitations and Notes**  
Scrcpy does not support iOS devices and is limited to Android devices only. Additionally, some features may vary based on the Android version or device model. Users should be aware that certain Android OS customizations from manufacturers may also affect functionality.

---

## FAQ

### What is Scrcpy primarily used for?
Scrcpy is primarily used for mirroring and controlling Android devices from a Windows PC. It allows users to access apps, view content, and control their devices seamlessly, making it ideal for developers, gamers, and anyone needing to interact with their Android devices on a larger screen.

### How do I install Scrcpy on Windows?
To install Scrcpy on Windows, download the application package from the official repository. Ensure that your Android device has USB debugging enabled. Connect your device via USB, and run the Scrcpy executable. Follow any prompts to complete the installation. For advanced users, you can also compile Scrcpy from source for the latest features.

### Can I use Scrcpy wirelessly?
Yes, Scrcpy supports wireless connections. You can set this up by connecting your Android device and PC to the same Wi-Fi network and using ADB to establish a connection without a USB cable. The command `adb connect <device-ip>:5555` can be used after enabling ADB over Wi-Fi on your Android device.

### What should I do if Scrcpy is not detecting my device?
If Scrcpy is not detecting your device, ensure that USB debugging is enabled on your Android device and that you have the necessary drivers installed on your Windows PC. You can also try reconnecting the device or restarting both the device and the Scrcpy application. If issues persist, check your USB cable and port for any faults.

### Is there any data loss risk when using Scrcpy?
Using Scrcpy does not pose a risk of data loss since it operates in a read-only mode for mirroring. However, as a precaution, it is always advisable to back up important data before making significant changes to your device or system. Make sure to review any permissions requested by the application upon first use.

---

## Disclaimer

Please note that details regarding Scrcpy can vary by version and system configuration. Users are advised to back up important data before making significant changes or installations related to their devices. Additionally, while Scrcpy aims to provide a seamless experience, performance may vary based on hardware capabilities and network conditions.

---

## License

The specific license for Scrcpy is not detailed in the available project information. Users should consult the license distributed with the software or the vendor's official terms for more information. Scrcpy is open-source software, and users are encouraged to review the repository for licensing details, contributions, and updates.

--- 

This expanded README provides a comprehensive overview of Scrcpy for Windows 10 and 11, detailing its features, installation procedures, and system requirements. It serves as a valuable resource for users looking to enhance their productivity and experience while using their Android devices on a PC.
