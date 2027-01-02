# Belgisch Brouwerijhandboek & Technologie — Python Notebooks

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

Interactieve Python-notebooks bij het handboek **Belgische Brouwerijhandboek & Technologie (BHBT)**.
Elke notebook vertaalt theorie naar kwantitatieve modellen die je zelf kan verkennen — van systeemdenken over waterchemie tot procesoptimalisatie.

```
Theorie  →  Model  →  Simulatie  →  Procesinzicht
```

---

## Snel starten

1. Klik op een **Open in Colab**-link bij de notebook die je wil openen.
2. Meld je aan met je Google-account (gratis).
3. Voer alle cellen uit via **Runtime → Run all** (`Ctrl + F9`).
4. Experimenteer met de **interactieve sliders** en analyseer het effect op de procesuitkomsten.

> **Tip:** je hoeft niets lokaal te installeren — alles draait in de browser via Google Colab.

---

## Overzicht van de notebooks

### Deel I — Context en systeemdenken

#### Hoofdstuk 1 — De Belgische brouwerijsector en het brouwproces

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Schematisch IPO-model](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/01_Deel_I_Context/H1_Belgische_brouwerijsector/BHBT_H1_Oefening1_Schematisch_IPO_model.ipynb) | Het brouwproces als gekoppeld input–proces–output-systeem. Interactieve sliders om het effect van variatie in moutmassa, extractopbrengst, kookintensiteit en vergistingsgraad op OG, FG en ABV te verkennen. Inclusief gevoeligheidsanalyse en Monte Carlo-simulatie. |

---

### Deel II — Grondstoffen

#### Hoofdstuk 2 — Water

Zes notebooks die samen een geïntegreerde waterdesign-workflow vormen — van fundamentele zuur–base-chemie tot volledig geautomatiseerde stijlgebaseerde optimalisatie.

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Mash pH-model (Henderson–Hasselbalch)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/01_Mash_pH_model_HH.ipynb) | Zuur–base-evenwichten en pH-voorspelling in de maisch. |
| 2 | [Waterprofiel & Residual Alkalinity](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/02_Waterprofiel_RA.ipynb) | Ionenbalans, alkaliniteit en het RA-concept van Kolbach. |
| 3 | [Waterblending & doelprofieloptimalisatie](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/03_Water_blending_optimizer.ipynb) | Optimale mengverhouding van waterbronnen berekenen. |
| 4 | [Zouttoevoegingen & stijlgebaseerde waterdesign](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/04_Zouttoevoegingen_stijl_waterdesign.ipynb) | Zouten doseren om een doelwaterprofiel te bereiken. |
| 5 | [Zout + zuur → pH-doel in de maisch](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/05_Zout_zuur_naar_mash_pH_doel.ipynb) | Gecombineerde zout- en zuurtoevoegingen voor pH-sturing. |
| 6 | [Capstone: AutoWaterDesign (Tripel / IPA / Stout)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/06_Capstone_AutoWaterDesign_Tripel_IPA_Stout.ipynb) | Volledig geautomatiseerd waterdesign voor drie Belgische/internationale stijlen. |

> **Kernidee:** waterdesign is geen losse berekening, maar een gekoppeld chemisch systeem waarin ionensamenstelling, alkaliniteit en pH elkaar beïnvloeden.

#### Hoofdstuk 3 — Mout

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Veilige bewaartijd van gerst](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/01_Veilige_bewaartijd_gerst.ipynb) | Een lineair model op logaritmische schaal voor de bewaartijd in functie van vocht en temperatuur. |
| 2 | [Afbraak van β-glucaan tijdens het kiemen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/02_Cytolyse_beta_glucaan_kiemen.ipynb) | Twee kinetische modellen voor de cytolyse, met het stoptijdstip en het ademhalingsverlies. |
| 3 | [Afeesten: enzymen, DMS-voorloper en kleur](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/03_Eesten_enzymen_DMS_kleur.ipynb) | Arrheniuskinetiek langs een eestprogramma, met de afweging tussen enzymen, SMM en kleur. |
| 4 | [Moutanalyse en modificatie](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/04_Moutanalyse_en_modificatie.ipynb) | Moutcertificaten verwerken met pandas en toetsen aan de streefwaarden. |
| 5 | [Van moutkwaliteit naar filtratiesnelheid](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/05_Filtratie_moutkwaliteit.ipynb) | De wet van Darcy met een gevoeligheidsanalyse van viscositeit, fijne deeltjes en drukverschil. |
| Hobby | [Rekenhulp voor mout en bier](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/H_Rekenhulp_mout_en_bier.ipynb) | Zeven rekenbladen met invulvelden voor de hobbybrouwer, zonder code te lezen. |

