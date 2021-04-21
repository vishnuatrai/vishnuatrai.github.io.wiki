
rm -rf ~/.rvm/usr/ssl/man

rvm pkg install openssl 

rvm requirements run 

rvm remove 2.0.0 

rvm install 2.0.0 --with-openssl-dir=$HOME/.rvm/usr



git clone <url>

git checkout source

rake generate

rake preview

git clone git@github.com:vishnuatrai/vishnuatrai.github.io.git _deploy

rake gen_deploy