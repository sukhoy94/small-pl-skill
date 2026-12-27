# Domeny, DNS, SSL i poczta na small.pl

## DNS

Serwery nazw: `dns1.small.pl`, `dns2.small.pl`.

```bash
devil dns add DOMENA                                  # nowa strefa
devil dns add DOMENA REKORD TYP ZAWARTOSC [TTL]
devil dns add DOMENA REKORD MX PRIORYTET ZAWARTOSC [TTL]
devil dns add DOMENA googlemail                       # szablon
devil dns templates
devil dns list DOMENA                                 # pokazuje ID rekordów
devil dns del DOMENA ID                               # jeden rekord
```

> `devil dns del DOMENA` bez ID usuwa **całą strefę**. Zawsze najpierw `devil dns list DOMENA`.

Przykłady:

```bash
devil dns add example.com www.example.com A 192.0.2.10
devil dns add example.com example.com CAA issue letsencrypt.org
```

Adresy IP serwera: `devil vhost list public` (także `private` i `all`). Rekord A strony wskazuje adres `webX.small.pl` z tej listy, a nie adres `sX.small.pl` używany do SSH.

## SSL

Rekord A musi już wskazywać na serwer.

```bash
devil vhost list public
devil ssl www add ADRES_IP le le DOMENA       # Let's Encrypt, odnawia się sam
devil www options DOMENA sslonly on
```

Własny certyfikat i zarządzanie:

```bash
devil ssl www add ADRES_IP CERTYFIKAT KLUCZ [DOMENA]
devil ssl www list
devil ssl www get ADRES_IP DOMENA
devil ssl www del ADRES_IP [DOMENA]
```

`CERTYFIKAT` i `KLUCZ` to ścieżki do plików. Klucz trzymaj poza katalogiem publicznym z `chmod 600`. Certyfikaty poczty obsługuje analogicznie `devil ssl mail`. Gdy Let's Encrypt odmawia, sprawdź rekord A, rekord CAA i propagację DNS.

## Poczta

```bash
devil mail account add ADRES
devil mail passwd ADRES
devil mail quota ADRES ROZMIAR
devil mail alias add ADRES_ZRODLOWY ADRES_DOCELOWY
devil mail alias del ADRES_ZRODLOWY
devil mail list DOMENA
devil mail account del ADRES
```

| Protokół | Host | Porty |
|----------|------|-------|
| SMTP | `mailX.small.pl` | 587, 465 (SSL), 25 |
| IMAP | `mailX.small.pl` | 143, 993 (SSL) |
| POP3 | `mailX.small.pl` | 110, 995 (SSL) |

Loginem jest pełny adres e-mail. Wybieraj połączenia szyfrowane.

Opcje: `devil mail options DOMENA OPCJA WARTOSC`, gdzie opcja to `rbl`, `spamfilter`, `restrictspf`, `movespam`, `outgoingip`, `allownets` lub `hidesenderip`. Zaufani nadawcy: `devil mail whitelist add|del DOMENA`, `devil mail whitelist list`.

### Dostarczalność

SPF — rekord TXT domeny:

```
v=spf1 a mx include:mailX.small.pl -all
```

Jeśli wysyłasz też przez inne usługi, dodaj ich `include` przed `-all`. Domena może mieć tylko jeden rekord SPF.

DKIM:

```bash
devil mail dkim sign DOMENA
devil mail dkim dns DOMENA            # dodaje rekord do strefy na small.pl
devil mail dkim dns DOMENA --print    # wypisuje rekord dla zewnętrznego DNS
```

Po `sign` poczta jest podpisywana **od razu**, więc rekord dodaj natychmiast. Inaczej wiadomości mogą być odrzucane.

W PHP `mail()` wymaga nadawcy, który istnieje jako skrzynka na koncie. Pewniejszy jest SMTP z logowaniem. Pocztę z innego serwera przeniesiesz przez `imapsync`, a filtry ustawisz w Sieve.
