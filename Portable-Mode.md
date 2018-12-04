# NOTICE: [Laverna is Dead](https://github.com/Laverna/laverna/wiki/DEAD-PROJECT-ALERT)
---

# Portable Mode

Laverna can support working in Portable Mode.
Portable mode means:
1. No Installaiton
   No need to install the program. It has all its dependencies withing its folder.
2. No Privileges
   No need for special privileges to run.
3. Self Contained
   No traces on the system besides updating the program folder itself (No configuration files in the user folder, registry keys, %APPDATA, etc...).

## How To Run Laverna in Portable Mode
### Windows
Same like [Portable version](https://github.com/Laverna/laverna/issues/537).
You have to use an absolute path like
```
.\laverna.exe --data-dir=D:\laverna-data
```
or the (ugly) relative path
```
laverna.exe --data-dir=../../laverna-data
```

### Linux
See [Portable version](https://github.com/Laverna/laverna/issues/537).

### macOS