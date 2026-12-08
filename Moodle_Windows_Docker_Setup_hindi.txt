MOODLE 5.3 SETUP: WINDOWS + WSL2 + DOCKER DESKTOP (sirf local testing ke liye)
==============================================================================
Har step order mein karein. "CHECK" pass na ho to aage mat badhein.
Agar C:\moodle-local pehle se bana hai (purana try), to pehle help maangein.

STEP 0: ZAROORI CHEEZEIN
- Windows 10 (22H2) ya 11, 64-bit
- 8 GB RAM, 10 GB+ free disk, internet
- BIOS mein Virtualization ON
  CHECK: Task Manager > Performance > CPU > "Virtualization: Enabled"

STEP 1: WSL2
Start menu > PowerShell > right click > Run as administrator:

wsl --install

PC restart karein. Phir:

wsl --update

STEP 2: DOCKER DESKTOP
docker.com se Docker Desktop install karke open karein.
Settings > General > "Use the WSL 2 based engine" ON.
Nayi PowerShell window kholein:

docker info
docker compose version

CHECK: dono bina error ke chalein.

STEP 3: MOODLE DOWNLOAD
PowerShell:

mkdir C:\moodle-local

https://download.moodle.org/releases/latest/ se Moodle 5.3 ka ZIP download karein.
Zip ko C:\moodle-local mein extract karein. Folder aisa hona chahiye:
C:\moodle-local\moodle\public

Test-Path C:\moodle-local\moodle\public\index.php
Test-Path C:\moodle-local\moodle\config-dist.php

CHECK: dono True. False ho to shayad moodle\moodle ban gaya hai; andar wala folder upar le aayein.

STEP 4: DOCKERFILE BANAYEIN
Neeche ka POORA block (@' se lekar last line tak) copy karke PowerShell mein paste karein, Enter dabayein.

$f = @'
FROM php:8.3-apache
RUN apt-get update && apt-get install -y --no-install-recommends libpng-dev libjpeg-dev libfreetype6-dev libzip-dev libicu-dev libxml2-dev unzip \
    && rm -rf /var/lib/apt/lists/* \
    && docker-php-ext-configure gd --with-freetype --with-jpeg \
    && docker-php-ext-install -j"$(nproc)" mysqli gd zip intl soap exif opcache \
    && a2enmod rewrite
ENV APACHE_DOCUMENT_ROOT=/var/www/html/public
RUN sed -ri -e 's!/var/www/html!${APACHE_DOCUMENT_ROOT}!g' /etc/apache2/sites-available/*.conf /etc/apache2/apache2.conf /etc/apache2/conf-available/*.conf
RUN printf '<Directory /var/www/html/public>\n  AllowOverride All\n  Require all granted\n  DirectoryIndex index.php\n  FallbackResource /r.php\n</Directory>\n' > /etc/apache2/conf-available/moodle.conf && a2enconf moodle
RUN printf 'max_input_vars=5000\nupload_max_filesize=100M\npost_max_size=100M\nmemory_limit=512M\n' > /usr/local/etc/php/conf.d/moodle.ini
RUN mkdir -p /var/moodledata && chown -R www-data:www-data /var/moodledata
'@
[IO.File]::WriteAllText("C:\moodle-local\Dockerfile", $f)

STEP 5: DOCKER-COMPOSE FILE
Poora block paste karein:

$f = @'
services:
  db:
    image: mariadb:11.4
    environment:
      MARIADB_ROOT_PASSWORD: RootPassword@123
      MARIADB_DATABASE: moodle
      MARIADB_USER: moodleuser
      MARIADB_PASSWORD: StrongPassword@123
    command: --character-set-server=utf8mb4 --collation-server=utf8mb4_unicode_ci
    volumes:
      - db_data:/var/lib/mysql
    healthcheck:
      test: ["CMD", "healthcheck.sh", "--connect", "--innodb_initialized"]
      interval: 5s
      timeout: 5s
      retries: 30
    restart: unless-stopped
  moodle:
    build: .
    depends_on:
      db:
        condition: service_healthy
    ports:
      - "127.0.0.1:8080:80"
    volumes:
      - ./moodle:/var/www/html
      - moodle_data:/var/moodledata
    restart: unless-stopped
volumes:
  db_data:
  moodle_data:
'@
[IO.File]::WriteAllText("C:\moodle-local\docker-compose.yml", $f)

STEP 6: CONFIG.PHP
Poora block paste karein:

$f = @'
<?php
unset($CFG);
global $CFG;
$CFG = new stdClass();
$CFG->dbtype    = 'mariadb';
$CFG->dblibrary = 'native';
$CFG->dbhost    = 'db';
$CFG->dbname    = 'moodle';
$CFG->dbuser    = 'moodleuser';
$CFG->dbpass    = 'StrongPassword@123';
$CFG->prefix    = 'mdl_';
$CFG->dboptions = array('dbcollation' => 'utf8mb4_unicode_ci');
$CFG->wwwroot   = 'http://localhost:8080';
$CFG->dataroot  = '/var/moodledata';
$CFG->admin     = 'admin';
$CFG->directorypermissions = 0775;
$CFG->routerconfigured = true;
require_once(__DIR__ . '/lib/setup.php');
'@
[IO.File]::WriteAllText("C:\moodle-local\moodle\config.php", $f)

STEP 7: START
cd C:\moodle-local
docker compose up -d --build

Pehli baar 10-20 minute lag sakte hain.

docker compose ps

CHECK: db "healthy" aur moodle "Up".

STEP 8: LIBRARIES CHECK
Test-Path C:\moodle-local\moodle\vendor\autoload.php

True aaye to Step 9. False aaye to ye chalayein, phir dobara check karein:

docker run --rm -v C:\moodle-local\moodle:/app composer install --no-dev --classmap-authoritative --ignore-platform-reqs

STEP 9: DATABASE INSTALL (ek hi line hai; dheere ho sakta hai)

docker compose exec -u www-data moodle php /var/www/html/admin/cli/install_database.php --agree-license --fullname="My Local Moodle" --shortname="Moodle" --adminuser="admin" --adminpass="Admin@12345" --adminemail="admin@example.com"

CHECK: end mein success message.

STEP 10: LOGIN
Browser: http://localhost:8080
Username: admin
Password: Admin@12345

ROZ KE COMMANDS (pehle: cd C:\moodle-local)
Start:  docker compose up -d
Stop:   docker compose stop
Logs:   docker compose logs moodle
Cron:   docker compose exec -u www-data moodle php /var/www/html/admin/cli/cron.php
DELETE ALL DATA (soch kar): docker compose down -v

PROBLEM AAYE TO
- docker info error: Docker Desktop open karein.
- Port 8080 busy: docker-compose.yml aur config.php dono mein 8080 ko 8081 karein, phir docker compose up -d
- Site slow: Windows folder se chalane par normal hai.
- Koi aur error: command, poora error, aur "docker compose logs" ka output bhejein.

Ye passwords aur setup live server ke liye NAHI hain.
