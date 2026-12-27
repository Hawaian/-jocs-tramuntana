# Tramuntana · Ment Activa

**Plataforma d’activitats i recursos d’estimulació cognitiva del Centre Ocupacional Tramuntana.**

▶️ **[Obre Ment Activa](https://hawaian.github.io/-jocs-tramuntana/)** · **[Registre de canvis](CHANGELOG.md)**

**Versió 3.3.0.5 · 25 de novembre de 2026**

## Què hi trobaràs

Ment Activa reuneix jocs i recursos per treballar l’atenció, la memòria, la comunicació, l’autonomia, el càlcul i altres habilitats. Es pot utilitzar al PC o a les tauletes compartides del centre.

- **Quatre serveis** amb recomanacions pròpies: STO, STOA, SOI i STO SFG.
- **Catàleg** ordenat alfabèticament, amb cerca i filtres per nivell i idioma. Les fitxes indiquen si l’enllaç obre un joc concret o un portal amb diverses activitats.
- **Activitats pròpies** amb tres nivells de dificultat: Comptem, Parelles, Què falta?, Troba l’intrús i Ordena nombres.
- **Activitats recents** per recuperar els recursos oberts a la mateixa tauleta.

## Com començar

1. Obre la web i tria **STO**, **STOA**, **SOI** o **STO SFG**. La pantalla es queda al lloc, es veu l’animació del servei i el catàleg queda disponible a sota.
2. Toca **⭐ Preferits** per veure els recursos recomanats del servei seleccionat. Per explorar el catàleg general, toca **Tots els jocs**.
3. Tria una categoria o cerca pel nom. Prem **Fitxa** si vols consultar l’objectiu, les indicacions i l’idioma abans d’obrir el recurs.
4. Per jugar a una activitat del centre, obre **Activitats pròpies** i selecciona el nivell.

## Accessibilitat i ús a les tauletes

El menú **⚙ Opcions de visualització** permet triar **Lletra gran**, **Lletra molt gran**, **Contrast alt** i **Reduir les animacions**. El mode **Lletra molt gran** mostra les fitxes en una sola columna. Les preferències es guarden al dispositiu.

A la CUBOT en vertical, la capçalera compacta deixa més espai al selector. Els botons d’informació i configuració queden a sobre de STO SFG tant en aquesta vista com al PC. En mòbil, queden a la cantonada superior dreta del selector de serveis.

### Animacions

En obrir Ment Activa, la roda verda del logotip de Tramuntana gira. Les icones dels quatre serveis tenen animacions pròpies i, quan en tries un, la pantalla es manté al lloc perquè puguis veure el moviment. El botó d’engranatge ⚙ obre el menú de visualització.

### Instal·lació i funcionament sense connexió

Obre Ment Activa a Brave o Chrome. Si el navegador ofereix **Instal·la l’aplicació** o **Afegeix a la pantalla d’inici**, fes servir aquesta opció per tenir-hi accés directe.

Després d’una primera càrrega amb connexió, la PWA i les activitats pròpies es poden obrir sense Internet. Els recursos externs i la sincronització de preferits necessiten connexió. Si la tauleta ja ha sincronitzat els preferits, la web pot mostrar l’última còpia disponible.

## Preferits compartits

Cada servei té la seva pròpia llista a Supabase. Els participants poden consultar-la sense iniciar sessió. L’edició està reservada als comptes autoritzats.

### Editar una llista

1. Obre **⚙ → Edita els preferits**. El primer cop, marca **Recorda l’accés en aquest dispositiu** i entra amb el compte de feina.
2. Tria el servei que vols editar i baixa al catàleg.
3. Toca **☆** per afegir un recurs o **★** per treure’l.
4. Prem **Desa i comparteix els canvis** i espera la confirmació abans de prémer **Tanca**.
5. En una altra tauleta, obre el mateix servei i toca **⭐ Preferits**. Recarrega la pàgina si vols comprovar el canvi immediatament.

A la CUBOT 1, **Tanca** surt del panell i conserva l’accés recordat. **Tanca la sessió d’administració** fa que la tauleta oblidi l’accés.

Per canviar la contrasenya, el panell d’edició inclou **Canvia la contrasenya**. Fes-ho des d’una sessió d’administració activa.

**Prova real de la 3.2.** S’ha desat **La Motxilla** com a favorita del **SOI** i s’ha comprovat que es veu des d’una altra tauleta.

## Fitxers principals

| Fitxer | Funció |
| --- | --- |
| [index.html](index.html) | Estructura de la pàgina i seccions. |
| [styles.css](styles.css) | Estils, accessibilitat visual i animacions. |
| [app.js](app.js) | Catàleg, activitats, preferits i connexió a Supabase. |
| [sw.js](sw.js) | Memòria cau i actualització de la PWA. |
| [manifest.webmanifest](manifest.webmanifest) | Identitat, icones i instal·lació de la PWA. |
| [favorits-cloud.json](favorits-cloud.json) | URL del projecte Supabase i clau publicable per a la web. |
| [favorits.json](favorits.json) | Llistes de reserva si el servei en línia no està disponible. |
| [analitica.json](analitica.json) | Configuració de l’analítica opcional. |
| [CHANGELOG.md](CHANGELOG.md) | Historial de versions i canvis. |

La web es publica amb **GitHub Pages**. Supabase gestiona l’accés d’administració i el desament de preferits. Les claus secretes i les contrasenyes es mantenen fora del repositori.

## Publicar una actualització

Puja els fitxers actualitzats a l’arrel del repositori. Quan GitHub Pages acabi, comprova la versió al peu de la web. Si la PWA mostra **Actualitza**, prem aquest botó per carregar la nova versió. Anota els canvis a [CHANGELOG.md](CHANGELOG.md).

*Centre Ocupacional Tramuntana · Recursos, estimulació i aprenentatge.*


## Actualització 3.3.0 preparada

Nou paquet preparat per revisar abans de publicar. La integració amb el Consell i qualsevol canvi de domini queden ajornats.

- Nou: Relaciona (2/3/5 parelles) amb selecció per dos tocs, fletxa i marca de parella resolta.
- Nou: Sopa de lletres (graelles 5/7/9): horitzontal, vertical i de dreta a esquerra. Selecció de primera i última lletra, sense arrossegar.
- Nou: Troba les diferències: plafons de símbols quotidians amb 2/3/4 diferències; no són escenes fotogràfiques.
- Nou: El rosco de les paraules: 4/6/10 lletres, opcions visuals als dos primers nivells i resposta escrita a l’avançat. Passa permet recuperar preguntes. Lectura de pistes a demanda si el navegador ho admet; la veu catalana depèn del dispositiu.
- Tots els jocs avancen manualment amb Continuem!; Parelles deixa veure les cartes incorrectes fins a prémer Continua.
- Reforços MOLT BÉ!, GENIAL!, HO HAS ACONSEGUIT!, grans, amb confeti i serpentines breus. Sense flaixos ni focs artificials intermitents. Reduir les animacions desactiva els efectes. So opcional desactivat d’entrada.
- Els jocs nous s’incorporen als preferits, recents i fitxes amb els mateixos mecanismes existents. No es canvien els comptes, dades ni configuració de Supabase o GoatCounter.

### Validació

Sintaxi JavaScript correcta. Proves funcionals amb DOM simulat: inici dels 9 jocs als tres nivells, resolució dels quatre jocs nous, avanç manual de Comptem i respecte de reducció de moviment. Les crides de xarxa s’han simulat: aquestes proves no certifiquen sincronització real.

Pendent abans de publicar: comprovació visual en PC, mòbil i CUBOT; interacció real amb la pantalla tàctil de 65 polzades; so i veu catalana; instal·lació/actualització i funcionament en mode avió després de carregar amb connexió; prova de preferits compartits entre dos dispositius. El navegador automatitzat no estava disponible durant la preparació.

### Publicació i reversió

1. Conservar una còpia del repositori abans de substituir fitxers.
2. Revisar aquesta versió en un entorn de proves.
3. Quan David confirmi la publicació, pujar el contingut del paquet a l’arrel del repositori existent.
4. Comprovar Versió 3.3.0 al peu, prémer Actualitza si apareix i verificar els jocs i preferits.
5. Per revertir, restaurar el commit anterior i publicar un identificador de memòria cau nou a sw.js perquè els dispositius rebin la reversió.


## Correcció 3.3.1

Missatges de celebració molt més grans amb fons i marc. Alternança MOLT BÉ!, GENIAL! i HO HAS ACONSEGUIT! també en encerts parcials. Confeti de colors i serpentines a tota la pantalla durant uns tres segons, sense capturar tocs. Aplaudiments generats de tres segons substitueixen el xiulet: so opcional, sense superposicions, inclòs a la memòria cau per funcionar sense connexió. Continuem! o canviar de joc cancel·la el so i l’efecte.

Es conserven les animacions del logotip i els serveis. Windows → Accessibilitat → Efectes visuals → Efectes d’animació ha d’estar activat per veure el moviment. La preferència de reduir moviment del sistema i de Ment Activa continua respectant-se.

Àudio: efecte original generat amb Sound, només aplaudiments, sense música ni paraules. Vegeu VALIDACIO_3_3_1.md per l’abast de les proves.


## 3.3.2 — Aplaudiments escollits

Substituït el clip generat per un fragment de 3,5 segons del fitxer d’aplaudiments aportat per David, amb final suavitzat. El confeti segueix sent un efecte de codi lleuger; els vídeos aportats són referències i no estan incrustats. Proves funcionals repetides amb resultat correcte; falta prova visual i d’audició al PC real.


## 3.3.3

Aplaudiments activats inicialment segons la petició de David, amb preferència desada i desactivació disponible. Botó Prova els aplaudiments i avís de fallada de reproducció. Confeti més abundant repartit des del primer instant i explosió central. No s’incorporen els vídeos de mostra.


## 3.3.4 — Frases de reforç

Encerts: GENIAL!, HO HAS ACONSEGUIT!, MOLT BÉ!, SEGUEIX AIXÍ!, alternats sense repetició consecutiva. Errors: Torna a intentar-ho!, Ànims!, Tu pots aconseguir-ho!, amb la pista corresponent i sense so negatiu. Gairebé! es reserva a Comptem quan la resposta és a una unitat. Les frases canvien amb les accions, sense interrupcions temporitzades. Parelles també celebra cada parella i el final.


## 3.3.5 — Opcions

Controls de so i proves traslladats de les activitats a ⚙ Opcions, apartat Celebracions. Nou botó Prova la celebració, sense iniciar ni reiniciar cap joc. Tanca la prova atura els efectes i retorna el focus al botó. Es conserva la preferència de so. Restableix les opcions també restableix el so activat.

Secret addicional: cinc clics seguits a la versió mostren una frase sorpresa de Tramuntana amb pluja d’estrelles. No canvia jocs ni preferits, no envia esdeveniments d’analítica i respecta les preferències de so i moviment.
