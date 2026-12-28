# ROFT tools

Free tools for Windows PCs. They have no adverts and no account, and nothing is installed or updated until you choose it.

**New here?** Get ROFT PC Tool Box first. From its window you can install the other tools.

| Tool | What it does | Download |
|---|---|---|
| **ROFT PC Tool Box** | One window for all the tools: it opens, installs, updates and removes them. Start here | [Version 0.12](https://github.com/ROFT-Business/tools/releases/download/roft-pc-tool-box-0.12/ROFT.PC.Tool.Box.Setup.0.12.exe) (32 MB) |
| **ROFT Files** | Browse up to four folders beside each other. Copy, move, rename, zip and open files | [Version 0.9.13](https://github.com/ROFT-Business/tools/releases/download/roft-files-0.9.13/ROFT.Files.Setup.0.9.13.exe) (38 MB) |
| **ROFT Reader** | Read PDF files, fill in forms, sign, black out, join and split | [Version 0.10.1](https://github.com/ROFT-Business/tools/releases/download/roft-reader-0.10.1/ROFT.Reader.Setup.0.10.1.exe) (36 MB) |
| **ROFT Guard** | Shows whether your antivirus works, and what starts by itself. It is not an antivirus | [Version 0.9.7](https://github.com/ROFT-Business/tools/releases/download/roft-guard-0.9.7/ROFT.Guard.Setup.0.9.7.exe) (32 MB) |
| **ROFT Cleaner** | Frees space, finds duplicates, uninstalls, and updates programs and drivers | [Version 1.7.1](https://github.com/ROFT-Business/tools/releases/download/roft-cleaner-1.7.1/ROFT.Cleaner.Setup.1.7.1.exe) (33 MB) |
| **ROFT Backup** | Copies what matters to another drive, and proves that the copy is good | [Version 0.9.2](https://github.com/ROFT-Business/tools/releases/download/roft-backup-0.9.2/ROFT.Backup.Setup.0.9.2.exe) (33 MB) |
| **ROFT Health** | Tells you whether the PC is healthy, and what would make it better | [Version 0.10.1](https://github.com/ROFT-Business/tools/releases/download/roft-health-0.10.1/ROFT.Health.Setup.0.10.1.exe) (32 MB) |
| **ROFT Setup** | Takes a new PC from first start to ready for use, step by step | [Version 0.9.1](https://github.com/ROFT-Business/tools/releases/download/roft-setup-0.9.1/ROFT.Setup.Setup.0.9.1.exe) (32 MB) |
| **ROFT Recovery** | Looks for deleted files. Do not install it on the drive that lost them | [Version 0.9.1](https://github.com/ROFT-Business/tools/releases/download/roft-recovery-0.9.1/ROFT.Recovery.Setup.0.9.1.exe) (37 MB) |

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
0d772dd3cc1fdfb1c4dc3202eba32b2753da0fee4b6941e37c8925a274ff844d  ROFT.Backup.Setup.0.9.2.exe
9b87994ca4be1e92d8cf6ab1afc70edb201513195c3d19fcd0f01f8b3a9dfd3f  ROFT.Cleaner.Setup.1.7.1.exe
c572c32e763c54d741c78ff4902ed28aa66b17fb049226364b99b9a85eb1de83  ROFT.Files.Setup.0.9.13.exe
7a803aa44457ea6a474ccbfc4407af48b6bca1ae23e18042ccf1f16c7f3c5b5a  ROFT.Guard.Setup.0.9.7.exe
113f756eec9b4b47da99beaa570e44578f152b0320d489a319dfe27952be7800  ROFT.Health.Setup.0.10.1.exe
d9f42a550f5036bd914020b80b1b43fe390bdbbaf29f2dca6dab53e006020b79  ROFT.PC.Tool.Box.Setup.0.12.exe
08daa25bb2569e61dca942176e08e103f6e5f840b7fc1165471f92bb27eeebb0  ROFT.Reader.Setup.0.10.1.exe
95b5b033ee075c1b7cecb5882cb51f0656d56c44c3a3419adf9b774130865090  ROFT.Recovery.Setup.0.9.1.exe
3da40d8a470ac708dc2a913142fd52dece2c819f68099bf67e658c99e6bffe0c  ROFT.Setup.Setup.0.9.1.exe
```

List of 2026-12-28. The installers here are the only ones from ROFT. If you found a copy somewhere else, do not use it.

[roftbusiness.org](https://roftbusiness.org)
