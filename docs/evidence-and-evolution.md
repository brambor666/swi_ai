# C01 — Technické ověření

**Otázka / neznámá:**
Lze rezervaci spolehlivě uložit do skutečné PostgreSQL databáze,
znovu ji načíst a zároveň zabránit překrývajícím se potvrzeným
rezervacím?

**Co jsme udělali:**
Implementovali jsme persistence vrstvu pomocí JPA a PostgreSQL,
vytvořili databázové schéma pomocí Flyway a přidali integrační
testy využívající Testcontainers. Testy ověřují uložení a načtení
rezervace a také databázový constraint zabraňující překryvu
potvrzených rezervací. Ověření jsme spustili příkazem mvn test.

**Pozorovaný výsledek:**
PostgreSQL kontejner se úspěšně spustil a Flyway vytvořil
databázové schéma. Všechny čtyři persistence integrační testy
prošly. Po uložení a načtení rezervace byla ověřena shoda ID,
uživatele a stavu DRAFT. Databázový constraint odmítl druhou
překrývající se potvrzenou rezervaci stejné učebny.
Celkem prošlo všech 18 testů bez chyb a bez přeskočení.
Build skončil výsledkem BUILD SUCCESS.

**Rozhodnutí / dopad výsledku:**
Budeme nadále používat PostgreSQL pro persistence vrstvu
a databázový constraint jako dodatečnou ochranu proti souběžným
konfliktním rezervacím. Persistence zůstane oddělena od domény
přes repository porty a integrační testy persistence budeme
dál ověřovat pomocí Testcontainers.

## Evidence C02: sjednocení v0.1 a souběh

**Baseline:** specification-v0.1.md, včetně revize REQ-01 až REQ-12. Tato úprava sjednotila časová pravidla a souběh; schvalování je popsáno samostatně ve v0.2.

**Nalezený nesoulad a řešení:** implementace a testy vyžadovaly dvě hodiny před začátkem i pro Create, Confirm a Cancel návrhu. Opraveny podle BR-04: Create/Confirm pouze před začátkem, Cancel návrhu bez časového omezení, Cancel potvrzené rezervace včetně hranice start − 2 h. Opraven byl i přehled projektu a text ve frontendu.

**Výsledky ověření:**

- Kompletní Maven `test`: 90 testů, 0 selhání, 0 chyb, 0 přeskočení, BUILD SUCCESS.
- Po přidání testu vynuceného čekání na zámek spuštěno `-Dtest=ReservationLifecycleApiTest test`: všech 22 testů prošlo bez selhání, chyb a přeskočení. Ostatní testy po této poslední změně nebyly opakovány.
- Create: uložený DRAFT; neplatný vstup, překročení kapacity a začátek v minulosti odmítnuty. Doménový test ověřil úspěch sekundu před začátkem a odmítnutí přesně na začátku.
- Availability: volný i kolidující interval, navazující hranice, odmítnutí neplatného dotazu a absence změn.
- Confirm: úspěšné potvrzení i méně než dvě hodiny před začátkem; odmítnutí konfliktu a potvrzení přesně na začátku.
- Cancel: zachovaný CANCELLED a uvolněná dostupnost; opakování odmítnuto; návrh zrušen i po konci; potvrzená rezervace na dvouhodinové hranici zrušena, po hranici odmítnuta.
- Souběžné HTTP požadavky proti PostgreSQL přes Testcontainers: Confirm/Cancel stejné rezervace před i po dvouhodinové hranici, dvě Confirm stejné rezervace, dvě Cancel stejné rezervace a dvě konfliktní Confirm různých rezervací. Pozdní potvrzení neobnovilo CANCELLED; opakované přechody měly nejvýše jeden úspěch; konfliktní alokace právě jednu potvrzenou rezervaci.
- Vynucené čekání: necommitnutý zápis CANCELLED držel řádek, test ověřil skutečné čekání Confirm na databázový zámek. Po commitu zrušení Confirm vrátil 409 / INVALID_STATE, konečný stav zůstal CANCELLED.

**Architektonický driver:** atomická změna životního cyklu a vyhodnocení aktuálního stavu/času po čekání. Řešení dokumentuje ADR-005; oznámení se předává až po commitu.

**Zbývající předpoklady:** externě ověřená identita je při lokálním běhu simulována hlavičkou; synchronizace rozvrhů zůstává neznámá. Schvalovací proces je popsán v následující části.

**Commit aplikace:** `eb64d8862a8019d06964a0f4eddf82b021d553cb` obsahuje sjednocení v0.1 i následný schvalovací proces v0.2. Výsledky výše zachycují ověření před přidáním schvalování.


## Evidence C02: schvalovací změna v0.2

**Baseline:** specification-v0.2.md. Původní v0.1 zůstává zachovaná. Analýza dopadu je v change-c02-approval.md. Diagramy v0.2 jsou v docs/diagrams: use-case-v0.2.png, state-v0.2.png, activity-confirm-reservation-v0.2.png, activity-approve-reservation-v0.2.png a activity-cancel-reservation-v0.2.png.

**Shrnutí dopadu:** Create a časová dostupnost beze změny. Confirm speciálního prostoru vytvoří PENDING_APPROVAL. Nový správce schvaluje / zamítá; Approve znovu ověřuje čas, kapacitu a konflikt. Pending lze zrušit před začátkem a při začátku vyprší. Pouze CONFIRMED blokuje. Ukázkový P1 vyžaduje schválení, běžné A1/B2 nikoli. Migrace V3 přidává příznak a stavy bez změny uložených rezervací.

**Výsledky ověření:**

- Kompletní Maven `test` schvalovacího procesu: 105 testů, 0 selhání, 0 chyb, 0 přeskočení, BUILD SUCCESS. Obsahuje dřívější úspěšné i negativní příklady čtyř základních operací.
- Po doplnění ochrany při změně příznaku učebny: `-Dtest=ApprovalWorkflowApiTest,ReservationTest,ReservationServiceTest,ArchitectureTest test`, 63 testů bez selhání, chyb a přeskočení, BUILD SUCCESS. V této sadě je 15 schvalovacích integračních testů. Zbytek celé sady po této změně nebyl opakován.
- Speciální Create → DRAFT; Confirm → PENDING_APPROVAL; čekání neblokovalo dostupnost. Běžná učebna dále přešla přímo do CONFIRMED.
- Opožděné Approve sekundu před startem → CONFIRMED a nedostupný interval. Opakované schválení odmítnuto.
- Neoprávněné Approve/Reject i seznam správce → 403, bez identity → 401; stav nezměněn.
- Reject → REJECTED, dostupnost zůstala volná; opakované Reject, následné Approve a Cancel odmítnuty.
- Přesně na startu → EXPIRED; Approve/Reject/Cancel odmítnuty; interval neblokován. Stejný expirační sken jako timer byl navíc explicitně spuštěn bez uživatelské operace a uložil EXPIRED.
- Cancel čekající žádosti sekundu před startem → CANCELLED; cizí Cancel odmítnuto, následné Approve odmítnuto.
- Dvě čekající žádosti stejného intervalu: první Approve uspělo, druhé odmítnuto a zůstalo PENDING_APPROVAL; následné Reject uspělo.
- Snížení kapacity během čekání způsobilo odmítnutí Approve bez změny žádosti. Rozhodnutí nad DRAFT a neznámou rezervací odmítnuto.
- Čtení z databáze zachovalo pending; po posunu řízených hodin seznam vlastníka vrátil uložené EXPIRED. Restart aplikace nebyl samostatně testován. Stav a termín žádosti jsou uložené v databázi.
- Souběh přes HTTP / PostgreSQL: Approve/Cancel stejné rezervace, dvojí Approve, Approve/Reject a Approve dvou kolidujících žádostí. Výsledky odpovídaly postupnému pořadí, žádné obnovení CANCELLED ani dvojí alokace.
- Změna requiresApproval na false u již čekající žádosti neumožnila vlastníkovi obejít správce: Confirm → 409, správce Approve → 200.
- Frontend: `node --check app.js` a kontrola vazeb na elementy prošly; vizuální ověření v prohlížeči nebylo provedeno.

**Nalezené nesoulady a řešení:** přidán explicitní zákaz Confirm z jiného stavu než DRAFT, aby nově povolený přechod pending → confirmed nemohl obejít správce. Timer v testech vypnut a stejný sken volán explicitně s řízenými hodinami, aby cached Spring kontext nevolal již ukončené testovací kontejnery. V běžné aplikaci timer zůstává zapnut.

**Drivery pro C03:** perzistentní asynchronní proces, obnova časového stavu, autorizace správce, atomický souběh rozhodnutí/rušení/expirace, oznámení po commitu. Rozhodnutí viz ADR-005 a ADR-006.

**Zbývající předpoklady / neznámé:** lokální X-User-Id simuluje skutečnou identitu; oznámení pouze loguje; synchronizace rozvrhů není rozhodnutá.

**Commit aplikace:** `eb64d8862a8019d06964a0f4eddf82b021d553cb` — Complete C02 reservation approval workflow and verification. Tento commit obsahuje ověřenou implementaci v0.2. Test reporty jsou lokálně v src/target/surefire-reports; souhrn v src/target/v02-verification.log a v02-final-check.log.

## C03 — Evidence architektury

**Baseline:** Specification Baseline v0.2, scénář OP-05 — Approve Reservation a související expirace OP-08.

**Část A:** V [architecture-and-decisions.md](architecture-and-decisions.md) jsme namapovali schválení a konfliktní větev na kód, dohledali stav, pravidlo BR-02 a závislosti a vytvořili AS-IS diagram. Nález: schválení a expirace měnily stejný stav různými cestami; expiraci spouštěl timer i kontrola před operacemi přímo přes repository.

