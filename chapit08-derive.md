# Kominote TWOKECRYPTO
# Chapit 8: Derive

## Objektif Aprantisaj

Nan fen chapit sa a, ou pral kapab:

1. Defini kisa yon derive ye ak karakteristik li yo
2. Eksplike diferan kalite derive prensipal yo
3. Konprann fonksyonman opsyon (call ak put)
4. Konprann fonksyonman kontra fiti
5. Distenge ant pwoteksyon ak espekislasyon
6. Evalye risk ak rekonpans derive yo
7. Konprann wòl derive nan mache finansye

---

## 8.1 Kisa Yon Derive Ye?

### Definisyon

```
┌─────────────────────────────────────────────────────────────────┐
│                    KISA YON DERIVE YE?                          │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Yon derive se yon kontra finansye ki valè li DERIVE    │   │
│  │  (soti) nan valè yon lòt aktif ki rele AKTIF SOU-JASAN │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  DYAGRAM:                                                       │
│                                                                 │
│  ┌──────────────────┐         ┌──────────────────┐             │
│  │  AKTIF SOU-JASAN │ ──────► │     DERIVE       │             │
│  │  (Underlying)    │  valè   │                  │             │
│  │                  │  derive │                  │             │
│  │  • Aksyon        │  de     │  • Opsyon        │             │
│  │  • Obligasyon    │         │  • Fiti          │             │
│  │  • Deviz         │         │  • Swap          │             │
│  │  • Matyè premyè  │         │  • Forward       │             │
│  │  • Endis         │         │                  │             │
│  │  • To enterè     │         │                  │             │
│  └──────────────────┘         └──────────────────┘             │
│                                                                 │
│  EGZANP SENP:                                                   │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Opsyon sou aksyon Apple:                               │   │
│  │  • Aktif sou-jasan: Aksyon Apple                        │   │
│  │  • Derive: Opsyon pou achte aksyon Apple nan 200$      │   │
│  │  • Valè opsyon an depann de pri aksyon Apple           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Poukisa Derive Egziste?

```
┌─────────────────────────────────────────────────────────────────┐
│              ITILIZASYON DERIVE                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. PWOTEKSYON (Hedging)                                       │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Redui oswa elimine risk                            │    │
│     │                                                      │    │
│     │  Egzanp: Yon kiltivatè ka vann fiti sou ble pou     │    │
│     │  garanti pri rekòlt li anvan sezon fini             │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  2. ESPEKISLASYON                                              │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Fè pwofi sou mouvman pri                           │    │
│     │                                                      │    │
│     │  Egzanp: Achte opsyon call si ou kwè aksyon ap      │    │
│     │  monte, san achte aksyon an dirèkteman              │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. ABITRAJ                                                    │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Pwofite diferans pri ant mache yo                  │    │
│     │                                                      │    │
│     │  Egzanp: Si pri fiti pa aliye ak pri kach,          │    │
│     │  negosyan ka fè pwofi san risk                      │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  4. AKSÈ AK EFISYANS                                           │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  • Aksè nan mache difisil (matyè premyè, deviz)     │    │
│     │  • Levye: Kontwole gwo pozisyon ak ti kapital       │    │
│     │  • Fleksibilite: Estrateji konplèks posib           │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.2 Opsyon

### Definisyon

