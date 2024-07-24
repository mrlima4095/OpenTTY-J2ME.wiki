# Welcome to Nano

OpenTTY Nano Editor is default OpenTTY Text editor, here you can write and edit notes, html pages (wap), shell script and others.

It can be acesssed by command `nano` or button at OpenTTY Side menu

![1000192807](https://github.com/user-attachments/assets/c8ee3bc3-4877-4ae9-b5f3-8ac214fd3697)

![1000192803](https://github.com/user-attachments/assets/9019116e-76d9-47e2-afd9-e78a3708fc10)

# HTML Viewer

Try type anything! If you press button [ back ] at rigth side it will return to OpenTTY console, in next time that you enter in nano (**At same session**) the text will continue there and you can continue to edit.

![1000192808](https://github.com/user-attachments/assets/eab39c46-d4a9-48d0-bf16-c61dccb7b626)
![1000192809](https://github.com/user-attachments/assets/b162fe36-45ac-4645-8631-9746d07efcb0)
![1000192810](https://github.com/user-attachments/assets/fbd2fe78-5a3c-4ec2-b920-6163ae4a02a1)

## Downloading HTML from websites

You can use command `wget` to download the websites HTML and it will be sended to Nano Editor. Note that it will replace what have been writed previously. [Click here to see wget documentation](https://github.com/mrlima4095/OpenTTY-J2ME/wiki/OpenTTY-Network-Tools#wget---saving-html-to-edit)

# Nano Commands

## Clearing the Editor

You can clear what you write at Nano Editor field with command `rnano` or pressing [ clear ] button at Nano Menu at left side.

![1000192811](https://github.com/user-attachments/assets/87248af8-2e24-464b-a767-feb8f53b9250)

## Running wroted scripts

Thinking that you write a **shell script** at editor field, you can run it returning to OpenTTY console and executing command `run`

## Getting console output 

If you want load the console output to editor, you can use command `getty` that all will be saved at Nano. You can edit it and show at console with command `raw` that send the text, or command `rraw` that clear console and set the text as console output (like the HTML Viewer).

## Getting text from an asset

If you want edit a text from an asset file at **classpath** you can use command `get <file>` and it will be saved to Nano. 
