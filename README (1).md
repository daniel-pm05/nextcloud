# Sprint 1 · Implantació de Nextcloud a PorçonsTech

Implantació de **Nextcloud** sobre la infraestructura web existent de PorçonsTech (Ubuntu Server, Apache, PHP, MySQL i WordPress), sense eliminar ni substituir WordPress.


---

## 1. Infraestructura

| Component | Ús |
|---|---|
| Ubuntu Server | Sistema operatiu del servidor |
| Apache | Servidor web que serveix WordPress i Nextcloud |
| PHP + mòduls | Execució de Nextcloud (`curl`, `gd`, `mbstring`, `intl`, `gmp`, `xml`, `imagick`, `zip`) |
| MySQL | Base de dades de Nextcloud (independent de la de WordPress) |

Nextcloud s'instal·la de manera independent a `/var/www/nextcloud`, accessible mitjançant un `Alias` d'Apache a `/nextcloud`. Les dades dels usuaris es guarden fora del directori públic, a `/var/nextcloud-data`.

---

## 2. Procediment

### 2.1 Comprovació del servidor

```bash
apache2 -v
php -v
mysql --version
sudo systemctl status apache2
sudo systemctl status mysql
```

### 2.2 Preparació de PHP

```bash
sudo apt update
sudo apt install php-curl php-gd php-mbstring php-intl php-gmp php-xml php-imagick php-zip unzip -y
sudo systemctl restart apache2
```

### 2.3 Base de dades

S'ha configurat MySQL amb el nivell d'aïllament que necessita Nextcloud (`/etc/mysql/mysql.conf.d/mysqld.cnf`, secció `[mysqld]`):

```ini
transaction_isolation = READ-COMMITTED
binlog_format = ROW
```

Creació de la base de dades i d'un usuari específic amb permisos només sobre ella:

```sql
CREATE DATABASE nextcloud CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;
CREATE USER 'nextcloud_user'@'localhost' IDENTIFIED BY 'CONTRASENYA_SEGURA';
GRANT ALL PRIVILEGES ON nextcloud.* TO 'nextcloud_user'@'localhost';
FLUSH PRIVILEGES;
```

Es fa servir un usuari propi en lloc de `root` pel principi de mínim privilegi: si Nextcloud es veu compromés, només queda exposada la seua base de dades.

### 2.4 Descàrrega i permisos

```bash
cd /tmp
wget https://download.nextcloud.com/server/releases/latest.zip
unzip latest.zip
sudo mv /tmp/nextcloud /var/www/nextcloud
sudo chown -R www-data:www-data /var/www/nextcloud

sudo mkdir -p /var/nextcloud-data
sudo chown -R www-data:www-data /var/nextcloud-data
sudo chmod 750 /var/nextcloud-data
```

### 2.5 Configuració d'Apache

Fitxer `/etc/apache2/sites-available/nextcloud.conf`:

```apache
Alias /nextcloud "/var/www/nextcloud/"

<Directory /var/www/nextcloud/>
    Require all granted
    AllowOverride All
    Options FollowSymLinks MultiViews

    <IfModule mod_dav.c>
        Dav off
    </IfModule>
</Directory>
```

```bash
sudo a2ensite nextcloud.conf
sudo a2enmod rewrite headers env dir mime
sudo apache2ctl configtest      # Syntax OK
sudo systemctl restart apache2
```

### 2.6 Assistent d'instal·lació

Des del navegador, a `https://EL_TEU_DOMINI/nextcloud`, es completa l'assistent amb:

| Camp | Valor |
|---|---|
| Compte d'administració | `admin_porconstech` |
| Carpeta de dades | `/var/nextcloud-data` |
| Base de dades | MySQL |
| Usuari de BD | `nextcloud_user` |
| Nom de la BD | `nextcloud` |
| Servidor | `localhost` |

---

## 3. Incidències i solucions

**El navegador va omplir automàticament les credencials de la base de dades** amb valors d'altres comptes (`admin`, `admin_dani`), la qual cosa va provocar l'error `SQLSTATE[HY000] [1045] Access denied`. Es van esborrar els camps i es van escriure a mà els valors correctes. També va caldre revisar la carpeta de dades, que per defecte apuntava a `/var/www/nextcloud/data` en lloc de `/var/nextcloud-data`.

**El servidor anava molt lent** i el panell es quedava carregant. El servidor té menys d'1 GB de RAM i no tenia swap, de manera que només quedaven uns pocs MB lliures. La solució va ser crear un fitxer de swap de 2 GB:

```bash
sudo fallocate -l 2G /swapfile
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

Després de l'ajust, `free -h` mostra 1,9 GiB de swap disponible.

---

## 4. Evidències

### E1 · Nextcloud accessible

Panell de Nextcloud carregat després de completar la instal·lació, iniciant sessió com a `admin_porconstech`.

![E1 - Nextcloud accessible](E1_nextcloud_accesible.png)

### E2 · Usuaris creats

Llista de comptes amb l'administrador i els tres usuaris de prova: `admin_porconstech`, `anna`, `marc` i `laura`.

![E2 - Usuaris creats](E2_usuarios_creados.png)

### E3 · Grup `projectes`

Grup `projectes` creat amb `anna` i `marc` com a membres. `laura` queda fora del grup a propòsit, per comprovar després els permisos limitats.

![E3 - Grup projectes](E3_grupo_projectes.png)

---

