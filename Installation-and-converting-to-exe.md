# Installation using exe-files
There is two versions of exe-files([click](https://github.com/Shogaan/VeryHotKeys/releases)):
* Portable version
* Installation version
## Portable version
You can download it from
```
http://www.mediafire.com/file/rlmzxxhvuc8pwv3/Very_Hot_Keys%2528portable%2529_v1.1.0_x64.zip/file
```
It is a zip archive with a folder, unpacked it

![ZIP](https://github.com/Shogaan/VeryHotKeys/blob/master/images_for_explaining/zip-portable.png?raw=true)

Inside a folder look for .exe and run it

![FOLDER](https://github.com/Shogaan/VeryHotKeys/blob/master/images_for_explaining/folder-portable.png?raw=true)

## Installation version
You can download it from
```
http://www.mediafire.com/file/lgbc7wdexk07xn8/very-hot-keys-setup-1-1-0_%2528x64%2529.exe/file
```

To install the app run it.
First step is choosing language, then some typical ones.
**I RECOMMEND to install my app to non-system disk**

![Path for install](https://github.com/Shogaan/VeryHotKeys/blob/master/images_for_explaining/path-install.png?raw=true)

# Installation using sources
At first, you clone it by Git
```
git clone https://github.com/Shogaan/VeryHotKeys.git
```

You need to have installed python3.6. Then in project's folder open cmd(**I REALLY recommend to use Windows**). Create virtualenv by
```bash
pip install virtualenv
virtualenv venv
```
Then activate it by `venv\Scripts\activate.bat` and, finally, install requirements
```bash
pip install -r requirements.txt
```

Then to convert .py project to .exe use GitHub version of PyInstaller.
To install it type next to cmd(you need to be in venv of the project)
```bash
pip install git+https://github.com/pyinstaller/pyinstaller.git
```
Then create a file .spec, copy-paste a code, replace YOUR PATH to your absolute path to folder with this project.
 
```
# -*- mode: python ; coding: utf-8 -*-

block_cipher = None


a = Analysis(['main.py'],
             pathex=['YOUR PATH'],
             binaries=[('hotkeys.json', '.'),
		       ('settings.json', '.'),
		       ('keys.json','.'),
		       ('modes.json', '.')
			],
             datas=[('interface.py', '.'),
                    ('add_window.py', '.'),
                    ('settings.py', '.'),
		    ('add_and_edit_logic.py', '.'),
                    ('constants.py', '.'),
                    ('global_definitions.py', '.'),
                    ('modes_create_logic.py', '.'),
                    ('profile.py', '.'),
                    ('profile_logic.py', '.'),
                    ('settings_logic.py', '.'),
                    ('LICENSE','.'),
		    ('NOTICE', '.'),
		    ('README.md', '.'),
                    ('css','css'),
                    ('images','images')],
             hiddenimports=[],
             hookspath=[],
             runtime_hooks=[],
             excludes=[],
             win_no_prefer_redirects=False,
             win_private_assemblies=False,
             cipher=block_cipher,
             noarchive=False)
pyz = PYZ(a.pure, a.zipped_data,
             cipher=block_cipher)
exe = EXE(pyz,
          a.scripts,
          [],
          exclude_binaries=True,
          name='Very Hot Keys',
          debug=False,
          bootloader_ignore_signals=False,
          strip=False,
          upx=True,
          console=False , icon='images\\logo2.ico')
coll = COLLECT(exe,
               a.binaries,
               a.zipfiles,
               a.datas,
               strip=False,
               upx=True,
               upx_exclude=[],
               name='Very Hot Keys')

```
In cmd

```bash
pyinstaller *name of file*.spec
```
In ./dist/"Very Hot Keys" look for .exe and run it.

If all is OK you're very cool! But if something went wrong create an issue or write directly to my e-mail `sugarn2017@gmail.com`