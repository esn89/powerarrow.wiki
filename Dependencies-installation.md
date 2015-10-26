## Welcome to the powerarrow dependencies installation tutorial!

Hello. I decided to write this tutorial based on my experience on how to set _powerarrow's dependencies_. This will not teach you how to modify the layout provided by powerarrow. If you're interested, check the [awesome wiki](http://awesome.naquadah.org/wiki/Main_Page): you will find some basis on _lua language_, _package descriptions_ and other things (you will also find user layouts like this one as well).

You'll need [awesome](http://awesome.naquadah.org/download/) and two packages: **Lua-oocairo** and [Vicious](http://awesome.naquadah.org/wiki/Vicious#Getting_Vicious). Follow the steps in these links.

I _really recommand_ to clone **powerarrow** with the **git** package. If you don't have the **git package**, first do:  

`sudo apt-get install git`  

once git is installed:  

`git clone https://github.com/esn89/powerarrow.git && cd powerarrow/ && cp -R awesome ~/.config/`

We're almost done! Well not quite, because **Lua-oocairo** is the only remaining. This is where things get complicated: **Lua-oocairo** was normally provided on the _Arch User Repository_. By luck, we can find its **git** [here](https://github.com/awesomeWM/oocairo).  
First, **return** to your home directory:  

`cd`  

**Clone Lua-oocairo**:  

`git clone "https://github.com/awesomeWM/oocairo.git`  

and **go to** the oocairo directory you just downloaded:  

`cd oocairo`  

In theory, you'll just to do the **three installation steps**  

`./configure && make && sudo make install`  

but most of the time it's fucked up. Thanks to _**o11c**_ who gave this [powerful answer](http://unix.stackexchange.com/questions/158960/can-not-run-configure-command-no-such-file-or-directory):  

`autoreconf -i`  

This will generate a configure script to make whatever work after that. You'll now **need to create** links for `pkg-build` on lua and cairo for `./configure`
If you **don't have** them installed:  

`sudo apt-get install lua5.2 libcairo2-dev`

Following instructions consider your _pkgconfig directory_ (where pkg-config checks for _.pc files_) is in `/usr/lib/pkgconfig` (The path I have in my Ubuntu)  
The Lua link can be **created** by adding to `/usr/lib/pkgconfig` the _lua.pc file_ (source [here](http://www.linuxfromscratch.org/blfs/view/svn/general/lua.html)):

`nano /usr/lib/pkgconfig/lua.pc`  

and **insert** the following:  

    V=5.2
    R=5.2

    prefix=/usr
    INSTALL_BIN=${prefix}/bin
    INSTALL_INC=${prefix}/include
    INSTALL_LIB=${prefix}/lib
    INSTALL_MAN=${prefix}/man/man1
    INSTALL_LMOD=${prefix}/share/lua/${V}
    INSTALL_CMOD=${prefix}/lib/lua/${V}
    exec_prefix=${prefix}
    libdir=${exec_prefix}/lib
    includedir=${prefix}/include

    Name: Lua
    Description: An Extensible Extension Language
    Version: ${R}
    Requires: 
    Libs: -L${libdir} -llua -lm
    Cflags: -I${includedir}

Finally, for _cairo.pc_, we need to **do as the following** (source [here](http://stackoverflow.com/questions/22100213/package-cairo-was-not-found-in-the-pkg-config-search-path-node-j-s-install-canv), answer by Piyush Dholariya):  

`locate cairo.pc && export PKG_CONFIG_PATH=/usr/lib/pkgconfig`

We now **check** if the link works:  

`pkg-config --atleast-version=1.12.2 cairo && echo $?`  

If it **returns a 0** then you're done with dependencies. If not, check what's wrong with cairo.

Final steps: **return to** oocairo directory and **install it**:  

`cd ~/oocairo && ./configure && make && sudo make install`

Congratulations, the dependencies are installed. Don't forget to **change the few configurations** based on your computer on `rc.lua` and `theme.lua` in the **powerarrow** folder.

If _something goes wrong_, **search** and if you _can't figure out how to solve your problem_, **comment** it here and **ask people** on appropriate IRCs.

Thanks for reading.