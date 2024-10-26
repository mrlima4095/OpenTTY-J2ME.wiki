* `about <lib>`: show info about a lib  
* `add [text]`: add the **text** in nano content, if not **text** add a line-break  
* `alias <name>=[command]`: create aliases  
* `basename <path>`: extract and show base-name from **path**  
* `bg <command>`: run **command** in background  
* `break`: stop all running Mod Threads from current session  
* `buff <text>`: set _stdin_ content as **text**  
* `call <phone>`: dial to **phone**  
* `cat <file>`: show content from **file** (_Resource_ or _RMS_)  
* `cd [path]`: charge working directory, if not **path** go to root directory
* `clear`: clear **stdout** (_console_) content
* `cp <file> [copy]`: copy a _RMS_ **file**, if not **copy** value it saves work into **[file]-copy**
* `curl <url>`: make a _HTTP Request_ in **url** and show response in **stdout** 
* `date`: show current date (_phone time settings_)
* `debug`: run debug script
* `dir [f]`: show directories in current path, if **f** show a list with _RMS_ files
* `du <file>`: show size of files
* `echo <text>`: show **text** in **stdout**
* `env [key]`: show all environment keys, if the **key** be found show it value
* `execute [command;]`: run commands in a once time, sepair it with **;**
* `exit`: exit from OpenTTY 
* `export <key>`: clear value of **key**
* `false`: do anything, but fail
* `find <pattern> <file>`: get **pattern** from **file** (_Conf params_)
* `forget`: clear command history
* `fw [ip]`: Search information about IPs (_ipinfo.io_ api)
* `genip`: generates random IP adresses
* `get <file>`: Get content from file (_Resource_ or _RMS_)
* `getty`: get content from **stdout** and send to nano content
* `github`: open MIDlet project in GitHub
* `gc`: run garbage collector (_memory clean_)
* `grep <pattern> <file>`: search **pattern** in **file**
* `hash <file>`: show **file** hash code
* `help`: show help file
* `history`: show command history
* `hostname`: show hostname
* `htop`: show memory usage
* `html`: show nano content as HTML
* `if (expr) [command]`: run a logical test and if expression are true run **command**
* `ifconfig`: show local IP Adress
* `import <lib>`: import **lib**
* `install <file>`: save nano content to _RMS_ **file**
* `json`: show nano content as **json** (_The content need be a conf to convert_)
* `locale`: show current device locale 
* `lock`: lock OpenTTY console
* `log [view|swap|add]`: log manager
* `login`: in old version used to login in a user
* `logcat`: show session logs
* `logout`: end user session and exit from OpenTTY
* `ls`: show resources
* `mount <drive>`: mount file system from a **drive** file
* `nano <file>`: open **file** with nano
* `netstat`: show network status (_true_ or _false_) 
* `open <url>`: request system api to open **url**
* `ph2s`: parse history to script
* `ping <url>`: ping into host
* `pkg <attr>`: get **attribute** from MIDlet
* `pjnc`: parse json to nano content
* `prscan <ip>`: scan for open ports 
* `pwd`: show current path
* `query <host> <data>`: request host sending data and wait for response
* `raw`: show nano content
* `rm`: delete a **file**
* `run [file]`: run a _RMS_ file as script
* `rraw`: clear **stdout** and show nano content
* `server`: start a simple TCP server
* `set <key>=[value]`: set **value** of **key**
* `sh`: OpenTTY Shell
* `stty`: 
* `time`
* `title <text>`
* `touch [file]`
* `trim`
* `true`
* `tty`
* `ttysize`
* `unalias <alias>`
* `uname`
* `unmount`
* `unset <key>`
* `vendor`
* `version`
* `warn <text>`
* `wget <url>`
* `whoami`
* `x11 [title|version|make <file>|reset]`