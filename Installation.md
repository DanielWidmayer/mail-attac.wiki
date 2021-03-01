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
To set up olefy please follow these steps:
* install the requirements with `pip install -r requirements.txt`
* `olefy.conf` to `/etc/olefy.conf`
* `olefy.service` to `/etc/systemd/system/olefy.service`
* `olefy.py` to `/usr/local/bin/olefy.py`
* enable and unmask the service
```
systemctl daemon-reload
systemctl unmask olefy.service
systemctl enable olefy.service
```
The file `/etc/olefy.conf` can be edited to change some behaviour of the olefy service. Some of these values don't need to be changed but it's worth mentioning that they are there. We also added a 'JOHN_PATH' variable that you should change according to where you installed john.
```
# olefy socket Configuration file

 # Use comma separated list of local ip addresses
 # Set OLEFY_BINDADDRESS=  (empty) to listen on all interfaces
OLEFY_BINDADDRESS=127.0.0.1, ::1
OLEFY_BINDPORT=10050

 # systemd PrivateTmp is used. The path will be /tmp/systemd....olefy.../tmp
OLEFY_TMPDIR=/tmp

 # no command line options allowed here
OLEFY_PYTHON_PATH=/usr/bin/python3
 # no command line options allowed here
OLEFY_OLEVBA_PATH=/usr/local/bin/olevba3

 # 10:DEBUG, 20:INFO, 30:WARNING, 40:ERROR, 50:CRITICAL
OLEFY_LOGLVL=10

 # olefy will do nothing with files under MINLENGTH characters
OLEFY_MINLENGTH=10

 # 0 - do not delete tmp files, 1 - delete tmp files
 #  regardless this setting systemd will restart the service all 4h
 #  and creates a new PrivateTmp
OLEFY_DEL_TMP=1

 # 0 - do not delete tmp files when failed, 1 - delete tmp files when failed
OLEFY_DEL_TMP_FAILED=1

 # define where you unpacked and made john functions runnable
JOHN_PATH=/home/ubuntu/john-1.9.0-jumbo-1/run
```
Another file we did some changes on is the `olefy.service` wich can usually be found at `/etc/systemd/system/olefy.service`. You should probably change the 'User' and 'Group' to your user account if it's not ubuntu by default.

## Add wwwordlist
If you didn't already install the **requirements.txt** mentioned in the previous section you can either install it with `pip install -r requirements.txt` or install bs4 manually with `pip install beautifulsoup4` as wwwordlist uses this library.  
Then you should copy the `wwwordlist.py` file to the same folder as the oletools handler `/usr/local/bin`.