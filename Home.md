# Welcome to the mail-attac wiki!

The idea of this project is based on the circumstance that an ever increasing amount of malware is being sent by mails that are password-protected. This way many usual attempts to scan mails for malware fail because the files are encrypted and cannot be scanned properly. This poses a major security risk for companies and private households.

The solution to this threat should therefore follow some basics steps. First after receiving the mail it should be split into mail text and attachments. The mail text should then be parsed to generate a wordlist that presumably contains the desired password. This whole approach only works for mails where the password is part of the mail text, as this is also probably the most common way you would encounter one of those mails. After a wordlist has been generated the attachments should be scanned. Malware is often attached as an encrypted archive file and that's what we are looking for. Once an encrypted archive file has been detected, the file and the corresponding wordlist will be passed to the John the Ripper Software Tool to check if the encryption can be cracked with one of the words found in the mail text. On success the archive should be extracted and passed back to the malware-scan service for further investigations. 
***
## Architecture
To achieve the goals described above we used the following tools. You can always use different tools, we just settled with these because they either got recommended or because they are beginner friendly.

### Mail-in-a-Box
Mail-in-a-Box is an open source software package used to set up and configure your own mailserver. It is aimed towards unexperienced users as it provides a mostly automatic configuration. It is based on the linux OS Ubuntu (v. 18.04 LTS), built on python scripts and implements many well known services such as Postfix, Roundcube, Dovecot and many more.  
Learn more about Mail-in-a-Box here: https://mailinabox.email/

### Rspamd
Rspamd is a well known fast and free open-source spam filtering system. It offers many customizable rules, analytic algorithms and services. Every incomming message is being analyzed and tagged with a spam score. Based on this score and the user confugiration further measurements are taken. But we didn't include Rspamd because of its filtering capabilities, instead we need it because it offers a socket connection to Olefy. And Olefy allows us to easily integrate our own code.  
Learn more about Rspamd here: https://rspamd.com/doc/

### Olefy
Olefy is a python daemon designed to scan office documents for malicious macros. But the main reason we use it for is because the python module oletools, which is a part of Olefy, can be added to Rspamd as external service. This gives us easy access to the parsed elements of a mail because every text and attachment can be sent through this service. The oletools-function will be called on every element and therefore we will replace its function with our code.  
Learn more about Olefy here: https://github.com/HeinleinSupport/olefy

### wwwordlist
wwwordlist is a github project used to generate a wordlist out of text. We use it to generate the wordlist out of the mail text. We could also parse the mail text manually with regular expressions.  
wwwordlist repository: https://github.com/Zarcolio/wwwordlist

### John the Ripper
Last but not least we use JtR to try and crack the encrypted archive attachment. John the Ripper is an open-source secruity tool to investigate passwords.  
Learn more about it here: https://www.openwall.com/john/ and https://github.com/openwall/john
***
## Implementation
### Mailserver setup
To set up a mailserver with Mail-in-a-Box you need a Domain and a virtual machine hosted somewhere on the internet. We used AWS as our cloud provider because of our free student access but you can probably choose any provider you like or host it on your own server. **Note:** If you decide to use AWS as your provider you will need to send them a request to remove their mailing restrictions, because AWS blocks port 25 (SMTP) by default to prevent spam.  
After following this Guide (https://mailinabox.email/guide.html) to set up the mailserver, we installed Rspamd.

### Olefy socket configuration
The functionality of Rspamd can be expanded by adding external services. To do this you need to modify `external_services.conf` which by default can be found at `etc/rspamd/local.d/external_services.conf`. We edited this file in regards to the [documentation](https://rspamd.com/doc/modules/external_services.html#oletools-specific-details):
```
# local.d/external_services.conf

oletools {
  # this setting defines on which port olefy will listen
  servers = "127.0.0.1:10050";

  # this setting tells Rspamd to split the mail apart and send every attachment and the mail text separately
  scan_mime_parts = true;

  # Rspamd assigns a content type to every part. Parts can then be filtered by regular expressions or file extensions to only allow the 
  # desired parts to be sent to the service.
  # We tried to filter only zip archives and plain text but somehow did not achieve what we were looking for. That is why we allow every
  # file with the * wildcart.
  mime_parts_filter_regex {
    etc = ".*";
  }

  #mime_parts_filter_ext {
  #  plain = "text/plain";;
  #  html = "text/html";
  #}
}
```