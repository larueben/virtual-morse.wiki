## How to build Virtual Morse from source code if needed
* Open Microsoft Visual Studio (2022)
* Select "Clone a Repository"
  * Under repository location, enter path for Virtual Morse Github repository, https://github.com/larueben/virtual-morse
  * Hit Clone
  * This will create the following folder structure: C:\Users\user\Source\Repos\virtual-morse
* Change the dropdown menu from "Debug" to "Release".
*Go to the Build menu, then select Build VirtualMorse (Ctrl+B).
  * This adds a folder called "Release" here: C:\Users\user\Source\Repos\virtual-morse\src\VirtualMorse\bin\Release
  * The contents of this release folder are all you need to run the application except for the .env file.
* Copy the .env.sample file from C:\Users\user\Source\Repos\virtual-morse and paste it into the Release folder.
