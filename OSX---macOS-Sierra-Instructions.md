## Download Open Electribe Editor (for Sierra)

You probably want this version:

[OpenElectribeEditor-v1.2.0-macosx.cocoa.x86_64.tar.gz](https://storage.googleapis.com/google-code-archive-downloads/v2/code.google.com/open-electribe-editor/OpenElectribeEditor-v1.2.0-macosx.cocoa.x86_64.tar.gz)

## Installing Java6 on OSX

1. Install [homebrew](https://brew.sh/)
2. Install caskroom versions: `brew tap caskroom/versions` (see: [homebrew-versions](https://github.com/caskroom/homebrew-versions))
3. Install java6: `brew cask install java6`
4. Confirm java6 is your default version: https://stackoverflow.com/questions/21964709/how-to-set-or-change-the-default-java-jdk-version-on-os-x/24657630#24657630

__Now you *should* be able to run OpenElectribeEditor on newer versions of OSX__


#### NOTES

- If you are still seeing an **"unable to open companion shared library"** error, try **right-clicking** -> **"show package contents"**, then running the program from there.

- You may need to start the program with the following command:
```
xattr -c OpenElectribeEditor.app
```
(see: https://github.com/skratchdot/open-electribe-editor/issues/35#issuecomment-350432943)

- ANOTHER NOTE: the only way I've been able to get it to run on High Sierra, is making sure java6 is the *only* jvm I have installed on my system.

#### Make sure java6 is your default:

https://stackoverflow.com/questions/21964709/how-to-set-or-change-the-default-java-jdk-version-on-os-x/24657630#24657630

First run `/usr/libexec/java_home -V` which will output something like the following:

```
Matching Java Virtual Machines (3):
1.8.0_05, x86_64:   "Java SE 8" /Library/Java/JavaVirtualMachines/jdk1.8.0_05.jdk/Contents/Home
1.6.0_65-b14-462, x86_64:   "Java SE 6" /System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home
1.6.0_65-b14-462, i386: "Java SE 6" /System/Library/Java/JavaVirtualMachines/1.6.0.jdk/Contents/Home

/Library/Java/JavaVirtualMachines/jdk1.8.0_05.jdk/Contents/Home
```

Pick the version you want to be the default (1.6.0_65-b14-462 for arguments sake) then:
```
export JAVA_HOME=`/usr/libexec/java_home -v 1.6.0_65-b14-462`
```
or you can specify just the major version, if it's unique, like
```
export JAVA_HOME=`/usr/libexec/java_home -v 1.8`
```
Now when you run java -version you will see:
```
java version "1.6.0_65"
Java(TM) SE Runtime Environment (build 1.6.0_65-b14-462-11M4609)
Java HotSpot(TM) 64-Bit Server VM (build 20.65-b04-462, mixed mode)
```
Just add the export `JAVA_HOME…` line to your shell’s init file.
```