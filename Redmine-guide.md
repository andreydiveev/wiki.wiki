# Установка redmine для debian 7.8

## Установка пакетов

**Пакеты для системы**
<pre>
apt-get install gcc build-essential zlib1g zlib1g-dev zlibc libzlib-ruby libssl-dev libyaml-dev libcurl4-openssl-dev apache2-mpm-prefork apache2-prefork-dev libapr1-dev libxslt-dev checkinstall git mc
</pre>


**Качаем и ставим ruby** - используем checkinstall чтобы вставал в качестве пакета

<pre>
cd ~
wget ftp://ftp.ruby-lang.org/pub/ruby/1.9/ruby-1.9.3-p547.tar.gz
tar xvfz ruby-1.9.3-p547.tar.gz
cd ruby-1.9.3-p547
./configure --enable-pthread --prefix=/usr/local
make && checkinstall --type=debian --install=yes --fstrans=no --pakdir='~'
</pre> 

checkinstall спрашивает шаги - прожимаем enter по всем пунктам (по дефолту)

**чекаем версию ruby**

<pre>
root@debian:~/ruby-1.9.3-p547# ruby -v
ruby 1.9.3p547 (2014-05-14 revision 45962) [x86_64-linux]
</pre>

**ставим поддержку ssl**


<pre>
cd ext/openssl/
ruby extconf.rb
make && checkinstall --type=debian --install=yes --fstrans=no --pakdir='~'
</pre>

**чекаем gem**

<pre>
root@debian:~/ruby-1.9.3-p547# gem -v
1.8.23.2
</pre>

**Ставим  гемы**

<pre>
gem install rdoc
gem install rails --no-ri --no-rdoc
</pre>

**Ставим passenger**

<pre>
gem install passenger
passenger-install-apache2-module
</pre>
__(жмём еnter -выбираем ruby)__

по окончанию обычно выдаёт сообщение
<pre>
Almost there!

Please edit your Apache configuration file, and add these lines:

   LoadModule passenger_module /usr/local/lib/ruby/gems/1.9.1/gems/passenger-5.0.16/buildout/apache2/mod_passenger.so
   <IfModule mod_passenger.c>
     PassengerRoot /usr/local/lib/ruby/gems/1.9.1/gems/passenger-5.0.16
     PassengerDefaultRuby /usr/local/bin/ruby
   </IfModule>
</pre>

ориентируемся на них (_важна версия_) - две части вывода кладём в разные файлы

кладём в _/etc/apache2/mods-available/passenger.load_

<pre>
LoadModule passenger_module /usr/local/lib/ruby/gems/1.9.1/gems/passenger-5.0.16/buildout/apache2/mod_passenger.so
</pre>

а в _/etc/apache2/mods-available/passenger.conf_ вторую часть плюс добавляем строку _"PassengerDefaultUser www-data"_
<pre>
<IfModule mod_passenger.c>
     PassengerRoot /usr/local/lib/ruby/gems/1.9.1/gems/passenger-5.0.16
     PassengerDefaultRuby /usr/local/bin/ruby
     PassengerDefaultUser www-data
   </IfModule>
</pre>

**включаем модуль**
<pre>
a2enmod passenger
service apache2 restart

</pre>

**качаем нужный redmine** на http://www.redmine.org/projects/redmine/wiki/Download
я взял свежий http://www.redmine.org/releases/redmine-3.1.0.tar.gz

**распаковываем**
<pre>
cd ~
wget http://www.redmine.org/releases/redmine-3.1.0.tar.gz
mkdir /opt/
tar -xvf redmine-3.1.0.tar.gz -C /opt/
mv /opt/redmine-* /opt/redmine
</pre>

**ставим ещё пакеты + сам redmine**

<pre>
gem install bundler mysql2
apt-get install libmagickwand-dev libmysqlclient-dev
cd /opt/redmine
bundle install --without postgresql
</pre>

**ставим mysql-server**
при установке задаём пароль root для mysql

<pre>
apt-get install mysql-server
</pre>

**создаём базу**
<pre>
# mysql -u root -p
</pre>
<pre><code class="SQL">
create database redmine character set utf8;
create user 'redmine'@'localhost' identified by 'password';
grant all privileges on redmine.* to 'redmine'@'localhost';
flush privileges;\q
</code></pre>