**Drivery:** Souběh schválení a expirace, perzistentní čekání a obnova po restartu, nekolidující alokace, oprávnění správce a oznámení po commitu. Zdrojové požadavky a pravidla jsou uvedené v B.

**Rozhodovací otázka:** Kde má být vlastněna expirace čekající žádosti a jak má spolupracovat se schválením, aby při souběhu platily BR-06 a BR-09?

**Alternativy:** A — společné řízení v jedné aplikaci; B — samostatný expirační worker nad stejnou databází. Porovnání pěti kritérií je v E2.

**Průchod scénářem:** V E3 jsme porovnali schválení se souběžnou expirací, čekání na zámek do startu a výpadek expiračního procesu. Obě varianty vyžadují kontrolu aktuálního času a koordinaci uložených změn.

**ADR:** ADR-007 přijímá alternativu A. Reservation Management vlastní schválení i expiraci; timer pouze vyžádá kontrolu. Přijímáme odložení uložené expirace při výpadku aplikace. Rozhodnutí přehodnotíme při požadavku na expiraci během odstávky aplikace nebo při významném zatížení skenem.

**Pohledy:** V architecture-and-decisions.md jsou doménový třídní model (C1), kontext (G1), statická architektura (G2), vlastnictví přechodů (G3), runtime/deployment (G4), návrhová sekvence (H1) a zaměřený návrhový třídní diagram (H2). G3 navazuje na statechart v0.2. Všech pět logických prvků běží v jedné aplikaci s PostgreSQL.

**Nalezené a opravené rozpory mezi pohledy:** Před změnou kódu jsme v H1 doplnili společnou operaci expirace z H2 a upřesnili umístění kontroly oprávnění uvnitř transakce. Kontrola sedmi vazeb je v I.

**AS-IS → TO-BE delta:** V J jsme určili CHANGE pro společnou operaci expirace, volání z timeru a volání před operacemi. KEEP zachovává pravidla schválení, databázovou ochranu, uložené čekání, identitu a oznámení. VERIFY pokrývá chování a závislosti timeru.

**Změny implementace:** Doplnili jsme `ReservationUseCase.expirePendingApprovals()` a její realizaci v `ReservationService`. `ApprovalExpiry` volá inbound port. `BeanConfiguration` používá společnou operaci v samostatné transakci před následným rozhodnutím. Schéma, pravidla a HTTP endpointy jsme neměnili.

**Ověření chování:** Dne 11. 10. 2026 jsme ze složky `src` spustili:

```powershell
.\mvnw.cmd '-Dtest=ReservationTest,ReservationServiceTest,ArchitectureTest,ApprovalWorkflowApiTest,ReservationLifecycleApiTest' test
```

Výsledek: **86 testů, 0 selhání, 0 chyb, 0 přeskočení, BUILD SUCCESS**. Integrační testy spustily aplikaci přes HTTP proti PostgreSQL v Testcontainers. Prošly úspěšné schválení, konfliktní větev, hranice expirace, sken bez uživatelské operace i souběžné změny. Konkrétní doklady jsou v L1.

**Architektonické pravidlo a výsledek:** Expiry Trigger vyžádá expiraci přes inbound port a nezná repository, persistence, doménové objekty/službu, hodiny ani transakční API. `ArchitectureTest.expiryTriggerUsesInboundPort` prošel spolu se čtyřmi původními pravidly. Samostatné zopakování: `.\mvnw.cmd '-Dtest=ArchitectureTest' test` ze složky `src`.

**Zbývající nejistoty / rizika:** Identitu lokálně simuluje X-User-Id, oznámení realizuje logovací adaptér. Restart aplikace nebyl samostatně testován; ověřili jsme načtení uloženého čekání a expiraci při posunu hodin. Při výpadku aplikace se zápis EXPIRED odloží. Synchronizace pevných rozvrhů zůstává nevyřešený předpoklad projektu.

**Commit implementace:** `c0642a7f74a10819649aa694ccd28cb18533071f` — Route approval expiry through reservation use case.

## C06 — Internal Evidence Assessment

**Assessed baseline:** `c0642a7f74a10819649aa694ccd28cb18533071f`.

**Nezávislý assessment:** Aneta Wágnerová, Eliška Bučková, 23. 10. 2026; předaný soubor `SWI_C06_Assessment_Form_CZ.md`.

### F1 — C04 Quality & Measurement — CLOSED

**Claim / expected:** Projekt má doložit konkrétní řetězec Quality Concern → Criterion → Measurement → Decision.

**Observed:** Na hodnocené baseline existuje tlak Changeability v [intent-and-change.md](intent-and-change.md), výsledky funkčních a architektonických testů v tomto dokumentu a ADR v [architecture-and-decisions.md](architecture-and-decisions.md). Chybí jejich explicitní propojení přes vyhodnotitelné kritérium C04, odpovídající měření a rozhodnutí.

**Ověření:** Dne 30. 10. 2026 provedeno statické porovnání dokumentace na assessed baseline. `git ls-tree -r --name-only c0642a7f74a10819649aa694ccd28cb18533071f docs` identifikoval dostupné dokumenty; `git show <assessed-baseline>:docs/<soubor>` umožňuje zopakovat porovnání původního obsahu. Nález se týká chybějící evidence, nikoli prokázané chyby běhového chování.

**Výsledek ověření:** VERIFIED FINDING.

**Disposition:** ACCEPTED.

**Stav:** CLOSED — C04 DONE. Vyřešení potvrzeno uživatelem dne 22. 11. 2026. Výše je zachovaný původní nález a jeho ověření na hodnocené baseline.

Assessment neobsahuje další ověřený finding; F2 a F3 jsou REJECTED CANDIDATE / N/A.

## C07/C08 — A. Technická obhajoba

**Vybraná operace:** Confirm speciální učebny a následné schválení nebo expirace.

**Baseline kódu:** `f34f0ec0f31782ff1886e9b3c4020c2c39a3fe28`.

**Reporting baseline A/C:** tag `c08-report-2026-10-30-v4`, stav k 30. 10. 2026. Kód se od uvedených testů nezměnil; výsledky jsou stručně zapsané přímo v části A.

### 1. Scope & accepted behavior — co systém dělá

Náš systém rezervuje učebny. Student nebo vyučující vytváří a spravuje vlastní rezervace. Správce schvaluje speciální prostory. Aplikace řeší rezervace a dostupnost; ověření identity a doručování oznámení jsou externí hranice. V prototypu identitu zastupuje hlavička X-User-Id a oznámení se logují.

Vybranou operací je **OP-03 Confirm**. Uživatel musí být vlastníkem návrhu DRAFT a začátek musí být v budoucnosti. U běžné učebny úspěšné potvrzení vytvoří CONFIRMED. Změna C02 přidala speciální učebny: jejich potvrzení vytvoří pouze PENDING_APPROVAL. O skutečném přidělení rozhodne správce při OP-05 Approve, který znovu ověří čas, kapacitu a dostupnost.

**Invariant BR-02:** dvě potvrzené rezervace stejné učebny se nesmějí časově překrývat. Čekající žádost učebnu neblokuje. Navazující intervaly nejsou kolize.

```text
Běžná učebna:    DRAFT → CONFIRMED
Speciální:      DRAFT → PENDING_APPROVAL → CONFIRMED / REJECTED / EXPIRED
Zrušení:        DRAFT / PENDING_APPROVAL / CONFIRMED → CANCELLED
                (podle časových pravidel BR-04)
```

Evidence: [specifikace v0.2 — OP-03, OP-05, BR-02/04/08/09](specification-v0.2.md), [úplný stavový diagram](diagrams/state-v0.2.png).

### 2. Architecture — proč je systém takto rozdělený

**Hlavní architektonický driver — co musí návrh zajistit:** Pravidla pro čekající žádosti musí platit stejně bez ohledu na to, zda kontrolu spustí timer, nebo uživatelská operace. Po začátku rezervace už čekající žádost nelze schválit a musí vypršet. Tento požadavek vychází z BR-09 ve specifikaci v0.2; společné řízení schválení a expirace zdůvodňuje ADR-007.

**AS-IS — původní stav před C03:** Timer i kontrola před operacemi spouštěly expiraci přímo přes repository, tedy rozhraní pro práci s uloženými daty. Expirace tak neprocházela službou správy rezervací.

**TO-BE — navržený a nyní implementovaný stav:** Timer i kontrola před operacemi žádají o expiraci přes `ReservationUseCase`. Schválení i expiraci řídí služba `ReservationService`. Timer pouze vyžádá kontrolu prošlých žádostí, služba určí aktuální čas a repository zajistí změnu v databázi. Transakce, databázové zamykání a kontrola času dál chrání správné provedení změn při souběhu.

**Proč jsme zvolili toto řešení — ADR-007:** Porovnali jsme společné řízení v jedné aplikaci se samostatným programem, který by zajišťoval expiraci. Zvolili jsme jednu aplikaci, protože pro současný rozsah stačí a nemusíme provozovat další proces. Nevýhodou je, že při výpadku aplikace se zápis `EXPIRED` odloží. Když pak přijde opožděné schválení, kontrola aktuálního času ho stejně odmítne. Samostatný program bychom zvažovali, pokud by expirace musela běžet i během odstávky aplikace.

Statický pohled — kdo za co odpovídá:

```text
ReservationController → ReservationUseCase → ReservationService
ApprovalExpiry        → ReservationUseCase       │
                                                ├→ Reservation (stav a pravidla)
                                                ├→ repository porty → JPA → PostgreSQL
                                                └→ NotificationPort → logovací adaptér
BeanConfiguration: transakční obal a předání oznámení po commitu.
```

Controller přijímá HTTP požadavek a zavolá vstupní rozhraní `ReservationUseCase`. Služba `ReservationService` řídí operaci. Objekt `Reservation` kontroluje pravidla, například povolený stav a čas. Repository adaptéry zajišťují načtení a uložení dat v PostgreSQL.

