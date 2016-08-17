To make Windows monitor i2pd process:

1. Open registry and go to: HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows\Windows Error Reporting\
2. Create folder "i2pd.exe"
3. In "i2pd.exe" folder create three entities:
  3.1. REG_DWORD "DumpCount" = "f" (15)
  3.2. REG_DWORD "DumpType" = "2"
  3.3. Text parametr "DumpFolder" = "C:\dev\i2pd\"

Warning: i2pd.exe should be run NOT from MSYS! Run it using mouse. Otherway it will not generate core dump.

How to read the dump:
... no info yet ...