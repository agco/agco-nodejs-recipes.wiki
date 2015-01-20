# Node.js environment setup cookbook

This pages describes environment setup under multiple scenarios and aims at helping developers pick the best choice for them.

Many of those setups are correlated: some are complementary (you can set things up for both local, docker-based, and remote, heroku-based flows, for example) while some may be done on top of one another (vagrant setup uses a base, docker-friendly box to create an environment where fig can run).

## Hands-free, vagrant-based setup

### Getting Ready

### How to do it: creating the Vagrant setup

See the hands-free title above? In this case, I lied. Setting up the Vagrant file may require specific changes per project, so the walkthrough below is not comprehensive.

### How to do it: using vagrant

1. Pull sources from git:
`  $ git clone git@github.com:kristofsajdak/vagrant-fig-nodejs-mongodb-elasticsearch.git`

2. CD into the repo and the folder containing the vagrant box definition (Vagrantfile, usually at the repo root);

3. Start the box. If the box still does not exist or is outdated, Vagrant will provision it for you:
`  $ vagrant up`

4. If you want to prompt into the box, run the following command, from within the dir where the Vagrantfile is:
`  $ vagrant ssh`

## Fig-based setup

### Getting Ready

### How to do it

## Manual, local set up

### Getting Ready

### How to do it

## Remote setup: Heroku

### Getting Ready

### How to do it


## Remote setup: Cloud9

### Getting Ready

### How to do it

