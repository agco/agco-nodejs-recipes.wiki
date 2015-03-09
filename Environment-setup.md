# Node.js environment setup cookbook

This pages describes environment setup under multiple scenarios and aims at helping developers pick the best choice for them.

Many of those setups are correlated: some are complementary (you can set things up for both local, docker-based, and remote, heroku-based flows, for example) while some may be done on top of one another (vagrant setup uses a base, docker-friendly box to create an environment where fig can run).

## Hands-free, vagrant-based setup

### Getting Ready

One of the major advantages of Vagrant usage is the breadth of environments it can work on. Using Windows in your computer (there, there, no need to be so sad, you've got our sympathy...)? You can use Vagrant for it. Using Mac? Also works? Use Linux, but you would rather keeping your environment pristine? Hop onboard, chap.

In order to use and setup Vagrant-based environments, you need Vagrant and a few of its dependencies. You can find installation instructions in the links below. **Please notice that most package management solutions, such as apt-get, may refer to older versions of Vagrant. Getting the latest version is recommended.**

* [Vagrant](https://docs.vagrantup.com/v2/installation/)
* [VirtualBox](https://www.virtualbox.org/manual/ch02.html). Vagrant can also run on VMWare, but the plugin for that is not free. Besides, most base boxes either allow both players (VirtualBox and VMWare) or just VirtualBox;

Recommended:
* [Vagrant cachier](https://github.com/fgrehm/vagrant-cachier). If you are doing a lot of vagrant provisioning, this will save on bandwidth and wait time...

` $ vagrant plugin install vagrant-cachier`

### How to do it: creating the Vagrant setup

See the hands-free title above? In this case, I lied. Setting up the Vagrant file may require specific changes per project, so the walkthrough below is not comprehensive -- you will probably need to get your hands (a bit) dirty.

Vagrant setup requires the creation of a Vagrantfile. You can either get it started by running `vagrant init` in the directory where you want the file to be located, or by copying the content below and editing it:

      # -*- mode: ruby -*-
      # vi: set ft=ruby :

      VAGRANTFILE_API_VERSION = "2"

      Vagrant.configure(VAGRANTFILE_API_VERSION) do |config|
        # Using a docker-friendly base box
        config.vm.box = "phusion/ubuntu-14.04-amd64"

        # Setting up cachier support
        if Vagrant.has_plugin?("vagrant-cachier")
            config.cache.scope = :box
        end

        # Synchronizing the current (repo) folder with a "/src" in the hosted box
        config.vm.synced_folder "./", "/src"

        # This causes Vagrant to install docker
        config.vm.provision "docker" do |d|
        end

        # Installing fig
        config.vm.provision "shell", inline: <<-SHELL
          apt-get update
          apt-get install -y curl
          curl -L https://github.com/docker/fig/releases/download/1.0.1/fig-`uname -s`-`uname -m` > /usr/local/bin/fig
          chmod +x /usr/local/bin/fig
        SHELL
      end

### How to do it: using vagrant

Once the Vagrantfile has been setup and commited to the repo, other team mates (meh, freeriders) can easily create vagrant boxes now:

1. Pull sources from git:

`  $ git clone git@github.com:kristofsajdak/vagrant-fig-nodejs-mongodb-elasticsearch.git`

2. CD into the repo and the folder containing the vagrant box definition (Vagrantfile, usually at the repo root);

3. Start the box. If the box still does not exist or is outdated, Vagrant will provision it for you:

`  $ vagrant up`

4. If you want to prompt into the box, run the following command, from within the dir where the Vagrantfile is:

`  $ vagrant ssh`

## Fig-based setup

### Getting Ready

If you are using Vagrant and you already got a nice Vagrantfile like the one above, you are done. Go grab a cold one or, even better, give one to whoever set it up for you.

Now, if you are running a Linux machine (or like to develop from within a hand-made Linux VM, who knows) and would rather avoid the overhead of running vagrant (after all containerization will provide all the isolation you need to keep your environment clean), these steps are for you.

To run this stack, you will need:
* [Docker:](https://docs.docker.com/installation/) you can either run the steps there or jump straight to the installation scripts (they are at the bottom, usually seen after you made everything manually). Here's the script for ubuntu:

`$ curl -sSL https://get.docker.com/ubuntu/ | sudo sh`

* [Fig (soon to become docker compose):](http://www.fig.sh/install.html) the link provides the installation instructions, that in our scenario boil down to running the following script:

`curl -L https://github.com/docker/fig/releases/download/1.0.1/fig-`uname -s`-`uname -m` > /usr/local/bin/fig; chmod +x /usr/local/bin/fig`

### How to do it: setting up fig

Example fig file

    cache:
      image: ubuntu-debootstrap:14.04
      volumes:
        - /cache
      command: echo
    db:
      image: dockerfile/mongodb
      expose:
        - "27017"
      command: mongod --smallfiles
    web:
      image: agco/buildstep
      volumes_from:
          - cache
      command: npm start
      volumes:
        - .:/localrepo/
        - ./env:/env
      environment:
        USE_LOCAL_REPO: true
        PORT: 9000
      ports:
        - "9000"
      links:
        - db

### How to do it: using fig

Once a proper fig.yml file is available at the repo, all you have to do is run `fig up` and have fig doing all the heavy lifting for you. This command will cause fig to spawn all containers listed in the yml file (downloading their images if not available locally -- this can take a while), link them as per the instructions and have them running.

You can also issue additional commands against your containers using fig, as in:

`$ fig run web npm test`

Assuming you have a node environment in the "web" container, this will run the command ´npm test´ for it. Additional containers will also be executed (but there's a switch to prevent them from doing so, if you so desire). Continuous integration builds usually run variations of this command.

`$ fig run db mongo`

Lets you run the iteractive mongo client, within the 'db' container.

`$ fig run web env`

Special command, outputs all fig-related environment variables, available to the 'web' container.

## Manual, local set up

### Getting Ready

Really? We go through all this stuff and you want to run a manual setup? Nope, not this time, no recipe for you.

### How to do it

Don't. But if you have to, consider using nvm and rvm to keep your environment sane. And if the reason for using a local setup is a GUI (such as IntelliJ), consider either using a GUI OS (such as Ubuntu desktop) as your vagrant base box.

## Build pack setup

While the steps above will give you automated, self discovering builds (sounds cool, right? It's even cooler in action), they won't give you build speed. Standard buildpacks recreate the solution from scratch, including the buildstack) which can make you wait a fair amount of time for npm installs and such. 

### Getting ready

Access to the previous tools is all you need. This section assumes you followed at least the 'fig' recipe. 

### How to do it

For this to work, you need:
* a cache-enabled buildpack
* a base Docker image 

## Remote setup: Heroku

This section walks you through the process of making your app Heroku friendly without loosing all the Docker goodies described above. The best documentation for Heroku is on Heroku itself, so you should consider this section an addendum. 

### Getting Ready



### How to do it


## Remote setup: Cloud9

### Getting Ready

### How to do it