#### Hoofdstuk 4 — Hop

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Isomerisatiekinetiek in ketel en whirlpool](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/01_Isomerisatiekinetiek.ipynb) | Vorming en afbraak van iso-α-zuren met Arrheniuskinetiek, bij een vaste of wisselende temperatuur. |
| 2 | [IBU-modellen vergelijken en afstellen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/02_IBU_modellen.ipynb) | Tinseth, Rager en Garetz naast elkaar, met een correctiefactor uit eigen metingen. |
| 3 | [Dry hopping: extractie tegen de tijd](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/03_Dry_hopping_extractie.ipynb) | Een eerste-orde-model aanpassen aan meetpunten, en contacttijd, dosis en bierverlies afwegen. |
| Hobby | [Rekenhulp voor hop](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/H_Rekenhulp_hop.ipynb) | Vijf rekenbladen met invulvelden: bitterheid, hoeveelheid hop, vervanging, dry hop en veilig bottelen. |

#### Hoofdstuk 5 — Gist

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Groei en suikeropname](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/01_Groei_en_suikeropname.ipynb) | Celgroei, sterolen en de volgorde van de suikers: te weinig gist, te weinig zuurstof of te koud? |
| 2 | [Alcoholvrij bier ontwerpen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/02_Alcoholvrij_bier.ipynb) | Van suikerprofiel en gistsoort naar alcoholgehalte, met een Monte Carlo-simulatie van de veiligheidsmarge. |
| 3 | [Een gist kiezen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/03_Een_gist_kiezen.ipynb) | Keuzehulp met 44 commerciële gisten en 18 andere culturen: bierstijl, temperatuur, suiker, fenolen en combinaties. |
| Hobby | [Rekenhulp voor gist](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/H_Rekenhulp_gist.ipynb) | Zes rekenbladen met invulvelden: pakjes, starter, gist uit de pot, vergistingsgraad, een andere gist en CO₂ in de kelder. |

#### Hoofdstuk 6 — Toevoegingen: graan, suiker, kleurkaramel, kruiden en fruit

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Hoeveel mout mag ik vervangen?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/01_Hoeveel_mout_mag_ik_vervangen.ipynb) | Een storting met maïs of suiker berekenen: massa's, alcohol, restextract en genoeg stikstof voor de gist. |
| 2 | [Een kriek zonder verrassingen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/02_Een_kriek_zonder_verrassingen.ipynb) | Een fruitbier ontwerpen: alcohol na de fruitgift, druk in de fles en verlies van de rode kleur. |
| Hobby | [Rekenhulp: wat doet deze extra met mijn bier?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/H_Rekenhulp_wat_doet_deze_extra.ipynb) | Vier onderdelen met invulvelden: suiker in je recept, kruiden van proefglas naar ketel, fruit in je bier, en druk in de fles. |

---

### Deel III — Wortproductie

#### Hoofdstuk 7 — Maischen en wortfiltratie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [De maischtemperatuur optimaliseren](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/01_Maischtemperatuur_optimaliseren.ipynb) | Zetmeel, enzymen en suikers in de maische volgen, en het kortste schema zoeken dat de gewenste vergistingsgraad haalt. |
| 2 | [De filterkuip simuleren](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/02_Filterkuip_simuleren.ipynb) | De wet van Darcy met een bed dat dichtslaat: filtertijd, hakken, rendement en de beste belading. |
| Hobby | [Rekenhulp voor maischen en spoelen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/H_Rekenhulp_maischen_en_spoelen.ipynb) | Vijf rekenbladen met invulvelden: maischwater, een stap met kokend water, rendement, hoeveelheid mout en spoelwater. |

