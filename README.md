# ROFT tools

Free tools for Windows PCs. They have no adverts and no account, and nothing is installed or updated until you choose it.

**New here?** Get ROFT PC Tool Box first. From its window you can install the other tools.

| Tool | What it does | Download |
|---|---|---|
| **ROFT PC Tool Box** | One window for all the tools: it opens, installs, updates and removes them. Start here | [Version 0.15](https://github.com/ROFT-Business/tools/releases/download/roft-pc-tool-box-0.15/ROFT.PC.Tool.Box.Setup.0.15.exe) (32 MB) |
| **ROFT Files** | Browse up to four folders beside each other. Copy, move, rename, zip and open files | [Version 0.9.15](https://github.com/ROFT-Business/tools/releases/download/roft-files-0.9.15/ROFT.Files.Setup.0.9.15.exe) (38 MB) |
| **ROFT Reader** | Read PDF files, fill in forms, sign, black out, join and split | [Version 0.10.2](https://github.com/ROFT-Business/tools/releases/download/roft-reader-0.10.2/ROFT.Reader.Setup.0.10.2.exe) (36 MB) |
| **ROFT Guard** | Shows whether your antivirus works, and what starts by itself. It is not an antivirus | [Version 0.9.8](https://github.com/ROFT-Business/tools/releases/download/roft-guard-0.9.8/ROFT.Guard.Setup.0.9.8.exe) (32 MB) |
| **ROFT Cleaner** | Finds what is wrong with the PC, repairs and cleans it, and updates programs and drivers | [Version 2.0.1](https://github.com/ROFT-Business/tools/releases/download/roft-cleaner-2.0.1/ROFT.Cleaner.Setup.2.0.1.exe) (34 MB) |
| **ROFT Backup** | Copies what matters to another drive, and proves that the copy is good | [Version 0.9.3](https://github.com/ROFT-Business/tools/releases/download/roft-backup-0.9.3/ROFT.Backup.Setup.0.9.3.exe) (33 MB) |
| **ROFT Setup** | Takes a new PC from first start to ready for use, step by step | [Version 0.12](https://github.com/ROFT-Business/tools/releases/download/roft-setup-0.12/ROFT.Setup.Setup.0.12.exe) (32 MB) |
| **ROFT Recovery** | Looks for deleted files. Do not install it on the drive that lost them | [Version 0.9.2](https://github.com/ROFT-Business/tools/releases/download/roft-recovery-0.9.2/ROFT.Recovery.Setup.0.9.2.exe) (37 MB) |

**Everything in one file**, for a PC with slow or no internet: [ROFT PC Tool Box with all tools, 2026-12-30.2](https://github.com/ROFT-Business/tools/releases/download/all-tools-2026-12-30.2/ROFT.PC.Tool.Box.2026-12-30.2.with.all.tools.zip) (276 MB). Right-click the zip, choose **Extract All**, and open the file in the new folder.

Made and tested on Windows 11. They should also run on Windows 10 (64 bits), but that has not been tested.

## Before you install

Windows does not know these tools yet, because they have no paid digital signature. That is why it shows a warning. The warning does not say that something harmful was found.

1. If your browser asks whether to keep the file, check its name and choose **Keep**.
2. Double-click the file. If Windows shows "Windows protected your PC", choose **More info**, check the file name again, and choose **Run anyway**.
3. Windows asks for your permission and shows "Unknown publisher". Choose **Yes** to install.

**Stop** when your antivirus says that it found a threat. If Smart App Control blocks the tool and there is no "Run anyway", the tool cannot be installed on that PC. Do not switch off Smart App Control or your antivirus for it.

Did you lose files? Do not install anything on the drive that lost them, not even ROFT Recovery.

## Updates

Each tool has a page **Updates**. When you open a tool, it looks here at most once a day whether there is a new version. It sends nothing about you or your PC. It accepts a new version only with the seal of ROFT, and installs it only when you choose it. If the new version does not start, the old one is put back.

## Fingerprints

To see the fingerprint of a file, open a terminal in its folder and type `certutil -hashfile "<name of the file>" SHA256`. It must be the same as here. If not, do not run the file.

```
89069b64ef145c85e506346dc80fa0da002f16643b808eb383349cf707e6fa50  ROFT.Backup.Setup.0.9.3.exe
b8f076acc22c83440261854f4bea2096f1a87da465ab9d5dab3d05cc4db6330b  ROFT.Cleaner.Setup.2.0.1.exe
f78c2b061da3ae177118759159b13e55b1853663fbbd9aa89cfe7a845c05f22e  ROFT.Files.Setup.0.9.15.exe
aad4993e902134caac5e8cd30cfd3309a1cfe1e86e5137d799dab409674a2f89  ROFT.Guard.Setup.0.9.8.exe
2a621b98591dd4d0d2cc2e7e778e6cd31f28bbbc9530a5421e4904da260286c0  ROFT.PC.Tool.Box.Setup.0.15.exe
f7bbf0419a0bde3ab7efa6d62afa183eedc69b8d86d28e1c73d52ad3f58aae14  ROFT.Reader.Setup.0.10.2.exe
1b52f2254b9ea16e274a2ed3f5f17ae3e2764a2ce40f154b35f027e1066ebe5b  ROFT.Recovery.Setup.0.9.2.exe
61b2948aea9e2f58b0c5ece648a304114b763bae6d39178bb08a2de56cff15a6  ROFT.Setup.Setup.0.12.exe
2758439e8ae9fbef118af7ca5e2676630e79aa7eb584d0480935d80539d25b25  ROFT.PC.Tool.Box.2026-12-30.2.with.all.tools.zip
```

List of 2026-12-30. The installers here are the only ones from ROFT. If you found a copy somewhere else, do not use it.

[roftbusiness.org](https://roftbusiness.org)
