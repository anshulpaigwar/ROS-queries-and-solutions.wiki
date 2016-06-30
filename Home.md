Welcome to the ROS-queries-and-solutions wiki!

## Configuring ubuntu for a better user experience:

### Here are few things you should follow while installing ubuntu: 

1. If you are a newbie and installing ubuntu for first time you should do some study before start with watch few videos example:[video_1](https://www.youtube.com/watch?v=hOz66FC0pWU) [video_2](https://www.youtube.com/watch?v=mOtMOws7GJg) [video_3](https://www.youtube.com/watch?v=K6CXT7spLxg).
2. While creating partition during ubuntu installation process important things are to keep swap_area twice the size as your ram and I would also recommend you to manually allocate space for root(/) and home directories (/home). 20 Gb is enough for root (place where ubuntu is installed and all your libraries reside here ) but you should allocate more space to home (place where all your media files exist).
3. If you are new to Linux file system I'll recommend you should read these:[link-1](http://askubuntu.com/questions/138547/how-to-understand-the-ubuntu-file-system-layout) [link-2](https://www.quora.com/What-is-the-purpose-of-each-folder-in-the-root-of-an-Ubuntu-installation).
4. If you are new to ubuntu command line I'll recommend you to go through [this](https://help.ubuntu.com/community/UsingTheTerminal) tutorial.

### Following things are my personal recommendations are optional but these things would surely make your life easy: 
#### Extremely handy tool:: Incremental history searching:

In terminal enter:
````
gedit  ~/.inputrc
````
Then copy paste and save:

````
"\e[A": history-search-backward
"\e[B": history-search-forward
"\e[C": forward-char
"\e[D": backward-char
````
From now on, and many agree this is the most useful terminal tool, it saves you a lot of writing/memorizing...

All you need to do to find a previous command is to enter say the first two or three letters and upward arrow will take you there quickly:

Say I want:

````
for f in *.mid ; do timidity "$f"; done
````
All I need to do is enter:
````
fo
````
And hit upward arrow command will soon appear.
***
#### Extremely handy tool:: scroll click to paste:
Whenever you select any text in ubuntu it automatically gets stored in your clipboard (separate one from Ctrl+c) and it stays there till you select another text. You can use scroll click to paste it wherever you want and as many time you want.

Just select any command(text) from your browser, open terminal and press scroll-click in terminal...Voila! you pasted in terminal. It is useful while installing software and you have to copy and paste lots of commands. **So always use mouse with ubuntu.**

For more info check this [link](http://askubuntu.com/questions/167570/how-does-middle-click-paste-work)

#### Useful Softwares to install:
Go to software center and install following:
 * Chromium browser (definitely the best browser)
 * Synaptic Package manager (very useful to check broken packages and repair them)
 * VLC player (yeah supports all kind of video and music file)
 * Record my desktop (very handy tool to record screen results of your project)
 * Geany (very lightweight and easy to use ide for all your codes). Also install Geany plugins to increase its functionalities(debugger, Version control, Markdown editor, ADD-ONs). Then install Geany themes to change the editor colour to black(reduces strain on eyes).
 * UGet (IDM for ubuntu)
 * Foxit_reader for pdfs. If you read lot of research paper Foxit supports annotations and text highlighting. (similar to adobe reader) Foxit reader is not available on software center but you can get it from its official website.

***
## Remove directory contents:
To remove the folder with all its contents(including all interior folders):

`rm -rf /path/to/directory`

To remove all the contents of the folder(including all interior folders) but not the folder itself:

`rm -rf /path/to/directory/*`

To remove all the "files" from inside a folder(not removing interior folders):

`rm -f /path/to/directory/*`

rm - stands for "remove"

-f - stands for "force" which is helpful when you don't want to be asked/prompted if you want to remove an archive, for example.

-r - stands for "recursive" which means that you want to go recursively down every folder and remove everything.
***
##Copy all content from one directory to another:
You can copy the content of a folder /source to another existing folder /dest with the command

`cp -a /source/. /dest/`
***

## Installations in ubuntu:
This is something very important that most of the people don't understand and just blindly copy paste the commands from websites to install Softwares and libraries in ubuntu.
The easy installation process and linking of libraries actually makes ubuntu superior than Windows and hence is preferred choice of developers.

### APT:
APT (the Advanced Packaging Tool) is an evolution of the Debian .deb software packaging system. It is a rapid, practical, and efficient way to install packages on your system. Dependencies are managed automatically, configuration files are maintained, and upgrades and downgrades are handled carefully to ensure system stability.

Basically, it's the official command line tool provided and managed by team Ubuntu to help you install Softwares.
**So what Softwares can I install through APT??**
The of Softwares you can install using APT are limited. The list of Softwares/libraries are managed by team Ubuntu are chosen after rigorous testing that they won't affect your system stability. You can find the list by using following command:
````
$ apt-cache pkgnames
```` 
The list is stored in apt cache offline and you can search them. But you need internet connection to install them.
`$ sudo apt-get update` updates the apt cache list and version of Softwares you can install.
`$ sudo apt-get install pkgnames` command downlods packages form ubuntu servers and install them.
`$ sudo apt-get upgrade` command actually compares the version of all the packages that are installed in your system with the version in apt cache and upgrades them if they are lower version. 