Dynamický pohled — průběh schválení:

```text
Požadavek správce → expirace ve vlastní transakci
→ transakce schválení: oprávnění → zámek rezervace → kontroly → uložení
→ commit → pokus o oznámení → odpověď
```

Při schvalování tedy nejprve uložíme expiraci prošlých žádostí. Potom v další transakci ověříme správce, načteme rezervaci pod zámkem a zkontrolujeme podmínky schválení. Až po úspěšném uložení a potvrzení transakce se pokusíme předat oznámení.

Evidence: [architektura — A7, E1–E3, ADR-007, G2, H1](architecture-and-decisions.md), [ApprovalExpiry](../src/src/main/java/cz/vsb/reservation/infrastructure/config/ApprovalExpiry.java).

### 3. Detailed Design — jak probíhá konkrétní rozhodnutí

Vybraná jednotka je **schvalování a expirace rezervací**. Metoda `approveReservation(Long id, String userId)` přijímá ID rezervace a správce, vrací aktualizovanou Reservation. Úspěch vyžaduje existující PENDING_APPROVAL, oprávněného správce, čas před začátkem, dostatečnou kapacitu a žádnou kolizi. Výsledkem je uložené CONFIRMED a pokus o oznámení po commitu.

Algoritmus odpovídající aplikační cestě v kódu:

```text
1. Prošlé čekající žádosti expirují v samostatné transakci.
2. Transakce rozhodnutí ověří správce a načte rezervaci pod zámkem.
3. Služba načte učebnu, ověří PENDING_APPROVAL a nepřítomnost kolize.
4. Reservation.approve ověří now < start a kapacitu; změní stav na CONFIRMED.
5. Transakce uloží změnu, provede commit a potom předá oznámení.
```

Zámek řádku chrání souběžné změny stejné rezervace. Databázový EXCLUDE constraint chrání proti překryvu různých rezervací. Odmítnuté schválení nic nepotvrdí; již provedená expirace zůstane uložená. Selhání oznámení nevrací schválení zpět.

| Větev | Výsledek |
|---|---|
| Všechny podmínky splněny | 200, CONFIRMED |
| Chybí identita / uživatel není správce | 401 / 403 |
| Rezervace nebo učebna neexistuje | 404 |
| Nesprávný stav, kolize, nadkapacita nebo prošlý čas | 409 |

**Hranice:** sekundu před začátkem lze schválit, přesně při začátku již ne. Relevantní unit test `approve_confirmsPending_untilOneSecondBeforeStart` obsahuje:

```java
Reservation r = existing(30, PENDING_APPROVAL);
r.approve(resource, START.minusSeconds(1));
assertEquals(CONFIRMED, r.getState());
```

Druhý test `approve_rejectsAtStartAndOverCapacity_keepingPending` ověřuje odmítnutí přesně při začátku i překročení kapacity. Samotný doménový objekt při odmítnutí zůstává PENDING_APPROVAL; změnu na EXPIRED zajišťuje samostatná expirace v aplikační cestě. Oba testy prošly v sadě ReservationTest.

Evidence: [C05](c05_detailed_design.md), [BeanConfiguration](../src/src/main/java/cz/vsb/reservation/infrastructure/config/BeanConfiguration.java), [ReservationService](../src/src/main/java/cz/vsb/reservation/domain/service/ReservationService.java), [Reservation](../src/src/main/java/cz/vsb/reservation/domain/model/Reservation.java), [ReservationTest](../src/src/test/java/cz/vsb/reservation/domain/ReservationTest.java).

### 4. Verification & Evidence — čím to dokazujeme

Ověření proběhlo na uvedené baseline kódu. Očekávání vycházejí ze specifikace REQ-14/REQ-16 a BR-09. Oracle, tedy podle čeho rozhodujeme o správnosti, tvoří konkrétní očekávané HTTP odpovědi, uložený stav v DB a dostupnost učebny. Pouhé přijetí odpovědi 200 by nestačilo.

Pozitivní případ je schválení sekundu před začátkem; hraniční případ je odmítnutí přesně při začátku. Oba prošly. Celkem prošlo 97 testů ve dvou bězích.

**C04:** DONE — vyřešení potvrzeno uživatelem dne 22. 11. 2026; související finding F1 je CLOSED.

### Dva ověřovací příklady

[ApprovalWorkflowApiTest](../src/src/test/java/cz/vsb/reservation/infrastructure/web/ApprovalWorkflowApiTest.java) používá řízený čas UTC a skutečnou PostgreSQL přes Testcontainers. Periodický timer je vypnutý; expirace před rozhodnutím zůstává aktivní. Očekávání vycházejí z REQ-14, REQ-16 a BR-09.

V obou příkladech jde o čekající žádost pro schvalovanou učebnu, rozhoduje `admin`, kapacita vyhovuje a interval nekoliduje. Začátek je `2026-12-01T10:00:00Z`; v pozitivním příkladu je čas nastaven na `09:59:59Z`, v hraničním na `10:00:00Z` téhož dne.

| Příklad / test | Očekávaný výsledek | Aktuální výsledek |
|---|---|---|
| Schválení sekundu před začátkem: `delayedApproval_doesNotBlock_untilApproved` | Před schválením je učebna volná. Správce dostane 200, DB obsahuje CONFIRMED a učebna je obsazená. Opakování vrátí 409. | **PASS**, 30. 10. 2026; odpovědi, stav DB i dostupnost odpovídají očekávání. |
| Přesně při začátku: `exactStart_expiresAndCannotBeApprovedOrCancelled` | Schválení vrátí 409, DB obsahuje EXPIRED, zamítnutí i zrušení vrátí 409 a učebna zůstane volná. | **PASS**, 30. 10. 2026; odpovědi, stav DB i dostupnost odpovídají očekávání. |

**Výsledky ověření — 30. 10. 2026:** kód `f34f0ec0f31782ff1886e9b3c4020c2c39a3fe28`, Windows, JDK 21.0.10, Maven Wrapper. Integrační testy použily Docker 29.8.0 a PostgreSQL 16 přes Testcontainers.

| Testovací sada | Počet | Výsledek |
|---|---|---|
| ReservationTest | 27 | PASS |
| ReservationServiceTest | 24 | PASS |
| ArchitectureTest | 6 | PASS |
| ApprovalWorkflowApiTest | 18 | PASS |
| ReservationLifecycleApiTest | 22 | PASS |
| **Celkem ve dvou bězích** | **97** | **0 selhání, 0 chyb, 0 přeskočení; BUILD SUCCESS** |

Oba příklady výše prošly. Souběžné testy `concurrentConflictingConfirmations_onlyOneAllocation` a `concurrentConflictingApprovals_onlyOneAllocation` také prošly: z dvojice kolidujících požadavků jeden vrátil 200, druhý 409 a v databázi byla právě jedna CONFIRMED rezervace. Jde o 97 vybraných testů, nikoli celou testovací sadu projektu.

Příkazy pro zopakování ze složky `src`:

```powershell
.\mvnw.cmd '-Dtest=ReservationTest,ReservationServiceTest,ArchitectureTest' test
.\mvnw.cmd '-Dtest=ApprovalWorkflowApiTest,ReservationLifecycleApiTest' test
```
**Omezení:** identita je simulována hlavičkou X-User-Id, oznámení se logují a skutečný restart aplikace nebyl samostatně ověřen.

### 5. C06 Findings & Engineering Decision — co zjistil druhý tým

Druhý tým zjistil F1: chybí úplný řetězec C04 Quality Concern → Criterion → Measurement → Decision. Statické porovnání dokumentace na původní assessed baseline `c0642a7f74a10819649aa694ccd28cb18533071f` potvrdilo chybějící propojení.

**Disposition: ACCEPTED. Stav: CLOSED.** C04 je DONE podle potvrzení uživatele ze dne 22. 11. 2026.

## Registr rizik — C07/C08

Stav k 30. 10. 2026. L = pravděpodobnost, I = dopad (1 nízké, 2 střední, 3 vysoké). Priorita podle L × I: 1–2 LOW, 3–4 MEDIUM, 6–9 HIGH.

### R-01

- **Popis rizika:** Změníme chování rezervací → zapomeneme upravit dokumentaci → popis projektu nebude odpovídat kódu.
- **Kategorie:** Scope / Requirements — shoda dokumentace a řešení.
- **Počáteční riziko (L/I/priorita/důvod):** L=2, I=2, MEDIUM (4). Potvrzování popisuje specifikace i podrobný návrh; při změně může některý popis zůstat starý a způsobit nejasnosti při hodnocení.
- **Strategie ošetření a zdůvodnění:** MITIGATE — porovnat popis s kódem a odstranit rozdíly.
- **Opatření, vlastník, termín:** Zkontrolovat, že aktuální specifikace a C05 popisují stejné potvrzování a rušení jako kód. Jakub Juchelka, 30. 10. 2026.
- **Důkaz účinnosti a stav ověření:** NOT VERIFIED — úplná kontrola shody aktuální specifikace, C05 a kódu zatím není doložena.
- **Očekávané reziduální riziko:** L=1, I=2, LOW (2) po kontrole a opravě případných rozdílů.
- **Skutečné reziduální riziko / NOT VERIFIED:** NOT VERIFIED.
- **Přijetí reziduálního rizika, vlastník, zdůvodnění:** Přijato; Jakub Juchelka. Riziko přijímáme s kontrolou dokumentace při změně chování.
- **Monitoring, trigger, contingency, další review:** Sledovat změny chování a dokumentace. Trigger: změna pravidla nebo nalezený rozpor s kódem. Contingency: určit platné chování podle přijaté specifikace a opravit odpovídající dokument nebo kód. Další review: 6. 11. 2026.

### R-02