#### Hoofdstuk 8 — Wortkoken, warmebreukafscheiding en koeling

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Koeltijd en warmteflux van een platenkoeler](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/01_Koeltijd_en_warmteflux.ipynb) | Een tegenstroomkoeler in stroken: eindtemperatuur, warm water, ijswater, aanslag en het DMS dat ontstaat terwijl het wort wacht. |
| 2 | [Zuurstoftransfer in wort simuleren](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/02_Zuurstoftransfer_in_wort.ipynb) | Bellen die oplossen in een leiding: druk, belgrootte, gasdebiet, en de keuze tussen lucht en zuivere zuurstof. |
| Hobby | [Rekenhulp voor koken en koelen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/H_Rekenhulp_koken_en_koelen.ipynb) | Vijf rekenbladen met invulvelden: volume en SG voor het koken, bijsturen, opwarmtijd, koeltijd en zuurstof. |

---

### Deel IV — Procescontrole, schaal en engineering

#### Hoofdstuk 9 — Procescontrole, schaal en engineeringprincipes

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Temperatuurregeling van een CCT simuleren](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/01_Temperatuurregeling_CCT.ipynb) | Een gisttank met koelmantel en vertragingen: aan/uit tegenover PI, de juiste instelling, en wanneer de mantel te klein is. |
| 2 | [Alcohol verwijderen: kolom of membraan?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/02_Alcohol_verwijderen.ipynb) | Vacuümkolom en omgekeerde osmose vergeleken op restalcohol, warmte, water en aroma. |
| 3 | [Drie suikers: het model van Gee en Ramirez](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/03_Drie_suikers_Gee_Ramirez.ipynb) | Glucose, maltose en maltotriose verdwijnen elk met een eigen snelheid: het effect van suikerprofiel, temperatuur, entdosis en stam. |
| 4 | [Bezonken of dood: waarom stopt een bovengisting?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/04_Bovengist_bezonken_of_dood.ipynb) | Een gistbalans met bezinking naast echte metingen, en waarom zwevende gist geen afsterving bewijst. |
| Hobby | [Rekenhulp voor meten, regelen en opschalen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/H_Rekenhulp_meten_regelen_opschalen.ipynb) | Vijf rekenbladen met invulvelden: thermometer nakijken, recept opschalen, volume voor het koken, temperatuur in het gistvat en ijsflessen. |

---

### Deel V — Gisting en maturatie

#### Hoofdstuk 10 — Gisting en maturatie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Propagatie en hergebruik plannen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/01_Propagatie_en_hergebruik.ipynb) | Stappen en duur van een propagatie, een planning per generatie en het goedkoopste aantal generaties. |
| 2 | [Vergistingscurve en diacetylrust](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/02_Vergistingscurve_en_diacetyl.ipynb) | Een curve aanpassen op metingen, en met een temperatuurprofiel het diacetyl en de tanktijd volgen. |
| 3 | [Warmte, koeling en CO₂-druk in een tank](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/03_Warmte_koeling_en_druk.ipynb) | De warmte van de gist, de maat van de koelmantel en de druk na het sluiten van het ventiel. |
| 4 | [Batch, roertank en teruggevoerde gist](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/04_Batch_roertank_en_gistterugvoer.ipynb) | Batch, roertanks en teruggevoerde gist vergelijken, het beste debiet kiezen en een voedingsschema voor fed-batch opstellen. |
| Hobby | [Rekenhulp voor gisting en bottelen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/H_Rekenhulp_gisting_en_bottelen.ipynb) | Vijf rekenbladen met invulvelden: vergistingsgraad, warmte van het gistvat, bottelsuiker, verborgen suiker en druk in fles of fust. |

---

### Deel VI — Downstream processing en kwaliteit

#### Hoofdstuk 11 — Filtratie en stabilisatie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Een kieselguhrfiltratie ontleden](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/01_Kieselguhrfiltratie_ontleden.ipynb) | Een rechte door een echte drukcurve: de koekweerstand berekenen, het einde van de cyclus voorspellen, en debiet en dosering kiezen. |
| 2 | [Een crossflowinstallatie ontwerpen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/02_Crossflowinstallatie_ontwerpen.ipynb) | Een membraan dat vervuilt: terugspoelen, reinigen, de beste flux en het aantal modules. |
| Hobby | [Rekenhulp voor helder bier](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/H_Rekenhulp_helder_bier.ipynb) | Vijf rekenbladen met invulvelden: koude rust, gelatine, lucht in het gistvat, verlies en gist bij het bottelen, en de oorzaak van troebel bier. |

