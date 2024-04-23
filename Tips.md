## How to create msi installer

[How to Create Setup MSI EXE File in Visual Studio 2019, 2022](https://youtu.be/GZXxKrTyfl8?si=4-w4MzOqZ-Zryi5N)

## How to sign msi file

1. Open powershell with administrator priviledge.
1. Go to the directory which includes signtool.exe
1. Run the following script.

`.\signtool.exe sign /f {pfx file path} /p {pfx password} /fd SHA256 {msi file path}`