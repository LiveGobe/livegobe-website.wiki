# Introduction
This file storage service works similar to Yandex.Disk or Google Drive, allowing users to store, share, and access files from any device with an internet connection. This guide will walk you through the basics of using this service.

# Setting Up an Account
Currently user registration is not available, you will have to ask this service's host to create an account for you.

# Filestorage Usage
## Folders and Files
![Filestorage Menu](https://github.com/LiveGobe/livegobe-website/assets/62285149/d3afefc7-f22a-48c7-94de-a0e174ba7354)

On the center you can see your folders (top block) and files (bottom block).

## Available Space
![Filestorage Available Space](https://github.com/LiveGobe/livegobe-website/assets/62285149/7001969e-73c2-4d69-9cee-58e0bd1fc64f)

On the top-left side you will see your available space and total space of your storage.

## Default, Folder and File Actions
![Main Options](https://github.com/LiveGobe/livegobe-website/assets/62285149/59abcc78-ae20-4fb5-8ff7-a0f00a176988)
![Folder Options](https://github.com/LiveGobe/livegobe-website/assets/62285149/80671e71-5865-4fb6-b604-0d650191f7be)
![File Options](https://github.com/LiveGobe/livegobe-website/assets/62285149/e5697a3e-6cea-478a-849c-b1045c96b460)

On the top-right side you will see available actions:
1. When no file/folder is selected, you can:
* Create a new folder
* Upload a single file
* Upload multiple files
2. When a folder is selected:
* Open selected folder (hotkey - <kbd>Enter</kbd>)
* Rename selected folder (hotkey - <kbd>F2</kbd>)
* Delete selected folder (hotkey - <kbd>DEL</kbd>)
3. When a file is selected:
* Show selected file's download page (hotkey - <kbd>Enter</kbd>)
* Download selected file
* Copy selected file's download link to clipboard 
* Rename selected file (hotkey - <kbd>F2</kbd>)
* Move file to different folder
* Delete selected file (hotkey - <kbd>DEL</kbd>)

## Folder/File Info
![Folder Info](https://github.com/LiveGobe/livegobe-website/assets/62285149/ffaa7f05-1558-4e54-ab4f-ca640457630f)
![File Info](https://github.com/LiveGobe/livegobe-website/assets/62285149/261f1490-ac4e-4a58-93db-3c68435366f1)

On bottom-left side you will see your selected file/folder information. Selecting a folder will show it's name and size. Selecting a file will show it's name, size, privacy toggle button (you can press it to make file available to everyone who has the link), upload date and file's MD5 hash.

## File Preview
![Filestorage Preview Image](https://github.com/LiveGobe/livegobe-website/assets/62285149/e8027c36-c003-41c6-a63a-1db81d4994f6)
![Filestorage Preview Video](https://github.com/LiveGobe/livegobe-website/assets/62285149/b7aa4f92-055f-493b-bba9-7fbabd99d87d)
![Filestorage Preview Audio](https://github.com/LiveGobe/livegobe-website/assets/62285149/78233e93-5d7b-4a5d-8d59-8daffe5ff09a)

On the bottom-right side you will see a preview of selected file. Currently only Images, Videos and Audios are supported.

## Search Bar
![Filestorage Search](https://github.com/LiveGobe/livegobe-website/assets/62285149/956aec25-369c-47ca-a439-c9c8a387a9dd)

Search bar allows to search for files/folders within current directory. Search is per word, separated by spaces.

## Coping Path to Folder
![Filestorage Copy Path Button](https://github.com/LiveGobe/livegobe-website/assets/62285149/e363bde1-a339-40e6-ac13-f09effc51039)

Pressing this button will copy path to current directory to clipboard, use it to easily move files between folders.

## Messages
![Filestorage Messages](https://github.com/LiveGobe/livegobe-website/assets/62285149/fd83d4eb-ddde-4ad5-8218-2b95697c053a)
![Filestorage Upload Message](https://github.com/LiveGobe/livegobe-website/assets/62285149/217afb00-2e75-4d8e-b0d5-5a9cbc43a743)
![Filestorage Upload Message Hover](https://github.com/LiveGobe/livegobe-website/assets/62285149/7ddf3cf2-ebe3-4724-bdd0-73b5a57daa86)

When any action is done, a message will show on bottom-right side, these messages will disappear with time or by clicking it. If the message is red, it indicates an error and it won't disappear with time, only by clicking.

When uploading files, an upload message will appear on bottom-left side. It shows progress percentage, upload speed and estimated time until completion. Hovering this message will show progress in flat values instead of percentages. If you want to abort the upload, click the upload message you want to cancel.