Welcome to the myELK-Stack-Tutorial wiki!

## **Step 0: Install Java**

ElasticSearch and Logstash currently require version 8 or higher of Java. The tools are then downloaded with the Apt commands. <br>

`$ sudo add-apt-repository ppa :webupd8team/java` <br>
`$ sudo apt-get update`

We install Java 8 from the PPA webupd8 repository. We can check the version with the following command: <br>

`$ sudo apt-get install oracle-java8-installer`

// 

# **Step 1: Install Elastic Search**

ElasticSearch uses a GPG public key that must be available on the server before it installs Elastic Search.

`wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -` <br>


This authentication key verifies the downloaded package. If Elastic tools are already installed, this step is not necessary.
<br>
Added the elastic 5.x repository to the source.list.d directory.
<br>
`echo "deb https://artifacts.elastic.co/packages/5.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elk.list`
<br>

Then you can install ElasticSearch database
`sudo apt-get update` <br>
`sudo apt-get install -y elasticsearch` <br>

# **Step 2: Configuring ElasticSearch**

Once ElasticSearch is correctly installed. Go to the configuration directory (cd / etc / elasticsearch /) to configure the elasticsearch.yml configuration file

➢ vim elasticsearch.yml
We can proceed to enable memory lock (see line 43).
`bootstrap.memory_lock: true`

➢ vim /usr/lib/systemd/system/elasticsearch.service
Remove the following comment:
`LimitMEMLOCK = infinity`

➢ vim / etc / default / elasticsearch
See line 60:
`MAX_LOCKED_MEMORY = unlimited`


➢ vim elasticsearch.yml
`network.host: localhost` <br>
`http.port: 9200`



These are security configurations. External access to the ElasticSearch instance (port 9200) is restricted. This makes it impossible to read our data or interrupt ElasticSearch's operation via the http API.
After editing the file: 

`sudo systemctl daemon-reload`
`sudo systemctl enable elasticsearch`
`sudo systemctl start elasticsearch`


# **Step 3 : Installing Logstash**

Start with:

`sudo apt-get install logstash`

Next two possible steps: Generate SSL certificates and Logstash data pipeline configuration.


Generate certificates: Creating an SSL certificate is useful for Filebeat (log collection tool) to verify the identity of the ELK Server.

`sudo mkdir -p /etc/pki/tls/certs` <br>
`sudo mkdir /etc/pki/tls/private`

It is necessary to create the directories where will be stored the certificates and the private key.
<br>

Two options are possible again: If a DNS configuration is present then it can be used to resolve the IP address of the ELK server (see option A). Otherwise we will use directly the IP address of the ELK server (see option B). <br>

### Option A : <br>
In `Vim /etc/hosts` add the server IP and Hostname (CN)
Don't forget in `cd /etc/pki/tls` :  <br>
`sudo openssl req -subj '/CN=server.local /' -x509 -days 365 -batch -nodes -newkey rsa:2048 -keyout private/logstash-forwarder.key –out certs/logstash-forwarder.crt` 


### Option B : <br>
Adding the private IP address of the ELK server in a field of the SSL certificate file. <br>
In `sudo vi /etc/ssl/openssl.cnf` change subjectAltName = IP: X.X.X.X
Don't forget in `cd /etc/pki/tls` :  <br>
`sudo openssl req -subj '/CN=server.local /' -x509 -days 365 -batch -nodes -newkey rsa:2048 -keyout private/logstash-forwarder.key –out certs/logstash-forwarder.crt` 

# **Step 4 : Configuring Logstash**

The Logstash configuration files are in JSON format and can be found in: "/etc/logstash/conf.d". These configuration files have 3 parts: Inputs, Filters and Outputs.

Create the config file `sudo vi /etc/logstash/conf.d/02-beats-input.conf` ( I added an example in this rep)

Then:
`sudo service logstash restart`
`sudo update-rc.d logstash defaults 96 9`


# **Step 5: Installing and configuring Kibana**

As usual : `sudo apt-get install –y kibana` 

Edit `nano /etc/kibana/kibana.yml`, 
By default, Kibana listens on localhost, so you have to change this to the IP address of the machine. Add the ElasticSearch URL `elasticsearch.url: "http://localhost:9200"`
After edit, 

`systemctl start kibana`
`systemctl enable kibana`

Access Kibana with `http://@ip:5601/` or `http://server-name:5601`



## You can add some security to Kibana with Nginx ! 

Install Nginx as usual with `sudo apt-get install -y nginx apache2-utils`
Go to `cd /etc/nginx/` then `vim sites-available/kibana`
Edit your security configuration ( I added an example in this rep)

Then: `sudo htpasswd -c /etc/nginx/.kibana-user admin` and TYPE YOUR _secure_ PASSWORD
Finally, `ln -s /etc/nginx/sites-available/kibana /etc/nginx/sites-enabled/`
`nginx -t`
`systemctl enable nginx`
`systemctl restart nginx`


