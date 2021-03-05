In order to test this project you don't need a mailservice, you only need the two services (Rspamd and olefy) to be up and running.  
To create a simple mail-object you can use the **sendfile.py** that we provided in /testmessages. The usage syntax would be `python3 sendfile.py "name@domain.dom" "subject xy" "mail body text" file1 file2 file3 ...` and the result will be a **mail.eml** file. You can always change those parameters to static ones as we did to make testing more comfortable. Either change the parameters to argv or define your own statics (email doesn't matter).
```
send_mail('%s@%s' % (user, host),
        #argv[1],
        ['testuser@pwcracker.email'],
        #argv[2],
        "Testing",
        #argv[3],
        "This mail text should be extracted and parsed. As a password for the possibly encrypted attached archive file we are using testword. Lets see how this goes!",
        #argv[4:]
        argv[1:]
    )
```
To then test the mail against our or your own service you can run `rspamc < mail.eml`. Afterwards you should be able to see the logs of olefy with `journalctl -u olefy -e`.

To check if your services are running you can use `systemctl status rspamd` or `systemctl status olefy`.

Another Contributor also provided a short video on how he tested our project: [![asciicast](https://asciinema.org/a/muxhHlRDHWk9QOdEvZxN3UF6H.svg)](https://asciinema.org/a/muxhHlRDHWk9QOdEvZxN3UF6H)
Credits to [Felix Bauer](https://github.com/Jack28)