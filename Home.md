Welcome to the NinjaSamples wiki!

This is a repo of NinjaTrader examples:
* Performance Sample (in work)
* Shared Code Sample (in work)

These examples are created in subfolders in C:\Users\..YourUserName..\Documents\NinjaTrader 8\bin\Custom, ass follows:
```
Custom
└─── Addons
│    └─── ExampleAddons
└─── Indicators
     └─── Examples
```

To get pull this code and use it you have two options:

Option 1: Download and manually install sample code
* Select the "Code" button and select download zip
* Unzip the downloaded file
* Place the "ExampleAddons" and "Examples" directories in the locations shown above.

Option 2: Pull a local repo directly into the proper locations under Ninja....\Custom folder structure
* Somewhere outside of the NinjaTrader .... Custom path create a folder for your local repo.  
** for example:  C:\Users\..YourUserName..\Documents\ExamplesRepo
* Create an "Examples" folder in C:\Users\..YourUserName..\Documents\NinjaTrader 8\bin\Custom\Indicators
* Create an "ExampleAddons" folder in C:\Users\..YourUserName..\Documents\NinjaTrader 8\bin\Custom\Addons
* Open a Terminal window running as Admin
** in windows search type "cmd" and then select "run as administrator"
* change directories into the ExampleRepo directory
```
cd "C:\Users\..YourUserName..\Documents\"
```
* run the following commands to create hard links in the ExampleRepo folder to the folders in your NinjaTrader Custom area.
```
mklink /J ExampleAddons C:\Users\..YourUserName..\Documents\NinjaTrader 8\bin\Custom\Addons\ExampleAddons
mklink /J Examples C:\Users\..YourUserName..\Documents\NinjaTrader 8\bin\Custom\Indicators\Examples
```
* **Remember to replace ...YourUserName with your Username in your windows directory tree**