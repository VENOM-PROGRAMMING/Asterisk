Setp I.

sudo apt update
sudo apt upgrade
sudo apt install wget   -> 
                            build-essential – compilator + make
                            libxml2-dev – XML support
                            libncurses5-dev – CLI/menus
                            uuid-dev – UUID support
                            libjansson-dev – JSON (ARI)
                            libsrtp2-dev – SRTP
                            libssl-dev – OpenSSL / TLS
                            libedit-dev – readline / CLI
                            libsqlite3-dev – SQLite optional
                            libspeex-dev / libspeexdsp-dev – codec Speex
                            libopus-dev – codec Opus
                            libgsm1-dev – codec GSM
                            libiksemel-dev – XMPP (op?ional)

Step II .

cd usr/src/
wget https://downloads.asterisk.org/pub/telephony/asterisk/asterisk-20-current.tar.gz
tar zxvf asterisk-20-current.tar.gz
rm -rf  asterisk-20-current.tar.gz

( check : PJPROJECT, OpenSSL, SRTP, CRYPTO și libjansson. )

cd asterisk-20-current
./configure
make menuconfig
make
sudo make install
sudo make config
sudo asterisk -rvvv




verificare: 
asterisk -rx "module load res_srtp.so"
asterisk -rx "module show like srtp"


Step III .

cd /etc/asterisk:

    ari.conf
        [general]
        enabled = yes
        pretty = yes

        [asterisk_user]
        type = user
        password = mypassword
        read_only = no
    
    
    pjsip.conf
        [transport-udp]
        type=transport
        protocol=udp
        bind=0.0.0.0


        [signalwire-auth]
        type=auth
        auth_type=userpass
        username=USERNAME
        password=PASSWORD

        ; ===== Identitate SignalWire =====
        [signalwire-aor]
        type=aor
        contact=sip:xxxxxxxx@hetwell-properties-995e22e79505.sip.com
        max_contacts=1

        ; ===== Endpoint SignalWire =====
        [signalwire-endpoint]
        type=endpoint
        transport=transport-udp
        context=from-signalwire
        disallow=all
        allow=ulaw
        outbound_auth=signalwire-auth
        aors=signalwire-aor
        media_encryption=sdes
        media_encryption_optimistic=no

        ; ===== Registration SignalWire =====
        [signalwire-reg]
        type=registration
        outbound_auth=signalwire-auth
        server_uri=sip:hetwell-properties-995e22e79505.sip.com
        client_uri=sip:xxxxxxxx@hetwell-properties-995e22e79505.sip.com
        contact_user=xxxxxxxx
        retry_interval=60
        forbidden_retry_interval=600
        expiration=3600

        ; ===== Identify SignalWire =====
        [signalwire-identify]
        type=identify
        endpoint=signalwire-endpoint
        match=hetwell-properties-995e22e79505.sip.com  

    extensions.conf
        [from-signalwire]
            exten => _X.,1,NoOp(Incoming call on ${EXTEN} from ${CALLERID(num)})
            same => n,Stasis(my-app)
            same => n,Hangup()

    http.conf
        [general]
        enabled = yes
        bindaddr = 0.0.0.0
        bindport = 8088



Step IV .
    ARI_URL=http://xx.xx.xx.xxx:8088
    ARI_USER=asterisk_user
    ARI_PASS=mypassword
    STASIS_APP=my-app

    const AriClient = require('ari-client');
    AriClient.connect(ARI_URL, ARI_USER, ARI_PASS)
    .then(client => {
        console.log('✅ Connected to ARI');
        client.on('StasisStart', async (event, channel) => handleCall(event, client, channel));
        client.on('StasisEnd', (event, channel) => {
            console.log(`📴 Call ended for channel ${channel.protocol_id}`);
        });
        client.on('disconnect', () => {
        if (!isShuttingDown) {
            console.log('⚠️ ARI disconnected!');
        }
        });
        client.start(STASIS_APP);
        console.log(`🚀 Stasis app '${STASIS_APP}' started`);
        const shutdown = () => {
        isShuttingDown = true;
        console.log('🛑 App is shutting down...');
        process.exit(0);
        };
        process.on('SIGINT', shutdown);
        process.on('SIGTERM', shutdown);
    })
    .catch(err => {
        console.error('❌ Failed to connect to ARI:', err);
    });