#### Hoofdstuk 12 — Afvullen, verpakken en pasteurisatie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Een tunnelpasteur narekenen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/01_Tunnelpasteur_narekenen.ipynb) | Van sproeiwater naar pasteurisatie-eenheden: het effect van één graad, een stilstand en de z-waarde. |
| 2 | [Zuurstof in de fles](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/02_Zuurstof_in_de_fles.ipynb) | Een balans over de lucht en de zuurstof: een tweede evacuatie, zuiverder gas of andere doppen? |
| Hobby | [Rekenhulp voor bottelen en tappen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/H_Rekenhulp_bottelen_tappen.ipynb) | Vijf rekenbladen met invulvelden: flessen en suiker, zuurstof in de hals, houdbaarheid, druk en slang van een vaatje, en de oorzaak van een flesprobleem. |

#### Hoofdstuk 13 — Reiniging en desinfectie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Een CIP-programma goedkoper maken](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/01_CIP_programma_goedkoper.ipynb) | Tijd, water, warmte en loog afwegen: warmer reinigen, sterkere loog of spoelen in stoten? |
| 2 | [Van spoelwater naar biogas](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/02_Van_spoelwater_naar_biogas.ipynb) | Een balans over acht deelstromen afvalwater: water besparen, minder bier verliezen, de buffertank en biogas. |
| Hobby | [Rekenhulp voor schoonmaken en ontsmetten](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/H_Rekenhulp_schoonmaken.ipynb) | Vijf rekenbladen met invulvelden: hoeveel middel, hoe goed spoelen, weekwater mengen, waterverbruik, en de vuile plek zoeken. |

#### Hoofdstuk 14 — Microbiologische controle en kwaliteitszorg

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Hoeveel monsters zijn genoeg?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/01_Hoeveel_monsters_zijn_genoeg.ipynb) | Kansrekening voor het labo: vindt een plaat of een steekproef van flessen de besmetting, en na hoeveel dagen wordt een fles troebel? |
| 2 | [Ruis of signaal? Een regelkaart lezen](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/02_Ruis_of_signaal_regelkaart.ipynb) | Een regelkaart met drie alarmregels, valse alarmen en procescapabiliteit voor de CO₂ in de fles. |
| Hobby | [Rekenhulp: houdt mijn bier het vol?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/H_Rekenhulp_houdt_mijn_bier_het_vol.ipynb) | Vier onderdelen met invulvelden: hoe kwetsbaar is je recept, tijd tot troebel bier, druk in de fles, en de schuldige achter een foute smaak. |

#### Hoofdstuk 15 — Historische ontwikkeling van het brouwproces

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Waarom won de batch?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/01_Waarom_won_de_batch.ipynb) | Batch tegenover continu: reactorvolume, mengbier bij een wissel van bier, en de tijd tot een wilde gist de tank overneemt. |
| 2 | [IJs of machine? Koude en schaal in 1880](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/02_IJs_of_machine.ipynb) | Hoeveel ijs of steenkool vraagt een lagerbier, en vanaf welke schaal kan een gistvat niet meer zonder koeling? |
| Hobby | [Rekenhulp: brouw zoals vroeger](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/H_Rekenhulp_brouw_zoals_vroeger.ipynb) | Vier onderdelen met invulvelden: kokend en koud water mengen, twee bieren uit één storting, een oud recept omrekenen naar jouw ketel, en ijs om af te koelen. |

