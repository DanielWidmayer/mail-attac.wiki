## Mail-in-a-Box setup
To set up a mailserver with Mail-in-a-Box you need a Domain and a virtual machine hosted somewhere on the internet. We used AWS as our cloud provider because of our free student access but you can probably choose any provider you like or host it on your own server. **Note:** If you decide to use AWS as your provider you will need to send them a request to remove their mailing restrictions, because AWS blocks port 25 (SMTP) by default to prevent spam.  
After following this Guide (https://mailinabox.email/guide.html) to set up the mailserver we installed Rspamd.  

**Disclaimer:** When we first started this project we managed to install Rspamd with MiaB so that if you send a real mail it would get passed to Rspamd. But since then our first virtual machine ran out of "free-time" due to inactivity and we had to start a new one where we didn't manage to make Rspamd and MiaB work together again. But since you don't need to use MiaB and every Mailservice that can work with Rspamd should theoretically be fine, it shouldn't be a problem.

## Rspamd installation
Please refer to this [Guide](https://rspamd.com/downloads.html) on how to install Rspamd on different systems.  
The functionality of Rspamd can be expanded by adding external services. To do this you need to modify `external_services.conf` which by default can be found at `/etc/rspamd/local.d/external_services.conf`. We edited this file in regards to the [documentation](https://rspamd.com/doc/modules/external_services.html#oletools-specific-details):
```
# local.d/external_services.conf

# using oletools olefy architecture for our service
oletools {
  
  # define TCP port
  servers = "127.0.0.1:10050"

  # flag wheter or not to scan mime parts
  scan_mime_parts = true;
  #scan_text_mime = true; 
 
  # define regexp
  mime_parts_filter_regex {
    HTML = "html";
    TXT = "text";
    ZIP = ".zip";
    7Z = ".7z";
    TAR = ".tar*";
    RAR = ".rar";
  }
}
```
## Olefy configuration
The file `etc/olefy.conf` can be edited to change some behaviour of the olefy service. These values don't need to be changed but are worth mentioning.