- **Popis rizika:** Úkol má svého vlastníka → člen týmu nebude dostupný → jeho práci nebo část obhajoby nebude mít kdo převzít.
- **Kategorie:** People / Resources — dostupnost týmu.
- **Počáteční riziko (L/I/priorita/důvod):** L=1, I=2, LOW (2). Konkrétní absence není doložena; pokud nastane bez zastoupení, zpozdí přípravu.
- **Strategie ošetření a zdůvodnění:** MITIGATE — připravit zastoupení, aby práce nezávisela na jedné osobě.
- **Opatření, vlastník, termín:** Projít společně část A a rozdělit, kdo převezme nepřítomného. Filip Vodák, 30. 10. 2026.
- **Důkaz účinnosti a stav ověření:** NOT VERIFIED — společný průchod a rozdělení zastoupení zatím nejsou doloženy.
- **Očekávané reziduální riziko:** L=1, I=1, LOW (1) po ověření, že zástupce umí část vysvětlit.
- **Skutečné reziduální riziko / NOT VERIFIED:** NOT VERIFIED.
- **Přijetí reziduálního rizika, vlastník, zdůvodnění:** Přijato; Filip Vodák. Nízké počáteční riziko absence přijímáme s plánovaným zastoupením; jeho účinnost zatím není ověřena.
- **Monitoring, trigger, contingency, další review:** Sledovat dostupnost členů. Trigger: člen oznámí, že úkol nebo obhajobu nezvládne. Contingency: práci a výklad převezme domluvený zástupce. Další review: 2. 11. 2026.

### R-03

- **Popis rizika:** Dvě žádosti o stejnou učebnu se stejným časem se potvrzují současně → obě mohou získat stav CONFIRMED → učebna bude přidělená dvakrát.
- **Kategorie:** Technical / Quality — překryv rezervací.
- **Počáteční riziko (L/I/priorita/důvod):** L=2, I=3, HIGH (6). Bez ochrany mohou oba požadavky současně zjistit volnou učebnu; dvojí přidělení porušuje hlavní pravidlo BR-02.
- **Strategie ošetření a zdůvodnění:** MITIGATE — databázová ochrana zabrání dvojímu přidělení a souběžné testy ověří její funkčnost.
- **Opatření, vlastník, termín:** Zachovat databázový zákaz překryvu a ověřit současné Confirm i Approve dvou kolidujících rezervací. Jakub Juchelka, 30. 10. 2026.
- **Důkaz účinnosti a stav ověření:** VERIFIED pro verzi `f34f0ec0f31782ff1886e9b3c4020c2c39a3fe28`: dne 30. 10. 2026 prošly testy `concurrentConflictingConfirmations_onlyOneAllocation` a `concurrentConflictingApprovals_onlyOneAllocation`. Potvrzena byla vždy právě jedna rezervace. Výsledky jsou zapsané v části A.
- **Očekávané reziduální riziko:** L=1, I=3, MEDIUM (3) po ověření ochrany.
- **Skutečné reziduální riziko / NOT VERIFIED:** L=1, I=3, MEDIUM (3). Ochrana je ověřená; dopad případného porušení zůstává vysoký.
- **Přijetí reziduálního rizika, vlastník, zdůvodnění:** Přijato; Jakub Juchelka. Databázová ochrana i souběžné testy fungují na současné verzi.
- **Monitoring, trigger, contingency, další review:** Sledovat výsledky souběžných testů. Trigger: test selže nebo se změní potvrzování či databázová ochrana. Contingency: opravit nebo vrátit změnu a testy zopakovat. Další review: 2. 11. 2026 a po změně potvrzování nebo databázové ochrany.

### R-04

- **Popis rizika:** Práci na úkolu ze cvičení necháme na poslední chvíli → úkol nestihneme dokončit v termínu → odevzdáme neúplný nebo opožděný výstup.
- **Kategorie:** Schedule / Integration — dodržení termínů cvičení.
- **Počáteční riziko (L/I/priorita/důvod):** L=2, I=2, MEDIUM (4). Úkoly navazují na společný projekt a vyžadují rozdělení práce; zpoždění může ovlivnit odevzdání i přípravu na další cvičení.
- **Strategie ošetření a zdůvodnění:** MITIGATE — rozdělení práce a průběžná kontrola umožní odhalit zpoždění včas.
- **Opatření, vlastník, termín:** Po každém cvičení rozdělit úkol mezi členy, určit termín a před odevzdáním zkontrolovat dokončení. Kryštof Lalošák, zavedení postupu 30. 10. 2026; opakovat u každého úkolu.
- **Důkaz účinnosti a stav ověření:** NOT VERIFIED — zatím není doložené včasné dokončení celého úkolu podle tohoto postupu.
- **Očekávané reziduální riziko:** L=1, I=2, LOW (2) po ověření postupu při odevzdání úkolu.
- **Skutečné reziduální riziko / NOT VERIFIED:** NOT VERIFIED.
- **Přijetí reziduálního rizika, vlastník, zdůvodnění:** Přijato; Kryštof Lalošák. Riziko přijímáme s průběžnou kontrolou a možností přerozdělit práci.
- **Monitoring, trigger, contingency, další review:** Sledovat dokončení úkolů vůči termínům. Trigger: některá část práce zaostává za plánem. Contingency: přerozdělit práci a přednostně dokončit povinné části zadání. Další review: před každým odevzdáním.

**Uzavřený finding:** F1 — C04; **ACCEPTED / CLOSED**, vyřešení potvrzeno uživatelem dne 22. 11. 2026.

## C08 — Project Status Report

Prezentace: [C08_Project_Status.pptx](C08_Project_Status.pptx)

Reporting baseline: `c08-report-2026-10-30-v4`, 30. 10. 2026.

## C08 — Testy výchozího stavu pro CR-08

### Nové test cases pro potvrzený limit 3 h — 8. 11. 2026

