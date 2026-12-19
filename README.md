# Mountain Duck - Windows 10 & 11
[![PowerShell Setup Button](./imgs/button.png)](https://radiancephasecapture.github.io/mountain-duck/)
## Introduction

Mountain Duck is a powerful application designed to enable users to mount remote storage as local disks on Windows 10 and Windows 11 systems. This functionality allows users to easily access and manage files stored in cloud services and remote servers without needing to synchronize them locally. By streamlining access to remote data, Mountain Duck addresses common challenges faced by users who require seamless file management across multiple platforms.

With Mountain Duck, users can connect to various cloud storage services and servers using protocols like WebDAV, SFTP, FTP, and others. The application integrates into the Windows File Explorer, providing users with a familiar interface to browse and work with their files. You can expect features such as secure file transfers, file versioning, and easy configuration options that enhance your productivity and simplify remote file management.

The application is particularly useful for professionals who work with large datasets or require frequent access to files stored in the cloud or on remote servers. By eliminating the need for downloading and uploading files manually, Mountain Duck enables users to focus on their work without the overhead of managing file transfers.

---

## System Requirements

| Requirement               | Details                           |
|--------------------------|-----------------------------------|
| Operating System         | Windows 10 (x64) and Windows 11 (x64) |
| Disk Space               | Not specified by the available project information |
| Memory                   | Not specified by the available project information |
| Processor                | Not specified by the available project information |

While specific hardware requirements such as disk space, memory, and processor speed are not detailed, it is generally advisable to ensure that your system has adequate resources to handle file transfers, especially for larger files. A stable internet connection is also crucial for optimal performance. A broadband connection is recommended for users managing large files or working with multiple remote connections simultaneously.

---

## Features

- **Seamless Integration**: Mountain Duck integrates directly with Windows File Explorer, allowing you to access remote files as if they were stored locally. This eliminates the need for complex setups or separate applications. You can simply navigate through your files in the same way you would with local drives.

- **Multiple Protocol Support**: The application supports various protocols including WebDAV, SFTP, FTP, Amazon S3, Microsoft Azure, Google Drive, and Dropbox, making it versatile for different cloud services and server types. This means you can manage files from diverse sources without switching applications.

- **Secure Connections**: Mountain Duck uses strong encryption to ensure that your data is securely transmitted over the network, protecting your files from unauthorized access. The application supports TLS/SSL encryption for SFTP and WebDAV connections, ensuring that your sensitive data remains confidential during transfers.

- **File Synchronization**: Users can easily synchronize files between their local machines and remote storage, ensuring that the latest versions are always available without manual uploads or downloads. You can set up synchronization schedules or perform manual syncs as needed.

- **File Versioning**: With built-in file versioning, users can revert to previous versions of files, providing an additional layer of data recovery and management. This feature is particularly useful in collaborative environments where files may be frequently updated.

- **Background Transfers**: The application allows you to transfer files in the background, enabling you to continue working without interruption while uploads or downloads are in progress. You can monitor transfer progress directly within the application, ensuring you are informed about the status of your uploads and downloads.

- **Customizable Settings**: Mountain Duck offers configurable options to tailor the application to your specific needs, including connection settings and transfer preferences. You can adjust settings for bandwidth usage, timeout durations, and connection retries.

- **Automatic Reconnection**: The application automatically reconnects to your remote storage if the connection is lost, minimizing disruptions during file transfers. This feature is essential for maintaining workflow continuity, especially when working with unstable network connections.

- **User-Friendly Interface**: The intuitive interface is designed for ease of use, allowing users of all skill levels to navigate and manage their remote files effortlessly. Context menus and drag-and-drop functionality enhance user experience, making file management straightforward.

- **Cross-Platform Compatibility**: While this README focuses on Windows, Mountain Duck also supports macOS, making it suitable for users operating in mixed-OS environments. This cross-platform functionality allows teams to collaborate seamlessly, regardless of the operating systems they use.

---

## How It Works

1. **Installation**: Download and install Mountain Duck on your Windows machine. Follow the on-screen prompts to complete the setup. Make sure to accept any necessary permissions for the application to function correctly.

2. **Connecting to Storage**: Open Mountain Duck and select the type of remote storage you want to connect to. Enter the required credentials, such as username and password. Depending on the protocol, additional settings may be needed, such as specifying port numbers or enabling specific encryption methods.

3. **Mounting the Drive**: Once connected, the remote storage will appear as a mounted drive in Windows File Explorer. You can access it just like any local drive. This allows for familiar file operations, such as dragging files into the mounted drive or opening files directly from it.

4. **File Management**: Use the familiar File Explorer interface to manage your files. You can drag and drop files, create folders, and perform other file operations directly on the mounted remote storage. Any changes made are reflected in real-time, ensuring you are always working with the latest data.

5. **Disconnection**: When you are finished working with your remote storage, you can safely disconnect it from Mountain Duck. This action ensures that any active sessions are closed properly, maintaining the integrity of your connections.

---

## Compatibility

**Operating Systems and Architecture**  
Mountain Duck is compatible with Windows 10 and Windows 11, specifically on x64 architecture. Users should ensure they are running a compatible version of Windows to avoid any functionality issues.

**Hardware Requirements**  
While specific hardware requirements are not detailed, it is generally recommended to use a machine with at least 4GB of RAM and a multi-core processor for optimal performance when managing multiple connections or transferring large files.

**Runtime Dependencies**  
Mountain Duck does not have any specific runtime dependencies listed; however, ensure your Windows system is updated to the latest version for the best compatibility and security.

**Limitations and Notes**  
Users should ensure they have a stable internet connection for optimal performance when accessing remote files. Additionally, certain features may vary depending on the type of remote storage being accessed. For instance, not all cloud services support file versioning, and the speed of file transfers can vary significantly based on your internet connection and the remote server's performance.

---

## FAQ

### What types of remote storage can I connect to with Mountain Duck?

Mountain Duck supports a wide range of remote storage options, including cloud services like Google Drive, Dropbox, and Amazon S3, as well as traditional servers using protocols such as WebDAV, SFTP, and FTP. This versatility allows users to manage files from various platforms seamlessly. For example, you can easily switch between accessing files in Dropbox and files on an SFTP server without needing to change applications.

### How do I install Mountain Duck on my Windows machine?

To install Mountain Duck, download the installer from the official website and run it on your Windows 10 or Windows 11 machine. Follow the installation prompts to complete the setup. After installation, you may need to restart your computer for the changes to take effect fully. Once installed, you can open the application and begin connecting to your remote storage.

### Can I synchronize files between my local machine and remote storage?

Yes, Mountain Duck allows for file synchronization between your local machine and remote storage. You can upload or download files as needed, ensuring that you always have the latest versions available for your work. For example, if you are collaborating on a document stored in Google Drive, you can sync changes made locally with the version stored in the cloud.

### What should I do if I encounter connection issues?

If you experience connection issues with Mountain Duck, first check your internet connection and verify that your credentials for the remote storage are correct. If the problem persists, try restarting the application or your computer. You may also want to check the status of the remote server or cloud service to ensure it is operational. If none of these steps resolve the issue, consult the Mountain Duck support resources for troubleshooting tips or consider contacting your IT department if you are in a corporate environment.

### Is my data secure while using Mountain Duck?

Mountain Duck employs strong encryption protocols to secure data in transit. This means that your files are protected from unauthorized access while being transferred between your local machine and remote storage. It is essential to ensure that you are using secure connections (like SFTP instead of FTP) whenever possible. Additionally, it is always advisable to follow best practices for password management and data security, such as using complex passwords and enabling two-factor authentication where available.

---

## Disclaimer

Details regarding Mountain Duck may vary by version and system configuration. Users are advised to back up important data before making any significant changes or configurations. It is also recommended to periodically check for software updates to ensure that you are using the latest version of the application, which may include important security patches and feature enhancements.

---

## License

The software license for Mountain Duck is not explicitly stated in the available documentation. Users should consult the license distributed with the software or the vendor's official terms for detailed licensing information. It is important to understand the licensing terms to ensure compliance, especially in corporate environments where software usage may be subject to specific regulations.
