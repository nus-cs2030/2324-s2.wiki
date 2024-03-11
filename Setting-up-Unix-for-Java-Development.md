# Setting Up Unix for Java Development

Depending on whether you are using a Windows or Mac machine, choose ONE of the following set-ups:

- [Setup for Windows (through Scoop & mSys)](#setup-for-windows-through-scoop--msys)
- [Setup for Windows (through Windows Subsystem for Linux)](#Setup-for-Windows-through-Windows-Subsystem-for-Linux)
- [Setup for Mac](#setup-for-mac)

Then test your setup with `jshell`:

- [Test Setup Using JShell](#test-setup-using-jshell)

## Setup for Windows (through Scoop & mSys)

### Step 1: Search Powershell

- Hit <kbd>⊞ Win</kbd> to open the Start menu, type `PowerShell` and press Enter.

### Step 2: Install the Scoop package manager for Windows

[Scoop](https://scoop.sh/) is a command-line software manager for Windows.

Run the following commands in the PowerShell window one at a time:

```PowerShell
Set-ExecutionPolicy RemoteSigned -Scope CurrentUser
```

```PowerShell
irm get.scoop.sh | iex
```

To ensure that each command is entered correctly, you may

- copy the command above by selecting it and then hitting <kbd>Ctrl</kbd> + <kbd>C</kbd>  
- go to the PowerShell window and paste the command above by hitting <kbd>Ctrl</kbd> + <kbd>V</kbd> . Press enter to run the command.

### Step 3: Install the msys Unix environment

Run the following command in the PowerShell window: 

```PowerShell
scoop install git
scoop install msys
```

If msys fails to complete its installation, you may instead try

```PowerShell
scoop install main/msys
```

### Step 4: Install openjdk17

Run the following commands in the PowerShell window one at a time:

```PowerShell
scoop bucket add java
scoop install openjdk17
```

After all installation is completed, hit <kbd>⊞ Win</kbd> to open the Start menu, type `msys` and press enter.

Alternatively, you may navigate to the folder
`C\Users\your_userid\scoop\apps\msys\current` and click on
`msys.bat`.

If you are still not able to successfully execute `msys.bat`, it
would most likely be due to your current userid containing spaces.
You will need to create another userid with no spaces as an "alias" 
to the current one.  In the search bar, type `cmd`, right click
the `Command Prompt` app and select `Run as administrator`.

Within the Command Prompt window, type and execute the following commands one after another.

```
c:
cd c:\Users
mklink /j myalias "User Id With Space"
```

You may replace `myalias` with any name that does not contain spaces.
This will become the userid you use to navigate to `msys.bat`.

Once inside the msys window, enter the following command.

```
echo "PATH=/c/Users/your_userid/scoop/apps/openjdk17/current/bin/:\$PATH" >> ~/.profile

source ~/.profile
```

The above is to ensure that msys points to the correct jdk.
YOU NEED ONLY DO THIS ONCE.

To open a File Explorer Window that points to the current directory, enter the following command in msys:

```
explorer.exe .
```

Note the trailing dot at the end.
This will be useful when you select your program for submission to
[CodeCrunch](https://codecrunch.comp.nus.edu.sg) later.

## Alternative Setup for Windows (through Windows Subsystem for Linux)

If you encounter problems with installing through Scoop and mSys, you may try to set-up a Unix environment through the Windows Subsystem for Linux (WSL) application.

### Step 1: Installing WSL

Open any command-line interface (e.g. `cmd` or `PowerShell`) and enter this following command:

```
wsl --install
```

Alternatively, you can download WSL from the Microsoft Store [here](https://www.microsoft.com/store/productId/9P9TQF7MRM4R?ocid=pdpshare)

![image](https://github.com/nus-cs2030/2324-s2/assets/140680858/75ddf519-d3b9-4e65-b0e7-fb483ba03d06)

After WSL has been installed, you will be prompted for a new UNIX username. It is OK if you do not key anything in.

![image](https://github.com/nus-cs2030/2324-s2/assets/140680858/3edb8411-8f11-44f4-990c-5a043f0b85fa)

### Step 2: Installing OpenJDK

After set-up is complete, type in this following command:

```
sudo apt install openjdk-17-jdk-headless
```

![image](https://github.com/nus-cs2030/2324-s2/assets/140680858/80cf5a7b-72fc-4667-9701-b878643d5c7f)

Once prompted, type `Y` and it will start installing.

### Step 3: Configuring the default editor on OpenJDK

As the default editor is not installed within WSL, you will encounter problems if you execute `/edit` without changing the default editor.

1: Execute `jshell`.

![image](https://github.com/nus-cs2030/2324-s2/assets/140680858/d78d5828-8fe2-4e1b-8c90-e18613e65817)

2: Enter this command: `\set editor -retain vim`, you can replace vim with any other pre-installed Unix text editors (like emacs)

![image](https://github.com/nus-cs2030/2324-s2/assets/140680858/beb2edb5-c05a-4f32-ae78-552360c4854e)

## Setup for Mac

Since the macOS is a Unix-based operating system, there is no setup required.

To access the Unix command line interface, hit <kbd>F4</kbd> to access LaunchPad, and type `Terminal` followed by  <kbd>enter</kbd> .

### Step 1: Install Command Line Development Tool

Run the following command within Terminal to install a set of command-line tools used for software development in macOS.

```Bash
xcode-select --install
```

### Step 2: Install Homebrew

[Homebrew](https://brew.sh/) is a command-line software manager for macOS.

If you have not installed Homebrew before, paste the following into your shell to install it.

```Bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
```

### Step 3: Install openjdk17

Run the following command in Terminal:

```
brew install openjdk@17
```

If the above does not work, then most likely you have a newer Mac
machine.  In this case, run the following commands instead:

```
/opt/homebrew/bin/brew shellenv
brew install openjdk@17
```

To open a Finder Window that points to the current directory, enter the following command in Terminal:


```
open .
```

Note the trailing dot at the end.
This will be useful when you select your program for submission to
[CodeCrunch](https://codecrunch.comp.nus.edu.sg) later.

## Test Setup Using JShell

In your Unix environment (`msys` or WSL2) for Windows, or `Terminal` for MacOS, type `jshell`
at the Unix prompt (denoted as `$` below):

```
$ jshell
|  Welcome to JShell -- Version 17.0.2
|  For an introduction type: /help intro

jshell>
```
Enter `1 + 1` at the `jshell>` prompt.  It should return `2`.

```
$ jshell
|  Welcome to JShell -- Version 17.0.2
|  For an introduction type: /help intro

jshell> 1 + 1
$1 ==> 2

jshell>
```

Now type `/exit` to quit `jshell`:

```
$ jshell
|  Welcome to JShell -- Version 17.0.2
|  For an introduction type: /help intro

jshell> 1 + 1
$1 ==> 2

jshell> /exit
|  Goodbye

```

Here's a tip: if you are interested in the list of JShell commands, you can type `/help` at the `jshell>` prompt.