#### Hoofdstuk 16 — Belgische bierstijlen en brouwschema's

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Teken je eigen stijlkaart](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/01_Teken_je_eigen_stijlkaart.ipynb) | Zet veertien Belgische bierstijlen op een kaart, eerst volgens kleur en alcohol, dan met zes eigenschappen tegelijk, en zoek de stijl die het dichtst bij je eigen bier ligt. |
| 2 | [Van stijl naar brouwfiche](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/02_Van_stijl_naar_brouwfiche.ipynb) | Reken een brouwschema om naar je eigen volume en rendement, en zie wat stamwort, suiker en maischtemperatuur met het bier doen. |
| Hobby | [Rekenhulp: jouw recept, jouw ketel](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/H_Rekenhulp_jouw_recept_jouw_ketel.ipynb) | Vier onderdelen met invulvelden: een Belgisch recept voor jouw ketel (veertien stijlen en zes varianten), andere hop gebruiken, alcohol berekenen, en suiker voor de fles. |

#### Hoofdstuk 17 — Sensorische eigenschappen en degustatie

| # | Notebook | Beschrijving |
|---|----------|--------------|
| 1 | [Hoeveel proevers heb ik nodig?](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/01_Hoeveel_proevers_heb_ik_nodig.ipynb) | Een driehoeksproef ontwerpen: hoeveel juiste antwoorden zijn meer dan toeval, en hoeveel proevers vinden een echt verschil? |
| 2 | [Tien bieren op één kaart](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/02_Tien_bieren_op_een_kaart.ipynb) | Een eenvoudige hoofdcomponentenanalyse (PCA): zet panelscores van vijf pilsen en vijf light bieren op één kaart, en leg je eigen bier ernaast. Gegevens: Malfliet et al. (2009). |
| Hobby | [Rekenhulp: ik en mijn proefpanel](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/H_Rekenhulp_ik_en_mijn_proefpanel.ipynb) | Vier onderdelen met invulvelden: is je driehoeksproef echt of toeval, hoeveel alcohol zit er in je proefavond, hoe lang blijft je bier op zijn best, en een smaakspin van twee bieren. |

---

## Didactische filosofie

Deze notebooks zijn geen kant-en-klare rekenmachines, maar **leeromgevingen** waarin je:

- **variabiliteit expliciet maakt** — via parameter sweeps en Monte Carlo-simulaties;
- **aannames zichtbaar maakt** — elk model documenteert wat het vereenvoudigt;
- **gevoeligheidsanalyses uitvoert** — om te begrijpen welke parameters het meest kritisch zijn;
- **technologische beslissingen onderbouwt** — met kwantitatieve argumenten in plaats van vuistregels.

De rode draad is het **systeemdenken** uit Hoofdstuk 1: brouwen als een gekoppeld biotechnologisch systeem waarin inputvariaties doorwerken naar productuitkomsten.

---

## Mapstructuur

De mapnamen gebruiken nog de oude hoofdstuknummers: de map `H6_…` hoort bij Hoofdstuk 7, `H7_…` bij Hoofdstuk 8, en zo verder tot `H15_…` bij Hoofdstuk 16. De map `H6T_Toevoegingen` hoort bij Hoofdstuk 6, de map `H17_Sensoriek` bij Hoofdstuk 17. Zo blijven de bestaande links en QR-codes werken.

```
BHBT-Python-oefeningen/
├── notebooks/
│   ├── 01_Deel_I_Context/
│   │   └── H1_Belgische_brouwerijsector/
│   ├── 02_Deel_II_Grondstoffen/
│   │   ├── H2_Water/          ← 6 notebooks
│   │   ├── H3_Mout/
│   │   ├── H4_Hop/
│   │   ├── H5_Gist/
│   │   └── H6T_Toevoegingen/
│   ├── 03_Deel_III_Wortproductie/
│   │   ├── H6_Maischen_Filtratie/
│   │   └── H7_Koken_Koelen/
│   ├── 04_Deel_IV_Procescontrole/
│   │   └── H8_Procescontrole_Schaal/
│   ├── 05_Deel_V_Gisting/
│   │   └── H9_Gisting/
│   ├── 06_Deel_VI_Downstream/
│   │   ├── H10_Filtratie_Stabilisatie/
│   │   ├── H11_Afvullen_Pasteurisatie/
│   │   ├── H12_Reiniging_Desinfectie/
│   │   └── H13_Microbiologie_Kwaliteit/
│   └── 07_Deel_VII_Historiek_Stijlen/
│       ├── H14_Historiek/
│       ├── H15_Bierstijlen/
│       └── H17_Sensoriek/
├── data/
├── docs/
├── LICENSE
└── README.md
```

