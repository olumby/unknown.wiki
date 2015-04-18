# Windows

## Create MakePBO.bat

    SET "PBO_DESTINATION_DIR=%USERPROFILE%\Documents\Arma 3 - Other       Profiles\CmdSft\missions\Unknown.Kunduz\build"
    SET "SOURCE_DIR=%USERPROFILE%\Documents\Arma 3 - Other Profiles\CmdSft\missions\Unknown.Kunduz"

    cd C:\Program Files (x86)\Bohemia Interactive\Tools\BinPBO Personal Edition

    BinPBO.exe "%SOURCE_DIR%" "%PBO_DESTINATION_DIR%" -PACK

## Add to exclude.lst

    ; Custom
    *\build\*
    *.git*
    .DS_Store

# Server

## Make host.sh

    #!/bin/sh
    
    /usr/bin/smbclient //gaming/Unknown.Kunduz -U oliverlumby -c "cd build; ls;";



