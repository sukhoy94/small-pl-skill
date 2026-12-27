# Bazy danych na small.pl

Hasła podawaj w odpowiedzi na pytanie programu, nie w poleceniu.

## MySQL

```bash
devil mysql db add BAZA [LOGIN] [--collate=utf8mb4_unicode_ci]
devil mysql db del BAZA
devil mysql user add UZYTKOWNIK
devil mysql user del UZYTKOWNIK
devil mysql passwd UZYTKOWNIK
devil mysql privileges UZYTKOWNIK[@HOST] BAZA +ALL
devil mysql list -v
```

`db add BAZA LOGIN` tworzy też użytkownika z prawami do bazy. Obie nazwy dostają przedrostek konta (`mNNNN_`), a login jest skracany do 16 znaków. Przepisz go z wyniku polecenia, inaczej połączenie zwróci błąd 1045.

```php
$pdo = new PDO('mysql:host=mysqlX.small.pl;dbname=BAZA;charset=utf8mb4', $uzytkownik, $haslo);
```

Kopia i przywracanie (`umask 077` sprawia, że zrzut odczyta tylko właściciel):

```bash
umask 077
mysqldump --host mysqlX.small.pl --user UZYTKOWNIK -p BAZA --no-tablespaces > kopia.sql
mysql --host mysqlX.small.pl --user UZYTKOWNIK -p BAZA < kopia.sql
```

Dodaj `--routines` dla procedur i funkcji, a `--default-character-set=latin1` lub `latin2` dla starych baz. Nie zapisuj zrzutów w katalogu publicznym.

### Dostęp z zewnątrz

Domyślny host `%.devil` wpuszcza tylko połączenia z serwerów hostingu. Najbezpieczniejszy jest tunel, bez zmiany uprawnień:

```bash
ssh -f LOGIN@sX.small.pl -L 3307:mysqlX.small.pl:3306 -N
mysql -h 127.0.0.1 -P 3307 -u UZYTKOWNIK -p BAZA
```

Gdy tunel nie wystarcza, otwórz dostęp dla **jednego adresu**:

```bash
devil mysql access add UZYTKOWNIK@TWOJE_IP
devil mysql privileges UZYTKOWNIK@TWOJE_IP BAZA +ALL
```

> `UZYTKOWNIK@%` otwiera logowanie z całego internetu. Unikaj tego; jeśli musisz, użyj osobnego użytkownika z silnym hasłem i minimalnymi uprawnieniami.

## PostgreSQL

```bash
devil pgsql db add BAZA
devil pgsql passwd BAZA
devil pgsql extensions BAZA ROZSZERZENIE
devil pgsql list
devil pgsql db del BAZA

umask 077
pg_dump -h pgsqlX.small.pl -U BAZA BAZA > kopia.sql
psql -h pgsqlX.small.pl -U BAZA BAZA < kopia.sql
```

Z zewnątrz tylko przez tunel:

```bash
ssh -f LOGIN@sX.small.pl -L 8543:pgsqlX.small.pl:5432 -N
psql -h 127.0.0.1 -p 8543 -U BAZA BAZA
```

## MongoDB

```bash
devil mongo db add BAZA
devil mongo passwd BAZA
devil mongo list
devil mongo db del BAZA

umask 077
cd ~ && mongodump -h mongoX.small.pl -d BAZA -u BAZA -p
mongorestore -h mongoX.small.pl -d BAZA -u BAZA ~/dump/BAZA -p
```

## Redis

Uruchamiasz własny proces. **Bez hasła dostęp może mieć każdy użytkownik serwera.** Pobierz wzorcowy `redis.conf` z projektu Redis i ustaw:

```
port 0
unixsocket /usr/home/LOGIN/domains/DOMENA/redis.sock
unixsocketperm 700
requirepass DLUGIE_LOSOWE_HASLO
```

```bash
chmod 600 redis.conf
screen -dmS redis redis-server redis.conf
```

Jeśli klient nie obsługuje socketu, zarezerwuj port TCP, ustaw `port PORT` i `bind 127.0.0.1`, zostaw hasło.

## Memcached

```bash
memcached -s /usr/home/LOGIN/domains/DOMENA/memcached.sock -a 700 -d -m 32
```

`-a 700` ogranicza socket do właściciela, `-m` to limit pamięci w MB. Memcached nie ma tu hasła, więc nie wystawiaj go na porcie TCP. Łącz się ścieżką do socketu. Redis i Memcached dodaj do crona przez `@reboot`, bo nie wstają same po restarcie serwera.
