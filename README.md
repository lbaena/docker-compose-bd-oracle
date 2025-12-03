
# docker-compose-bd-oracle

Descripció
- Conjunt de serveis Docker per executar una instància Oracle Database (latest) i APEX/ORDS (latest) per desenvolupament o proves.
- Fitxer d'orquestració: [docker-compose.yaml](docker-compose.yaml)

Requisits
- Docker i Docker Compose (v2 recomanada).
- Espai per al volum de dades persistent.

Posar en marxa
1. Revisa i personalitza les variables d'entorn:
   - Dades del container de base: [database/database.env](database/database.env) (veure exemple [database/database.env.example](database/database.env.example)). Variable principal: [`ORACLE_PWD`](database/database.env).
   - Connexió APEX/ORDS: [apex/apex.env](apex/apex.env) (veure exemple [apex/apex.env.example](apex/apex.env.example)). Variable principal: [`CONN_STRING`](apex/apex.env).

2. Executa:
```bash
# language: sh
docker compose up -d
```

3. Accedeix als serveis:
- Oracle Listener: localhost:1521
- APEX/ORDS: http://localhost:8181

Arxius i rutes importants
- Orquestració: [docker-compose.yaml](docker-compose.yaml)
- Variables d'entorn (reals): [database/database.env](database/database.env), [apex/apex.env](apex/apex.env)
- Exemples d'entorn: [database/database.env.example](database/database.env.example), [apex/apex.env.example](apex/apex.env.example)
- Scripts personalitzats que s'executen al startup/setup:
  - [database/custom_scripts/after_startup](database/custom_scripts/after_startup)
  - [database/custom_scripts/after_setup](database/custom_scripts/after_setup)
- .gitignore evita pujar fitxers d'entorn: [.gitignore](.gitignore)

Volums i xarxes
- Volum persistent de dades: oracle_data (nomat com a `oracle_data_0484` al [docker-compose.yaml](docker-compose.yaml))
- Xarxa definida: `oracle_network` (internal).

Notes
- Per seguretat, els fitxers *.env estan a .gitignore; puja només exemples o instruccions.
- Si canvies la `CONN_STRING` a [apex/apex.env](apex/apex.env), assegura't que el servei de base estigui en funcionament i que el nom del container coincideixi amb el que s'usa a la cadena.


