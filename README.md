<p align="center">
  <img src="https://img.shields.io/badge/status-in%20development-ff69b4?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/python-3.10%2B-blue?style=for-the-badge" alt="Python">
  <img src="https://img.shields.io/badge/discord-C2%20channel-5865F2?style=for-the-badge" alt="Discord">
</p>

<h1 align="center">DreaRat</h1>

<p align="center">
  A remote access trojan using Discord as a C2 channel, written in Python.
</p>

---

> ⚠️ Disclaimer: This project is intended for authorized use on devices you own or have written permission to test. The author is not responsible for misuse.

Status: In Development

---

## Table of Contents
- Features
- Requirements
- Setup

---

## Features - 
a tick means as of now is available empty box means the feature as of now is not available but may be getting worked on for the next release.
- [x] Help cmd
- [x] Discord-based C2
- [x] Python-based implant
- [x] Password's and Token "Stealing" 
- [x] Webcam Photo
- [x] Screen shot
- [x] Device info
- [x] Start on boot
- [x] File Upload
- [x] File Downlaod
- [x] File Run
- [x] File attached Run without download via upload to Discord
- [x] Name Run (cmd.exe, main.html, main.py...)
- [x] Path Delete
- [x] Path Run
- [x] Keyboard Type
- [ ] Keyboard Type via Press able buttons on Discord
- [x] Victim's public address 
- [x] ISP Info
- [x] Ipaddress 
- [x] City/Town (From ip)
- [x] Vpn Detect
- [x] Proxy detect
- [x] Saved Networks and Login creds (May have bugs)
- [x] Saved Bluetooth Devices (May have bugs)
- [x] Change Desktop wallpaper via Discord attachment
- [x] 60s Mic Record
- [x] Customizable Popup Message (Title and Content)
- [x] Saved Windows Logins with Browser Paths
- [x] Saved Discord Token
- [ ] Saved Roblox Token
- [x] Shutdown Victim's pc
- [x] Sleep Victim's pc
- [x] Restart Victim's pc
- [x] Lock Victim's pc (Brings Victim's pc to the sign in page you get if your pc is idle for long)

Stuff like start on boot have to be turned on and can be turned off

---

## Requirements
- Python 3.10 or newer
- requirements.txt Library 
- A Discord account 
- The Discord app (Should work on web too but recemented to use the app)
 

---

## Setup

### 1. Download & Install
[Download the release by clicking on this blue text](https://github.com/mus0r-dr0p/DreaRat/releases/tag/v1.0)

### 2. Install Dependencies
(if you don't have theses already)
-------------
- Download Python from https://python.org
 <img width="835" height="417" alt="image" src="https://github.com/user-attachments/assets/5361bbf2-6746-4cee-a3d5-b0fda8bf0723" />

- Click on "Or get the standalone installer for Python (What ever it says as long as its 3.10.0 or higher)

-Open command prompt and paste in this
-pip install -r requirements.txt (you may need to press enter 2 times if it doesn't start downloading after one)

### 3. Create a Discord Bot
1. Go to https://discord.com/developers/applications
2. Click New Application - Name it anything but "Rat" "Trojan"
3. Go to the Bot tab in the left sidebar
4. Click Reset Token - Copy the token (you'll need this later)
5. Under Privileged Gateway Events, enable ALL three:
   - Server Members Intent
   - Message Content Intent
   - Presence Intent
6. Make your discord server make sure to add your bot
<img width="222" height="58" alt="image" src="https://github.com/user-attachments/assets/05451af2-ac15-46f2-bd4c-3152bac84431" />
<img width="508" height="78" alt="image" src="https://github.com/user-attachments/assets/1e0da5c4-0143-4d16-88d3-12c55c73f6b5" />
<img width="548" height="522" alt="image" src="https://github.com/user-attachments/assets/e7729628-ebdd-404e-ba14-05563db56bc7" />
<img width="235" height="306" alt="image" src="https://github.com/user-attachments/assets/53d17a0b-106e-47c8-9704-c2fef2f76666" />
<img width="406" height="542" alt="image" src="https://github.com/user-attachments/assets/7e92dc44-6a0a-4bdd-9cee-22a63d95cc12" />
<img width="1208" height="685" alt="image" src="https://github.com/user-attachments/assets/6727dd67-c65d-47f0-a8a8-fe313f114d2d" />
<img width="212" height="80" alt="image" src="https://github.com/user-attachments/assets/88e12949-a493-42c7-b51e-2b62517c8a37" />
<img width="1240" height="206" alt="image" src="https://github.com/user-attachments/assets/5a49194a-3a0a-4a1e-b163-80181436e66c" />
<img width="1488" height="305" alt="image" src="https://github.com/user-attachments/assets/b0b72480-9376-4eb5-a8fd-01367d7cfa9a" />
<img width="250" height="232" alt="image" src="https://github.com/user-attachments/assets/6df20a99-be6c-464a-97dd-299ac31c2208" />
<img width="1500" height="292" alt="image" src="https://github.com/user-attachments/assets/5509139e-9f1a-4567-a225-9b82b8c4d93b" />
<img width="407" height="346" alt="image" src="https://github.com/user-attachments/assets/f7d21184-0693-451b-a377-e206a5da8a11" />
<img width="511" height="420" alt="image" src="https://github.com/user-attachments/assets/4f29ab75-2e11-4241-82be-faf0e16a56ee" />
<img width="1495" height="677" alt="image" src="https://github.com/user-attachments/assets/9f845787-a3b2-4161-84f1-76de80f31333" />







Copy the Token and save it in a .txt for now or just come back later and get a new Token
all of the screenshots from the bot page do thos settings first before token or adding your
bot to your server. (messed up order will make cleaner and updated photos in the next update
of the repo)

### 4. Invite the Bot to Your Server
Copy the link and that's it if you did it how i did it it should already get admin and its own role if not then make it a role and give it admin

### 5. Create a role for your bot with admin perms
1. Go to Server Settings - Roles
2. Click Roles
3. You know how to do this why am i even giving a tut of this part

### 6. Enable Developer Mode & Get IDs
1. Go to User Settings - Advanced
2. Toggle Developer Mode to ON
3. Right-click The Category you made if not make one and copy the Category id

### 7. Make the Rat work
<img width="587" height="375" alt="image" src="https://github.com/user-attachments/assets/918f5600-12e8-4aef-a0b7-38e8f93bee15" />

- Edit the Bot Token, User id and category id parts to all have the correct Token or id in them

- Don't send your Token to anyone or anything if you did reset it

### 8. Make sure no one can access the server

Make it apply to join and don't share the invite
if your paranoid you can do more things on top of that

### 9. Run It
Test it on your own pc, Vm or WebVm to make sure it works first
------

If you want it as a .exe i would recommend https://github.com/brentvollebregt/auto-py-to-exe

-----------------------
People can get your Token by converting the exe back into raw files so you can experiment with stopping that


### 10.
This isn't a repost of some other Discord Rat so some things may have bugs
-----------------------------------------------------------------------------------
I tried to keep it as simple as possible when making it
-----------------------------------------------------------------------------------
If you have a suggestion feel free to make a comment
-----------------------------------------------------------------------------------
I will be working to improve and post new releases with bug fix's and more features
-----------------------------------------------------------------------------------
