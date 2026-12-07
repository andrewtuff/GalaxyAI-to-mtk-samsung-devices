<div align="center">

# 🌌 Galaxy AI Enabler 💫

### ✨ Unlock Galaxy AI on Samsung One UI ✨

![Version](https://img.shields.io/badge/Version-2.5-brightgreen?style=for-the-badge&logo=github&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-Open%20Source-181717?style=for-the-badge&logo=github&logoColor=white)
![Samsung](https://img.shields.io/badge/Samsung-Galaxy%20AI-1428A0?style=for-the-badge&logo=samsung&logoColor=white)
![One UI](https://img.shields.io/badge/One%20UI-Supported-1428A0?style=for-the-badge&logo=samsung&logoColor=white)
![KernelSU](https://img.shields.io/badge/KernelSU-Root-orange?style=for-the-badge&logo=android&logoColor=white)
![APatch](https://img.shields.io/badge/APatch-Root-blue?style=for-the-badge&logo=android&logoColor=white)
![NoMount](https://img.shields.io/badge/NoMount-Required-red?style=for-the-badge&logo=github&logoColor=white)

![MediaTek](https://img.shields.io/badge/MediaTek-Tested-brightgreen?style=for-the-badge&logo=mediatek&logoColor=white)
![Snapdragon](https://img.shields.io/badge/Snapdragon-Not%20tested-yellow?style=for-the-badge&logo=qualcomm&logoColor=white)
![Exynos](https://img.shields.io/badge/Exynos-Not%20tested-yellow?style=for-the-badge&logo=samsung&logoColor=white)

</div>

---

## 🚨 Before you install (REQUIRED) 🚨

🧩 You **must** install the **NoMount** metamodule **before** flashing this module!

🔗 **NoMount:** https://github.com/maxsteeel/nomount

📌 What is NoMount?
NoMount is a VFS path redirection metamodule for KernelSU and APatch. It manages how other modules are applied at boot, without making real mounts. 🛡️

📋 Steps:
1️⃣ Download the latest NoMount zip from its **Releases** page 📥
2️⃣ Flash it in **KernelSU** or **APatch** ⚡
3️⃣ **Reboot** your device 🔄
4️⃣ Only then flash **Galaxy AI Enabler** ✅

⚠️ **Kernel note:**
• 🟢 GKI kernels **5.10+** → no kernel changes needed (NoMount ships pre-compiled LKMs)
• 🔴 Older kernels (4.14 / 4.19) or strict kernels → NoMount must be built into your kernel, see the NoMount repo for details

> 💡 Not sure which kernel you have? Run `uname -r` in a terminal.

---

## 🆕 What's new in v2.5 🎉

🔧 Fixed **most known issues** from previous versions
💥 Fixed **AOD crash**
🖼️ Fixed **wallpaper setting from Gallery**
🪄 Fixed **Photo Editor AI (Photo Assist)**
🎧 Added **Audio Eraser**
🔊 Added **Dolby Atmos without headphones**
📢 Added **Dual speaker** for unsupported devices
📱 Added support for **more devices** 🚀

⚠️ **Known issue:** 🎙️ Bixby wake-up is not working yet

---

## 📱 Supported chipsets

| Chipset | Status |
|---|---|
| 🟢 MediaTek | ✅ Tested |
| 🔴 Snapdragon | ⚠️ Not tested |
| 🔵 Exynos | ⚠️ Not tested |

> 💡 Snapdragon and Exynos should work, but they have **not been tested** yet.
> If you try it, please report your result! 🙏

---

## ✨ Features

🎙️ Bixby barge-in & long key service
🧹 Object Eraser
✂️ Image Clipper
🪄 Photo Editor AI (Photo Assist)
🎧 Audio Eraser
🔊 Dolby enabled without headphones
📢 Dual speaker for devices that don't officially support it
🌦️ Weather Wallpaper
🌥️ Now Brief

---

## 📦 Installation

0️⃣ ✅ Make sure **NoMount** is already installed (see above) 🧩
1️⃣ Flash this zip in **KernelSU** or **KernelsuNext** 🔐
2️⃣ Reboot your device 🔄
3️⃣ Enable AI features in **Settings → GalaxyAI** ⚡

---

## 📋 Requirements

📱 Samsung device running **One UI**
🔐 Root: **KernelSU** or **APatch** (and forks)
🧩 **NoMount** metamodule installed first
🧠 Root or Temp root
🏗️ arm64 architecture

---

## ⚠️ Disclaimer

Use at your own risk. 🙏
Back up your data before flashing. 💾
NoMount works at the kernel level and is intended for research and development. 🧪
If something goes wrong, remove the module to restore the original state. 🔙

---

## 🧪 Tested on

📱 [A155F] • 🧠 MediaTek • 🎨 One UI [9.0]

📱 [A26 5G] • 🧠 Exynos • 🎨 One UI [9.0]

📱 [A34 5G] • 🧠 MediaTek • 🎨 One UI [9.0]

📱 [A07 A08] • 🧠 MediaTek • 🎨 One UI [9.0]


---

## 🔗 Source & Contact

👤 **Author:** [@andrewtuff](https://github.com/andrewtuff)
💬 **Telegram:** [@andrewtuff](https://t.me/andrewtuff)

## 🙏 Credits

🧩 [NoMount](https://github.com/maxsteeel/nomount) by maxsteeel

<div align="center">

### 💙 Enjoy & please ⭐ star the repo! 💙

</div>
