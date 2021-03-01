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

**Note**: If you change any of these config-files you will have to reload the service with `systemctl daemon-reload`.

## Add wwwordlist
If you didn't already install the **requirements.txt** mentioned in the previous section you can either install it with `pip install -r requirements.txt` or install bs4 manually with `pip install beautifulsoup4` as wwwordlist uses this library.  
Then you should copy the `wwwordlist.py` file to the same folder as the oletools handler `/usr/local/bin`.

## oletools handler
This is the part where we replaced the original oletools functionality with our code. You can find it inside the `olefy.py` file if you search for the **oletools()**-function. Feel free to change and adjust this function to your needs but remember to restart (`systemctl restart olefy`) the service if you've made changes.
```
# calling oletools
def oletools( stream, tmp_file_name, lid ):
    if olefy_min_length > stream.__len__():
        logger.error('{} {} bytes (Not Scanning! File smaller than {!r})'.format(lid, stream.__len__(), olefy_min_length))
        out = b'[ { "error": "File too small" } ]'
    else:
        tmp_file = open(tmp_file_name, 'wb')
        tmp_file.write(stream)
        tmp_file.close()

        # get file mime type with libmagic
        file_magic = magic.Magic(mime=True, uncompress=True)
        file_mime = file_magic.from_file(tmp_file_name)
        logger.info('{} {} (libmagic output)'.format(lid, file_mime))

        # placeholders for temporary files
        wordlist_file = '/tmp/{}-wordlist'.format(lid.strip('<>'))
        archive_file = '/tmp/{}-archive'.format(lid.strip('<>'))
        hash_file = '/tmp/{}-hash'.format(lid.strip('<>'))

        # check mime of stream for plain or text, this should be the mailtext
        if 'plain' in file_mime or 'text' in file_mime:
            try:
                logger.debug('Mail-body: {}'.format(stream.decode('utf-8','ignore')))
                # extract the wordlist from the mailtext
                wordlist = wwwordlist.runwwwordlist(stream.decode('utf-8', 'ignore'),'mailfile')
                # write wordlist to file
                if os.path.isfile(wordlist_file) == False:
                    wFile = open(wordlist_file, 'w')
                    for word in wordlist:
                        wFile.write(word + '\n')
                    wFile.close()
            except Exception as e:
                logger.debug('An Error Occured!: ' + str(e))

            if os.path.isfile(archive_file):
                logger.info('archive file found')
                # JOHN THINGS
                try:
                    jobj = subprocess.run(['bash', '-c', john_path+'john --wordlist="%s" %s'%(wordlist_file, hash_file)], stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
                    logger.debug(jobj.stdout.decode('UTF-8'))
                    if jobj.stderr:
                        logger.debug(jobj.stderr.decode('UTF-8'))
                    pw = subprocess.run([john_path+'john', '--show', hash_file], stdout=subprocess.PIPE)
                    pw = pw.stdout.decode('UTF-8').split(':')[1].split('\n')[0]
                    logger.info(pw)
                except Exception as e:
                    logger.debug('An Error Occured: ' + str(e))
            else: logger.info('archive file not found')

        # if the mime was not text or html it should be an archive type
        else:
            # check if archive file already exists, perform zip2john if it does not
            if os.path.isfile(archive_file) == False:
                try:
                    #logger.info(stream)
                    aFile = open(archive_file, 'wb')
                    aFile.write(stream)
                    aFile.close()
                    cobj = None
                    # make archive john-readable, you need to check for every supported archive format because john uses different functions for them
                    if stream[:6] == b'\x37\x7A\xBC\xAF\x27\x1C': #7z
                        cobj = subprocess.run(['bash', '-c', john_path+'7z2john.pl %s > %s'%(archive_file, hash_file)], stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
                    elif stream[:6] == b'\x52\x61\x72\x21\x1A\x07': #rar
                        cobj = subprocess.run(['bash', '-c', john_path+'rar2john %s > %s'%(archive_file, hash_file)], stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
                    elif stream[:4] == b'\x50\x4B\x03\x04': #zip
                        cobj = subprocess.run(['bash', '-c', john_path+'zip2john %s > %s'%(archive_file, hash_file)], stdout=subprocess.PIPE, stderr=subprocess.STDOUT)
                    if cobj.stderr:
                        logger.debug(cobj.stderr.decode('UTF-8'))
                except Exception as e:
                    logger.debug('Error: ' + str(e))

            # check if wordlist already exists, try to crack password if it exists
            if os.path.isfile(wordlist_file):
                try:
                    if olefy_loglvl < 20:
                        with open(wordlist_file, 'r') as wlf:
                            words = wlf.read()
                        logger.debug('Words from wordlist-file: {}:'.format(words))
                    # JOHN THINGS
                    jobj = subprocess.run(['bash', '-c', john_path+'john --wordlist="%s" %s'%(wordlist_file, hash_file)], stdout=subporcess.PIPE, stderr=subprocess.STDOUT)
                    logger.debug(jobj.stdout.decode('UTF-8'))
                    if jobj.stderr:
                        logger.debug(jobj.stderr.decode('UTF-8'))
                    pw = subprocess.run([john_path+'john', '--show', hash_file], stdout=subprocess.PIPE)
                    pw = pw.stdout.decode('UTF-8').split(':')[1].split('\n')[0]
                    logger.info(pw)
                except Exception as e:
                    logger.debug('{}'.format(str(e)))

            else: logger.info('wordlist file not found')

    # logger.debug('{} response: {}'.format(lid, out.decode('utf-8', 'ignore')))
    return b'\t\n\n\t'
```