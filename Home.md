Welcome to the CakePhpEnv wiki!

手順メモ

    bundle install --path vendor/bundle

    bundle exec knife solo init chef-repo


    bundle exec knife cookbook create mysql_server -o site-cookbooks/
    bundle exec knife cookbook create mysql_client -o site-cookbooks/
    bundle exec knife cookbook create customphp -o site-cookbooks/
    bundle exec knife cookbook create cakephp -o site-cookbooks/

    bundle exec berks vendor cookbooks


    vagrant reload --provision

CentOS

    systemctl start httpd
    systemctl enable httpd

    sudo vi /etc/httpd/conf/httpd.conf
    ・DocumentRootの変更
    ・<Directory "/var/www">の変更

    sudo vi /etc/firewalld/zones/public.xml
    <service name = "http"/>を追加    