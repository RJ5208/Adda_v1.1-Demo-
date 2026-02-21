Adda_v1.1 - Demo Version

First step: download the rar file from this link:
https://drive.google.com/file/d/1_KeiQw2bAN-HSWt9lccdm5tAXg1Osnj8/view?usp=drivesdk

Digital Signature Verification

What is this?
This file has a digital fingerprint (SHA512 hash) to verify it hasn't been tampered with.

How to Verify:

1. Open Command Prompt (cmd.exe)

2. Type this command (replace the filename with your actual path):

```cmd
C:\Windows\System32\certutil.exe -hashfile "C:\YourPath\Adda_v1.1_demo.rar" SHA512
```

3. Compare the output with the hash below:

```
c920917dd0855ad56aecffb253f347407d392657ac6fbb5151453265a5925fd5e18ee5a444c3d6b3d7d1a94821f4fa422891f73f2820072cdcb5a95e8758d9c3
```

If they match → File is original and safe.
If different → File has been modified or corrupted.

---

Quick Start

1. Extract the ZIP file to any folder
2. Run Adda.exe
3. Follow the UI instructions

That's it! No installation required.

---

Important Notes

This is an early demo version.

· Basic functionality only
· Technical details will be released in future versions
· UI/UX improvements coming soon
· It's not 100% secure yet, but it's certainly more secure than similar programs that typically use fixed keys.
Also, that (impossible) only holds true under certain security assumptions—such as values not being tampered with after extraction by OpenCV, the operating system and hardware not being treacherous, and the third key being longer than file!

---

Requirements

· Windows 10 (64-bit)
· No additional software needed

---

Thank you for trying Adda!

© 2026 Reza Jabarouti. All rights reserved.
