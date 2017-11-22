CCleaner-Updater is an application that can run silently in the background and will check the CCleaner website for an update.

If an update is found it will be downloaded and silently installed. If you have User Access Control enabled in Windows, UAC may still prompt you before the installation starts.

Given the [CCleaner malware](https://www.pcworld.com/article/3225407/security/ccleaner-downloads-infected-malware.html) that was discovered a few months ago, I don't feel comfortable using CCleaner but am making the source available to all

Installation instructions:

Open the project in Visual Studio
Install these NuGet packages if they are not installed: jint,NSoup,System.Threading.Tasks
Compile and run

The project also includes an installer project if you want to develop an installer for this application although it isn't needed because it can run as a standalone application. If you do want to use it as a standalone application, make sure the necessary dll files (NSoup.dll and jint.dll) are in the same folder as the executable.

