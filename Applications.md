OpenTTY API since 1.9 big update bring the Application creation support, you will learn more about this API below.

## Programming envirroment

You not need to write codes directly at OpenTTY Editor **nano**, I have created the _OpenTTY Server_ that can be used to send files across the platforms. The structure of OpenTTY Applications is writed in a properties-like file.

```
[ Config ]

name=Application Name
version=1.0.0
description=Your app description

api.version=1.11 [OpenTTY release that your app was created]
api.error=execute echo Invalid version; [If the user try execute this in a other version this command will be run]

process.name=myapp [Process name - optional]
process.type=server/ bind [server type - optional, if you want start a server for app]
process.port=31522 [server port - optional, if you want start a server it will be the port]
process.host=index.hmtl [if it will be a HTTP server you can set the HTML page file]
process.db=sh [if it will be a bind server restrict it to a specific shell like x11]

include=myotherapp1,forge [import other apps dependecies]

config=execute echo Hello, World!; [what will be executed at app start]
command=mycommand1,mycommand2 [write your commands]

mycommand1=execute echo this is command 1; [set the command for aliases]
mycommand2 [...]

shell.name=
shell.args=

[ COMMAND ]

item.label=
item.cmd=

[ DISPLAY ]

screen.title=
screen.content=
screen.back.label=
screen.back=
screen.button=
screen.button.cmd=

canvas.title=
canvas.content=
canvas.content.link=
canvas.button=
canvas.button.cmd=
canvas.back.label=
canvas.back=
canvas.mouse=
canvas.background=

quest.title=
quest.label=
quest.key=
quest.cmd=
quest.back=

list.title=
list.content=
list.back.label=
list.back=
list.button=
``` 
 