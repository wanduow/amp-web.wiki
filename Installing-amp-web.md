amp-web (as well as ampy, nntsc, amppki) is currently packaged for Debian Jessie, Stretch, Buster and Ubuntu 16.04 Xenial, 18.04 Bionic, 20.04 Focal. Other Linux distributions will need to install from source. Although many of the dependencies are also packaged and easy to install, the versions offered by Debian/Ubuntu are sometimes out of date so may require manual steps to install.

## Install RabbitMQ Broker

The AMP server uses a [RabbitMQ](https://www.rabbitmq.com) server to store all the incoming measurement data before it is processed. It receives the data directly from clients and persists it to disk until [nntsc](https://github.com/wanduow/nntsc) can process it and store it in a format useful for the web interface. Your distribution may package erlang and the RabbitMQ server and you are free to use those, though depending on your distribution they might be outdated. You are encouraged to use up to date versions from the official providers. On Debian/Ubuntu you can install `erlang` and `rabbitmq-server` using the [official RabbitMQ instructions](http://www.rabbitmq.com/install-debian.html).

The configuration file `/etc/rabbitmq/rabbitmq.config` will need to be updated with the location of SSL credentials that are trusted by the clients - this example assumes that you are using the `amppki` package and that the CA certificate is installed in the default location (see [Configuring amp-web](https://github.com/wanduow/amp-web/wiki/Configuring-amp-web/#installing-server-certificates) for more information). It will allow `PLAIN` connections with usernames and passwords from the local machine, but any connections from remote hosts must use SSL.

     [
      {ssl, [{versions, ['tlsv1.2']}]},
      {rabbit, [
        {tcp_listen_options,
             [binary,
             {packet,        raw},
             {reuseaddr,     true},
             {backlog,       128},
             {nodelay,       true},
             {linger,        {true, 0}},
             {exit_on_close, false}]
        },
        {tcp_listeners, [{"localhost", 5672}]},
        {ssl_listeners, [5671]},
        {ssl_options, [
                       {cacertfile,"/etc/amppki/cacert.pem"},
                       {certfile,"/etc/rabbitmq/keys/amppki-cert.pem"},
                       {keyfile,"/etc/rabbitmq/keys/amppki-key.pem"},
                       {verify,verify_peer},
                       {fail_if_no_peer_cert,true},
                       {honor_cipher_order,true},
                       {versions, ['tlsv1.2']},
                       {ciphers,[
                         {ecdhe_ecdsa,aes_256_gcm,null,sha384},
                         {ecdhe_rsa,aes_256_gcm,null,sha384},
                         {ecdhe_ecdsa,aes_128_gcm,null,sha256},
                         {ecdhe_rsa,aes_128_gcm,null,sha256},
                         {ecdhe_ecdsa,aes_256_cbc,sha384,sha384},
                         {ecdhe_rsa,aes_256_cbc,sha384,sha384},
                         {ecdhe_ecdsa,aes_128_cbc,sha256,sha256},
                         {ecdhe_rsa,aes_128_cbc,sha256,sha256}
                       ]}
                      ]},
        {auth_mechanisms, ['PLAIN', 'EXTERNAL']},
        {log_levels, [{connection, error}]},
        {ssl_cert_login_from, common_name},
        {default_user, <<"guest">>},
        {default_pass, <<"guest">>}
      ]},
      {kernel, [
    
      ]}
    ,
    % Additional config
      {amqp_client, [
        {ssl_options, [
          {versions, ['tlsv1.2']},
          {ciphers,[
            {ecdhe_ecdsa,aes_256_gcm,null,sha384},
            {ecdhe_rsa,aes_256_gcm,null,sha384},
            {ecdhe_ecdsa,aes_128_gcm,null,sha256},
            {ecdhe_rsa,aes_128_gcm,null,sha256},
            {ecdhe_ecdsa,aes_256_cbc,sha384,sha384},
            {ecdhe_rsa,aes_256_cbc,sha384,sha384},
            {ecdhe_ecdsa,aes_128_cbc,sha256,sha256},
            {ecdhe_rsa,aes_128_cbc,sha256,sha256}
          ]}
        ]}
      ]}
    ].

## Install InfluxDB

InfluxDB is used by [nntsc](https://github.com/wanduow/nntsc) to store the time series data. You'll likely need to get it from the [official site](https://portal.influxdata.com/downloads) to get a recent version:

    $ wget https://dl.influxdata.com/influxdb/releases/influxdb_1.1.1_amd64.deb
    $ sudo dpkg -i influxdb_1.1.1_amd64.deb
    $ sudo systemctl start influxdb.service

You will also need the python API bindings:

    $ sudo pip install influxdb


## Install amp-web

Install amp-web (as well as the other AMP components) from the official repository:

    sudo apt-get install curl apt-transport-https gnupg
    curl -1sLf 'https://dl.cloudsmith.io/public/wand/amp/setup.deb.sh' | sudo -E bash
    sudo apt-get install nntsc ampy amp-web amppki

Or see https://cloudsmith.io/~wand/repos/amp/setup/#formats-deb for other ways to add the repository.

The web site should be up and running, though there will be no data to display and no clients will be able to connect until further [configuration](Configuring-Amp-Web) takes place.