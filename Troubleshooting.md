
# 🧱 Minecraft PortMaster Troubleshooting Guide

### Made for helpers, testers, and the "I broke it again" squad 😅

This guide is aimed at those helping others troubleshoot issues with the Minecraft Port on PortMaster. It’s based on the most common and easily fixable problems we’ve seen.


## 🤪 Stupidity Prevention Zone (a.k.a. "Did You Follow the Instrucions?")

> **Before you ask for help...**
> Take a deep breath. Ask yourself:
> *"Did I actually follow the instructions, or did I YOLO it?"* 😅

Ive made a beautiful, delicious, easy-to-follow **video tutorial** to help you install this port **without frying your brain**. Please watch it first.

📺 **[👉 Click here to watch the installation video 👈](https://youtu.be/YUPjGGzSBJQ?si=X5PxTgrfTMDPbgCn)**

If you still mess up **after** watching it, we’ll help. But if you didn’t watch it and ask something that’s literally shown... we will lovingly bonk you with a virtual stick. 🪵✨

## 🖥️ OS & Device Specific Notes

### ❌ Crossmix or "PACK" for Trimui Devices

Crossmix and similar setups are **not supported** on Trimui-based devices and **won’t be supported anytime soon.** Please use **KNULLI** or **muOS** instead.


### 🚫 Rocknix and Panfrost (OpenGL3)

While Rocknix supports OpenGL3, **it often performs poorly on low-power devices** (like those with RK3326 chips). It sounds good in theory, but in practice... not so much.

---

## ❗ Common Errors

### ❌ Missing Runtimes

```
/tmp/weston/westonwrap.sh: line 48: /tmp/javaruntime/bin/java: No such file or directory
```

This one’s straightforward: the Java runtime is missing.
👉 You need to download it from the [PortMaster-New/runtimes](https://github.com/PortsMaster/PortMaster-New/tree/main/runtimes) repo and place it in their `PortMaster/libs` folder.

> **Note:** The Launcher *should* warn you about this. If you didn’t get a warning, **update the port**.

---

### 🏴‍☠️ Piracy Error

```
Exception in thread "main" java.lang.NoClassDefFoundError: com/mojang/authlib/yggdrasil/YggdrasilAuthenticationService
```

The red flag here is:
`com/mojang/authlib/yggdrasil/YggdrasilAuthenticationService`
This error **usually means they’re using a pirated copy** of Minecraft.

We only support legit users. Period.

---

## 🐌 Performance Issues

Let’s be honest: most of these devices **aren’t gaming beasts**—especially the R36S. Don't expect 60 FPS… or even 30.

But here’s how you can help:

* ✅  **lower all in-game settings** or use a pre-made `options.txt`.
   - [options.txt for 1.7.10](https://github.com/Dia2809/Minecraft-startfiles-PortMaster/blob/main/options.txt)
* ✅ Recommend **1.7.10 or 1.12.2 with Forge + Optifine**, which can boost performance noticeably (but still won’t be perfect).

---

## 💬 Need More Help?

If you're stuck on an issue **with the port** (not your life problems 💀), join the Discord server and explain your situation.

If you’re here **helping someone else** and you’re part of the crew, feel free to ping me anytime. You're doing great! 💪