```
┌─────────────────────────────────────────────────────────────────┐
│                       OPSYON                                    │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Yon opsyon se yon kontra ki bay ACHETE a DWA           │   │
│  │  (men pa obligasyon) pou achte oswa vann yon aktif      │   │
│  │  nan yon pri espesifik (pri egzèsis) anvan oswa nan     │   │
│  │  yon dat espesifik (dat ekspirasyon)                    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  DE TIP OPSYON:                                                 │
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────┐      │
│  │     OPSYON CALL         │  │     OPSYON PUT          │      │
│  │     (Opsyon Achte)      │  │     (Opsyon Vann)       │      │
│  ├─────────────────────────┤  ├─────────────────────────┤      │
│  │                         │  │                         │      │
│  │  Dwa pou ACHTE aktif    │  │  Dwa pou VANN aktif     │      │
│  │  nan pri egzèsis        │  │  nan pri egzèsis        │      │
│  │                         │  │                         │      │
│  │  Ou pwofite si pri      │  │  Ou pwofite si pri      │      │
│  │  aktif MONTE            │  │  aktif DESANN           │      │
│  │                         │  │                         │      │
│  └─────────────────────────┘  └─────────────────────────┘      │
│                                                                 │
│  ELEMAN KLE:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Pri Egzèsis (Strike): Pri pou achte/vann aktif      │   │
│  │  • Dat Ekspirasyon: Dènye jou opsyon valid             │   │
│  │  • Prim: Pri ou peye pou opsyon an                     │   │
│  │  • Aktif Sou-jasan: Sa opsyon an baze sou              │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Opsyon Call

```
┌─────────────────────────────────────────────────────────────────┐
│                    OPSYON CALL                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON: Dwa pou ACHTE aktif nan pri egzèsis               │
│                                                                 │
│  EGZANP:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Aksyon XYZ negosye nan: 100$                           │   │
│  │  Ou achte: Call ak pri egzèsis 105$                     │   │
│  │  Prim peye: 3$                                          │   │
│  │  Ekspirasyon: 1 mwa                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SENARYO NAN EKSPIRASYON:                                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SI PRI = 115$:                                         │   │
│  │  • Ou egzèse: Achte nan 105$ → Vann nan 115$           │   │
│  │  • Pwofi brit: 115$ - 105$ = 10$                       │   │
│  │  • Pwofi nèt: 10$ - 3$ (prim) = 7$ pa aksyon           │   │
│  │                                                         │   │
│  │  SI PRI = 100$:                                         │   │
│  │  • Pa egzèse (poukisa achte nan 105$ si mache = 100$?) │   │
│  │  • Pèt: 3$ (prim ou te peye)                           │   │
│  │                                                         │   │
│  │  PÈT MAKSIMÒM: Prim peye (3$)                          │   │
│  │  PWOFI MAKSIMÒM: Ilimite (pri ka monte san limit)      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  GRAF PWOFI/PÈT POU ACHTE CALL:                                │
│                                                                 │
│  PWOFI                                                          │
│    │                              ╱                             │
│    │                           ╱                                │
│    │                        ╱                                   │
│    │                     ╱                                      │
│  ──┼──────────────────●────────────────── PRI AKTIF            │
│    │                 105  108                                   │
│  -3├─────────────────                                          │
│    │  (Pèt = Prim)                                             │
│  PÈT                                                            │
│                                                                 │
│  Pwen Rantabilite = Pri Egzèsis + Prim = 105 + 3 = 108$        │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Opsyon Put

