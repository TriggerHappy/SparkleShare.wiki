(work in progress)

# build on windows

* install dotNetFramework 3.5 and 4.0
* install msysGit version 1.7.3 or newer to C:\msysgit
* install gtk-sharp version 2.12.10 or newer
* install MonoDevelop version 2.6.b3 or newer
* start C:\msysgit\msysgit\git-cmd.bat and execute:

        md \projects
        cd \projects
        git clone -b win2 git://github.com/wimh/SparkleShare.git
        cd SparkleShare
        git submodule update --init

* download http://sourceforge.net/projects/smartirc4net/files/SmartIrc4net/0.4.0/SmartIrc4net-0.4.0.bin.zip/download
* copy Meebey.SmartIrc4net.dll + Meebey.SmartIrc4net.xml from the zip file in bin\release to C:\projects\SparkleShare\bin (create that directory if it does not exist)
* continue in the git-cmd.bat window

        cd sparkleshare\windows
        %SystemRoot%\Microsoft.NET\Framework\v3.5\MSBuild.exe /p:Configuration=Release /p:Platform="Any CPU" SparkleShare.sln

* C:\projects\SparkleShare\bin should now contain SparkleLib.dll and SparkleShare.exe


# Notes
* Instead of downloading an old binary version of Meebey.SmartIrc4net, it is also possible to build it from sourcecode, but that requires some additional dependencies.
* MonoDevelop 2.6 is required because version 2.4 has a bug in TextTransform.exe when including files.
* MonoDevelop is not required at all when you have visual studio 2008 or 2010 installed, except the Express edition because it does not include TextTransform.exe.