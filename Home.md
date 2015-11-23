#mod_auth_env

mod_auth_env provides the ability to specify the name of the Apache remote user based on internal Apache environment variables available at the time of the Apache authentication verification step occurs, or to set the Apache remote user to always be some literal string. In other words it is a way to do "fake" Apache authentication. The specifically ensures that mod_GnuTLS is load first, so that Variables from GnuTLS client certificate verification can be used to specific the Apache authenticated user.

This module was created for the Freedombox Project to allow the Freedombox managed web applications to recognize remote users who authenticate with SSL Client certificates derived from their PGP keys. The [monkeysphere project](http://web.monkeysphere.info/) and the [mod_gnutls project](https://mod.gnutls.org/) combined provide everything you need to 1) create personal client SSL certificates based on your personal PGP, and 2) verify the SSL Client certificate key presented to the server is trusted based on the PGP web of trust using the Monkeysphere Validation agent. Unfortunately once the SSL client client certificate is verified and a SSL/TLS tunnel is built, Apache's native authentication mechanism does not have the ability to set the REMOTE_USER variable based on the identity information contained in the SSL certificate. Web applications could be modified to pull the remote user's identity from environmental variables but each web application would need to be modified to work specifically with PGP derived SSL Client certificates. You can see a [demo](https://demo.monkeysphere.info/) of this setup from the Monkeysphere developers.

Similar functionality is provide as part of Apache httpd when using mod_ssl using [AuthBasicFake](https://httpd.apache.org/docs/trunk/es/mod/mod_auth_basic.html#authbasicfake) and [FakeBasicAuth](https://httpd.apache.org/docs/trunk/es/mod/mod_ssl.html#ssloptions). mod_ssl does not provide a tie in with monkeysphere validation agent to validate the client certificate based on the PGP web of trust, and the AuthBasicFake functionality is tied specifically to mod_ssl.

The use of the module is not limited to populating REMOTE_USER based on mod_gnutls provided environmental variables. You can use this module to populate REMOTE_USER with any environmental variable available at the time the Apache Authentication phase occurs. For instance you could use it to automatically log a remote user in with a username set as their IP address. You can also use it to force all remote users to have the exact same REMOTE_USER name such as "demo." Since this module is about as simple as a practical apache authentication modules get, this is probably a good learning example to create your own custom apache authentication module.

## download and install

You can download the code from Github (https://github.com/matujo/mod_auth_env).

    git clone https://github.com/matujo/mod_auth_env.git

The source code is compiled and installed by apxs2 (from apache2-dev), like so:

    sudo apxs2 -c -i mod_auth_env.c

You will need to configure apache to load the module. Create /etc/apache2/mods-available/auth_env.load

The contents of the auth_env.load file are

    LoadModule auth_env_module /usr/lib/apache2/modules/mod_auth_env.so


Enable the module

    sudo a2enmod auth_env


Configure mod_auth_env to use a variable from mod_gnu_tls to specify the REMOTE USER:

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

#Monkeypshere & Client SSL Authentication
You can find complete instructions on creating a client SSL certificate based on your PGP key, and configuring the monkeysphere validation agent on the server at the [Freedombox's wiki.](https://wiki.debian.org/FreedomBox/ConfiguringModGnuTLS)