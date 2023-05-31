Images for this project are built and maintained by PTFS Europe, and, once built, should be self-upgrading for the duration of a suite's lifetime. That said, you may wish to make your own adjustments to the image to aid in your building process. If this is the case, please read on - otherwise, see [Using the k.d.d](Using the k.d.d) for instructions on how to build Koha from source using the images on DockerHub.

It is worth mentioning here, that these steps are written for Debian systems. While members of the Debian family, including Ubuntu, should work, they are untested. Arch-based systems such as Manjaro will **not** work, nor will Windows or macOS machines. You've been warned!

## Cloning the repository
To build a Docker image, you'll be wise to clone this repository first. If you're a complete git novice, see the quick primer I wrote, [Cloning with git](Cloning with git). This repository is versioned against the Koha suites, so you'll notice a branch for 21.11, 22.11, etc. PTFS Europe only supports the xx.11 releases of Koha, so if you wish to build another version, you'll need to modify the codebase to suit.

To clone a copy of this repository, run:
```bash
git clone --filter=blob:none --branch=22.11 https://gitlab.com/ptfs-europe/koha-debs-docker.git ~/koha-debs-docker
```

Make sure you replace the branch with the correct suite you wish to build!

## Installing prerequisites
Firstly, we are going to need Docker, installed correctly (as per my own preferences ;-)) - to do this, please follow the [Installing Docker correctly](Installing Docker correctly) article, making minor adjustments for your own preferences.

Once Docker is installed, we can begin fetching the `pbuilder` suite. To do this, run the following `apt` commands:
```bash
sudo apt update
sudo apt install devscripts pbuilder dh-make fakeroot bash-completion debian-archive-keyring -y
```

I'd also recommend checking the Debian archive keyring is present on the system, as it will be required by `pbuilder`. A simple `ls` will suffice:
```bash
$ ls -lh /usr/share/keyrings/debian-archive-keyring.gpg
-rw-r--r-- 1 root root 55K Jan 25  2022 /usr/share/keyrings/debian-archive-keyring.gpg
```

We now have all the tools we need to build a `base.tgz` file for Docker's ingestion later on. Let's begin with that now.

## Generating a base.tgz file
Now that we have everything installed, we can now move on to generating the tarfile. This has been abstracted for us, but if you want to do it by hand, you can see the script [in the GitLab repo](https://gitlab.com/ptfs-europe/koha-debs-docker/-/blob/master/build/Pbuilderbuild/prep_base_tarfile.sh). If you decide to use the script, the process goes something like:
```bash
cd ~/koha-debs-docker/build/Pbuilderbuild
sudo ./prep_base_tarfile.sh
```

Ensure you `cd` to the correct directory relative to where you cloned the repository further up in this guide, of course. These commands simply follow in that example. If you do want to tweak the build process slightly, you can edit the `pbuilder.env` file, which should be situated in the same directory as the `prep_base_tarfile.sh` script.

On the provision that your system is compatible, and all the right tools are installed, you should have a `base.tgz` in the same directory as the `prep_base_tarfile.sh` script. Now we can actually build the docker image, from the Dockerfile!

## Building the Docker image
With the base.tgz file prepped for use, we can turn our attention to building the Docker image. To begin, we need to move the base.tgz file to the correct directory.
```bash
mv ~/koha-debs-docker/build/Pbuilderbuild/base.tgz ~/koha-debs-docker/build/Dockerbuild/
```

With this now in-situ, we can build the Docker image. The fundamental process is to `cd` into the Dockerbuild directory, and run `docker build`. The `cd` part is important, because Docker needs to know what context to fetch. It's also important this Dockerbuild directory is clutter-free as much as possible, so make **sure** only the cloned files plus base.tgz exists in that directory! To begin:
```bash
cd ~/koha-debs-docker/build/Dockerbuild
cat Dockerfile | docker build -t koha-debs:testbuild -f - .
```

This process will step through a few build steps, before reporting an SHA hash at the end. This probably isn't very useful to read, so run `docker image ls` to get a list of all your images. If everything has gone according to plan, one should see an image tagged with the value passed using the `-t` flag.

From here, you've got a few options. You could [push your image to DockerHub](https://docs.docker.com/engine/reference/commandline/push/), or [use the k.d.d](Using the k.d.d) with the image you've just built in lieu of the DockerHub image we provide. Your options are vast!

In any event, good luck, and good hunting!
