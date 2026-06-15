---
layout: default
title: "Trin 8"
nav_order: 10
---

## Trin 8: Færdiggør bygning af siden

Klik på **<> Code** i topmenuen.

![Vælg Code i topmenuen](../images/08-01_config.png)

Vælg derefter filen `_config.yml` i repository'ets rodmappe (*root directory*).

![Vælg _config.yml-filen](../images/08-02_config.png)

Der skal nu foretages en mindre tilføjelse til standardfilen, så siderne kan bygges. Her kan du også ændre sidens titel og beskrivelse.

![Sådan ser filen ud, før der tilføjes indhold](../images/08-03_config.png)

Klik på blyantsikonet i filens overskrift for at redigere filen.

![Tryk på blyanten for at redigere](../images/08-06_config-edit.png)

Indsæt følgende kode nederst i filen:

```yaml
defaults:
  - scope:
      path: ""         # alle filer i hele repository'et
      type: "pages"    # markdown-sider
    values:
      layout: "default"
      has_toc: false   # fjerner overordnet "Table of contents". Sæt til true her eller i headeren på de enkelte sider.
```

> **Bemærk:** Det er vigtigt at være omhyggelig med indrykningerne i `.yml`-filen, da de har betydning for syntaksen. Forkerte indrykninger vil medføre fejl.

Når ændringerne er foretaget, klikker du på **Commit changes**.

![Commit changes](../images/08-04_config.png)

Skriv en sigende commit-besked, så det senere er let at se, hvilke ændringer der er foretaget, og eventuelt hvorfor.

![Eksempel på commit-besked](../images/08-05_config.png)

Afslut ved at vælge **Commit changes**.
