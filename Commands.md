1. `add (text)`: Add _text_ in nano, if _text_ is missing add a blank line.  
2. `about (app)`: Show info about _app_, like **package name** and **version**.  
3. `alias [name]=(command)`: Create aliases with _name_ to _command_, if no arguments wrote, show alias list.  
4. `basename (path)`: Get file name from the complete _path_.  
5. `bg [command]`: Run _command_ in background (**Another Thread**).  
6. `bind`: Start MIDlet remote shell.  
7. `bruteforce [command]`: Run _command_ while process **bruteforce** is alive.  
8. `builtin [command]`: Run _command_, bypassing aliases.  
9. `build`: Show MIDlet building info.  
10. `case <operator> (expr) [command]`: Use advanced operators (**file**, **root**, **trace**) to evaluate _expression_, if it was successfully, _command_ will be run.  
11. `cat [file]`: Show content of _file_.  
12. `curl [url]`: Make a HTTP request in _url_ and show response in console.  
13. `call [phone]`: Request to Device API to start a call in the _phone number_.  
14. `clear`: Clear console content.  
15. `chmod [node]`: Request Permission of _node_ to Device API.  
16. `cd [path]`: Charge current path.  
17. `cp [origin] (file)`: Copy _origin_, if _file_ is missing the copy will be named as **[origin]-copy**.  
18. `dd [device] (file)`: Write content of _file_ in to Device.  
19. `du [file]`: Show size of _file_.  
20. `dir <**v**/**s**/**f**>`: Show files, **v** to write in console, **s** to open Device File explorer and **f** to MIDlet files.  
21. `date`: Show current date.  
22. `debug`: Run debug script.  
23. `env (key)`: Show envirronment keys.  
24. `echo (text)`: Show _text_ in console, if _text_ is missing add a blank line.  
25. `exit`: Close MIDlet.  
26. `export [key]`: Clear content of _key_.  
27. `execute [command]`: Run many commands in once time, separe their with char **;**.  
27. `exec [command]`: Run many commands in once time, separe their with char **&**.  
28. `false`: Do anything, but fail.  
29. `forget`: Clear session history.  
30. `fdisk`: List Device roots.  
31. `find [file] [key]`: Get _key_ from a conf _file_.
32. `for <key> (file) [command]`: Recursive run. Execute command with _key_ begin the current line.  
33. `fw (ip)`: Show info about _IP Adress_.  
34. `gc`: Run Garbage Collector.  
35. `get [file]`: Get content of a file and send it to nano.  
36. `grep [file] (text)`: Check if _file_ has the (text) in your content.  
37. `genip`: Generate random IP Adress.  
38. `getty`: Send content of console and send it to nano.  
39. `gaddr [host]`: Get IP Adress of a _host_ or **domain**.  
40. `github`: Open MIDlet GitHub repository.  
41. `hostname`: Show host name.  
42. `hostid`: Show host ID.  
43. `htop`: Open Memory Manager.  
44. `help`: Show help.  
45. `hash (file)`: Get hash code of _file_.  
46. `html`: Show nano content as HTML.  
47. `history`: Show session history.  
48. `import (app)`: start application.    
49. `install [file]`: save nano content in _file_.  
50. `ifconfig`: Show local IP Adress.  
51. `if (expr) [command]`: evaluate simple expressions (**==**, **!=**, **startswith**, **endswith**) and if it successfully run command.  
52. `java [operator] (file)`: MIDlet Java ME instance.  
53. `json`: Parse nano content, if it be a conf file, to json format and show in console.  
54. `kill [pid]`: Stop a process with their **PID**.  
55. `ls`: Show assets (default files in jar).  
56. `log [operator]`: Log Manager (**add** to add logs, **clear** to clear logs, **view** to read logs and **swap** to save logs in a file).  
57. `logcat`: Show logs in console.  
58. `login`: Command disabled since **1.8.3**, login when MIDlet run in the first time.  
59. `logname`: Show your username.  
60. `logout`: Close MIDlet and request a new user name in next run.  
61. `locale`: Show Device locale.  
62. `lock`: Block MIDlet session, insert the username to return to MIDlet.
63. `mail`: Show message from MIDlet developers.  
64. `mount [file]`: Mount a virtual filesystem from _file_.
65. `netstat`: Check if Device has network acess.  
66. `nano (file)`: Open nano.  
67. `nc [ip:port]`: Connect to a remote host (**UDP** not supported).  
68. `open [url]`: request Device API to open _url_.  
69. `pkg [package]`: Get app and Device properties.  
70. `ps`: Show process list.  
71. `pwd`: Show current path.  
72. `proxy [url]`: HTTPS proxy for old devices.  
73. `prscan [ip]`: Scan open ports for _IP Adress_.  
74. `ph2s`: Save session history in a script file.  
75. `pjnc`: Like command `json`, but it replace content.  
76. `ping [url]`: Test time to connect in _url_ 
77. `query [ip:port] (data)`: Send data to _host_ and the server response will be saved in file named in key **$QUERY**.  
78. `run (file)`: Run scripts, if _file_ is missing run nano content.  
79. `report`: Send a mail to developers relating bugs.   
80. `reset`: Create a PushRegistry alarm, Close MIDlet and open it again. Only in supported Devices.  
81. `raw`: Show nano content in console.   
82. `rraw`: Clear console and show nano content. `execute clear; raw;`.  
83. `rm [file]`: Delete _file_. 
84. `server`: Start a server.  
85. `sleep [int: time]`: Stop current **Thread** by _time_.  
86. `seed [int: level]`: Generate random number from 0 to range _level_.  
87. `set [key]=(value)`: Set value of _key_.
89. `start [service]`: Start _service_. 
90. `stop [service]`: Force _service_ stop. 
91. `sed [operator]`: String Editor. 
92. `sh`: Start shell.  
93. `true`: Do anything, successfully.  
94. `tick (text)`: Set current screen **Ticker**, if _text_ is missing clear current.   
95. `tty`: Show virtual path to _TTY_.
96. `ttysize`: Show length of _TTY_.  
97. `title (text)`: Set main title. if _text_ is missing set title as default `OpenTTY $VERSION`.  
98. `touch (file)`: Create a file, or clear it content.  
99. `todo`: Personal Task Manager.  
100. `trace [pid | check] (process)`: Process checker.  
101. `top [free | used | total]`: Show memory status in console.  
102. `unalias [alias]`: Remove aliases.   
103. `uname`: Show Device properties.  
104. `unset [key]`: Remove _key_.  
105. `vnt [file]`: Parse text of _file_ to VNT format.   
106. `vendor`: Show MIDlet vendor name.  
107. `version`: Show MIDlet version.  
108. `warn [text]`: Show an alert with _text_.   
109. `wget [url]`: Make a HTTP request in _url_ and save response in nano.  
110. `xterm`: Command that return to console. Can be charged with aliases.   
112. `x11`: X Server Interface 