**Настраиваем connection** 
<pre>
cp /opt/redmine/config/database.yml.example /opt/redmine/config/database.yml
mcedit /opt/redmine/config/database.yml
</pre>

_**+!!!крайне важны отступы - два пробела+**_
<pre>
production:
  adapter: mysql2
  database: redmine
  host: localhost
  username: redmine
  password: password
  encoding: utf8
</pre>

**делаем токен**
<pre>
rake generate_secret_token
</pre>

**создаём таблицы** - не забываем передавать окружение в переменной
<pre>
RAILS_ENV=production rake db:migrate
</pre>


**необходимые каталоги с правами**

<pre>
cd /opt/redmine
mkdir tmp tmp/pdf public/plugin_assets tmp/cache
chown -R www-data:www-data files log tmp public/plugin_assets
chmod -R 775 files log tmp public/plugin_assets
</pre>


сервер уже можно потестировать
для Redmine 2.x.x

<pre>
ruby script/rails server webrick -e production -b 0.0.0.0
</pre>

для Redmine 3.x.x

<pre>
bundle exec rails server webrick -e production -b 0.0.0.0
</pre>

заходим на сервер http://address:3000

## Создание домена

**создаём файл**
<pre>
mcedit /etc/apache2/sites-available/redmine.conf
</pre>

<pre>
<VirtualHost *:80>
 ServerName redmine.testdomain.ru
 DocumentRoot /opt/redmine/public

  RailsEnv production
  RackBaseURI /
  Options -MultiViews

</VirtualHost>
</pre>


**включаем шаблон**

<pre>
a2ensite redmine.conf
service apache2 restart
</pre>


## Настройка почты

Для  работы почты устанавливаем postfix и bsd-mailx (замена стандартному sendmail)
<pre>
apt-get install postfix bsd-mailx
</pre>
_при установке выбрать "интернет-сайт"
почтовое имя redmine.testdomain.ru_

**закрываем 25 порт снаружи**
<pre>
postconf -e "inet_interfaces = loopback-only"
service postfix reload
</pre>

копируем конфиг 
<pre>
cp /opt/redmine/config/configuration.yml.example /opt/redmine/config/configuration.yml
</pre>

**Добавляем в файл _configuration.yml_ содержимое ниже после директивы default:**
<pre>
mcedit /opt/redmine/config/configuration.yml
</pre>

+**_тут главное не нарушать отступы и не ставить табы - отступ каждой подсекции строго два пробела - иначе можно потерять несколько часов на дебаге ))_**
+

должно получится
<pre>
default:
  email_delivery:
    delivery_method: :smtp
    smtp_settings:
      address: localhost
      port: 25
      domain: redmine.testdomain.ru
      authentication: :none
      enable_starttls_auto: false
      openssl_verify_mode: 'none'
</pre>


Рестарт apache
<pre>
service apache2 restart
</pre>

Остальные настройки почты через админку(адрес отправки, шаблон письма). Там же можно отправить тестовое письмо - без наличия обратной зоны большая вероятность что письмо будет попадать в "Cпам"

## Как ставить плагины 

на примере https://bitbucket.org/bugzinga/redcase/downloads/redcase-1.0.zip
заливаем плагин в _/opt/redmine/plugins_

<pre>
cd /opt/redmine/plugins
wget https://bitbucket.org/bugzinga/redcase/downloads/redcase-1.0.zip
unzip redcase-1.0.zip
bundle install 
</pre>
для redmine 3.x.x
<pre>
rake redmine:plugins RAILS_ENV=production
</pre>

для redmine 2.x.x 
<pre>
bundle exec rake redmine:plugins NAME=redсase RAILS_ENV=production
</pre> 

## Установка тем

Самая годная тема

<pre>
cd /opt/redmine/public/themes/
git clone git://github.com/pixel-cookers/redmine-theme.git 
service apache2 restart
</pre>
Дальше тему выбираем в админке
+**Для тем и плагинов обязательно смотреть совместимость версий (2.x.x 3.x.x)**+