```
┌─────────────────────────────────────────────────────────────────┐
│                     OPSYON PUT                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON: Dwa pou VANN aktif nan pri egzèsis                │
│                                                                 │
│  EGZANP:                                                        │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Aksyon XYZ negosye nan: 100$                           │   │
│  │  Ou achte: Put ak pri egzèsis 95$                       │   │
│  │  Prim peye: 2$                                          │   │
│  │  Ekspirasyon: 1 mwa                                     │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  SENARYO NAN EKSPIRASYON:                                      │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  SI PRI = 85$:                                          │   │
│  │  • Ou egzèse: Vann nan 95$ → Achte nan mache nan 85$   │   │
│  │  • Pwofi brit: 95$ - 85$ = 10$                         │   │
│  │  • Pwofi nèt: 10$ - 2$ (prim) = 8$ pa aksyon           │   │
│  │                                                         │   │
│  │  SI PRI = 100$:                                         │   │
│  │  • Pa egzèse (poukisa vann nan 95$ si mache = 100$?)   │   │
│  │  • Pèt: 2$ (prim ou te peye)                           │   │
│  │                                                         │   │
│  │  PÈT MAKSIMÒM: Prim peye (2$)                          │   │
│  │  PWOFI MAKSIMÒM: Pri egzèsis - Prim (si pri rive 0)    │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  GRAF PWOFI/PÈT POU ACHTE PUT:                                 │
│                                                                 │
│  PWOFI                                                          │
│    │  ╲                                                        │
│    │    ╲                                                      │
│    │      ╲                                                    │
│    │        ╲                                                  │
│  ──┼─────────●──────────────────────────── PRI AKTIF           │
│    │        93  95                                              │
│  -2├──────────────────────────────────────                     │
│    │         (Pèt = Prim)                                      │
│  PÈT                                                            │
│                                                                 │
│  Pwen Rantabilite = Pri Egzèsis - Prim = 95 - 2 = 93$          │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Pozisyon nan Opsyon

```
┌─────────────────────────────────────────────────────────────────┐
│              KAT POZISYON OPSYON                                │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│                    CALL                     PUT                 │
│              ─────────────────      ─────────────────           │
│                                                                 │
│  ACHTE       • Dwa pou ACHTE        • Dwa pou VANN             │
│  (Long)      • Peye prim            • Peye prim                │
│              • Pwofite si monte     • Pwofite si desann        │
│              • Pèt limite (prim)    • Pèt limite (prim)        │
│              • Pwofi ilimite        • Pwofi limite             │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  VANN        • Obligasyon vann      • Obligasyon achte         │
│  (Short)     • Resevwa prim         • Resevwa prim             │
│              • Pwofite si pa monte  • Pwofite si pa desann     │
│              • Pwofi limite (prim)  • Pwofi limite (prim)      │
│              • Pèt ilimite!         • Pèt limite               │
│                                                                 │
│  ─────────────────────────────────────────────────────────────  │
│                                                                 │
│  ATANSYON:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VANN OPSYON = RISK WO!                                 │   │
│  │  Espesyalman vann call san kouvèti (naked call)        │   │
│  │  ka gen pèt ilimite!                                   │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Faktè Ki Afekte Pri Opsyon

```
┌─────────────────────────────────────────────────────────────────┐
│          FAKTÈ KI AFEKTE PRI OPSYON                             │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  PRI OPSYON = VALÈ ENTENSÈK + VALÈ TAN                         │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VALÈ ENTENSÈK:                                         │   │
│  │  Pwofi si egzèse imedyatman                            │   │
│  │                                                         │   │
│  │  Call: Maks(0, Pri Aktyèl - Pri Egzèsis)               │   │
│  │  Put: Maks(0, Pri Egzèsis - Pri Aktyèl)                │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  VALÈ TAN:                                              │   │
│  │  Posibilite pri ka chanje anvan ekspirasyon            │   │
│  │  Diminye lè ekspirasyon apwoche (time decay)           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  FAKTÈ                EFEKT SOU CALL    EFEKT SOU PUT          │
│  ───────              ──────────────    ─────────────          │
│  Pri aktif monte      Monte ↑           Desann ↓               │
│  Pri aktif desann     Desann ↓          Monte ↑                │
│  Volatilite monte     Monte ↑           Monte ↑                │
│  Tan pase             Desann ↓          Desann ↓               │
│  To enterè monte      Monte ↑           Desann ↓               │
│  Dividann             Desann ↓          Monte ↑                │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.3 Kontra Fiti (Futures)

### Definisyon

```
┌─────────────────────────────────────────────────────────────────┐
│                   KONTRA FITI                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Yon kontra fiti se yon akò OBLIGATWA pou achte oswa    │   │
│  │  vann yon aktif nan yon pri ak dat espesifik nan lavni  │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  DIFERANS AK OPSYON:                                           │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  OPSYON: Dwa (ou ka chwazi pa egzèse)                   │   │
│  │  FITI: Obligasyon (ou dwe onore kontra a)               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  KARAKTERISTIK:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Negosye sou bous òganize (CME, ICE)                  │   │
│  │  • Kontra estanda (gwosè, dat)                          │   │
│  │  • Maj obligatwa (depo)                                 │   │
│  │  • Règleman jounal (marked to market)                   │   │
│  │  • Pifò pa mennen a livrezon fizik                      │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EGZANP KONTRA:                                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Fiti sou Petwòl Brit (WTI):                            │   │
│  │  • Gwosè kontra: 1,000 baril                            │   │
│  │  • Pri aktyèl: 80$ pa baril                             │   │
│  │  • Valè kontra: 80$ × 1,000 = 80,000$                  │   │
│  │  • Maj obligatwa: ~5,000$ (sèlman ~6% valè!)           │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Fonksyonman Fiti

