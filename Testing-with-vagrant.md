Vagrant is a tool to manage virtual machines for testing and development. It makes it easy to make, share and use virtual machines for testing.

We have made a vagrant box for testing and development of Waymarked Trails (and route.is) based on a Ubuntu Quantal (Ubuntu 12.10) box. It comes complete with all necessary software installed and setup, and to have your own Waymarked Trails server up and running all you need to do is:

## Setup

1. [Install vagrant](http://vagrantup.com/v1/docs/getting-started/index.html).
2. Add the Waymarked Trails box:

        vagrant box add wt http://dl.dropbox.com/u/234927/quantal32-wt.box

    At the moment the box is 2 GB in boxed form.
3. Make and start your own box:

        mkdir wt-test
        cd wt-test
        vagrant init wt
        vagrant up

## Use

Your box is now up and running, and with the default port forwarding you can access your own personal Waymarked Trails installation with your web browser at <http://localhost:4567>

To tweak it you simply log in to the server with:

    vagrant ssh

From there you can also start the Django development web server (see [Installation](https://github.com/lonvia/waymarked-trails-site/wiki/Installation)) which will have serve the site with address <http://localhost:8080>

### Updates

To update we suggest you use keep a repository in the `vagrant` directory which is shared among the host and guest machine and available at `/vagrant` on the guest machine. Then you can work on the files in the host machine, and push them to the bare repository inside the guest machine, emulating a production environment as close as possible. You could also host your website in the vagrant directory and have your changes immediately available.

#### git push setup

ssh to your waymarkedtrails machine:

    vagrant ssh

Setup your repository to work on:

    cd /vagrant
    git clone ~/waymarked-trails-site.git

You can now work on the code either on your host machine or in the virtual machine, and every time you want to make your changes active, you commit and push to the bare repository in the vagrant home directory:

    git push origin

You could also push from the host machine, but then you need to [get the ssh config](https://groups.google.com/forum/?fromgroups=#!topic/vagrant-up/B5WIfDcIRtE), and [configure ssh to use the insecure key](http://superuser.com/questions/232373/tell-git-which-private-key-to-use).

#### Serve from vagrant directory

To commit and push every time you want to see your changes can be quite time consuming and redundant and uneccesary, but serving directly from your repository in `/vagrant` is easy. To test with the Django development server simply follow the "Test your setup" section of [[Installation]] (remember to change the paths), and to test with apache you can enable the wt-test-vagrant apache virtual host settings:

    cd /vagrant/waymarked-trails-site
    cp /srv/www/wt-test/last_update .
    sudo a2dissite wt-test
    sudo a2ensite wt-test-vagrant
    sudo service apache2 restart

## Making of the box

The box was made approximately according to [making a vagrant box](https://github.com/WNRI/route.is/wiki/Making-a-vagrant-box), and source files are hosted on [WNRI/wt-vagrant](https://github.com/WNRI/wt-vagrant).

## State of the software in the box

The box was made in the beginning of October 2012, and thus the Ubuntu server is still beta, and the OSM database is from that time. The OSM database is limited to Norway, and so you will need to zoom in on Norway to see any data.

Be aware that this box probably has a fair amount of cruft and redundant software because it was made by first updating a precise32 box to quantal, and then installing Waymarked Trails wasn't as straight-forward as it should have been. A leaner box based on Debian Wheezy would be much appreciated.