# Welcome to the mail-attac wiki!

The idea of this project is based on the circumstance that an ever increasing amount of malware is being sent by mails that are password-protected. This way many usual attempts to scan mails for malware fail because the files are encrypted and cannot be scanned properly. This poses a major security risk for companies and private households.

The solution to this threat should therefore follow some basics steps. First after receiving the mail it should be split into mail text and attachments. The mail text should then be parsed to generate a wordlist that presumably contains the desired password. This whole approach only works for mails where the password is part of the mail text, as this is also probably the most common way you would encounter one of those mails. After a wordlist has been generated the attachments should be scanned. Malware is often attached as an encrypted archive file and that's what we are looking for. Once an encrypted archive file has been detected, the file and the corresponding wordlist will be passed to the John the Ripper Software Tool to check if the encryption can be cracked with one of the words found in the mail text. On success the archive should be extracted and passed back to the malware-scan service for further investigations. 
***
## Architecture
To achieve the goals described above we used the following tools. You can always use different tools, we just settled with these because they either got recommended or because they are beginner friendly.

### Mail-in-a-Box (not needed!)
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


--- CODE DESCRIPTION --- To be done ...