```
┌─────────────────────────────────────────────────────────────────┐
│               FONKSYONMAN FITI                                  │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  POZISYON:                                                      │
│                                                                 │
│  ┌─────────────────────────┐  ┌─────────────────────────┐      │
│  │     POZISYON LON        │  │     POZISYON CHÒT       │      │
│  │     (Achte fiti)        │  │     (Vann fiti)         │      │
│  ├─────────────────────────┤  ├─────────────────────────┤      │
│  │                         │  │                         │      │
│  │  Akò pou ACHTE aktif    │  │  Akò pou VANN aktif     │      │
│  │  nan dat espesifik      │  │  nan dat espesifik      │      │
│  │                         │  │                         │      │
│  │  Pwofite si pri MONTE   │  │  Pwofite si pri DESANN  │      │
│  │                         │  │                         │      │
│  └─────────────────────────┘  └─────────────────────────┘      │
│                                                                 │
│  EGZANP RÈGLEMAN JOUNAL:                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  Jou 1: Ou achte fiti petwòl nan 80$                   │   │
│  │         Maj depoze: 5,000$                              │   │
│  │                                                         │   │
│  │  Jou 2: Pri fiti monte a 82$                           │   │
│  │         Pwofi: (82-80) × 1,000 = 2,000$                │   │
│  │         Nouvo balans: 7,000$                            │   │
│  │                                                         │   │
│  │  Jou 3: Pri fiti desann a 79$                          │   │
│  │         Pèt: (79-82) × 1,000 = -3,000$                 │   │
│  │         Nouvo balans: 4,000$                            │   │
│  │         (Si anba maj obligatwa, dwe ajoute lajan!)     │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

### Tip Kontra Fiti

```
┌─────────────────────────────────────────────────────────────────┐
│                 TIP KONTRA FITI                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. FITI MATYÈ PREMYÈ                                          │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  • Enèji: Petwòl, gaz natirèl                       │    │
│     │  • Metal: Lò, ajan, kuiv                            │    │
│     │  • Agrikòl: Ble, mayi, soja, kafe                   │    │
│     │  • Elvaj: Bèf, kochon                               │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  2. FITI FINANSYE                                              │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  • Endis aksyon: S&P 500, NASDAQ, Dow Jones         │    │
│     │  • Deviz: EUR/USD, GBP/USD, JPY                     │    │
│     │  • To enterè: Bon Trezò, Eurodollar                 │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. FITI AKSYON ENDIVIDYÈL                                     │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  • Fiti sou aksyon espesifik                        │    │
│     │  • Mwens komen pase fiti endis                      │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.4 Fiti vs Opsyon

### Konparezon

```
┌─────────────────────────────────────────────────────────────────┐
│                  FITI VS OPSYON                                 │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  KARAKTERISTIK      FITI               OPSYON                  │
│  ──────────────     ────               ──────                  │
│                                                                 │
│  Obligasyon         Wi, obligatwa      Non, dwa sèlman         │
│  Kou inisyal        Maj (piti)         Prim (peye alavans)     │
│  Risk               Ilimite de bò      Achetè: Limite (prim)   │
│                                        Vandè: Ka ilimite       │
│  Pwofi              Ilimite de bò      Depann de pozisyon      │
│  Règleman           Jounal             Nan ekspirasyon/egzèsis │
│  Estanda            Wi                 Wi (nan bous)           │
│  Livrezon           Posib              Rasman                  │
│                                                                 │
│  GRAF PWOFI/PÈT:                                               │
│                                                                 │
│  FITI LON:              ACHTE CALL:                            │
│                                                                 │
│  PWOFI    /             PWOFI         /                        │
│    │     /                │          /                         │
│    │    /                 │         /                          │
│  ──┼───●───── PRI       ──┼────────●───── PRI                  │
│    │  /                   │                                    │
│    │ /                  -P├────────                            │
│  PÈT                    PÈT                                    │
│                                                                 │
│  (Simetrik)             (Asimetrik - pèt limite)              │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.5 Kontra Alavni (Forwards)

### Definisyon ak Konparezon ak Fiti

```
┌─────────────────────────────────────────────────────────────────┐
│              KONTRA ALAVNI (FORWARDS)                           │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Kontra pèsonalize ant de pati pou achte/vann yon aktif │   │
│  │  nan yon pri ak dat espesifik nan lavni                 │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  FORWARD VS FITI:                                               │
│                                                                 │
│  KARAKTERISTIK      FORWARD            FITI                    │
│  ──────────────     ───────            ────                    │
│  Negosyasyon        Gre-a-gre (OTC)    Bous òganize            │
│  Kontra             Pèsonalize         Estanda                 │
│  Risk kontrepati    Wi                 Non (chanm klering)     │
│  Likidite           Ba                 Wo                      │
│  Règleman           Nan fen sèlman     Jounal                  │
│  Fleksibilite       Wo                 Ba                      │
│                                                                 │
│  ITILIZASYON KOMEN:                                            │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Echanj deviz (pi komen)                              │   │
│  │  • Kontra sou matyè premyè espesifik                    │   │
│  │  • To enterè                                            │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.6 Swap

