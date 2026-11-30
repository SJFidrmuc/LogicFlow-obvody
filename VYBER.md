# Výběr z knihovny obvodů

<!-- Tento soubor vytváří nástroj nastroje/kontrola – neupravujte ho ručně. -->

Výběr 19 obvodů z 88 v knihovně (v info.toml `vyber = true`) pro stránku Knihovna obvodů na webu projektu. Všechny obvody jsou v [katalogu](KATALOG.md).

## Kombinační obvody

| Obvod | Autor | Obtížnost | Popis | Štítky |
| --- | --- | --- | --- | --- |
| [Hradla AND a OR](obvody/kombinacni/hradla-and-or/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | začátečník | Dva přepínače A a B ovládají hradlo AND a hradlo OR. Porovnejte jejich pravdivostní tabulky na pracovní ploše Analýza. | hradla, pravdivostní tabulka |
| [Komparátor 2 bity](obvody/kombinacni/komparator-2-bity/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Porovnání dvoubitových čísel ze dvou komparátorů 1 bit: o výsledku rozhoduje vyšší bit, při rovnosti vyšších bitů nižší bit. A>B = (A1>B1) + (A1=B1)·(A0>B0). Úloha 7.11. | výuková knihovna, kombinační obvody, podobvody |
| [Multiplexor 4:1](obvody/kombinacni/multiplexor-4-1/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | začátečník | Funkční blok MUX: dvoubitová adresa S vybere jeden ze čtyř datových vstupů a pošle ho na výstup Y. | multiplexor, funkční blok |
| [Multiplexor 4:1 z hradel](obvody/kombinacni/multiplexor-4-1-z-hradel/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Výběr jednoho ze čtyř datových vstupů adresou S1 S0; každý součin odpovídá jedné adrese (mintermu). Stejnou funkci má obvod 74153. | výuková knihovna, kombinační obvody |
| [Poloviční sčítačka](obvody/kombinacni/polovicni-scitacka/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | začátečník | Sečte dva jednobitové vstupy A a B: součet S z hradla XOR, přenos C z hradla AND. | sčítačka, XOR, AND |
| [Úplná odčítačka](obvody/kombinacni/uplna-odcitacka/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Odečte B a výpůjčku Bi z nižšího řádu od A: D = A ⊕ B ⊕ Bi, Bo = ¬A·B + ¬(A ⊕ B)·Bi. Úloha 7.8. | výuková knihovna, aritmetika |
| [Úplná sčítačka ze dvou podobvodů](obvody/kombinacni/uplna-scitacka-z-podobvodu/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Úplná sčítačka složená ze dvou polovičních sčítaček jako podobvodů a hradla OR pro výsledný přenos. Klávesou Tab otevřete podobvod. | sčítačka, podobvody |

## Sekvenční obvody

| Obvod | Autor | Obtížnost | Popis | Štítky |
| --- | --- | --- | --- | --- |
| [Čítač 0–7 z klopných obvodů T](obvody/sekvencni/citac-0-7-z-klopnych-obvodu-t/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Asynchronní tříbitový čítač nahoru: každý stupeň je řízený výstupem Q̄ předchozího klopného obvodu T. | čítač, klopný obvod, T, asynchronní |
| [Dekadický čítač se sedmisegmentovkou](obvody/sekvencni/dekadicky-citac-se-sedmisegmentovkou/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Čtyřbitový čítač nulovaný hradlem AND při stavu 10 (1010), převodník BCD na 7 segmentů a sedmisegmentovka. Takto vzniká čítač do libovolného čísla. | čítač, BCD, sedmisegmentovka |
| [Johnsonův čítač 4 bity](obvody/sekvencni/johnsonuv-citac-4-bity/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Posuvný registr, jehož poslední výstup se vrací negovaný (Qn3 → D): 0000 → 0001 → 0011 → 0111 → 1111 → 1110 → … – osm stavů, sousední se liší v jediném bitu. | výuková knihovna, sekvenční obvody, klopný obvod |
| [Klopný obvod D s hodinami](obvody/sekvencni/klopny-obvod-d-s-hodinami/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | začátečník | Klopný obvod D řízený hranou hodin: při náběžné hraně uloží hodnotu vstupu D. Sledujte časový diagram. | klopný obvod, D, hodiny |
| [Klopný obvod D s nulováním (z NAND)](obvody/sekvencni/klopny-obvod-d-s-nulovanim-z-nand/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Klopný obvod D řízený náběžnou hranou C s asynchronním nulováním R (aktivní v 1) ze šesti hradel NAND – zapojení obvodu 7474. Dvě vstupní paměti RS si při C = 0 připraví D; náběžná hrana C podle něj nastaví nebo vynuluje výstupní paměť a dokud je C = 1, změny D už neprojdou. R = 1 nuluje hned, bez ohledu na hodiny. Po spuštění simulace je stav neznámý (X), dokud nepřijde hrana C nebo R. | funkční blok, vnitřní zapojení, sekvenční obvody, z hradel NAND |
| [Posuvný registr 4 bity](obvody/sekvencni/posuvny-registr-4-bity/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Čtyři klopné obvody D zapojené za sebou: s každou hranou hodin se data posunou o jeden bit. | registr, posuvný registr, klopný obvod, D |
| [Klopný obvod RS z hradel NOR](obvody/sekvencni/rs-z-hradel-nor/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Paměťový obvod ze dvou zpětnovazebně propojených hradel NOR. Začíná ve stavu X, teprve nastavení S nebo nulování R určí stav. | klopný obvod, RS, paměť |
| [Synchronní čítač 4 bity](obvody/sekvencni/synchronni-citac-4-bity/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Čítač nahoru 0–15 ze čtyř klopných obvodů JK se společnými hodinami. Stupeň se překlopí, když jsou všechny nižší stupně v 1: J = K = Q0·Q1·… | výuková knihovna, sekvenční obvody, klopný obvod |
| [Synchronní čítač modulo 10 (BCD)](obvody/sekvencni/synchronni-citac-modulo-10-bcd/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Dekadický čítač 0–9 z klopných obvodů JK: po 9 (1001) následuje 0. J1 = Q0·¬Q3, K1 = Q0, J2 = K2 = Q0·Q1, J3 = Q0·Q1·Q2, K3 = Q0. Úloha 7.14 (čítač modulo N); stejnou funkci má 7490. | výuková knihovna, sekvenční obvody, klopný obvod |

## Aplikace

| Obvod | Autor | Obtížnost | Popis | Štítky |
| --- | --- | --- | --- | --- |
| [Alarm s pamětí](obvody/aplikace/alarm-s-pameti/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Zabezpečovací zařízení: je-li zapnuté (Z = 1) a otevřou se dveře (D), okno (O) nebo hlásí čidlo pohybu (P), rozsvítí se alarm A a svítí dál i po zavření dveří, dokud se zařízení nevypne (Z = 0). Paměť tvoří klopný obvod RS z NOR. Úloha 7.6. | výuková knihovna, aplikace |
| [Indikace funkce ventilátorů](obvody/aplikace/indikace-funkce-ventilatoru/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Tři ventilátory A, B, C (1 = běží). Zelená: běží všechny. Žlutá: jeden stojí. Červená: stojí dva nebo všechny (majoritní funkce negovaných vstupů). Úloha 7.7. | výuková knihovna, aplikace |
| [Semafor](obvody/aplikace/semafor/obvod.logicflow) | Mgr. Stanislav Jan Fidrmuc | středně pokročilý | Dvoubitový synchronní čítač z klopných obvodů T a dekodér světel: červená → červená + oranžová → zelená → oranžová → červená … Každá náběžná hrana hodin C posune semafor o jednu fázi. | výuková knihovna, aplikace, klopný obvod |

