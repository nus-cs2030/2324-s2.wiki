<h1>Summary of commands that we find useful for Practical</h1>
<br/>
<br/>

<h2>**CLI commands**</h2>

1. cd

- Navigate to a specific folder - cd "[folder_name]" -> in this case, if your folder name has a space, enclose your folder name in a string so that the space is bypassed.
e.g. cd "Folder A"

- Navigate out of a folder - cd ..

2. javac *.java
- javac *.java is a fast an easy way to compile all your java files, so that you can check for any compilation errors!
In this case, javac compiles the java files while *.java is a way of telling your compiler "all files in this folder that has java extension".

3. upwards and downwards arrow keys
- helps u to navigate through your command history, which will make 4. quite useful in practical

4. jshell [list of files in bottom up dependency]
- This is very useful in practical if you are doing level by level.
- e.g. jshell ShareARide.java TakeACab.java JustRide.java Request.java ........

5. vim [java files] -p
- e.g. vim X.java Y.java Z.java -p -> this will open up X.java, Y.java and Z.java concurrently. Switch tabs using gt in normal mode

6. right click on the mouse
- right click on the mouse can be used to copy and paste commands in the Command Line Interface, which would help when you want to test your code.

<br/>
<br/>
<br/>

<h2>**VIM commands**</h2>

- I -> insert mode (edit file mode)
- esc -> normal mode (where u write commands to save your file etc)
- v -> visual mode (this is useful for copy pasting.)

- Copy pasting
1. Press v to enter visual mode
2. Use arrow keys to highlight the parts you want to copy
3. Press esc to enter normal mode
4. Press y to yank
5. Go to the place u want to paste the text
6. Press p to paste

- Undo - In normal mode, enter :u
- Redo - Press Control + r
- Save and exit - In normal mode, enter :wq
- Exit without saving - In normal mode, enter :q
