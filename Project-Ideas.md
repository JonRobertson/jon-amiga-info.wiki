### Build AROS  
As a learning experiment and to see how far I could get, download the AROS source and attempt to build AROS.  

### Text Elite  
I believe my first project will be to port Text Elite to Free Pascal.  There is already an AROS port, so I shouldn't have to investigate AROS changes.  The source is in C, so a port to Pascal should be easy.  And it is text based.  Not only does this avoid learning MUI/Zune right off the bat, but I enjoyed a lot of text games back in the '80s.  Hopefully I'll enjoy not only porting Text Elite, but making some changes/tweaks and let it be a sandbox, if you will, for trying new things that aren't OS or GUI specific.

### Free Pascal / SDL / AROS  
Grab the SDL Free Pascal wrappers and attempt to build a very simple app that uses SDL.  
Once successful, look at porting/converting a SDL game to AROS/Free Pascal, as a learning experience.  

Investigate the possibility of porting the Free Pascal Easy Game Scripting with Lua (EGSL) library to AROS.  

Investigate the possibility of porting the Free Pascal Pulsar2D library.

Attempt to write Pascal code that can read and write [IFF files](http://sandervanderburg.blogspot.com/2012/06/iff-file-format-experiments.html)  

### Research best way to port software  
How is most software ported today?  
Is something like [Geek Gadgets](https://archive.org/details/cdrom-geek-gadgets-2) still being used?  If not, would it be beneficial to port GeekGadgets?  
Is there a package manager, like apt-get, RPM, or NIX, currently being used for AROS?  Seems like a great way to implement "software" or "system" updates.  

As an extension to that, I'd love to see the aros-exec archives turned into something more like an app store.  The store could be built in such a way to allow apps to be purchased and developers paid, but the primary focus would be the management and deployment of all new software or software updates, including system components and automatically updating apps that users have previously installed.  Basically think of the Apple or Google Play app stores.  I think Ares Computers is working on something like this for the AEROS distro, but I'd like to see something implemented that would work for all AROS distributions and all platforms.  Not a small undertaking, to be sure...  

[Nix script to build AmigaOS packages/applications](https://github.com/svanderburg/nix-amigaosenv)  

### Existing open source projects to look at, study, and consider attempt porting to FPC/LCL at both a learning experiment and a test of Lazarus/LCL
[EaglePlayer](http://www.eagleplayer.de/)  


### git client  
I've heard a few requests for a git client.  After a quick review of the git source code, that is a huge project.  
[install from source](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git#Installing-from-Source).  
[git source code](https://github.com/git/git)  
[git maintainer how-to](https://github.com/git/git/blob/master/Documentation/howto/maintain-git.txt)  

I want to contribute but I'm not passionate about porting the entire project.  If I pursue a AROS git client, I'd use the [GitHUB API]() and implement a minimal command-line client.  During the process, consider whether there is benefit to writing additional GitHUB API helper code in Free Pascal.  If so, consider whether creating a non-visual LCL component would be helpful.  

### Wanderer  
xxx

yyy

Grab the source for Wanderer and determine how difficult it would be (for me) to compile/build/test locally.  
If successful, make a minor change and learn how to make my custom build the "normal/default" Wanderer on my system.  
If successful, look at some of the Wanderer enhancement requests and take a stab and completing one.  

### JCL  
Attempt to compile [JCL](https://github.com/project-jedi/jcl) under AROS FPC  

### mORMot  
Attempt to compile mORMot under AROS FPC  

### AROS Package Format and Management Tools
[Power2People bounty](https://power2people.org/projects/package-manager/)  

### Creating a smooth fpc/Lazarus install  
Look at the Mac OS X install scripts used by [GetLazarus](http://www.getlazarus.org/) and [DustLayer](http://dustlayer.com/c64-coding-tutorials/2013/2/10/dust-c64-command-line-tool).  Determine if something similar can be done for Lazarus.  Does AROS already have a package manager in place?  If not, I'd be very interesting in porting/implementing one.  

### Creating a distribution  
Out of curiosity, investigate what is required to build a distribution and create distributions that match the various AROS virtual machines I'm using.  I'd have no plans to distribute them, although I might ask if anyone was willing to test for me.

### Other projects to potentially convert to Free Pascal, to improve my skills and to possibly locate and flush out missing pieces of FPC RTL/LCL  
[Glulx interpreter - Text format adventure games](http://eblong.com/zarf/glulx/index.html) [(AROS port)](http://archives.aros-exec.org/?function=showfile&file=game/adventure/glulxe.i386-aros.lha) [(source code)](https://github.com/erkyrath/glulxe) - Requires [Glk](http://eblong.com/zarf/glk/index.html) - I can't find a FPC wrapper/interface for Glk  
[Various Text Adventure & MUD](http://www.ifarchive.org/indexes/if-archiveXgamesXsource.html)  

### Commodore 64 hacking  
[Commodore 64 assembly coding on the command line](http://csl.sublevel3.org/post/c64-coding/)  
