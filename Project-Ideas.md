### Text Elite  
I believe my first project will be to port Text Elite to Free Pascal.  There is already an AROS port, so I shouldn't have to investigate AROS changes.  The source is in C, so a port to Pascal should be easy.  And it is text based.  Not only does this avoid learning MUI/Zune right off the bat, but I enjoyed a lot of text games back in the '80s.  Hopefully I'll enjoy not only porting Text Elite, but making some changes/tweaks and let it be a sandbox, if you will, for trying new things that aren't OS or GUI specific.

### Free Pascal / SDL / AROS  
Grab the SDL Free Pascal wrappers and attempt to build a very simple app that uses SDL.  
Once successful, look at porting/converting a SDL game to AROS/Free Pascal, as a learning experience.  

Investigate the possibility of porting the Free Pascal Easy Game Scripting with Lua (EGSL) library to AROS.  

Investigate the possibility of porting the Free Pascal Pulsar2D library.

### git client  
I've heard a few requests for a git client.  After a quick review of the git source code, that is a huge project.  
[install from source](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git#Installing-from-Source).  
[git source code](https://github.com/git/git)  
[git maintainer how-to](https://github.com/git/git/blob/master/Documentation/howto/maintain-git.txt)  

I want to contribute but I'm not passionate about porting the entire project.  If I pursue a AROS git client, I'd use the [GitHUB API]() and implement a minimal command-line client.  During the process, consider whether there is benefit to writing additional GitHUB API helper code in Free Pascal.  If so, consider whether creating a non-visual LCL component would be helpful.  

### Wanderer  
Grab the source for Wanderer and determine how difficult it would be (for me) to compile/build/test locally.  
If successful, make a minor change and learn how to make my custom build the "normal/default" Wanderer on my system.  
If successful, look at some of the Wanderer enhancement requests and take a stab and completing one.  

### JCL  
Attempt to compile [JCL](https://github.com/project-jedi/jcl) under AROS FPC  

### mORMot  
Attempt to compile mORMot under AROS FPC  

### AROS Package Format and Management Tools
[Power2People bounty](https://power2people.org/projects/package-manager/)  

### Creating a distribution  
Out of curiosity, investigate what is required to build a distribution and create distributions that match the various AROS virtual machines I'm using.  I'd have no plans to distribute them, although I might ask if anyone was willing to test for me.

### Other projects to potentially convert to Free Pascal, to improve my skills and to possibly locate and flush out missing pieces of FPC RTL/LCL  
[Glulx interpreter - Text format adventure games](http://eblong.com/zarf/glulx/index.html) [(AROS port)](http://archives.aros-exec.org/?function=showfile&file=game/adventure/glulxe.i386-aros.lha) [(source code)](https://github.com/erkyrath/glulxe) - Requires [Glk](http://eblong.com/zarf/glk/index.html) - I can't find a FPC wrapper/interface for Glk  
[Various Text Adventure & MUD](http://www.ifarchive.org/indexes/if-archiveXgamesXsource.html)  
