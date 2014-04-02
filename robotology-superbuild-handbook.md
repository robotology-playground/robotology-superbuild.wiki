This handbook contains a guide for installing the robotology build system.

The single ''super'' build (the robotology build) pulls code from all the repositories and compiles everything. This mechanisms work similar to a binary distribution, but it provides access to the source code and ''forces'' everybody to get used to the toolchain. Contributions are favored by the fact that everybody has access to the sources and can compile all the modules.

The modules need ot be versioned using the GIT source revision tool. Repositories can be hosted on different servers depending on the choice of the group that maintains it. For example open source code can be hosted on [Github](https://github.com]. To restrict access to your repository to the Walkman consortium (or even specific users) we setup a gitlab server that can store repositories (this server).

Requirements
==========

To simplify integration the software is developed and should be tested run on a single well-defined Linux distribution. At the moment this is Linux Ubuntu 13.04. This can change in the future when new releases are made available and contains important updates..

Installation
========

The first step to begin the procedure is to install git

```bash
sudo apt-get install git
```

and configure it.

```bash
git config --global user.name "John Doe"
git config --global user.email "john.doe@example.com"
```

Then you need to create your ssh keys 

To generate a new SSH key just open your terminal and use code below, after substituting the "john.doe@example.com" string with the email you are using (you should use the same both for github and gitlab) 

```bash
ssh-keygen -t rsa -C "john.doe@example.com"
# Creates a new ssh key using the provided email
# Generating public/private rsa key pair...
```

Next just use code below 

```bash
cat ~/.ssh/id_rsa.pub
# ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQC6eNtGpNGwstc....
```

and add it to your [Github ssh keys](https://github.com/settings/ssh)
If you wish  you can add color in git, and notification of the current branch while navigating folders. See the Additional Steps section for more info.

After configuring git you can proceed to download the robotology build system

```bash
git clone git@github.com:robotology-playground/robotology-superbuild.git
```

and switch to the desired tag (see the Use cases section).
and to install your dependencies by running, from inside the robotology-superbuild folder

```bash
sudo scripts/get_dependencies.sh
```

lastly, you can begin the build process by running

```bash
scripts/bootstrap.sh
```

Super Build Workflow
================

Once you perform a 

```bash
source robotology-setup.bash
```

it is possible to develop your own modules by having them link against the super build-installed libraries.
While an easy workflow would be to work in the source folders downloaded by the superbuild, there is currently a bug that can cause loss of non-pushed modifications to a source folder in the case when the corresponding build folder for a module is deleted.
For this reason, when working on a certain, module, let's call it module_a, it is advised to run the following steps.

```bash
cp -R robotology/modules/module_a my_worskspace/
cd my_workspace/module_a
mkdir build
cd build
cmake .. -DCMAKE_INSTALL_PREFIX=$ROBOTOLOGY_ROOT/build/install
make
make install
```

where the `my_workspace` folder is your preferred folder for developing, and might be a catkin workspace if you are developing a catkin module. Notice how the make install step is needed if you are developing a shared library, while it is not needed if you are working on an executable only project, in which case of course you must remember run the executable locally to test it (e.g. `./module_a` runs the local version, `module_a` looks for the installed version)
You can do the same with a file browser and QtCreator, by copying your module folder in your preferred location, opening the CMakeLists.txt file with QtCreator from the shell, e.g.

```bash
qtcreator my_workspace/module_a &
```

and then, on the CMake build menu, set as arguments 
```
-DCMAKE_INSTALL_PREFIX=$ROBOTOLOGY_ROOT/build/install
```

then, in the projects section, you can add a make install build step.
 ![custom build step instructions](http://www.vladislavonline.com/wp-content/uploads/2011/07/QTCreator.png "Adding a custom install build step on qtcreator")


Alternative Workflows
-------------------------------

Other robotology development workflows are possible. 
To begin with the easiest, after building the superbuild, you will have in the build folder a set of out-of-source build folders for your modules. For example, for module_a, you will have a folder $ROBOTOLOGY_ROOT/build/modules/module_a

To build it you can proceed to run

```bash
cd $ROBOTOLOGY_ROOT/build/modules/module_a
make
make install
```

which has the advantage of being easily integrated inside the qtcreator workflow, by selecting the right build folder when opening $ROBOTOLOGY_ROOT/modules/module_a/CMakeLists.txt and [adding a build step for installation to the project](http://www.vladislavonline.com/wp-content/uploads/2011/07/QTCreator.png) 

### A note of advice

***warning*** at the time of writing, running ```make module_a``` from the main build folder (e.g. $ROBOTOLOGY_ROOT/build) is dangerous as it might reset your src folder (e.g. $ROBOTOLOGY_ROOT/modules/module_a) to the version on the repository, discarding your changes. If you want to be sure you will never run that command in the wrong moment, you should run

```bash
cd $ROBOTOLOGY_ROOT/build
rm Makefile
cd $ROBOTOLOGY_ROOT
rm CMakeLists.txt
```

when you will need to update the superbuild, you can always clone it from scratch or run

```bash
cd $ROBOTOLOGY_ROOT
git checkout CMakeLists.txt
cd $ROBOTOLOGY_ROOT/build
cmake ..
```

to restore the deleted files.

Use Cases
========

Following is a list a cases with relative recommended workflows

### Changing Configuration File

> Bob is a new team member. He wants to get up to speed, poke around, and learn a bit about what is available before starting to develop. He has a blank-slate computer plus access to robots which are ready to go. He needs to pull a tagged demo named tag_a, run it, modify some configuration file parameters in the module_a module and install them to test the walk with the new parameters.

```bash
git clone git@gitlab.icub.org:arocchi/robotology.git
git checkout tag_a
sudo scripts/get_dependencies.sh
scripts/bootstrap.sh
cd $ROBOTOLOGY_ROOT/modules/module_a/app/conf
gedit initial_configuration.ini
cd $ROBOTOLOGY_ROOT/build/modules/module_a/
make
make install
```

If Bob likes the changes, he can commit them

```bash
cd $ROBOTOLOGY_ROOT/modules/module_a/app/conf
git add initial_configuration.ini
git commit -m "New configuration improves speed by 50%"
git push
```

### Developing a new module

> Joe is starting a new module. He has the superbuild built. He needs to create a new repo, modify a YCM template CMakeFiles.txt and add his dependencies.  A little coding later he's ready for his first build and test... Finally he must make his code available to others via the superbuild.

By following the _Creating a new Project_ section in this page, Joe creates its module in Github, and starts developing on it.
After seeing that everything works, he follows the same guide to add it to the superbuild.

### Updating dependencies

> Dave is doing standard development. He pulls the robotology tag that he needs (tag_a) and then goes to his development repositories and branches, codes, tests, and merges his source as needed. Midway through the day Mark pushes changes to a dependency (dep_a) and tells Dave about this. He updates the dependency and continues working. At the end of the day he 
pushes his updated repositories. Colleagues should now be able to use the new features he created.

While Dave is working, Mark pushes some updated dependency. There are two cases now.
If Mark is working on the same branch Dave is using of dep_a (it means they are collaborating for a project deadline!) then Dave needs to update it as soon as Mark pushes the changes online.

The easy way is to run

```bash
cd $ROBOTOLOGY_ROOT/build
make update_all
make dep_a
```

which will make sure the dependency is updated. ***Note*** however, that if you are using the alternative workflow, you risk losing your work. Of course, if you are an expert you can always solve that manually, that is

```bash
cd $ROBOTOLOGY_ROOT/modules/dep_a
git pull
cd $ROBOTOLOGY_ROOT/build/modules/dep_a
make; make install
```
In our case, Dave is using the recommended worflow so everything goes smoothly ;)

### Superbuild dependencies

> Sam is developing and fine tuning control code on the robot hardware. He makes some adjustments to the code and configuration on his laptop (the first of many) and is ready to test it on the robot. He pushes directly to the git repo of the robot, opens an ssh terminal to the robot to compile and run his new code. The robot has the last stable build of all dependencies. 
> Sam has been using the testing version of two dependencies; one will generate a compiler error because of a API change, the other had a bugfix dealing with a math error that causes non-obvious errors which is the behavior of the robot which holds the 
pre-bugfix code. 
> How does Sam detect and resolve each of these dependency problems? (Said another way, the robotology tag for the laptop and the robotology tag for the robot are different.)

Since the robot is using the branch master of the superbuild, every module and dependency is downloaded from their respective branch (usually master) and repo.
Sam on the other side uses a test branch of robotology, which uses test branches for many modules and dependencies.
Before going on the robot, Sam should merge the changes from his module from the test branch to the master branch, then test it using a local installation of the robotology build, master version.

```bash
cd my_workspace/dep_b;
git checkout tag-robot-is-using
git merge tag-of-latest-bugfix
git push
cd my_workspace
git clone git@gitlab.icub.org:arocchi/robotology.git
mv robotology robotology-robot
cd robotology-robot
git checkout tag-robot-is-using
scripts/bootstrap.sh
```

When his changes work on the local installation of the robotology build which has the same tag as the robot version, then he can proceed to compile everything on the robot.

In the case when there are API inconsistencies, Sam could decide to build a branch of the robot superbuild by modifying the ```cmake/ProjectsTags.cmake``` file. In our case, since dep_a is incompatible with the latest version of YARP, he will do the following on his laptop

```bash
cd robotology-robot
git branch new-tag-to-solve-dependencies-conflict
git checkout new-tag-to-solve-dependencies-conflict
cd external/YARP
git log
```

he will proceed to copy paste the commit hashtag of the desired version of YARP, cc8bc62, then write

```bash
echo "set(YARP_TAG cc8bc62)" >> cmake/ProjectsTags.cmake

git add cmake/ProjectsTags.cmake
git push origin new-tag-to-solve-dependencies-conflict
cd build
make update-all
make
```

After testing the API conflict has been solved, he can go on the robot and run

```bash
git clone git@gitlab.icub.org:arocchi/robotology.git
mv robotology robotology-new-tag
cd robotology-new-tag
git checkout new-tag-to-solve-dependencies-conflict
scripts/bootstrap.sh
```

### Integrating issues

> Bob, Joe, and Sam are integrating everything. They are each working with some combination of 3 superbuild directories, each superbuild is configured for a particular computer (C2, Motor, Vision). All non-present developers have tagged their repos with the version that can be considered stable or otherwise communicated the version for the integration. Bob, Joe and Sam will spend time tweaking code and configuration to produce a working demo. Then the integration should 
result in a demo that can be retrieved at any time in the future.

Let's suppose the version for the integration of the previous modules is not always the master version, in particular for mod_a and mod_b we need to use the tags ca8bc61 and 4010df1. Bob takes care of creating a new superbuild branch for the demo, by issuing

```bash
git clone git@gitlab.icub.org:arocchi/robotology.git
mv robotology robotology-demo-1
cd robotology-demo-1
cd $ROBOTOLOGY_ROOT/build
cmake ..; make update-all;
cd $ROBOTOLOGY_ROOT/modules/mod_a
git checkout ca8bc61
cd $ROBOTOLOGY_ROOT/modules/mod_b
git checkout 4010df1

scripts/admin/branch-all.sh demo-1
git push origin demo-1
```

now, everyone can check everything works and continue integrating in the demo superbuild, and issue on their laptops and on the robot computer the commands

```bash
git clone git@gitlab.icub.org:arocchi/robotology.git
mv robotology robotology-demo-1
cd robotology-demo-1
git checkout demo-1
scripts/bootstrap.sh
```





Creating a new Project in Github and adding it to the superbuild
--------------------------------------------------------------------------------------------------------------

From the [new repository](https://github.com/new) page, you need to create a new repository for your module. Once you have the new project, let's call it project_x, you need to create a new file inside the robotology/cmake folder named Buildproject_x.cmake
You can take any other file in the same folder as example.
Once you add the Buildproject_x.cmake file, you need to modify che main CMakeLists.txt file in the superbuild folder by adding the line

```
find_or_build_package(project_x)
```

Since the robotology build does not provide at the moment a build_package macro, and until it does, in case your module exports libraries and includes used by other modules, it is advised to add to the CMakeLists.txt file also the command

```
set(USE_SYSTEM_PROJECT_X OFF CACHE BOOL "Initial cache")
```

Then you can add the modifications to robotology and push them

```bash
git add cmake/Buildproject_x.cmake
git add CMakeLists.txt
git commit -m "Added project_x to the superbuild"
git push origin master
```

Freezing dependencies and modules versions
------------------------------------------------------------------

By writing the correct hashtag for dependency or modules in the ```cmake/ProjectsTags.cmake``` file it is possible to use a specific set of tags/branches for a build.

In the branch ```DRC_third_sprint_week``` of the robotology folder, you can take a look at a working example for the ProjectsTags.cmake file


Simulation, Robot, Default profiles
-------------------------------------------------

One can activate the simulation (control time and simulation time are in sync) or default profile (for use with the robot) by running the (self-explanatory) script

```bash
setup.sh
```

The setup script will call the desired scripts in order to configure the system (e.g. ```profiles/default/activate-local.sh``` and ```profiles/simulation/activate-local.sh```)

Known Issues
==========

### When editing the include files of my library, I lose changes
When you install your includes, your IDE might prefer to redirect you to the installed versions rather than the one in your src folder when following an `#include` directive in your code. You might risk not noticing this if you are not used to the workflow of installing your libraries locally. You should therefore list your include files in your `CMakeLists.txt` file, you can take a look at several other projects already in the superbuild to see how this is done. By doing this you will have a list of includes listed in your IDE  which you can edit directly, making sure they come from the src folder instead of the install folder. This step is allowed and encouraged by CMake to communicate to the IDE the list of include files in your project and does not disrupt the compilation process since (the header files are skipped when compiling)[http://www.cmake.org/cmake/help/v2.8.12/cmake.html#prop_sf:HEADER_FILE_ONLY].

Also remember that in qtcreator hovering the mouse over the filename in the top bar shows a tooltip with the full filename.



Additional Steps
============

You can increase your productivity in using git by following the steps below

Some Color
-----------------

Colors in git are very useful, you can enable them by running:

```bash
git config --global color.pager true
git config --global color.ui auto
```

Bash Prompt
------------------

Modify your `~/.bashrc` file with:

```bash
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\[\033[00;32m\]$(__git_ps1 " (%s)")\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w$(__git_ps1 " (%s)")\$ '
fi
```
