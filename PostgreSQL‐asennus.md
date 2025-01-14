# Asetukset
palvelimella on seuraavat asetukset:

```
Installation Directory: C:\Program Files\PostgreSQL\17
Server Installation Directory: C:\Program Files\PostgreSQL\17
Data Directory: C:\Program Files\PostgreSQL\17\data
Database Port: 5433
Database Superuser: postgres
Operating System Account: NT AUTHORITY\NetworkService
Database Service: postgresql-x64-17
Command Line Tools Installation Directory: C:\Program Files\PostgreSQL\17
pgAdmin4 Installation Directory: C:\Program Files\PostgreSQL\17\pgAdmin 4
Stack Builder Installation Directory: C:\Program Files\PostgreSQL\17
Installation Log: C:\Users\adm\AppData\Local\Temp\install-postgresql.log
```

# Tietokannan luominen
PGAdmin 4.8 versiossa on ongelmia tietokannan luomisessa, jos luonti ei onnistu graafisessa käyttöliittymässä, tietokannan voi luoda query editor - ikkunassa seuraavalla komennolla/scriptilla:
```sql
-- Database: testaus
 
-- DROP DATABASE IF EXISTS testaus;
 
CREATE DATABASE testaus
    WITH
    OWNER = postgres
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
 
COMMENT ON DATABASE testaus
    IS 'Python-testauksen tietokanta';
```
> :bulb: jos query editor painike ei aktivoidu, valitse tietokannaksi "postgres", jolloin painike aktivoituu ja kopioi edellinen skripti editorin ikkunaan ja painasuorita-painiketta (poista comment(ehkä))

```sql
-- Database: testaus
 
-- DROP DATABASE IF EXISTS testaus;
 
CREATE DATABASE testaus
    WITH
    OWNER = postgres
	TEMPLATE = template0
    ENCODING = 'WIN1252'
    LC_COLLATE = 'Finnish_Finland.1252'
    LC_CTYPE = 'Finnish_Finland.1252'
    LOCALE_PROVIDER = 'libc'
    TABLESPACE = pg_default
    CONNECTION LIMIT = -1
    IS_TEMPLATE = False;
```

loppu skripti