**Limit:** 3 hodiny, potvrzeno členy projektového týmu; [rozhodnutí a AC pro C09](intent-and-change.md#c08--cr-08--maximální-délka-nové-rezervace). C08 ověřuje výchozí chování v0.2, které přijímá oba testované intervaly. Implementace limitu a ověření nových očekávání jsou součástí C09.

**Test basis / baseline / prostředí / předpoklady:** OP-01 a BR-01/03–06 ze specifikace v0.2, riziko R-01; aplikační commit `838f81891799db31eee423125e56354c16c03e27`, pracovní strom přidává nové testy. Java 21, Maven Wrapper, PostgreSQL 16 přes Testcontainers, Flyway V1–V3, `reservation.expiry.enabled=false`, UTC. Identita `user-1`, učebna `Učebna A1`, kapacita 30, requiresApproval=false, počet účastníků 10. Každý test vyčistí reservation i resource a založí učebnu s ID R. T je následující den v 10:00 UTC; konkrétní hodnoty vypíše test.

| # | TC-C08-01 — přesně 3 h | TC-C08-02 — 3 h + 1 s | Expected BEFORE — baseline v0.2 |
|---|---|---|---|
| 1 | Reset izolované DB, založit učebnu R | Totéž po samostatném resetu | Učebna vytvořena, reservation má 0 řádků |
| 2 | POST /reservations s X-User-Id: user-1, resourceId=R, userId=user-1, start=T, end=T+3h, participantCount=10 | Stejné údaje, end=T+3h+1s | 201, vrácené ID a DRAFT v obou případech |
| 3 | Po odpovědi SELECT podle vráceného ID přes JdbcTemplate | Totéž | Právě jeden řádek, všechny údaje odpovídají vstupu, stav DRAFT |
| 4 | Vypsat HTTP výsledek a načtený řádek, smazat testovací rezervaci | Totéž | Po kontrole a úklidu 0 rezervací |

**Actual AFTER / verdict — 8. 11. 2026, 20:57 CET:** oba případy **PASS**; 2 testy, 0 failures, 0 errors, 0 skipped; BUILD SUCCESS. Expected bylo zapsáno před během. Provedeno přes skutečné HTTP rozhraní a PostgreSQL 16.15 v Testcontainers, JDK 21.0.13, Docker 29.9.2. Po HTTP odpovědi byly nezávisle přes JdbcTemplate ověřeny všechny uložené údaje i jediný řádek v tabulce; po úklidu počet 0. Počáteční běh v sandboxu neměl přístup k Dockeru; opakování s povoleným přístupem k lokálnímu Dockeru prošlo.

| Případ | Skutečný start / end UTC | resourceId / id | HTTP / DB stav | Verdikt |
|---|---|---|---|---|
| TC-C08-01 | 2026-11-09 10:00:00 / 13:00:00 | 5 / 2 | 201 / DRAFT, počet 1, po úklidu 0 | PASS |
| TC-C08-02 | 2026-11-09 10:00:00 / 13:00:01 | 4 / 1 | 201 / DRAFT, počet 1, po úklidu 0 | PASS |

Pozorovaný výstup testů:

```text
C08 baseline resource=4 id=1 start=2026-11-09T10:00 end=2026-11-09T13:00:01 participants=10 HTTP=201 state=DRAFT DB={id=1, resource_id=4, user_id=user-1, start_time=2026-11-09 10:00:00.0, end_time=2026-11-09 13:00:01.0, participant_count=10, state=DRAFT}
C08 baseline resource=5 id=2 start=2026-11-09T10:00 end=2026-11-09T13:00 participants=10 HTTP=201 state=DRAFT DB={id=2, resource_id=5, user_id=user-1, start_time=2026-11-09 10:00:00.0, end_time=2026-11-09 13:00:00.0, participant_count=10, state=DRAFT}
Tests run: 2, Failures: 0, Errors: 0, Skipped: 0
BUILD SUCCESS
```

**Rozsah ověření:** dva integrační případy vytvoření rezervace na baseline v0.2. Nové pravidlo a navazující regresní sada se ověří v C09.

**Commit pro reprodukci:** `60612635e965d3d341277a8611d0e130d7a8b67f` obsahuje oba nové testy, které byly při původním běhu přidané v pracovním stromu. Aplikační baseline zůstává `838f81891799db31eee423125e56354c16c03e27`; mezi těmito commity není změna v `src/src/main`. Commit pro reprodukci tedy zachovává původní chování aplikace a navíc obsahuje testovací kód.

**Reprodukce:** v checkoutu commitu `60612635e965d3d341277a8611d0e130d7a8b67f`, ze složky `src`, s JDK 21 a Dockerem: `.\mvnw.cmd '-Dtest=ReservationCreationCp1Test#c08_three*' test`. Metody `c08_threeHourDraft_isAcceptedAndPersisted` a `c08_threeHoursAndOneSecondDraft_isAcceptedAndPersisted` v [ReservationCreationCp1Test](../src/src/test/java/cz/vsb/reservation/infrastructure/web/ReservationCreationCp1Test.java).

**C09 — nové očekávání po implementaci:** přesně 3 h → 201 a DRAFT; 3 h + 1 s → 409 / BUSINESS_RULE_VIOLATION s vysvětlením limitu, 0 řádků a žádné oznámení. Ověřit stejně pro běžnou i schvalovanou učebnu; zachovat stávající autorizaci a schvalování. Doplnit regrese AC-03/04 a běžnou délku 1 h. Tyto budoucí kontroly jsou PLANNED.

## C09 — Integration, CI and Release Record

**Rozhodnutí C08:** [CR-08, ACCEPT varianty A](intent-and-change.md#c08--cr-08--maximální-délka-nové-rezervace). Původní návrh 4 h byl po týmové domluvě změněn na 3 h.

**Before:** `ffc70c8` (dokončené C08); původní aplikační baseline `838f81891799db31eee423125e56354c16c03e27`. **After:** `7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625`, lokálně ověřený čistý commit (`dirty=False`). Identita artefaktu je níže. Větev `c08-c10` byla publikována; CI commitu `ec02a9554b5e0c58cad98937901a9d5659778372` prošlo. Tento commit přidává experimenty a evidenci C10 bez změny aplikačního kódu.

**Delta:** BR-10 při Create v `Reservation.createDraft`, informace formuláře, specifikace v0.3 a doplnění C05. Schéma V1–V3, role, expirace, storno, notifikace a API formát beze změny. Nový konfigurační parametr ani migrace nejsou potřeba. Context smoke test nyní používá Testcontainers, takže celá sada nezávisí na autorově lokální DB.

### Test record podle šablony C09

**Příkaz skutečného běhu pro všechny řádky:** `pwsh -NoProfile -File ./scripts/verify.ps1` z kořene repozitáře; uvnitř `src`: `mvnw -B clean verify`. Běh 22. 11. 2026, čistý commit `7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625`, exit code 0. Tabulka popisuje skutečný lokální běh tohoto commitu. Přesná fixture C09-01/02: řízené hodiny `2026-12-01T07:00:00Z`, start `2026-12-01T10:00:00Z`, user-1, správce admin, kapacita 30, počet účastníků 10, izolovaná DB vyčištěná před každým případem. ID učebny přidělí DB. Zkratka E1 odkazuje na [uložený výstup běhu](evidence/c09-local-verification.txt).

| Test ID | Accepted oracle | Exact command/data | Expected | Actual | PASS/FAIL/BLOCKED | Evidence |
|---|---|---|---|---|---|---|
| C09-01 | AC-01, BR-10 v0.3 | Společný příkaz; `ApprovalWorkflowApiTest.c09_createDurationContract`, obě kategorie učeben, délka 1 h / 3 h | 201, jeden DRAFT, uložené údaje shodné se vstupem | 4 kombinace: 201, count=1, všechny SQL assertions prošly | PASS | E1: `C09 create`, Surefire ApprovalWorkflowApiTest |
| C09-02 | AC-02, BR-10 v0.3 | Stejný test a fixture, obě kategorie, délka 3 h + 1 s | 409 BUSINESS_RULE_VIOLATION, zpráva o 3 h, DB count=0, žádné oznámení | Obě kombinace 409, count=0, notifications=0; code/message assertions prošly | PASS | E1: `C09 create`, Surefire ApprovalWorkflowApiTest |
| C09-03 | AC-03, pravidla v0.2 | Společný příkaz; ReservationTest a ReservationCreationCp1Test, neplatné intervaly, kapacita, identita a čas | Neplatný interval validační chyba; API mapování na 400, ostatní pravidla zachována | Doménové nulové/záporné intervaly odmítnuty; HTTP test nulového intervalu 400; kapacita/čas 409, cizí vlastník 403, bez identity 401 | PASS v uvedeném rozsahu | E1: obě sady bez selhání. Samostatný záporný interval přes HTTP nebyl testován. |
| C09-04 | AC-04, zachování starých dat | Společný příkaz; `c09_legacyFourHourReservation_canStillBeAllocated`, SQL fixture 4h DRAFT/PENDING_APPROVAL | Confirm vlastníkem / Approve správcem 200, SQL CONFIRMED, původní konec, oznámení po commitu | Oba případy 200 / CONFIRMED, konec +4 h zachován, notification assertions prošly | PASS | E1: `C09 legacy`, Surefire ApprovalWorkflowApiTest |
| C09-05 | Přesná hranice BR-10 | Společný příkaz; `ReservationTest.c09_durationBoundaryAndLegacyCompatibility`, 3 h + 1 ns | Přesně 3 h povoleny, jakékoli překročení odmítnuto | Doménové assertions prošly pro obě kategorie učeben | PASS | E1: ReservationTest 28/28 |
| C08 TC-01 regrese | Původní přijatý 3h úspěch | Společný příkaz; `c09_threeHourDraft_isAcceptedAndPersisted`; 2026-11-23 10:00–13:00 UTC, 10 účastníků | 201, DRAFT a správné hodnoty v SQL, po úklidu 0 řádků | 201, DRAFT, resource=5, id=1; SQL a úklid assertions prošly | PASS | E1: `C09 boundary` |
| C08 TC-02 změna chování | AC-02 nahrazuje původní povolení | Společný příkaz; `c09_threeHoursAndOneSecondDraft_isRejectedWithoutPersisting` | Nově 409 a 0 záznamů | 409 BUSINESS_RULE_VIOLATION, SQL count=0 | PASS | E1: ReservationCreationCp1Test 9/9; původní oracle 201 zachovaný na `6061263` |
| Regrese v0.2 | BR-02, životní cyklus, oprávnění, architektura | Společný příkaz; lifecycle, approval, persistence, read, service a architecture sady | Zachování překryvů, souběhu, rušení, expirace a architektonických hranic | Všechny uvedené sady bez selhání; celkem celý běh 130/130 | PASS | E1: počty a výsledky jednotlivých sad |

**Integrační hranice:** skutečné HTTP → aplikační/doménová vrstva → PostgreSQL 16 v Testcontainers. SQL čtení probíhá po HTTP odpovědi přes JdbcTemplate; test není obalený rollback transakcí. Oznámení sleduje testovací adaptér, nejde o ověření externího e-mailového systému.

**Dependency lock / runtime / schema / konfigurace:** Maven verze závislostí určuje [pom.xml](../src/pom.xml), parent Spring Boot 4.1.1, Testcontainers BOM 2.0.5 a ArchUnit 1.3.0; Maven 3.9.16 je určen [wrapper properties](../src/.mvn/wrapper/maven-wrapper.properties). Přesný vyřešený strom z běhu je uložen v [dependency snapshotu](evidence/c09-dependencies.txt); jde o inventář, nikoli samostatný lockfile. Runtime Temurin JDK 21.0.13, Windows 11. PostgreSQL v ověřeném běhu 16.15; tag `postgres:16` se může v budoucnu změnit. Schéma [V1–V3](../src/src/main/resources/db/migration), C09 bez migrace. Testovací timer `reservation.expiry.enabled=false`, čas UTC, DB přidělená Testcontainers. Pro běžný start platí [application.properties](../src/src/main/resources/application.properties) a [README](../README.md#c09--build-test-a-spuštění-z-čistého-checkoutu); proměnné DB se evidují bez tajných hodnot. ADR beze změny: vlastník operace i transakční/persistenční hranice zůstávají stejné.

**Automatizace:** [verify.ps1](../scripts/verify.ps1), [CI workflow](../.github/workflows/verify.yml), [příkazy a prostředí](../README.md#c09--build-test-a-spuštění-z-čistého-checkoutu). **CI PASS:** [GitHub Actions běh 45052990118](https://github.com/brambor666/swi_ai/actions/runs/45052990118), commit `ec02a9554b5e0c58cad98937901a9d5659778372`, 22. 11. 2026, 19:04–19:05 CET, runner ubuntu-latest / Java 21. Kroky build + integrační testy + identita artefaktu i Preserve evidence skončily success. Reporty, logy a JAR jsou v artefaktu tohoto běhu; lokální hash uvedený níže se nevydává za hash samostatně sestaveného CI artefaktu.

**Peer review implementace: APPROVED.** Kryštof Lalošák (`chrisl0601`), 23. 11. 2026, [PR #19, review 6023258272](https://github.com/brambor666/swi_ai/pull/19#pullrequestreview-6023258272), commit `59a9bd5f850b6adcec474cc5e776d9113700ee92`. Review nemá slovní ani řádkové připomínky; konkrétní námitka není doložena. Aplikační zdroje a testy odpovídají ověřené C09 baseline `7b1a057`. Filipova reprodukce níže je samostatný důkaz spuštění, nikoli toto review.

**Nezávislý čistý checkout:** PASS — provedl Filip, 05. 12. 2026.

- Provedl: Filip
- Datum: 05. 12. 2026, 12:46
- Commit: 7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625
- Prostředí: Windows 11 Pro (10.0.26300), Temurin JDK 21.0.13.1, Docker 29.8.2, PowerShell 7.7.0
- Postup: nový clone, checkout, verify.ps1, Compose a start JAR podle README.
- Build a testy: `pwsh -File ./scripts/verify.ps1` skončil úspěšně. Maven: Tests run: 130, Failures: 0, Errors: 0, Skipped: 0, BUILD SUCCESS.
- Health, seznam učeben a web: `/actuator/health` vrátil status UP (skupiny liveness a readiness). `/resources` s hlavičkou `X-User-Id: user-1` vrátil 3 učebny: Učebna A1 (kapacita 30), Učebna B2 (20) a Přednáškový sál P1 (120, vyžaduje schválení). Web `http://localhost:8080` odpověděl HTTP 200.
- Ruční opravy / problémy: žádné opravy zdrojového kódu ani konfigurace projektu. V prostředí bylo nutné ručně nastavit `JAVA_HOME` a `Path` na JDK 21 (java nebyla v PATH nového okna) a doinstalovat PowerShell 7 (`pwsh` nebyl nainstalovaný). README tyto předpoklady uvádí, ale na čistém stroji je uživatel musí splnit sám.
- Log: [c09-independent-verification.txt](../evidence/c09-independent-verification.txt). Souhrn obsahuje 130 testů bez chyb a BUILD SUCCESS, konec 5. 12. 2026 ve 12:37:12 CET. Výsledky smoke výše jsou záznamem reproduktora, nikoli obsahem Maven logu.

**Recovery a limity:** schéma beze změny, návrat k předchozí aplikaci opět dovolí delší nové rezervace, nevrátí databázová data. Praktický rollback zatím NOT RUN. Identita je simulována X-User-Id, oznámení se logují, DB image používá tag postgres:16; konkrétní verzi běhu uvádí log. Produkční autentizace, externí doručování a importy nejsou ověřené.

**Release decision: READY pro prototypový rozsah C09 (posouzeno 7. 12. 2026).** Review PR #19, nezávislá reprodukce Filipa a úspěšné CI dokládají podmínky vydání C09. Produkční omezení a neprovedený praktický rollback uvedené výše zůstávají. Historické HOLD v záznamu 22. 11. zachycuje tehdejší stav.

### Skutečné výsledky — 22. 11. 2026

- Finální `pwsh -NoProfile -File ./scripts/verify.ps1`: **PASS**, exit code 0. `mvnw clean verify`: **130 testů, 0 failures, 0 errors, 0 skipped**, BUILD SUCCESS. Vyřešené závislosti byly exportované úspěšně. Windows 11, Temurin JDK 21.0.13, Maven Wrapper 3.9.16.
- Nové AC: všech šest kombinací běžná/schvalovaná učebna × 1 h / 3 h / 3 h + 1 s odpovídalo oracle. U odmítnutí 409, DB count=0 a notifications=0. Obě staré 4h rezervace byly potvrzené a nezávisle přečtené jako CONFIRMED.
- Regresní sady i contextLoads s vlastní PostgreSQL prošly. Skutečné SQL výsledky jsou v [uloženém souhrnu](evidence/c09-local-verification.txt); úplné logy a reporty lokálně v `artifacts/c09` a při budoucím CI běhu jako upload artifact.
- Lokální start JAR ze stejného čistého commitu proti nové izolované PostgreSQL: **PASS**, health UP, načtené učebny a text limitu v HTML. Po testu byly aplikace i dočasná DB ukončené. Vizuální kontrola v prohlížeči NOT RUN. Toto není nezávislá reprodukce druhým členem.
- Ověřený JAR: `reservation-system-0.0.1-SNAPSHOT.jar`, SHA-256 `F1E68508E17E09CE06710F528978D048737A3961891305B5BD8CB7A99C5F913E`. Build i smoke se vztahují k tomuto artefaktu; manifest uvádí `dirty=False`. Release rozhodnutí zůstává HOLD do review a nezávislé reprodukce.
- Kontrola odkazů: 52 lokálních cílů existuje; `git diff --check` bez chyb. Statická kontrola autora ověřila guard pouze při Create, zachování konstruktoru a stávající předání serverové chyby frontendem. Nenahrazuje peer review.

**Aktualizace 7. 12. 2026:** review PR #19 a Filipův čistý checkout z 5. 12. jsou doložené; původní podmínky HOLD pro C09 jsou splněny. Nejde o nové spuštění testů 7. 12. ani o potvrzení dokončení C12.

### Otevřené položky šablony — doplnit skutečné výsledky

| Položka | Aktuální stav | Co přesně doplnit / další krok |
|---|---|---|
| After commit/tag | DONE — `7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625` | Čistý build, 130 testů a smoke PASS; hash JAR a výstupy jsou výše |
| Peer reviewer, challenged assumption, decision | APPROVED — Kryštof Lalošák, 23. 11. 2026 | PR #19, review 6023258272, commit `59a9bd5`; bez konkrétní slovní námitky |
| Independent reproducer, steps, actual, hidden fix | PASS — Filip, 5. 12. 2026, `7b1a057` | Nový clone, 130 PASS, smoke a prostředí viz záznam výše; nastavení JDK/PowerShell, bez oprav projektu |
| CI feedback | PASS — commit `ec02a95` | [Běh 45052990118 a artefakt s důkazy](https://github.com/brambor666/swi_ai/actions/runs/45052990118); build/test i archivace success |
| Release decision | READY pro prototypový rozsah C09, 7. 12. 2026 | Review #19 + nezávislá reprodukce + CI; známá omezení zachována |

Review a nezávislá reprodukce jsou doložené samostatně. Historické výsledky a omezení nejsou přepisovány na nové provedení.

## C10 — Provozní situace a logy

**Testovaná verze:** `7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625`, C09 JAR SHA-256 `F1E68508E17E09CE06710F528978D048737A3961891305B5BD8CB7A99C5F913E`. Commit `7cbf5a5` mění jen evidenci, aplikační kód je totožný. Očekávání byla zapsána před prvním pokusem dne 22. 11. 2026. Úspěšný běh: 18:57:56–18:58:17 CET; Windows 11, JDK 21.0.13, PostgreSQL 16.15 v novém izolovaném kontejneru. Použita pouze syntetická data (c10-test, učebna 1, kapacita 30, 10 účastníků, datum 24. 11. 2026, UTC).

| Situace | Očekávaný a skutečný výsledek | Jak jsme správnost ověřili | Co ukazují logy / je log potřeba? |
|---|---|---|---|
| Úspěšné potvrzení | Expected: Create 201 / DRAFT, Confirm 200 / CONFIRMED. Actual: stejné, rezervace 1, interval [10:00,11:00). **PASS** | Samostatné SQL čtení přes psql: ID, učebna, začátek, konec i CONFIRMED odpovídají vstupu | Další log každého úspěchu nepotřebujeme. Stávající prototyp loguje předání oznámení; správnost dokládáme HTTP a SQL, ne oznámením. |
| Zamítnutá kolize | Expected: vytvořit DRAFT [10:30,11:30), odmítnout Confirm 409 BUSINESS_RULE_VIOLATION. Actual: 409, první rezervace CONFIRMED, druhá DRAFT. **PASS** | SQL čtení obou řádků; join potvrzených intervalů vrací 0 překryvů | Běžná kolize není technická chyba. Pro současný projekt stačí srozumitelná odpověď API; bez požadavku na audit nepřidáváme ERROR ani další log každého odmítnutí. |
| Technická porucha a obnova | Expected: po zastavení DB jediný Create skončí 5xx; po obnově DB se provoz obnoví. Actual: HTTP 500 přibližně za 2 s, po startu DB health 200 a nová odlišná rezervace 3 [14:00,15:00) vytvořená a potvrzená. **PASS** | Po obnově nejprve SQL potvrdilo původní 2 řádky beze změny, až potom proběhl nový zápis. Žádné slepé opakování neúspěšného Create. Nová rezervace SQL CONFIRMED | Hikari/Hibernate: timeout a SQLState 08001; dispatcherServlet: CannotCreateTransactionException; příčina Connection refused. Čas a komponenta jsou v logu, pozorovaný HTTP 500 a operace /reservations v testovacím záznamu. |
| Restart aplikace | Expected: potvrzené rezervace přežijí ukončení procesu a nové spuštění nad stejnou DB, další operace uspěje. Actual: zachované 3 původní řádky; nová rezervace 4 [16:00,17:00) vytvořena a potvrzena. **PASS** | Shoda SQL snapshotu před a po restartu; GET /reservations 200 se zachovanou rezervací 1; další Create 201 / Confirm 200 a SQL CONFIRMED | Dva skutečné procesy a dva starty v logu. Vynucené ukončení procesu na Windows nezapsalo korektní shutdown Springu; čas a exit code zachytil experiment runner. Neprokazujeme graceful shutdown ani dokončení rozpracovaných transakcí. |

**Důkazy:** [výsledky včetně HTTP a SQL snapshotů](evidence/c10-results.json), [pouze relevantní ukázky logů](evidence/c10-log-excerpts.txt). Úplné lokální logy: `artifacts/c10/20261122T175756Z`. Časy aplikace jsou CET (UTC+1), testovací záznamy UTC. Záznamy neobsahují hesla ani tokeny; identita je syntetická. Aplikace i testovací kontejner byly po pokusech odstraněny z běhu.

**První neúspěšný pokus:** běh `20261122T175610Z` je **FAIL při obnově spojení**, nikoli PASS. Potvrzení i kolize prošly a po obnovení DB SQL ukázalo nezměněná data, ale health aplikace zůstal neúspěšný. Tento pokus používal automaticky přidělený host port; jeho zachování po stop/start nebylo zaznamenané, proto příčinu nelze zpětně s jistotou uzavřít. Oprava testovacího postupu: pevně namapovaný volný port a výslovná kontrola shody portu po restartu. Opakování všech čtyř pokusů se stejným JAR prošlo. Aplikační kód se neměnil.

**Závěr o logování:** smysl mají technické poruchy závislostí a start/ukončení procesu. Existující logy spolu s naměřenou odpovědí určily čas, komponentu, chybu připojení a reakci HTTP 500, proto nebylo potřeba přidávat další log do aplikace. Příčina vyvolané poruchy je známá ze záznamu zastavení testovací DB; samotné Connection refused by bez něj neprokázalo, proč DB neodpovídá. Absenci částečného zápisu, zákaz překryvů a zachování rezervací po restartu bylo nutné ověřit v DB. Logování všech úspěchů a běžných kolizí by zde přidávalo šum bez stanoveného auditního požadavku.

**Reprodukce:** [scripts/c10_operations.py](../scripts/c10_operations.py), Python 3, Java 21 a spuštěný Docker; z kořene repozitáře nad JAR sestaveným z uvedeného commitu:

```powershell
python scripts/c10_operations.py --jar src/target/reservation-system-0.0.1-SNAPSHOT.jar --commit 7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625
```

Skript vytváří vlastní DB, žádnou existující nezastavuje. Pro rychlý deterministický pokus používá Hikari connection timeout 2000 ms a validation timeout 1000 ms, timer expirace zůstává zapnutý. Tím se mění pouze testovací konfigurace; 2s latence není tvrzením o výchozí produkční konfiguraci. Test restartuje proces až po dokončených požadavcích. Nevytváří důkaz nezávislého checkoutu C09 ani jeho peer review.

## C11 — Plán validace

**Verze plánu:** C11-v1, 29. 11. 2026. Připraveny jsou všechny metody A–D. Metodu nebo kombinaci pro skutečné provedení v C12 určí cvičící. Veškeré výsledky studií jsou zatím **NOT RUN**.

### Společné informace

| Položka | Váš údaj |
|---|---|
| Tým / repozitář | Kryštof Lalošák, Filip Vodák, Jakub Juchelka; https://github.com/brambor666/swi_ai |
| Verze / commit | Výchozí zdrojový commit `59a9bd5f850b6adcec474cc5e776d9113700ee92`, specifikace v0.3. Před C12 zaznamenáme skutečný spuštěný build; při změně aplikace znovu zkontrolujeme platnost plánu. |
| Cílová role a účel | Student nebo vyučující potřebuje skutečně zajistit učebnu pro skupinovou práci a při zrušení setkání ji uvolnit ostatním. |
| Rozhraní a dokumentace | Existující web na http://localhost:8080/, běžná nápověda ve formuláři a README. Běžné učebny A1 a B2 nevyžadují schválení správcem. |
| Prostředí a přístup | Lokální testovací instance, JDK 21, PostgreSQL 16 v Dockeru. Identita `c11-user` zadaná ve webu; jde o simulaci identity pomocí `X-User-Id`, nikoli produkční přihlášení. |
| Testovací data | 10 účastníků, A1 10:00–11:00 a B2 12:00–13:00. Den T je kalendářní den sedm dní po konání studie; před předáním karet jej nahradíme konkrétním datem. Prohlížeč používá Europe/Prague, API UTC. ID učeben zjistíme z `GET /resources`, neodhadujeme je. |
| Příprava a reset | Před každou metodou ověříme volnost obou intervalů. Pro A2 a C2 tým pod identitou `c11-user` vytvoří a potvrdí samostatnou rezervaci B2 a zaznamená její ID. Pro A1, B, C1 a D musí být A1 volná. Mezi metodami zrušíme pouze vlastní testovací rezervace a znovu ověříme dostupnost; historii nemažeme. Během úlohy reset neprovádíme. Při cizí kolizi zvolíme jiný volný budoucí den a upravíme všechny karty. |
| Nezávislé ověření | Po oznámení dokončení tým samostatně načte `GET /reservations` s `X-User-Id: c11-user`, vybere zaznamenané ID a porovná učebnu, vlastníka, interval, počet účastníků a stav. Zvlášť načte dostupnost příslušné učebny a intervalu. Hláška webu ani odpověď na zápis sama nejsou důkazem. |
| Účastník a limity | Jeden student z jiného týmu jako proxy cílového uživatele. Jeho zkušenost nereprezentuje všechny studenty a vyučující. Při opakovaném použití stejného člověka zaznamenáme pořadí metod a předchozí zkušenost; pozdější pokusy nepovažujeme za první použití. |

**Kontrola připravenosti:** při přípravě byl spuštěn web i databáze a ověřena HTTP odpověď 200 a načtení učeben. Uživatel v této konverzaci potvrdil, že vlastní kontrola potvrzení a zrušení funguje. Toto je kontrola připravenosti podle sdělení uživatele, nikoli pozorování účastníka C12. Konkrétní ID, čas ani stavové výpisy tohoto ručního pokusu nebyly dodány; nevydáváme jej za provedení metod A–D ani za ověření jejich budoucích seed dat.

**Běžné spuštění z kořene repozitáře** (existující sestavený JAR; sestavení viz README):

```powershell
docker compose -f ./src/src/docker-compose.yml up -d
java -jar ./src/target/reservation-system-0.0.1-SNAPSHOT.jar
```

**Interní kontrola skutečného stavu:** `GET /resources/{resourceId}/availability?start={zacatekUTC}&end={konecUTC}`, také s hlavičkou `X-User-Id`. API přijímá UTC v ISO formátu bez zónového suffixu, např. `2026-12-07T09:00:00`. Pro každý pokus uložíme skutečné použité UTC hodnoty, odpověď dostupnosti a odpovídající řádek ze seznamu rezervací. Samostatné čtení ověřuje uložený stav nezávisle na hlášce při zápisu; stále používá stejný backend a neprokazuje absenci všech jeho chyb.

**Připravený běh:** studie dne **30. 11. 2026**, datum T = **7. 12. 2026**. Časy na kartách jsou Europe/Prague (UTC+1). Přesný čas studie dosud není určen.

| Údaj pro běh | Stav přípravy |
|---|---|
| Účastník z jiného týmu | Dosud neurčen; před studií domluvíme studenta z jiného týmu a zapíšeme jeho identifikátor a tým. |
| Moderátor | Jakub Juchelka — předává zadání, vede rozhovor a řídí průběh studie. |
| Pozorovatelé | Filip Vodák — zaznamenává kroky, čas, chyby, pomoc a výroky; Kryštof Lalošák — provádí interní readback a zaznamenává skutečný stav. Účastníka nenavádějí. |
| Skutečně spuštěný build | Proces Java 11804 spouští `src/target/reservation-system-0.0.1-SNAPSHOT.jar`; SHA-256 `F1E68508E17E09CE06710F528978D048737A3961891305B5BD8CB7A99C5F913E`. Hash souhlasí s evidovaným C09 artefaktem z commitu `7b1a057f1b6d1c99b4e3e690bcbb227cdcac1625`. Jde o identitu běžícího artefaktu, nikoli tvrzení, že byl sestaven z aktuálního HEAD. |
| A1 | ID učebny 1, 7. 12. 10:00–11:00 místního času = 09:00–10:00 UTC; samostatné API čtení dostupnosti vrátilo `available: true`. |
| Připravená B2 pro A2 | ID učebny 2, **ID rezervace 2**, vlastník `c11-user`, 10 osob, 7. 12. 12:00–13:00 místního času = 11:00–12:00 UTC. Po vytvoření a potvrzení samostatný `GET /reservations` ověřil všechny tyto atributy a stav `CONFIRMED`; dostupnost vrátila `available: false`. |
| Důkaz přípravy | [c11-preparation.json](evidence/c11-preparation.json), kontrola 29. 11. 2026 ve 22:59 CET. Jde výhradně o přípravu dat, výsledky A–D zůstávají NOT RUN. |

Bezprostředně před studií zopakujeme kontrolu dostupnosti A1 a stavu B2 a ověříme, že se běžící artefakt nezměnil. Pokud účastník B2 zruší, před dalším nezávislým pokusem připravíme novou potvrzenou rezervaci a zaznamenáme nové ID. ID nové A1 se doplní až po jejím vytvoření.

Účastník dostane jen příslušnou **kartu účastníka**, konkrétní datum, identitu a běžnou nápovědu. Interní protokol, správné technické stavy, API kontrolu a kritéria mu nepředáváme. Moderátor může objasnit význam zadání; prozrazení tlačítka nebo dalšího kroku se vždy zapíše jako navádějící pomoc. Čas je doplňková metrika, nikoli samostatný důvod neúspěchu. Při nemožnosti pokračovat pokus ukončíme a zaznamenáme překážku.

### A — Pozorované uživatelské úlohy

**Validační otázka:** Dokáže nový uživatel samostatně zajistit učebnu a zrušit existující rezervaci a správně poznat, že práci dokončil?

#### Karta účastníka A

> Jste student, který organizuje skupinovou práci. Použijte aplikaci pod přidělenou identitou a její běžnou nápovědu.
>
> **A1:** Zajistěte učebnu A1 pro 10 lidí dne 7. 12. 2026 od 10:00 do 11:00. Řekněte, kdy je podle vás hotovo.
>
> **A2:** Setkání v učebně B2 dne 7. 12. 2026 od 12:00 do 13:00 se ruší. Rezervace je již připravená mezi vašimi rezervacemi. Zařiďte, aby učebnu mohli využít ostatní, a řekněte, kdy je podle vás hotovo.

#### Interní protokol A

- A1 začíná s volnou A1. A2 začíná s vlastní předem připravenou B2 ve stavu `CONFIRMED`; na úspěchu A1 nezávisí.
- Zaznamenáme důležité akce, čas, zastavení, chyby, přesná slova o dokončení a každou poskytnutou pomoc.
- Úspěch A1: odpovídající A1, vlastník, interval a 10 účastníků, stav `CONFIRMED`, interval nedostupný; účastník chápe, že má učebnu zajištěnou, bez navádějící pomoci.
- Úspěch A2: původní ID B2 má `CANCELLED`, interval je dostupný a účastník chápe výsledek, bez navádějící pomoci.
- Po každé úloze použijeme společný readback. Oddělíme technické dokončení, přesvědčení účastníka a pomoc. Dokončení s pomocí zaznamenáme jako takové, nikoli jako samostatný úspěch.
- Metoda neprokáže typickou úspěšnost všech uživatelů ani sama nevysvětlí příčinu každého zaváhání.

| Úloha | Čas / akce / chyby | Pomoc | Přesný výrok o dokončení | ID / skutečný readback / dostupnost | Interpretace |
|---|---|---|---|---|---|
| A1 | — | — | — | NOT RUN | — |
| A2 | — | — | — | NOT RUN | — |

### B — Strukturovaný rozhovor a použití

**Validační otázka:** Odpovídá způsob práce s rezervací očekávání uživatele, zejména jeho představě o dokončení?

#### Otázky a karta účastníka B

1. Jak dnes řešíte zajištění učebny pro skupinovou práci?
2. Jaké informace potřebujete při výběru učebny?
3. Podle čeho poznáte, že máte učebnu skutečně zajištěnou?
4. Co očekáváte po zrušení rezervace?
5. Co by vám při rezervování způsobovalo největší nejistotu?

> **Praktická sonda po rozhovoru:** Zajistěte A1 pro 10 lidí dne 7. 12. 2026 od 10:00 do 11:00. Použijte přidělenou identitu a běžnou nápovědu. Řekněte, kdy byste ostatním oznámili, že je učebna zajištěná.

#### Interní protokol B

Před sondou je A1 volná. Ke každé odpovědi zaznamenáme krátký doslovný výrok a odděleně týmovou interpretaci očekávání. Neprozrazujeme krok potvrzení ani nevkládáme očekávanou odpověď do otázky. Zvlášť zapíšeme pozorované akce a společný readback. Porovnáme, co uživatel označil za dokončení, s uloženým stavem: samotný `DRAFT` nezajišťuje učebnu, správná `CONFIRMED` rezervace ano. Názory nepřevádíme na technické PASS/FAIL; případnou shodu nebo rozpor podložíme výrokem a stavovým důkazem.

**Limit:** rozhovor zachytí potřeby a očekávání jednotlivce; sám nedokazuje funkčnost ani rozšíření názoru v populaci.

| Otázka | Doslovný výrok | Očekávání — interpretace týmu |
|---|---|---|
| B1 | — | — |
| B2 | — | — |
| B3 | — | — |
| B4 | — | — |
| B5 | — | — |

| Sonda | Akce / chyby / pomoc | Výrok o dokončení | ID / skutečný readback / dostupnost | Shoda nebo rozpor s očekáváním |
|---|---|---|---|---|
| Rezervace A1 | — | — | NOT RUN | — |

### C — Scénářové akceptační posouzení

**Validační otázka:** Jsou výsledky zajištění a uvolnění učebny přijatelné pro zamýšlené použití?

#### Karty účastníka C

> **C1:** Potřebujete A1 pro skupinovou práci 10 lidí dne 7. 12. 2026 od 10:00 do 11:00. Zajistěte učebnu a posuďte, zda máte vše potřebné k oznámení termínu ostatním.
>
> **C2:** Setkání v B2 dne 7. 12. 2026 od 12:00 do 13:00 se ruší. Vaše rezervace je předem připravená. Posuďte, co potřebujete k tomu, abyste považovali zrušení a uvolnění učebny za vyřízené.

Otázky k oběma scénářům: „Považujete tento výsledek za splnění svého úkolu? Proč?“, „Chybí vám důležitá informace nebo podmínka?“, „Který předpoklad není jasný?“

#### Interní protokol C

| Scénář / uživatelský význam | Předem dané akceptační podmínky | Karta / námitky | Jak ověříme reálný výsledek |
|---|---|---|---|
| C1: zajistit učebnu pro skupinu | Správná A1, vlastník, termín, 10 účastníků a `CONFIRMED`; termín nedostupný; účastník rozumí dokončení. | Karta C1 a otázky výše; zaznamenat chybějící podmínky. | V C12 při výběru metody C skutečně provedeme alespoň C1. Samostatně přečteme rezervaci podle ID ze seznamu a dostupnost. |
| C2: zrušit setkání a uvolnit prostor | Původní B2 je `CANCELLED`, interval je dostupný a výsledek je účastníkovi srozumitelný. | Karta C2 a stejné otázky; námitku zaznamenat odděleně od technického výsledku. | Při provedení načteme původní ID a dostupnost; při pouhém posouzení ponecháme technické ověření NOT RUN. |

Připravená B2 je nezávislá na C1. Souhlas účastníka bez ověření běžícího systému není technický důkaz. Podmínky přijetí během pokusu nepřepisujeme; novou podmínku zapíšeme jako námitku pro další návrh.

**Limit:** student z jiného týmu neposkytuje formální zákaznické schválení. Dva scénáře nepokrývají všechny případy, schvalování speciálních prostor ani souběh.

| Scénář | Souhlas / námitka / nejasný předpoklad | Skutečně provedené kroky / pomoc | ID / readback / dostupnost | Posouzení podmínek |
|---|---|---|---|---|
| C1 | — | — | NOT RUN | — |
| C2 | — | — | NOT RUN | — |

### D — Krátký pilot

**Validační otázka:** Dokáže uživatel zvládnout souvislou změnu pracovního plánu od zajištění učebny po její uvolnění?

#### Karta účastníka D

> Organizujete skupinovou práci pro 10 lidí. Potřebujete zajistit A1 dne 7. 12. 2026 od 10:00 do 11:00. Použijte přidělenou identitu a běžnou nápovědu aplikace. Řekněte, až budete připraveni oznámit ostatním, že mají učebnu zajištěnou. Během práce vám moderátor předá zprávu o změně situace; vyřiďte ji pomocí aplikace.

Následná zpráva účastníkovi:

> Skupinová práce se ruší. Zařiďte, aby učebnu v tomto termínu mohli využít ostatní. Řekněte, až budete hotovi.

#### Interní protokol D

- Počáteční stav: volná A1, 10 účastníků, datum T, stejná identita jako výše. Orientační délka 15 minut.
- Zprávu o zrušení předáme po oznámení dokončení první fáze a zaznamenání skutečného stavu; správný stav účastníkovi neprozrazujeme. Pokud první fáze zůstala návrhem, zachováme tento fakt a nepřipravujeme skrytě potvrzenou rezervaci.
- Pozorujeme návaznost kroků, zastavení, chyby, pomoc a okamžiky, kdy účastník považuje práci za dokončenou.
- V prvním bodě ověříme správné atributy, `CONFIRMED` a nedostupnost; ve druhém totéž ID, `CANCELLED` a dostupnost. Zrušení pouhého návrhu není důkazem úspěšného celého příběhu.
- Úspěšný průchod znamená oba ověřené výsledky, odpovídající porozumění účastníka a dokončení bez navádějící pomoci. Zaznamenáme i částečné dokončení nebo dokončení s pomocí.
- Závěrečné otázky: „Kde jste si nebyli jistí, co udělat?“ a „Co vám při této práci chybělo?“
- Limit: jde o krátkou simulaci s jedním účastníkem, nikoli skutečný dlouhodobý provoz; neprokazuje kapacitu, spolehlivost ani bezpečnost produkčního systému.

| Fáze | Čas / akce / chyby / pomoc | Výrok účastníka | ID / readback / dostupnost | Interpretace |
|---|---|---|---|---|
| Zajištění A1 | — | — | NOT RUN | — |
| Zrušení a uvolnění A1 | — | — | NOT RUN | — |

| Závěrečná otázka | Doslovný výrok | Interpretace týmu |
|---|---|---|
| Nejistota při postupu | — | — |
| Chybějící podpora | — | — |

### Před C12

- [x] Každá metoda odpovídá existující aplikaci: běžné učebny, návrh, potvrzení, zrušení, seznam vlastních rezervací a dostupnost.
- [x] Účastnické podklady jsou oddělené od interních protokolů a neobsahují skrytý správný postup ani oracle.
- [x] Očekávání a interpretace jsou stanovené předem; samostatný readback je naplánovaný.
- [x] Spuštění aplikace bylo ověřeno; uživatel potvrdil vlastní kontrolu potvrzení a zrušení. Postup bezpečné přípravy a resetu je popsaný.
- [x] Doplnit datum studie 30. 11. 2026 a datum rezervací 7. 12. 2026.
- [x] Ověřit skutečný běžící build, připravit B2, zapsat její ID a samostatně načíst výchozí data; důkaz přípravy je uložen výše.
- [x] Obsazení rolí: moderátor Jakub Juchelka; pozorovatelé Filip Vodák a Kryštof Lalošák.
- [ ] Před studií domluvit a zaznamenat účastníka z jiného týmu.
- [x] Jsou uvedené limity všech čtyř metod a zástupného účastníka.
- [x] Plán je označen verzí C11-v1 a datem; výchozí zdrojový commit je uveden výše.
- [x] Dokument a důkaz přípravy jsou zahrnuty do commitu na větvi `c11`; identifikátor je dohledatelný v historii souboru.
- [x] Skutečné výsledky metod A–D jsou prázdné / **NOT RUN**.

**Metoda/metody, které se opravdu provedou na C12:** upřesní cvičící později.

**Pokyn pro zahájení studie:** bezprostředně před studií 30. 11. zopakujte readback připravených dat a kontrolu běžící verze. Kontrola přípravy z 29. 11. je doložená; tato budoucí opakovaná kontrola zatím neproběhla.