### Definisyon ak Tip

```
┌─────────────────────────────────────────────────────────────────┐
│                        SWAP                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  DEFINISYON:                                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  Yon swap se yon akò ant de pati pou echanje fli lajan  │   │
│  │  nan lavni selon kondisyon yo fikse alavans             │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  TIP SWAP PRENSIPAL:                                           │
│                                                                 │
│  1. SWAP TO ENTERÈ (Interest Rate Swap)                        │
│     ┌─────────────────────────────────────────────────────┐    │
│     │                                                      │    │
│     │  PATI A ◄──── To Fiks (5%) ────► PATI B             │    │
│     │         ◄──── To Flote (SOFR) ──►                   │    │
│     │                                                      │    │
│     │  Egzanp: A peye to fiks 5%, resevwa SOFR            │    │
│     │          B peye SOFR, resevwa to fiks 5%            │    │
│     │                                                      │    │
│     │  Itilizasyon: Jere ekspozisyon a to enterè          │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  2. SWAP DEVIZ (Currency Swap)                                 │
│     ┌─────────────────────────────────────────────────────┐    │
│     │                                                      │    │
│     │  PATI A ◄──── Enterè an USD ────► PATI B            │    │
│     │         ◄──── Enterè an EUR ────►                   │    │
│     │                                                      │    │
│     │  + Echanj kapital nan kòmansman ak fen              │    │
│     │                                                      │    │
│     │  Itilizasyon: Jere ekspozisyon a deviz              │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. SWAP DEFÒ KREDI (CDS - Credit Default Swap)                │
│     ┌─────────────────────────────────────────────────────┐    │
│     │                                                      │    │
│     │  ACHETÈ ──── Prim regilye ────► VANDÈ               │    │
│     │         ◄──── Pèman si defò ────                    │    │
│     │                                                      │    │
│     │  Tankou asirans kont defò yon obligasyon            │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.7 Pwoteksyon (Hedging) ak Derive

### Egzanp Pwoteksyon

```
┌─────────────────────────────────────────────────────────────────┐
│              PWOTEKSYON AK DERIVE                               │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  EGZANP 1: KILTIVATÈ BLE                                       │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  Sitiyasyon: Kiltivatè ap rekòlte ble nan 3 mwa        │   │
│  │  Laperèz: Pri ble ka desann anvan rekòlt               │   │
│  │                                                         │   │
│  │  Solisyon: VANN FITI BLE                               │   │
│  │  • Garanti pri vant alavans                            │   │
│  │  • Si pri desann, pwofi nan fiti konpanse pèt nan ble  │   │
│  │  • Si pri monte, pèt nan fiti, men ble vo plis         │   │
│  │                                                         │   │
│  │  Rezilta: Pri garanti, kèlkeswa sa ki pase nan mache   │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EGZANP 2: ENVESTISÈ AK AKSYON                                 │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  Sitiyasyon: Ou gen 100 aksyon Apple nan 150$          │   │
│  │  Laperèz: Pri ka desann nan kout tèm                   │   │
│  │                                                         │   │
│  │  Solisyon: ACHTE PUT                                   │   │
│  │  • Achte put ak pri egzèsis 145$                       │   │
│  │  • Si pri desann anba 145$, ou ka vann nan 145$        │   │
│  │  • Si pri monte, ou pèdi sèlman prim put la            │   │
│  │                                                         │   │
│  │  Rezilta: Pwoteksyon kont gwo pèt, kenbe potansyèl wo  │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
│  EGZANP 3: KONPAYI ENPÒTATÈ                                    │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                                                         │   │
│  │  Sitiyasyon: Konpayi dwe peye 1 milyon ewò nan 6 mwa   │   │
│  │  Laperèz: Ewò ka vin pi chè kont dola                  │   │
│  │                                                         │   │
│  │  Solisyon: ACHTE FORWARD EUR/USD                       │   │
│  │  • Bloke to dechanj jodi a pou nan 6 mwa               │   │
│  │  • Konn egzakteman konbyen ou pral peye an dola        │   │
│  │                                                         │   │
│  │  Rezilta: Elimine ensètitid sou kou                    │   │
│  │                                                         │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.8 Risk Derive

