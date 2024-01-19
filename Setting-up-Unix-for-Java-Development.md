# Setting Up Unix for Java Development

Depending on whether you are using a Windows or Mac machine, choose ONE of the following set-ups:

- [Setup for Windows](#setup-for-windows)
- [Setup for Mac](#setup-for-mac)

Then test your setup with `jshell`:

- [Test Setup Using JShell](#test-setup-using-jshell)

## Setup for Windows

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

In `msys` for Windows, or `Terminal` for MacOS, type `jshell`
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
