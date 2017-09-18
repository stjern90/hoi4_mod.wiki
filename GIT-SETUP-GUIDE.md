stj3rn: 1) get "GIT for windows" and "GIT turtoise"
stj3rn: 2) register on Github.com
stj3rn: 3) get notepad++ or similar
Cyrus Jackson: installing git now
Cyrus Jackson: so you're working on GIT Tortoise?
stj3rn: yea
stj3rn: we use GIT turtoise
stj3rn: tell me your github name when you are done
stj3rn: and go to mydocuments/paradox interactive/hoi IV/
stj3rn: and take the _Backup folder thats highest in the list
Cyrus Jackson: cyrusjackson is my github name
stj3rn: do you have a _BAckup folder?
Cyrus Jackson: I have some old one
Cyrus Jackson: I can start the game and crash it with the save to create
Cyrus Jackson: a new one
stj3rn: 4) right click anywhere -> TurtoiseGIT->Settings->red icon "Git"- in the menu to the left -> enter email and name fields <<<<<<< IMPORTANT, DOES NOT NEED TO BE CORRECT EMAIL!!!!
stj3rn: It can be any _Backup file
stj3rn: 5) go to https://github.com/stjern90/hoi4_mod, click green button "clone or download", copy link
stj3rn: 6) go to the chosen _backup folder -> right click -> Git Turtoise -> Git clone -> pase address in "URL" field -> OK
stj3rn: the emil and name does not have to be correct
Cyrus Jackson: mod is on the way :p
stj3rn: great!
stj3rn: 7) after download, go back to mydocuments/paradox interactive/hoi IV/ -> mod/ -> copy any of the .mod files, rename it to whatever. -> replace text with this:
stj3rn: name="Total War - Black ICE Submod"
path="_Backup_(2016-12-22_12-58-26)/mod/bicemodded/"
dependencies={
"Blackice HOI IV"
"Blackice HOI IV gfx-addon"
}
tags={
"Balance"
"Gameplay"
}
picture="BICE_TW.jpg"
remote_file_id="806209426"
supported_version="1.4.1"
stj3rn: .
stj3rn: .
stj3rn: .
stj3rn: Adjust the path so that it points to your "bicemodded" folder, it should be : path="_Backup_(xxxxxxxxx)/hoi4_mod/bicemodded/" I think
stj3rn: you need to inptut the stuff where the "xxxxxx" is
stj3rn: 8) chnage the line: name="Total War - Black ICE Submod" to another name, "...submod local" maybe. Launch game -> see if you now have "Total War - Black ICE Submod local" in you modlauncher list
Cyrus Jackson: almost done
Cyrus Jackson: yep it's here
Cyrus Jackson: submod local
stj3rn: good
Cyrus Jackson: kind of used to Paradox mod handling thanks to Stellaris modding
stj3rn: so now you launch the mod thats in "bicemodded" folder
stj3rn: great
stj3rn: after you restart PC the git folders will have color icons, you probably dont have that yet
stj3rn: so now go to hoi4_mod or whatever the main folder is called
Cyrus Jackson: yeah
stj3rn: right click -> switch/checkout -> click 3 dots -> remotes -> hoi_1_40 -> okay
stj3rn: thats the latest branch so we need to switch to that
stj3rn: right click -> Git Turtoise ->.... ****** I forgot that step
Cyrus Jackson: ah there lol
Cyrus Jackson: I was searching in my original right click menu and wondering if I did something wrong
Cyrus Jackson: done
Cyrus Jackson: Success
stj3rn: now you should be able to do right click -> git turtoise -> show log
stj3rn: if you do it on Black ICE folder you will see all their versions, like 2.3 and 2.2
stj3rn: if you do it on bicemodded you will see all our commits
stj3rn: you can always right click anywhere in such a log and to "comapre with working tree", or just lcick in the list to get a new list with file schanged in that commit
Cyrus Jackson: yep I see it
stj3rn: just teaching you basics now
stj3rn: great, so now go to any folder in bicemodded
Cyrus Jackson: okay
Cyrus Jackson: in interface
stj3rn: and just add a space or something in a file. just soemthing that doesnt do anything
Cyrus Jackson: done
stj3rn: now right click on bicemodded -> g turtoise -> Diff
stj3rn: you should be able to see the line you changed and saved
stj3rn: I forgot to tell you to save btw
stj3rn: do you see your pending change?
Cyrus Jackson: yep
stj3rn: okay great now exit that
stj3rn: right click -> commit -> make sure its commiting to hoi_1_40 branch, should be obvious -> enter soem comment -> press commit
stj3rn: now get the log up again and see if there is a new commit done by you
Cyrus Jackson: yeah
stj3rn: if you see it -> right click -> g turtoise -> push -> make sure both "local" and "remote" is set to "HOI_1_40"
Cyrus Jackson: HOI_1_40 test
Cyrus Jackson: ASTleaders.gfx
Cyrus Jackson: 1 line added
stj3rn: and when you click okay you push the commits to the github server
Cyrus Jackson: roger
stj3rn: you need to enter your github credentials
stj3rn: and accept the colaboration invite I sent you on github
Cyrus Jackson: there
Cyrus Jackson: accepted the invite
stj3rn: now you should be able to push to the server


Tell me if you have any problems with GIT or queastions about where to find stuff.