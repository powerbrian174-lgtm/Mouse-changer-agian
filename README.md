# Mouse-changer-agian
please use notepad and click save as then change it to .bat
 and copy this code under here

 @echo off
:: Self-elevate to Administrator if not already
>nul 2>&1 "%SYSTEMROOT%\system32\cacls.exe" "%SYSTEMROOT%\system32\config\system"
if '%errorlevel%' NEQ '0' (
    echo Requesting administrative privileges...
    goto UACPrompt
) else ( goto gotAdmin )
:UACPrompt
    echo Set UAC = CreateObject^("Shell.Application"^) > "%temp%\getadmin.vbs"
    echo UAC.ShellExecute "%~s0", "", "", "runas", 1 >> "%temp%\getadmin.vbs"
    "%temp%\getadmin.vbs"
    exit /B
:gotAdmin
    if exist "%temp%\getadmin.vbs" ( del "%temp%\getadmin.vbs" )
    pushd "%CD%"
    CD /D "%~dp0"

:menu
cls
echo [1] Change to Error Icon
echo [2] Restore Normal Arrow
set /p opt="Selection: "

if "%opt%"=="1" (
    powershell -ExecutionPolicy Bypass -Command "Set-ItemProperty 'HKCU:\Control Panel\Cursors' 'Arrow' 'C:\Windows\Cursors\no_r.cur'; $p='[DllImport(\"user32.dll\")]public static extern bool SystemParametersInfo(int u,int v,string l,int f);'; Add-Type -MemberDefinition $p -Name 'W' -Namespace 'A'; [A.W]::SystemParametersInfo(0x0057,0,$null,1)"
    echo Cursor Changed!
    pause
    goto menu
)
if "%opt%"=="2" (
    powershell -ExecutionPolicy Bypass -Command "Set-ItemProperty 'HKCU:\Control Panel\Cursors' 'Arrow' ''; $p='[DllImport(\"user32.dll\")]public static extern bool SystemParametersInfo(int u,int v,string l,int f);'; Add-Type -MemberDefinition $p -Name 'W' -Namespace 'A'; [A.W]::SystemParametersInfo(0x0057,0,$null,1)"
    echo Cursor Restored!
    pause
    exit
)
goto menu
