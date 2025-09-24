# Overview

This is installation of cafe-grader on Ubuntu server 22.04. Ideally, we need at least two separated hosts, one for web and database and another one for grader processes. However, it is possible to combined them into one host but great care should be taken so that there are enough ram and CPU for all processes. Moreover, the running time of each submission might fluctuate 

1. Install required packages.
1. Create a database and a user in mysql.
1. Install RVM for ruby versioning.
1. Install and setup ioi/isolate from [ioi/isolate](https://github.com/ioi/isolate)
1. Install and setup configurations for cafe-grader from [cafe-grader-team](https://github.com/cafe-grader-team/cafe-grader-web)
1. Deploy cafe-grader on Phusion Passenger with apache.

# Install required package

First, we need to update the system.

```
cafe@grader:~$ sudo apt update
cafe@grader:~$ sudo apt upgrade
```

Next, install all required package via apt
```
cafe@grader:~$ sudo apt install apache2 apache2-dev mysql-server git software-properties-common mysql-server libmysqlclient-dev libcap-dev apt-transport-https nodejs postgresql postgresql-server-dev-all unzip
```

We also need to install package for supported programming languages.
```
cafe@grader:~$ sudo apt install ghc g++ openjdk-18-jdk fpc php-cli php-readline golang-go cargo python3-venv
```


# Install RVM

We suggest using RVM for management of version of ruby. Since Ubuntu has dedicated package for RVM we will use that. Just follow instruction given in [github.com/rvm/ubuntu_rvm](https://github.com/rvm/ubuntu_rvm). For your convenience, the step are reproduced here.

First, we add the custom PPA, update the system and install RVM.

```
cafe@grader:~$ sudo apt-add-repository -y ppa:rael-gc/rvm
cafe@grader:~$ sudo apt update
cafe@grader:~$ sudo apt install rvm
```

We also need to add our user to the rvm group.

```
sudo usermod -a -G rvm $USER
```

This is very important.

* You have to reboot since RVM change a lots of system. Mostly, only a cycle of logout/login is required but rebooting is better.
* If you are using GUI version of Ubuntu, be sure to have Gnome Terminal (or any other terminal you are using) perform login every time. This can be done by mark the check box “Run command as a login shell” in Gnome terminal or by adding –login to bash.

# Preparing a database
We need a mysql database and a user/password. For demonstration, we will use a database named `grader` with user/pass as `grader_user`/`grader_pass`. Please adjust accordingly.

cafe-grader also use solid_queue via database back end, we then need the database named `grader_queue` as well. 

```
cafe@grader:~$ sudo mysql -u root

mysql> create database grader;
Query OK, 1 row affected (0.00 sec)

mysql> create database grader_queue;
Query OK, 1 row affected (0.00 sec)

mysql> create user grader_user@localhost identified by 'grader_pass';
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> grant all privileges on grader.* to grader_user@localhost;
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> grant all privileges on grader_queue.* to grader_user@localhost;
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> flush privileges;
Query OK, 0 rows affected (0.00 sec)
```

If we use separated grader hosts, we also need to add a db user for those host as well. For demonstration, we will add a user for any host.

```
mysql> create user grader_user@'%' identified by 'grader_pass';
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> grant all privileges on grader.* to grader_user@'%';
Query OK, 0 rows affected, 1 warning (0.00 sec)

mysql> flush privileges;
Query OK, 0 rows affected (0.00 sec)
```
We also need to tell mysql to bind to a an incoming interface for mysql. We assume that it is 10.0.0.1 for now. We have to modify 
`/etc/mysql/mysql.conf.d/mysqld.cnf` and add the IP of the host into `bind-address`. 
In the end, the line should read as
```
bind-address            = 127.0.0.1,10.0.0.1
```

Finally, restart the mysql server.
```
cafe@grader:~$ sudo service mysql restart
```

# Install ioi/isolate
This step is required for any host that will run the grading process. If you use the same host for both db/web/grader, please be noted that the step shown below will disable swap file and you must be sure that the resource is enough on the host. For example, you might run 6 grader processes each take about 1GB (defined by each problem in the cafe-grader.) On 8GB machine, this leaves only 2GB for mysql and webserver, it also takes 6 cores simultaneously. 

We run each submission under a container. We use [ioi/isolate](https://github.com/ioi/isolate) and it need to be installed manually. The required step for download and installation is shown below. However, you might need to setup additional kernel flag and some system configuration to ensure reproducibility of the result.

## Download and install ioi/isolate
First, we need to install some dependencies.

```
cafe@grader:~$ sudo apt install libcap-dev libsystemd-dev
```

Basically, this download isolate source code into `~/isolate` then compile and copy it into the necessary directory. Please see [ioi/isolate](https://github.com/ioi/isolate) for additional notes and comment. 
```
cafe@grader:~$ git clone https://github.com/ioi/isolate.git
cafe@grader:~$ cd isolate
cafe@grader:~/isolate$ make isolate
cafe@grader:~/isolate$ sudo make install
```

## Setup kernel flag
IOI/Isolate requires some set up in the kernel configuration especially for control group which is required to run java submissions. The instruction here is adapted for Ubuntu from section _12 Installation_ and _13 Reproducibility_ of the [manual](http://www.ucw.cz/moe/isolate.1.html) of ioi/isolate. Please read those sections before doing the following.

### Remove swap space

Default installation of Ubuntu has a swap file at `/swap.img`, we need to disable and remove this file and mount point.

1. Turn of swap by `sudo swapoff /swap.img`
2. Remove the swap file `sudo rm /swap.img`
3. Comment the swap file in the filesystem config by editing `/etc/fstab` and comment the line that read as
```
/swap.img       none    swap    sw      0       0
```
to 
```
#/swap.img       none    swap    sw      0       0
```
4. We also need to reboot, but the next step (Add kernel flags) will also require reboot so we will do it at the next step.

### Set up kernel parameters
Isolate suggests several adjustment to the kernel parameters (see https://www.ucw.cz/isolate/isolate.1.html). It also provides
checking script `isolate-check-environment` which can be run with `sudo isolate-check-environment --execute` to set most of
the parameters but it won't survive reboot. So, we have to set set most of them as a systemd service. 
Isolate also comes with its own service that watch for the Linux control group (which is enabled in the next step.)

1. Symlink isolate systemd script. Assuming that the isolate is cloned into `/home/cafe/isolate`
```bash
cafe@grader:~$  sudo ln -s /home/cafe/isolate/systemd/isolate.service /etc/systemd/system/
```

2. Write our own systemd service. Copy the following content into `/etc/systemd/system/set-ioi-isolate.service`
```
[Unit]
Description=Set Transparent Hugepage and Core Pattern Settings for IOI isolate
After=multi-user.target

[Service]
Type=oneshot
ExecStart=/bin/sh -c "echo never > /sys/kernel/mm/transparent_hugepage/enabled; \
                      echo never > /sys/kernel/mm/transparent_hugepage/defrag; \
                      echo 0 > /sys/kernel/mm/transparent_hugepage/khugepaged/defrag; \
                      echo core > /proc/sys/kernel/core_pattern;"
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```
3. Reload the service daemon and make our service start at boot. This does not start our service yet but we will reboot after we set the kernel boot parameters in the next step.
```bash
sudo systemctl daemon-reload
sudo systemctl enable set-ioi-isolate.service
sudo systemctl enable isolate.service
```

4. Disable the address space randomization. This is done by adding the following line to `/etc/sysctl.d/99-sysctl.conf`

```bash
# IOI isolate
kernel.randomize_va_space=0
```

### Add kernel boot parameters 
As of version 1.10.1, Isolate requires cgroup version 2 which is the default for Ubuntu 24.04. However, for earlier Ubuntu, we might need `swapaccount=1 systemd.unified_cgroup_hierarchy=1` option in GRUB. The following step show what should be configured for Ubuntu 24.04. 

1. Edit the grub config file using `sudo vi /etc/default/grub` and add the following opions to the `GRUB_CMDLINE_LINUX_DEFAULT`
```
cgroup_enable=memory
```
The line should read as 

```
GRUB_CMDLINE_LINUX_DEFAULT="cgroup_enable=memory"
```

  * If you are on earlier version, you might need to enable cgroup v2 by using `GRUB_CMDLINE_LINUX_DEFAULT="cgroup_enable=memory swapaccount=1 systemd.unified_cgroup_hierarchy=1"` instead

2. Update grub with the new config and reboot.
```bash
cafe@grader:~$ sudo update-grub
cafe@grader:~$ sudo reboot
```

# Install cafe-grader

## Directory structure
Cafe-grader needs a separated based directory as a working space for both the webserver and grader process. We suggest following structure
```
[base-directory]
├── web                     # app directory (sync with github)
└── judge                   # working space
    ├── isolate_problem     # cache for testdata of each problem (do not delete directly )
    ├── isolate_submision   # cache for run result of each submission (large / should be cleaned up regularly using cron)
    └── raw                 # upload cache
```

In this guide, we assume that `[base-directory]` is named `cafe_grader` and it should be anywhere in the user's home directory. Let us assume that it is `/home/grader/cafe-grader` for the remaining of this guide. The starting command is with git clone which will create the base directory. The other structure will be created automatically by the process. 

## Download and config the app
1. Download via github by `git clone https://github.com/cafe-grader-team/cafe-grader-web.git cafe_grader/web`
4. Install ruby by `rvm install 3.2.1`. The required version might be something else other than 3.2.1, please see `cafe_grader/web/Gemfile` for the specific version.
5. Download any gem required by the app. This can be done by `cd` into the app directory so that RVM can detect the required ruby version and gemset and use `bundle`

   ```bash
   cafe@grader:~$ cd ~/cafe_grader/web
   ruby-3.2.1 - #gemset created /usr/share/rvm/gems/ruby-3.2.1@grader
   ruby-3.2.1 - #generating grader wrappers..............
   cafe@grader:~$ bundle
   ```
2. Set up the config files. There are 3 config files: `config/application.rb`, `config/database.yml` and `config/worker.yml`, each has it own example as `config/xxx.yy.SAMPLE` 
   1. For `application.rb` nothing is really need to be updated except for the `config.time_zone` options to match the server timezone.
   2. For `database.yml`, you should edit the username, password and database name to match ones in your setting. Be noted that you might need to edit the host address if you use multiple host setup.
   3. For `worker.yml`, you should edit the `web:` key to match the URL of your cafe-grader website.

## Setting up initial data
These step must be done only on the db/web host. For grader process hosts, please skip 

1. Rails need a master key file to be created at `config/master.key`. This can be set up easily by 
   ```bash
   cafe@grader:~/cafe_grader/web$ rails credentials:edit
   ```
   Noted that you might need to set an EDITOR environment variable. In that case, invoke the command by `EDITOR=nano rails -e production credentials:edit`
2. Setup the database
   ```bash
   cafe@grader:~/cafe_grader/web$ rails db:setup DISABLE_DATABASE_ENVIRONMENT_CHECK=1 RAILS_ENV=production 
   cafe@grader:~/cafe_grader/web$ rails db:seed RAILS_ENV=production 
   ```
3. Install Node.js and yarn 4. They are required for building the asset pipeline. 

1. We install them from NodeSource. We choose v22 but later version should work fine.

    ```
    cafe@grader:~$ cd ~
    cafe@grader:~$ curl -sL https://deb.nodesource.com/setup_22.x -o nodesource_setup.sh
    cafe@grader:~$ sudo bash nodesource_setup.sh
    cafe@grader:~$ sudo apt install nodejs
    ```

5. Enable corepack for installation of latest Yarn

    ```
    cafe@grader:~$ sudo corepack enable
    cafe@grader:~$ corepack prepare yarn@stable --activate 
    cafe@grader:~$ cd cafe_grader/web
    cafe@grader:~/cafe_grader/web$ yarn
    ```

5. Precompile the asset.
   ```bash
   cafe@grader:~/cafe_grader/web$ rails assets:precompile RAILS_ENV=production 
   ```
## Grader process
For a host that will run the grader processes, we need to start a grader process and setup a cronjob that watch and re-start the process when needed.
1. Start the grader process. The following command start 4 grader processes. You can adjust the number to match your hardware. We suggest using #core - 2 for a dedicated grader process host. 

   ```bash
   cafe@grader:~/cafe_grader/web$ RAILS_ENV=production rails r "Grader.restart(4)"
   ```

2. Setup watchdog crontab by
   ```bash
   cafe@grader:~/cafe_grader/web$ whenever --update-crontab
   ```

Be noted that the directory `~/cafe_grader/judge/isolate_submission` will be filled by input/output and binaries of each submission and it is going to take a lot of space. You can setup a crontab to clean it up for any old file (for example, older than 48 hours). The following cron script is an example of clean up task that runs on 02:00 of everyday.
   ```
   0 2 * * * find /home/grader/cafe_grader/judge/isolate_submission/ -maxdepth 1 -mtime +1 -exec rm -rf {} \;
   ```
## Set up solid queue dispatcher
The solid queue is a queue system for cafe-grader. It requires separated dispatcher which can be started by `rails solid_queue:start`. However, we need it to start automatically at boot. Assuming systemd init process on Ubuntu 24.04, create a file `/etc/systemd/system/solid_queue.service`

```ini
[Unit]
Description=Solid Queue for cafe-grader
After=network.target

[Service]
# The user that runs your Rails application
# !!! change to your Linux user name !!!
User=cafe 

# The directory where your Rails application is deployed
WorkingDirectory=/home/cafe/cafe_grader/web

ExecStart=/bin/bash -lc 'bundle exec rails solid_queue:start'

# Set the Rails environment to production
Environment=RAILS_ENV=production

# Restart the service if it fails
Restart=on-failure
RestartSec=5s

# Standard output and error logging
StandardOutput=journal
StandardError=journal

[Install]
WantedBy=multi-user.target
```

Finally, reload and enable the service

```bash
sudo systemctl daemon-reload
sudo systemctl enable solid_queue
```

# Setup Apache and Phusion passenger
Please follow the guide shown in <https://www.phusionpassenger.com/docs/tutorials/deploy_to_production/>

# Langauge Setup
Currently, cafe-grader supports following languages.
1. c, cpp
2. python
3. java
4. haskell
5. ruby
6. go
7. rust
8. php
9. pascal

See [[Language Setup|Language-Setup]] page for more detail.