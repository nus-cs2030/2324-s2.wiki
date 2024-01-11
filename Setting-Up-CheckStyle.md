# Setting up Vim and Checkstyle

After setting up your Unix environment, open up your environment by keying in ``msys`` into the command line, followed by ``explorer.exe .`` in the following window. (Note the '.')
```
msys
```


Type ``explorer.exe .`` in the msys window. (Note the '.')

In msys window:
```
explorer.exe .
```

This should open up the relevant folder. 

### Vim Settings

Get the relevant .vimrc file here: https://github.com/nus-cs2030/2324-s1/blob/main/.vimrc

![image](https://github.com/nus-cs2030/2324-s1/assets/48056361/8fd098ac-8a80-4356-bb1e-21d1f1f1fe82)

Paste the .vimrc file into the folder. 

**NOTE:** After downloading the file, make sure there is NO .txt extension. (Enable 'file name extensions' on your file explorer to make sure).

![image](https://github.com/nus-cs2030/2324-s1/assets/48056361/07285e42-d94f-4751-bca1-a818c7cbf913)

RENAME IT to .vimrc without the .txt.

![image](https://github.com/nus-cs2030/2324-s1/assets/48056361/c96025e9-b1be-42e7-a1db-7897e584b4c8)



### Checkstyle

Download the [checkstyle-10.3.3-all.jar](https://github.com/nus-cs2030/2324-s1/blob/main/checkstyle-10.3.3-all.jar) and the [cs2030_checks.xml](https://github.com/nus-cs2030/2324-s1/blob/main/cs2030_checks.xml) file to the same folder as before.

### Making sure you did it right:

Your folder should look something like the following (give or take a few files).
![image](https://github.com/nus-cs2030/2324-s1/assets/48056361/8ef46ea7-0684-407f-a214-3b2946fb2c85)


# Shortcut to run Checkstyle

To run checkstyle normally, you do:

```java -jar checkstyle-10.3.3-all.jar -c cs2030_checks.xml YourFilenameHere.java```

But we can make it simpler to run.

**DISCLAIMER:** Shortcuts are just a convenience. You may risk corrupting the startup scripts. Back up often!

### 1. Setting up your profile

Type the following:

```
echo $SHELL
```

The following outputs correspond to the file you should create:
* /bin/sh -> .profile
* /bin/bash -> .bash_profile
* /bin/zsh -> .zprofile

Create your (.profile/.bash_profile/.zprofile) file if it doesn't already exist. You can do this by creating a new text file and renaming it accordingly. 
**Make sure to remove the .txt extension. (Enable 'file name extensions' on your file explorer to make sure).**

![image](https://github.com/nus-cs2030/2324-s1/assets/48056361/440ba17a-8e9c-4f65-8250-48ed28d525ca)


### 2. To make checkstyle alias on specific java file only
Add alias to anywhere in the file and save it
```
alias checkstyle="java -jar checkstyle-10.3.3-all.jar -c cs2030_checks.xml"
```

### 3. To run the file in msys:
```
checkstyle (your filename or *.java)
```

e.g.

```
checkstyle HelloWorld.java
```

If you get `Command 'checkstyle' not found, ...`, try restarting your session.