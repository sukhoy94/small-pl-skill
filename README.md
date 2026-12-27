# Skill small.pl dla Claude Code

Skill po polsku, który uczy [Claude Code](https://claude.com/claude-code) pracy z hostingiem [small.pl](https://small.pl) (platforma Devil): wdrażania, konfiguracji i rozwiązywania problemów.

## Zakres

- wdrażanie przez Git i rsync: PHP, Django, Flask, Node.js, Ruby, Java, proxy
- polecenia `devil`, cache, WAF, cron, logi, porty
- MySQL, PostgreSQL, MongoDB, Redis, Memcached
- domeny, DNS, SSL, poczta, SPF i DKIM

## Instalacja

W Claude Code:

```
/plugin marketplace add sukhoy94/small-pl-skill
/plugin install small-pl@small-pl-skill
```

Albo w terminalu:

```bash
claude plugin marketplace add sukhoy94/small-pl-skill
claude plugin install small-pl@small-pl-skill
```

Uruchom Claude Code ponownie. Skill włącza się sam przy pytaniach o small.pl albo po wpisaniu `/small-pl:small-pl-php`.

### Ręcznie, bez pluginu

```bash
git clone https://github.com/sukhoy94/small-pl-skill.git
mkdir -p ~/.claude/skills
cp -R small-pl-skill/skills/small-pl-php ~/.claude/skills/
```

Wtedy polecenie to `/small-pl-php`. Wybierz jeden sposób, inaczej skill będzie widoczny dwa razy.

## Uwagi

Projekt nieoficjalny, niezwiązany z small.pl. Powstał na podstawie dokumentacji https://pomoc.small.pl/ (stan na grudzień 2026). Przy rozbieżnościach decyduje dokumentacja. Przykłady zawierają wyłącznie dane zastępcze; nie wpisuj do skilla haseł ani danych swojego konta.

## Licencja

[MIT](LICENSE)
