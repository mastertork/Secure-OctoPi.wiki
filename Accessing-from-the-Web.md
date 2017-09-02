##  Testing Access

There are multiple ways to setup access from the web.  I would suggest using a Dynamic DNS service as most likely you don't have a static IP address assigned from your *ISP*.  But first lets test and make sure this all works!

Go to [Whats My IP](http://www.whatsmyip.org/) to find out the *public IP address your ISP assigned you**.  It will be something weird that does not match your normal IP addressing scheme.  Just point your browser at 
```
https://<your ip address>
```
You will most likely be faced with a big warning stating that the site may not be secure.  This is quite normal and expected.  The reason being is that our SSL certificate is self signed, and not issued by a Certifying Authority.  I will most likely be writing further instructions on how to add [Lets Encrypt](https://letsencrypt.org/) to HAProxy so we can use a legitimate signed SSL certificate.  But for now a self signed certificate will do, we still get the encryption we are looking for.  So click `trust this site anyways` or something of the like depending on your browser. This should bring you to a prompt asking you for the user name and password you setup for HAProxy.  Once you successfully login you should see your OctoPi interface. **FINALLY!!**

##  Setting Up a Dynamic DNS

I will write more on this in the future.  For now is suggest using [Duck DNS](http://www.whatsmyip.org/)  they have instructions for setting it up on the Raspberry Pi [here](https://www.duckdns.org/install.jsp), chose `Pi` under the operating system.