### Risk Prensipal

```
┌─────────────────────────────────────────────────────────────────┐
│                   RISK DERIVE                                   │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  1. RISK LEVYE                                                 │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Derive pèmèt kontwole gwo pozisyon ak ti kapital   │    │
│     │  • Pwofi ka gwo                                     │    │
│     │  • Men pèt ka gwo tou!                              │    │
│     │  • Ka pèdi plis pase sa ou envesti                  │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  2. RISK KONTREPATI                                            │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Risk lòt pati a pa ka onore kontra a               │    │
│     │  • Pi wo nan mache gre-a-gre (forwards, swap)       │    │
│     │  • Redui nan bous ak chanm klering                  │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. RISK LIKIDITE                                              │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Ka difisil pou soti nan pozisyon                   │    │
│     │  • Espesyalman nan mache gre-a-gre                  │    │
│     │  • Oswa nan kontra pa popilè                        │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  4. RISK KONPLEKSITE                                           │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Derive ka konplèks pou konprann                    │    │
│     │  • Erè nan kalkil                                   │    │
│     │  • Move konpreyansyon kondisyon                     │    │
│     │  • Estrateji ki pa aliye ak objektif                │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  5. RISK SISTEMIK                                              │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Derive ka afekte tout sistèm finansye              │    │
│     │  • 2008: CDS te kontribye nan kriz finansye         │    │
│     │  • Entèkoneksyon ant enstitisyon                    │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  AVÈTISMAN:                                                     │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  ⚠ DERIVE PA POU TOUT MOUN!                            │   │
│  │  • Bezwen konesans avanse                               │   │
│  │  • Risk pèt sibstansyèl                                 │   │
│  │  • Kòmanse ak edikasyon anvan ou negosye               │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## 8.9 Wòl Derive nan Mache Finansye

### Kontribisyon Pozitif

```
┌─────────────────────────────────────────────────────────────────┐
│           WÒL DERIVE NAN MACHE FINANSYE                         │
├─────────────────────────────────────────────────────────────────┤
│                                                                 │
│  KONTRIBISYON POZITIF:                                          │
│                                                                 │
│  1. TRANSFÈ RISK                                               │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Pèmèt moun ki pa vle risk transfère l              │    │
│     │  bay moun ki vle pran risk (espekislatè)            │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  2. DEKOUVÈT PRI                                               │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Pri fiti bay enfòmasyon sou atant mache            │    │
│     │  sou pri lavni                                      │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  3. EFISYANS MACHE                                             │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Abitraj konekte pri nan diferan mache              │    │
│     │  Ogmante likidite                                   │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  4. AKSÈ                                                       │
│     ┌─────────────────────────────────────────────────────┐    │
│     │  Pèmèt aksè nan mache difisil                       │    │
│     │  (matyè premyè, deviz etranje)                      │    │
│     └─────────────────────────────────────────────────────┘    │
│                                                                 │
│  ENKYETID:                                                      │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │  • Levye ekstrèm ka kreye enstabilite                   │   │
│  │  • Espekislasyon ka kreye bil                           │   │
│  │  • Konpleksite rann sipèvizyon difisil                  │   │
│  │  • Entèkoneksyon ka pwopaje kriz                        │   │
│  └─────────────────────────────────────────────────────────┘   │
│                                                                 │
└─────────────────────────────────────────────────────────────────┘
```

---

## Rezime Chapit

### Pwen Kle

1. **Derive** se kontra finansye ki valè yo derive nan lòt aktif (aktif sou-jasan)

2. **Opsyon** bay dwa (pa obligasyon) pou achte (call) oswa vann (put) nan pri espesifik

3. **Fiti** se kontra obligatwa pou achte/vann nan dat lavni nan pri fikse

4. **Forward** sanble ak fiti men negosye gre-a-gre ak kontra pèsonalize

5. **Swap** se echanj fli lajan ant de pati (to enterè, deviz)

6. **Pwoteksyon** itilize derive pou redui risk, tandiske **espekislasyon** chèche pwofi

7. **Risk** enkli levye, kontrepati, likidite, ak konpleksite

8. **Derive** jwe wòl enpòtan nan transfè risk ak efisyans mache, men ka kreye risk sistemik

---

## Tèm Kle

| Tèm | Definisyon |
|-----|------------|
| **Derive** | Kontra ki valè li depann de lòt aktif |
| **Aktif Sou-jasan** | Aktif derive a baze sou |
| **Opsyon Call** | Dwa pou achte nan pri espesifik |
| **Opsyon Put** | Dwa pou vann nan pri espesifik |
| **Pri Egzèsis** | Pri pou egzèse opsyon |
| **Prim** | Pri peye pou achte opsyon |
| **Fiti** | Kontra obligatwa pou achte/vann nan lavni |
| **Forward** | Kontra pèsonalize gre-a-gre |
| **Swap** | Echanj fli lajan ant de pati |
| **Pwoteksyon** | Itilize derive pou redui risk |
| **Espekislasyon** | Negosye pou fè pwofi sou mouvman pri |
| **Maj** | Depo obligatwa pou kontra fiti |
| **Levye** | Kontwole gwo pozisyon ak ti kapital |

---

## Kesyon Revizyon

### Kesyon Konpreyansyon

1. Kisa yon derive ye epi ki relasyon li gen ak aktif sou-jasan?

2. Ki diferans ant opsyon call ak opsyon put?

3. Ki diferans ant fiti ak opsyon?

4. Eksplike kijan pwoteksyon fonksyone ak yon egzanp.

5. Ki risk prensipal nan negosye derive?

### Kesyon Refleksyon

6. Poukisa yon kiltivatè ta itilize fiti?

7. Ki sitiyasyon ki ta fè ou achte yon opsyon put?

8. Poukisa derive ka danjere pou envestisè ki pa gen eksperyans?

9. Ki wòl pozitif derive jwe nan mache finansye?

10. Poukisa derive te kontribye nan kriz finansye 2008?

### Egzèsis Pratik

11. **Kalkil**: Si ou achte yon call ak pri egzèsis 50$ ak prim 3$, ki pwofi ou si pri aksyon rive nan 60$ nan ekspirasyon?

12. **Analiz**: Yon konpayi dwe peye 500,000 ewò nan 3 mwa. Ki kalite derive li ta ka itilize pou pwoteksyon?

13. **Aplikasyon**: Si ou gen 100 aksyon nan pri 100$, kijan ou ta itilize opsyon pou pwoteje pozisyon ou?

---

## Lekti Adisyonèl

Pou aprann plis sou sijè sa yo, nou rekòmande:

- Retounen nan Chapit 3: Tip Mache yo (pou konprann mache derive)
- Retounen nan Chapit 4: Ekonomi Debaz (pou konprann faktè ki afekte pri)

---

*← Chapit Anvan: Fon Mityèl ak FNB*

---

## Konklizyon Liv la

Felisitasyon! Ou fin li **Mache Finansye: Yon Gid Konplè**. Ou kounye a gen yon fondasyon solid nan:

- Kijan mache finansye fonksyone
- Ki moun ki patisipe nan mache yo
- Diferan kalite enstriman finansye
- Prensip ekonomik ki dirije mache yo

Kontinye aprann, pratike, ak envesti ak prekosyon!
