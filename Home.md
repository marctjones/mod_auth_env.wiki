#mod_auth_env

mod_auth_env provides the ability to transparently specify the name of remote user based on internal environment variables available at the time of the Apache authentication verification step or a literal string. In other words it is a way to do "fake" Apache authentication and specify the remote username to be some fixed string or base the remote username on some environmental variable like the remote ip address. It specifically ensures that GnuTLS is load first, so that Variables from GnuTLS client certificate verification can be used to specific the Apache authenticated user.

Now why would you want to do this? I don't really know why. I wanted to use random variable out of client certificates. Perhaps you want to use remote IP address or something more unusual. Since this module is about as simple as a practical apache authentication modules get, this is probably a good learning example too.

## download and install

You can download the code from Github (https://github.com/matujo/mod_auth_env).
    git clone https://github.com/matujo/mod_auth_env.git

The source code is compiled and installed by apxs2 (from apache2-dev), like so:

    sudo apxs2 -c -i mod_auth_fake.c

You will need to configure apache to load the module. Create /etc/apache2/mods-available/auth_fake.load

The contents of the auth_fake.load file are

    LoadModule auth_fake_module /usr/lib/apache2/modules/mod_auth_fake.so


Enable the module

    sudo a2enmod auth_fake


Configure mod_auth_fake to use a variable from mod_gnu_tls to specify the REMOTE USER:

    <Location />
        AuthType Fake
        AuthFakeUser SSL_CLIENT_S_AN0
        #AuthFakeUser Marc
        #AuthGroupFile /etc/apache2/groups
        Require group freedombox
        #Require valid-user
        Require user RFC822NAME:mjones@softwarefreedom.org
    </Location>

Note you can use groupfile authorization as well.

Create a groupfile called /etc/apache2/groups

    freedombox: RFC822NAME:mjones@softwarefreedom.org RFC822NAME:myfriendsname@example.org
