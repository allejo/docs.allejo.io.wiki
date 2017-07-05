BZFlag does not have an easy way of handling plug-ins for server owners; for this reason I have done my best to standardize all of **my** plug-ins to follow the same convention. This means most of my plug-ins can be compiled the exact same way (unless they require some dependencies).

## Compiling

1. Check out the latest BZFlag source code. I will often make changes to the BZFlag API in order to introduce new features, so the latest BZFS source is recommended for most of my plug-ins.
   ```
   git clone -b 2.4 https://github.com/BZFlag-Dev/bzflag.git bzflag
   ```
   - **Heads Up!** If you already have a clone of BZFlag, be sure to `git pull` the latest changes.

1. Go into the newly checked out source code and then the plugins directory.
   ```
   cd bzflag/plugins
   ```

1. Run a git clone of the plug-in repository from within the plugins directory.
   ```
   git clone https://github.com/allejo/<plug-in name>.git
   ```

1. Retrieve any Git submodules; I typically use [my own little library](https://github.com/allejo/bztoolkit) for common functionality so this will pull it.
   ```
   cd <plug-in name>; git submodule update --init
   ```
1. Instruct the build system to generate a Makefile and then compile and install the plugin. 
   ```
   cd ../..; ./autogen.sh; ./configure; make; make install;
   ```

   - **Heads up!** This is an over simplified step that will *not* actually compile the plug-in with the build as-is. [Read more about how to enable a plug-in in the build system](https://forums.bzflag.org/viewtopic.php?f=79&t=19104). Also, be sure that you traverse the correct number of directories. You should be running `autogen.sh` and friends from the root of the BZFlag clone.

## Updating

1. Go into the plug-in folder located in your plugins folder.
1. Pull the changes from Git.
   ```
   git pull origin release; git submodule update --init
   ```

1. (Optional) If you have made local changes to any of the files from this project, you may receive conflict errors where you may resolve the conflicts yourself or you may simply overwrite your changes with whatever is in the repository, which is recommended. *If you have a conflict every time you update because of your local change, submit a pull request and it will be accepted, provided it's a reasonable change.*
   ```
   git reset --hard origin/release; git pull
   ```

1. Compile the changes.
   ```
   make; make install;
   ```