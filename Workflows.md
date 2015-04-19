# Windows

## Create MakePBO.bat

```bat
SET "PBO_DESTINATION_DIR=%USERPROFILE%\Documents\Arma 3 - Other Profiles\<username>\missions\<mission-folder>\build"
SET "SOURCE_DIR=%USERPROFILE%\Documents\Arma 3 - Other Profiles\<username>\missions\<mission-folder>"

cd C:\Program Files (x86)\Bohemia Interactive\Tools\BinPBO Personal Edition

BinPBO.exe "%SOURCE_DIR%" "%PBO_DESTINATION_DIR%" -PACK
```
## Add to exclude.lst

```
; Custom
*\build\*
*.git*
.DS_Store
```

# Server

## Create MissionServer.sh

```bash
#!/bin/sh
    
/usr/bin/smbclient //<share>/<folder> -U <username> -c "cd build; ls;";
```