---

## Vereisten

| Wat | Details |
|-----|---------|
| **Omgeving** | [Google Colab](https://colab.research.google.com/) (gratis, geen installatie) |
| **Account** | Google-account |
| **Uitvoering** | Cellen sequentieel uitvoeren (Run all) |
| **Lokaal draaien** | Optioneel: `pip install numpy matplotlib ipywidgets` + Jupyter |

---

## Bijdragen

Suggesties, verbeteringen en nieuwe oefeningen zijn welkom.
Open een [issue](https://github.com/ronniewillaert/BHBT-Python-oefeningen/issues) of maak een pull request.

---

## Licentie

Dit project valt onder de [MIT-licentie](LICENSE).





# Belgisch Brouwerijhandboek — Python Notebooks

Deze repository bevat interactieve Python-notebooks die aansluiten bij het **Belgisch Brouwerijhandboek**.

De notebooks volgen dezelfde structuur als het handboek en bouwen van:

**Conceptueel systeemdenken → Kwantitatieve modellering → Procesanalyse → Technologische optimalisatie**

Elke notebook implementeert een expliciet procesmodel waarin variabelen, aannames en interacties zichtbaar worden gemaakt.

---

# 🚀 Quick Start

1. Open een notebook via de **Google Colab-link**.
2. Log in met je Google-account.
3. Kies *Runtime → Run all*.
4. Experimenteer met parameters en analyseer de impact op procesuitkomsten.

Aanbevolen startpunt:
- **Deel I — Hoofdstuk 1: IPO-model van het brouwproces**

---

# Deel I — Context en systeemdenken

## Hoofdstuk 1 — Schematisch IPO-model van het brouwproces

Het brouwproces wordt gemodelleerd als een gekoppeld input–proces–output-systeem.  
Variatie in één inputparameter wordt geanalyseerd op zijn impact op **OG**, **FG** en **ABV**.

- **[Open in Google Colab — IPO-model](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/01_Deel_I_Context/H1_Belgische_brouwerijsector/BHBT_H1_Oefening1_Schematisch_IPO_model.ipynb)**

---

# Deel II — Grondstoffen

## Hoofdstuk 2 — Water

De onderstaande notebooks vormen samen één geïntegreerde waterdesign-workflow:  
van fundamentele zuur–base-chemie tot volledig geautomatiseerde stijlgebaseerde optimalisatie.

1. **[Mash pH model (Henderson–Hasselbalch)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/01_Mash_pH_model_HH.ipynb)**  
2. **[Waterprofiel & Residual Alkalinity (RA)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/02_Waterprofiel_RA.ipynb)**  
3. **[Waterblending & doelprofieloptimalisatie](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/03_Water_blending_optimizer.ipynb)**  
4. **[Zouttoevoegingen & stijlgebaseerde waterdesign](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/04_Zouttoevoegingen_stijl_waterdesign.ipynb)**  
5. **[Zout + zuur → pH-doel in de maisch](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/05_Zout_zuur_naar_mash_pH_doel.ipynb)**  
6. **[Capstone — Volledig automatisch waterdesign (Tripel / IPA / Stout)](https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/06_Capstone_AutoWaterDesign_Tripel_IPA_Stout.ipynb)**  

Deze workflow weerspiegelt industriële realiteit:  
waterdesign is geen losse berekening, maar een gekoppeld chemisch systeem waarin ionensamenstelling, alkaliniteit en pH elkaar beïnvloeden.

---

# Didactische filosofie

Deze repository bevat geen losse scripts.  
Elke notebook:

- maakt variabiliteit expliciet  
- maakt aannames zichtbaar  
- analyseert gevoeligheid  
- ondersteunt technologische beslissingen  

**Theorie → Model → Simulatie → Procesinzicht**

---

# Gebruik

De notebooks draaien in **Google Colab** en vereisen geen lokale installatie.

Voor optimale werking:
- Gebruik een Google-account  
- Open via de Colab-link  
- Run alle cellen in volgorde  

---

# Licentie

Zie LICENSE-bestand.
