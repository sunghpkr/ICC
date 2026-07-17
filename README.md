# Icon Control Center

**Easily replace the icons of Windows executable files (.exe) with your desired images!**

`Icon Control Center` is a Windows-exclusive utility that allows users to easily change the icons of their desired executable files into their own unique icons without any complex processes.

---

## Key Features

* **Easy Icon Replacement:** With an intuitive interface, you can select the desired `.exe` file and apply an icon (`.ico`).

* **System Safety:** It safely modifies only the resource area of ​​the executable file. It does not touch core system files.

* **Portable:** No separate installation process is required. It works immediately after running a single file.

* **Transparent Open Source:** All source code is publicly available, so you can use it with peace of mind without worrying about security.

---

## Installation and Usage

It is a single executable file that requires no separate installation.

1. Download the latest version of `IconControlCenter.exe` from the [Releases page](https://github.com/sunghpkr/icc/releases).

2. Run the program.

3. Select the `.exe` file to change the icon for, select the `.ico` file to apply it to, and then click the **[Apply]** button.

> **Security Notice:** Due to the nature of this program modifying Windows resources, your antivirus software may display a warning upon initial execution. This is a common occurrence with open-source projects. You can rest assured, as you can directly check the code in this repository or build and use it.

---

## Building Directly

If you wish to modify the source code or build the program yourself, please follow the steps below.

```bash

# 1. Clone the repository

git clone

# 2. Install necessary libraries

pip install -r requirements.txt

# 3. Build as a single executable using Nuitka

python -m nuitka --onefile --windows-disable-console --standalone main.py