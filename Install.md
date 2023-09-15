# Installation Guide

Welcome to the Installation Guide !

## Here we check 3 version of the install
- 1 With Pterodactyl
- 2 With Docker
- 3 Normal install

## Pterodactyl install
### Prerequis
- Pterodactyl server
- Admin acces
- 100% of CPU
- 512Mo of RAM
- 2048Mo or more of storage

### Step 1
Go to you admin panel (`http://<your ptero ip>/admin`)

### Step 2
Go to the nests manager (`http://<your ptero ip>/admin/nests`)

and select 
![image](https://github.com/Zerbaib/CleanDiscordBot/assets/81523999/afd109d1-dc78-4eb8-ba27-89330f03f422)

Choose [this file](https://raw.githubusercontent.com/Zerbaib/CleanDiscordBot/main/build/pterodactyl-egg/CleanBotDiscord-egg.json)

### Step 3
Set Discord nests:

![image](https://github.com/Zerbaib/CleanDiscordBot/assets/81523999/e3e4c299-92fc-41ce-8ea7-cb2bb93c742b)

And click on import

### Step 4
Create a server with this egg:
- Go on `http://<your ptero ip>/admin/servers`
- Click on 
![image](https://github.com/Zerbaib/CleanDiscordBot/assets/81523999/059fc102-1c7f-42e3-907d-0630821e486b)

And put:
- Server name: your bot name
- Server Owner: your profile
- Allocation Management: what you want
- No need db
- CPU: 100%
- RAM: 512Mo
- Storage: 2048Mo
- Enable OOM killer: True
- For the nests configuration set:

![image](https://github.com/Zerbaib/CleanDiscordBot/assets/81523999/2ec11a8b-0d3d-4a92-a8b4-d6f053540751)

- You can now create the server (ps: If the argument is not tell here do not touch it)

the install as now running

### Step 5
Config the bot at the startup

You have many question for the config in the console:

![image](https://github.com/Zerbaib/CleanDiscordBot/assets/81523999/3fde2229-896d-459e-9f65-37fa52247be3)

You just need to put the var.
**IF YOU DON'T WANT USE A CHANNEL ID OR YOUR API SET `132465789` VALUE**

### Step 6
You can now kill the bot and start it and done !

