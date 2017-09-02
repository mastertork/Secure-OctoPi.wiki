##  Testing Access

There are multiple ways to setup access from the web.  I would suggest using a Dynamic DNS service as most likely you don't have a static IP address assigned from your *ISP*.  But first lets test and make sure this all works!

Go to [Whats My IP](http://www.whatsmyip.org/) to find out the *public IP address your ISP assigned you**.  It will be something weird that does not match your normal IP addressing scheme.  Just point your browser at 
```
https://<your ip address>
```
this should prompt you for the user name and password you setup for HAProxy.  Once you successfully login you should see your OctoPi interface. **FINALLY!!**

##  Setting Up a Dynamic DNS

I will right more on this in the future.  For now is suggest using [Duck DNS](http://www.whatsmyip.org/)  they have instructions for setting it up on the Raspberry Pi [here](https://www.duckdns.org/install.jsp), chose `Pi` under the operating system.