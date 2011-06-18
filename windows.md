(work in progress)

# build on windows

* install dotNetFramework 3.5 and 4.0 (dotNetFx40_Full_x86_x64.exe)
* install msysGit-fullinstall-1.7.3.1-preview20101002.exe to C:\msysgit
* install gtk-sharp-2.12.10.win32.msi
* install MonoDevelop-2.6.b3.msi
* start C:\msysgit\msysgit\git-cmd.bat and execute:

      md \projects
      cd \projects
      git clone -b win2 git://github.com/wimh/SparkleShare.git
      cd SparkleShare
      git submodule update --init

 * download http://sourceforge.net/projects/smartirc4net/files/SmartIrc4net/0.4.0/SmartIrc4net-0.4.0.bin.zip/download
 * copy Meebey.SmartIrc4net.dll + Meebey.SmartIrc4net.xml from the zip file in bin\release to C:\projects\SparkleShare\bin (create bin if it does not exist)
 * continue in the git-cmd.bat window

      cd sparkleshare\windows
      %SystemRoot%\Microsoft.NET\Framework\v3.5\MSBuild.exe /p:Configuration=Release /p:Platform="Any CPU" SparkleShare.sln

 * C:\projects\SparkleShare\bin should now contain SparkleLib.dll and SparkleShare.exe
