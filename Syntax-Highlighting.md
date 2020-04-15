# The problem
Ast3roiDS uses headers from the `ctrulib` library for interaction with Nintendo 3DS.

Code editors won't be able to find the .h files to provide syntax highlighting when coding the game. There are several ways to solve this, here we present one of the simplest ones

## Software
You will need 3 things to make this work:

* A capable code editor.
* A plugin or other way to make such editor read ctags files.
* A program to index headers and create ctags.


We are using [emacs](https://www.gnu.org/software/emacs/) as a code editor, [flycheck](https://www.flycheck.org/en/latest/) for syntax highlighting and [GNU Global](https://www.gnu.org/software/global/) for creating ctag files.

# Process
We will describe the process used this our chosen programs. The way to make syntax highlighting work with other tools should be very similar. 
## GTAGS
1. Install `GNU Global`.
2. Go to `$DEVKITPRO/libctru/include` and execute `gtags`.
3. Change the file group and user if necessary, to make sure that they can be read by your user:  
```# chmod <username> GPATH GRTAGS GTAGS && chgrp <username> GPATH GRTAGS GTAGS```
4. Repeat steps 2 and 3 for `$DEVKITPRO/devkitARM/include` and `$DEVKITPRO/devkitARM/lib/gcc/arm-none-eabi/<version>/include`.
5. Go to the Ast3roiDS top level folder.
6. Write  
```$ GTAGSLIBPATH=/$DEVKITPRO/libctru/include:/$DEVKITPRO/devkitARM/include:$DEVKITPRO/devkitARM/lib/gcc/arm-none-eabi/<version>/include gtags```

## Flycheck
1. Make sure you have installed a recent `emacs` version.
2. Follow the [FlyCheck installation manual](https://www.flycheck.org/en/latest/user/installation.html).
3. Make sure you have activate flycheck-mode when browsing a source file.
4. Profit!

## Tidyness and advice
You won't need to do anything more to make things work, but here below is some advice to keep things clean and updated in case there are heavy changes in the code.

* Add the `GPATH`, `GRTAGS` and `GTAGS` to your .gitignore file.
* You may want to use git's [post-commit, post-checkout and post-merge hooks](https://git-scm.com/docs/githooks) on a local level to make absolutely sure that your tags files are always correctly generated.
* It is good practice to regenerate your tag files if devkitpro is updated or otherwise changed. You can do it manually or, depending how you installed it, use [Pacman hooks](https://wiki.archlinux.org/index.php/Pacman#Hooks) or any other utility that suits you.