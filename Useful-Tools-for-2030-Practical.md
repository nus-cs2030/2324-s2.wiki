<h1>Summary of commands that we find useful for Practical</h1>
<h2>CLI commands</h2>

<h3>1. cd</h3>

<ul>
<li> Navigate to a specific folder - cd "[folder_name]" -> in this case, if your folder name has a space, enclose your folder name in a string so that the space is bypassed. <br/> e.g. cd "Folder A" </li>
<li> Navigate out of a folder - cd .. </li>
</ul>

<h3>2. javac *.java</h3>
<ul>
<li> javac *.java is a fast an easy way to compile all your java files in the folder, so that you can check for any compilation errors with ease! </li>
<li> In this case, javac compiles the java files while *.java is a way of telling your compiler "all files in this folder that has java extension". </li>
</ul>

<h3>3. upwards and downwards arrow keys</h3>
<ul>
<li>helps u to navigate through your command history</li>
<li>usage of the upwards and downwards arrow keys also work in jshell to navigate through your command history!</li>
</ul>

<h3>4. jshell [list of files in bottom up dependency]</h3>
<ul>
<li>e.g. jshell ShareARide.java TakeACab.java JustRide.java Request.java </li>
<li>In the example above, the command in CLI opens ShareARide, TakeACab, JustRide and Request in jshell, so you do not have to /open each of them one by one</li>
<li>When doing level by level in practical, use this with the upwards arrow keys (use upwards arrow keys to go to your last used jshell command in CLI and then add the new files you have created accordingly before pressing enter to run) </li>
</ul>

<h3> 5. vim [java files] -p </h3>
<ul>
<li> e.g. vim X.java Y.java Z.java -p </li>
<li> this will open up X.java, Y.java and Z.java concurrently. </li>
<li> Switch tabs using gt in vim's normal mode </li>
</ul>

<h3> 6. right click on the mouse </h3>
<ul>
<li> right click on the mouse can be used to copy and paste commands in the CLI, which would help when you want to test your code. </li>
</ul>

<br/>
<br/>
<br/>

<h2>VIM commands</h2>

<ul> Below are some of the useful commands in Vim, but is by no means an exhaustive list. To learn more, you may refer to this [cheatsheet](https://vim.rtorr.com/) or try this guided [tutorial](https://openvim.com/). All the best in your Vim learning journey! </ul>

<h3> Useful Modes </h3>
<ul>
<li> esc -> normal mode (where u write commands to save your file etc) </li>
<li> I (from normal mode) -> insert mode (edit file mode) </li>
<li> v (from normal mode) -> visual mode (this is useful for copy pasting.) </li>
</ul>

<h3> Useful VIM tools </h3>
<h4> Copy pasting within vim </h4>
<ol>
<li> Press v to enter visual mode </li>
<li> Use arrow keys to highlight the parts you want to copy </li>
<li> Press y to yank </li>
<li> Press esc to enter normal mode </li>
<li> Go to the place u want to paste the text </li>
<li> Press p to paste </li>
</ol>

<h4> Undo </h4>
<ol> <li> In normal mode, enter :u </li> </ol>

<h4> Redo </h4>
<ol> <li> Press Control + r </li> </ol>

<h4> Save and exit </h4>
<ol> <li> In normal mode, enter :wq </li> </ol>

<h4> Exit without saving </h4>
<ol> <li> In normal mode, enter :q or :q! </li> </ol>

<h4> Moving forward fast (word by word) </h4>
<ol> <li> In normal mode, enter e {x} times to move forward by x number of words </li> </ol>

<h4> Moving backwards fast (word by word) </h4>
<ol> <li> In normal mode, enter b {x} times to move backwards by x number of words </li> </ol>

<h3> Window Management and Productivity Commands </h3>

<h4> Tabs in vim </h4>

<ul>
<li> Use :tabnew `filename` </li>
<li> If `filename` is a file that already exists, Vim will open it in the new tab, otherwise it will create a new file with that filename </li>
<li> gt or :tabn[ext] - move to the next tab </li>
<li> gT or :tabp[revious] - move to the previous tab </li>
<li> :tabc[lose] - close the current tab and all its windows </li>
<li> :tabo[nly] - close all tabs except for the current one </li>
<li> :tabdo command - run the command on all tabs (e.g. :tabdo q - closes all opened tabs) </li>
</ul>

<h4> Split Windows

<ul>
<li> :sp[lit] file - open a file in a new buffer and split window </li>
<li> :vs[plit] file - open a file in a new buffer and vertically split window </li>
<li> :vert[ical] ba[ll] - edit all buffers as vertical windows </li>
</ul>

<h4> Other commands

<ul>
<li> :ter[minal] - open a terminal window
</ul>