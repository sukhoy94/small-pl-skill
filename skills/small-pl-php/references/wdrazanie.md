# Wdrażanie na small.pl

## Kolejność

1. Skieruj domenę na serwer i dodaj stronę odpowiedniego typu.
2. Prześlij kod (Git lub rsync).
3. Zainstaluj zależności na serwerze — to FreeBSD, więc binaria z Linuksa i macOS nie zadziałają.
4. Ustaw sekrety, wykonaj migracje, zbuduj pliki statyczne.
5. Usuń domyślny `public/index.html` i wykonaj `devil www restart DOMENA` (nie dotyczy PHP).
6. Dodaj SSL, potem `sslonly on`.
7. Sprawdź: `curl -I https://DOMENA` oraz `tail ~/domains/DOMENA/logs/error.log`.

## Git: wdrożenie po `git push`

Na serwerze:

```bash
devil binexec on      # zaloguj się ponownie
devil repo repository add git REPO priv
devil repo account add git REPO UZYTKOWNIK
```

Plik `~/repo/git/priv/REPO/hooks/post-receive`:

```sh
#!/bin/sh
unset GIT_INDEX_FILE
export GIT_WORK_TREE="/usr/home/LOGIN/domains/DOMENA/public_html/"
export GIT_DIR="/usr/home/LOGIN/repo/git/priv/REPO/"
/usr/local/bin/git checkout -f
```

Dla innych typów zmień `public_html` na `public_python`, `public_nodejs` lub `public_ruby` i dopisz na końcu instalację zależności oraz `devil www restart DOMENA`. Nadaj prawo: `chmod +x hooks/post-receive`.

Lokalnie:

```bash
git remote add produkcja LOGIN@repoX.small.pl:repo/git/priv/REPO/
git push produkcja main
```

Przez HTTPS adres to `https://repoX.small.pl/git/priv/LOGIN/REPO/`.

- `checkout -f` wdraża gałąź z `HEAD` repozytorium. Jeśli wypychasz `main`, a `HEAD` wskazuje `master`, wykonaj w katalogu repozytorium `git symbolic-ref HEAD refs/heads/main`.
- `checkout -f` **nadpisuje** zmiany zrobione ręcznie na serwerze.
- Dokumentacja podaje adres `ssh://LOGIN@repoX.small.pl:~/repo/…`, ale Git źle go rozumie (bierze `:~` za część hosta). Używaj formy powyżej albo `ssh://LOGIN@repoX.small.pl/~/repo/…`.
- Kto może wypychać do repozytorium, ten wdraża kod na produkcję. Dawaj dostęp tylko zaufanym osobom.
- Przy stronie PHP wszystko z repozytorium trafia do `public_html`, więc nie trzymaj w nim sekretów, zrzutów baz ani konfiguracji.
- Repozytorium `pub` może czytać każdy. Wybieraj `priv`.
- Dokumentacja podaje w jednym miejscu `~/repo`, w innym `~/repositories`. Sprawdź `ls ~`.

## Rsync

```bash
rsync -avzn --exclude .git --exclude '.env*' --exclude '*.sql' --exclude node_modules ./ LOGIN@sX.small.pl:~/domains/DOMENA/public_html/
```

`-n` to próba bez zmian; usuń ją po sprawdzeniu listy. `--delete` kasuje na serwerze pliki, których nie ma lokalnie, także przesłane przez użytkowników. Gdy na serwerze nie ma `rsync`, użyj `scp` lub SFTP.

## PHP z frameworkiem

Laravel i Symfony wystawiają tylko katalog `public/`. Kod trzymaj obok, a `public_html` zamień na dowiązanie (to ogólny wzorzec, nie zalecenie z dokumentacji small.pl):

```bash
cd ~/domains/DOMENA
mv public_html public_html.stare
ln -s /usr/home/LOGIN/domains/DOMENA/aplikacja/public public_html
cd aplikacja && composer84 install --no-dev --optimize-autoloader
```

Jeśli PHP nie widzi plików aplikacji, dodaj jej katalog przez `php_openbasedir`. Nigdy nie wgrywaj całego projektu z `.env` do `public_html`.

### Wydania przełączane dowiązaniem

`public_html` może być dowiązaniem, np. do `current/public`. Domyślny `open_basedir` obejmuje jednak tylko `public_html`, więc PHP nie zobaczy `vendor/` ani wspólnego `.env`. Dodaj katalog domeny (polecenie dopisuje go do domyślnej listy):

```bash
devil www options DOMENA php_openbasedir /usr/home/LOGIN/domains/DOMENA
```

Wersję PHP ustaw w `~/domains/DOMENA/.htaccess`, poza wydaniami, żeby wdrożenie jej nie nadpisało.

Klucz SSH do automatycznych wdrożeń ogranicz w `~/.ssh/authorized_keys` do jednego skryptu. Skrypt czyta żądanie z `SSH_ORIGINAL_COMMAND` i odrzuca wszystko poza dozwolonymi poleceniami:

```
restrict,command="/bin/sh /usr/home/LOGIN/bin/wdroz.sh" ssh-ed25519 AAAA… opis
```

Gdy `current` wskazuje aktywne wydanie, po przełączeniu PHP może jeszcze przez chwilę pokazywać stare. PHP 8.4 ma na small.pl `realpath_cache_ttl = 300`, w konsoli i na stronie WWW (odczyt z grudnia 2026). Automatyczny test po wdrożeniu powinien więc:

- porównywać identyfikator wydania zwracany przez stronę, a nie tylko kod 200,
- czekać na nowe wydanie dłużej niż 300 sekund, zanim uzna wdrożenie za nieudane.

Równoległe wdrożenia blokuj przez `/usr/local/bin/flock -n PLIK`.

## Python

Domyślnie 3.11; dostępne 2.7 i 3.8–3.15.

```bash
devil binexec on
mkdir -p ~/.virtualenvs && cd ~/.virtualenvs
virtualenv ENV -p /usr/local/bin/python3.12
devil www add DOMENA python /usr/home/LOGIN/.virtualenvs/ENV/bin/python production
. ~/.virtualenvs/ENV/bin/activate
cd ~/domains/DOMENA/public_python
rm public/index.html
pip install -r requirements.txt
```

### Django

`manage.py` ma leżeć bezpośrednio w `public_python`. Plik `passenger_wsgi.py`:

```python
import os
import sys

sys.path.append(os.getcwd())
os.environ['DJANGO_SETTINGS_MODULE'] = 'PROJEKT.settings'

from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```

W `settings.py`:

```python
import os

DEBUG = False
SECRET_KEY = os.environ['SECRET_KEY']
ALLOWED_HOSTS = ['DOMENA']
SESSION_COOKIE_SECURE = True
CSRF_COOKIE_SECURE = True
STATIC_URL = '/static/'
MEDIA_URL = '/media/'
STATIC_ROOT = os.path.join(BASE_DIR, 'public', 'static')
MEDIA_ROOT = os.path.join(BASE_DIR, 'public', 'media')
```

Potem:

```bash
python manage.py check --deploy
python manage.py migrate
python manage.py collectstatic
python passenger_wsgi.py      # brak błędów = konfiguracja poprawna
devil www restart DOMENA
```

### Flask

`passenger_wsgi.py`, gdy aplikacja jest w `aplikacja.py`:

```python
import os
import sys

sys.path.append(os.getcwd())
from aplikacja import app as application
```

### Gdy pip nie kompiluje pakietu

```bash
export CFLAGS=-I/usr/local/include CXXFLAGS=-I/usr/local/include
export CC=gcc CXX=g++ MAKEFLAGS=-j1
cpuset -l 0 pip install PAKIET
```

## Node.js

Wersje 16, 18, 20, 22 (domyślna), 23–26 jako `nodeNN` i `npmNN`.

```bash
devil www add DOMENA nodejs /usr/local/bin/node22 production
cd ~/domains/DOMENA/public_nodejs
rm public/index.html
npm22 ci
npm22 run build
devil www restart DOMENA
```

Plikiem startowym jest `app.js` w `public_nodejs`. Passenger sam podstawia port, więc `listen()` może dostać dowolny i nie trzeba go rezerwować:

```js
const http = require('http');
http.createServer((req, res) => res.end('Działa')).listen(3000);
```

Domyślna wersja w powłoce: `mkdir -p ~/bin && ln -fs /usr/local/bin/node22 ~/bin/node && ln -fs /usr/local/bin/npm22 ~/bin/npm`, a `~/bin` dodaj do `PATH`. Pakiety globalne: `npm config set prefix ~/.npm-global`, a `~/.npm-global/bin` dodaj do `PATH`.

Next.js i podobne: potrzebny jest własny `app.js` uruchamiający serwer. Jeśli build przekracza limity konta, zbuduj lokalnie i prześlij wynik, ale zależności z binariami zainstaluj na serwerze.

## Ruby

Wymaga `binexec`. RVM: `rvm install 3.2.4 --autolibs=disabled`. Plik `config.ru` ma leżeć w `public_ruby`, a jako binarium strony podaj ścieżkę do zainstalowanego Ruby.

```bash
cd ~/domains/DOMENA/public_ruby
rm public/index.html
gem install bundler
bundle install
RAILS_ENV=production bundle exec rake db:migrate
devil www restart DOMENA
```

## Mise: inne wersje języków

Instaluje Pythona, Node.js, Ruby, Rust i Go. Wymaga `binexec`.

```bash
mkdir -p ~/.tmp
TMPDIR=~/.tmp mise install python@3.13
mise env -s bash python@3.13 >> ~/.bash_profile
```

## Zmienne środowiskowe

Passenger czyta **tylko** `~/.bash_profile`:

```bash
export DATABASE_URL='...'
```

Potem `chmod 600 ~/.bash_profile` i restart strony. Zmienne są wspólne dla całego konta, więc przy kilku aplikacjach użyj osobnych plików konfiguracyjnych poza katalogiem `public`.

## Proxy: aplikacje z własnym serwerem

Dla Javy, Go, Perla, WebSocketów i wszystkiego spoza Passengera:

```bash
devil port add tcp PORT "aplikacja"
devil www add DOMENA proxy localhost PORT
```

Opcjonalnie dodaj na końcu ścieżkę, np. `/aplikacja`. Aplikacja powinna słuchać na `127.0.0.1`. Prefiksu `https://` użyj tylko wtedy, gdy sama mówi po HTTPS. Uruchom ją w `screen` lub `tmux` i dodaj do crona wpis `@reboot`.

**Java:** 8, 11 (domyślna), 17–22, 25–27; wybór przez `JAVA_VERSION`, np. `JAVA_VERSION=17 java -version`. **Tomcat** 8.5, 9.0, 10.1: skopiuj z `/usr/local/apache-tomcat-*`, zarezerwuj dwa porty (HTTP i shutdown), wpisz je w `conf/server.xml`.
