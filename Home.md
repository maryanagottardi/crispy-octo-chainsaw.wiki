Welcome to the crispy-octo-chainsaw wiki!
PASSO A PASSO GIT HUB:

Welcome to Git (version 1.8.0-preview20121022)
Run 'git help git' to display the help index.
Run 'git help <command>' to display help for specific commands.
631510309@SALA604-24 ~
$ echo # crispy-octo-chainsaw >> README.md
631510309@SALA604-24 ~
$ git init
Initialized empty Git repository in C:/Users/631510309/.git/
631510309@SALA604-24 ~ (master)
$ ls
Ambiente de impress??o
Ambiente de rede
AppData
Configura????es locais
Contacts
Cookies
Dados de aplicativos
Desktop
Documents
Downloads
Favorites
Links
Menu Iniciar
Meus documentos
Modelos
Music
NTUSER.DAT
NTUSER.DAT{016888bd-6c6f-11de-8d1d-001e0bcde3ec}.TM.blf
NTUSER.DAT{016888bd-6c6f-11de-8d1d-001e0bcde3ec}.TMContainer00000000000000000001
.regtrans-ms
NTUSER.DAT{016888bd-6c6f-11de-8d1d-001e0bcde3ec}.TMContainer00000000000000000002
.regtrans-ms
Pictures
Recent
Saved Games
Searches
SendTo
Videos
ntuser.dat.LOG1
ntuser.dat.LOG2
ntuser.ini
ntuser.pol
631510309@SALA604-24 ~ (master)
$ rn -
sh.exe": rn: command not found
631510309@SALA604-24 ~ (master)
$ rm -Rf .git
631510309@SALA604-24 ~
$ git status
fatal: Not a git repository (or any of the parent directories): .git

631510309@SALA604-24 ~
$ git clonehttps://github.com/maryanagottardi/crispy-octo-chainsaw.git
git: 'clonehttps://github.com/maryanagottardi/crispy-octo-chainsaw.git' is not a
 git command. See 'git --help'.

631510309@SALA604-24 ~
$ git clone https://github.com/maryanagottardi/crispy-octo-chainsaw.git
Cloning into 'crispy-octo-chainsaw'...
error: The requested URL returned error: 404 while accessing https://github.com/
maryanagottardi/crispy-octo-chainsaw.git/info/refs?service=git-upload-pack
fatal: HTTP request failed

631510309@SALA604-24 ~
$ git config -l
core.symlinks=false
core.autocrlf=true
color.diff=auto
color.status=auto
color.branch=auto
color.interactive=true
pack.packsizelimit=2g
help.format=html
http.sslcainfo=/bin/curl-ca-bundle.crt
sendemail.smtpserver=/bin/msmtp.exe
diff.astextplain.textconv=astextplain
rebase.autosquash=true
http.proxy=http://192.168.0.1:8080
https.proxy=https://192.168.0.1:8080

631510309@SALA604-24 ~
$ git config --global https.proxy http://192.168.7.253:8080

631510309@SALA604-24 ~
$ git clone https://github.com/maryanagottardi/crispy-octo-chainsaw.git
Cloning into 'crispy-octo-chainsaw'...
error: The requested URL returned error: 404 while accessing https://github.com/
maryanagottardi/crispy-octo-chainsaw.git/info/refs?service=git-upload-pack
fatal: HTTP request failed

631510309@SALA604-24 ~
$ git config --global http.proxy http://192.168.7.253:8080

631510309@SALA604-24 ~
$ git clone http//github.com/maryanagottardi/crispy-octo-chainsaw.git
fatal: repository 'http//github.com/maryanagottardi/crispy-octo-chainsaw.git' do
es not exist

631510309@SALA604-24 ~
$ git clone http://github.com/maryanagottardi/crispy-octo-chainsaw.git
Cloning into 'crispy-octo-chainsaw'...
warning: You appear to have cloned an empty repository.
