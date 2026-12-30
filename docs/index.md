# Belgisch Brouwerijhandboek — Python Oefeningen

Deze repository bevat interactieve Python-notebooks die aansluiten bij het **Belgisch Brouwerijhandboek**.  
De notebooks volgen dezelfde structuur als het handboek en bouwen van **conceptueel systeemdenken** naar **kwantitatieve modellering**, **procesanalyse** en **technologische optimalisatie**.

Elke notebook implementeert een expliciet procesmodel waarin variabelen, aannames en interacties zichtbaar worden gemaakt.

---

## Deel I — Context en systeemdenken

### Hoofdstuk 1 — Belgische brouwerijsector en het brouwproces

Deze notebook vertaalt de concepten uit Hoofdstuk 1 naar een kwantitatief **input–proces–output-model** van het brouwproces.

### 1. Schematisch model van het brouwproces (input–proces–output)

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/01_Deel_I_Context/H1_Belgische_brouwerijsector/BHBT_H1_Oefening1_Schematisch_IPO_model.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab"/>
</a>

In deze oefening wordt het brouwproces gemodelleerd als een keten van gekoppelde procesblokken.  
Variatie in één inputparameter wordt geanalyseerd op zijn impact op productparameters zoals **OG**, **FG** en **ABV**.  
De nadruk ligt op systeeminteractie, variabiliteit en procesgevoeligheid.

---

## Deel II — Grondstoffen

### Hoofdstuk 2 — Water

De onderstaande notebooks vormen samen één geïntegreerde **waterdesign-workflow**:  
van fundamentele zuur–base-chemie tot volledig geautomatiseerde stijlgebaseerde optimalisatie.

---

## Leerpad — Geïntegreerd waterdesign

Deze zes notebooks vormen één coherente ontwerpcyclus voor brouwwater.  
Ze bouwen conceptueel én computationeel op elkaar voort en weerspiegelen industriële realiteit:  
waterdesign is een gekoppeld chemisch systeem waarin ionensamenstelling, alkaliniteit en pH elkaar beïnvloeden.

### Aanbevolen volgorde

---

### 1. Mash pH model (Henderson–Hasselbalch)

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/01_Mash_pH_model_HH.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Begrijp hoe bufferwerking en zuurtoevoeging de maisch-pH beïnvloeden.

---

### 2. Waterprofiel & Residual Alkalinity (RA)

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/02_Waterprofiel_RA.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Analyseer een bestaand waterprofiel en evalueer de geschiktheid voor verschillende bierstijlen.

---

### 3. Waterblending & doelprofieloptimalisatie

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/03_Water_blending_optimizer.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Ontwerp mengstrategieën (bv. leidingwater + RO-water) om een doelprofiel te benaderen.

---

### 4. Zouttoevoegingen & stijlgebaseerde waterdesign

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/04_Zouttoevoegingen_stijl_waterdesign.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Corrigeer ionenverhoudingen gericht op smaakbalans (Cl⁻/SO₄²⁻), mondgevoel en vergistingsgedrag.

---

### 5. Zout + zuur → pH-doel in de maisch

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/05_Zout_zuur_naar_mash_pH_doel.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Integreer minerale correcties met zuurtoevoeging om het gewenste mash pH-bereik te bereiken.

---

### 6. Capstone — Volledig automatisch waterdesign (Tripel / IPA / Stout)

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H2_Water/06_Capstone_AutoWaterDesign_Tripel_IPA_Stout.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Ontwerp een volledig waterprofiel — inclusief blending, zoutstrategie en pH-correctie — via geautomatiseerde optimalisatie.

---

### Hoofdstuk 3 — Mout

Vijf notebooks volgen de proceslijn van gerst tot wort: bewaren, kiemen, eesten, mout beoordelen en filtreren.

---

### 1. Veilige bewaartijd van gerst

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/01_Veilige_bewaartijd_gerst.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een lineair model op logaritmische schaal voor de bewaartijd in functie van vocht en temperatuur.

---

### 2. Afbraak van β-glucaan tijdens het kiemen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/02_Cytolyse_beta_glucaan_kiemen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Twee kinetische modellen voor de cytolyse, met het stoptijdstip en het ademhalingsverlies.

---

### 3. Afeesten: enzymen, DMS-voorloper en kleur

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/03_Eesten_enzymen_DMS_kleur.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Arrheniuskinetiek langs een eestprogramma, met de afweging tussen enzymen, SMM en kleur.

---

### 4. Moutanalyse en modificatie

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/04_Moutanalyse_en_modificatie.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Moutcertificaten verwerken met pandas en toetsen aan de streefwaarden.

---

### 5. Van moutkwaliteit naar filtratiesnelheid

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/05_Filtratie_moutkwaliteit.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

De wet van Darcy met een gevoeligheidsanalyse van viscositeit, fijne deeltjes en drukverschil.

---

### Rekenhulp voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H3_Mout/H_Rekenhulp_mout_en_bier.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Zeven rekenbladen met invulvelden: weken, drogen, kostprijs, storting, kleur, enzymen en alcohol.

---

### Hoofdstuk 4 — Hop

Drie notebooks volgen de hop van de ketel tot de koude tank.

---

### 1. Isomerisatiekinetiek in ketel en whirlpool

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/01_Isomerisatiekinetiek.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vorming en afbraak van iso-α-zuren met Arrheniuskinetiek, bij een vaste of wisselende temperatuur.

---

### 2. IBU-modellen vergelijken en afstellen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/02_IBU_modellen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Tinseth, Rager en Garetz naast elkaar, met een correctiefactor uit eigen metingen.

---

### 3. Dry hopping: extractie tegen de tijd

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/03_Dry_hopping_extractie.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een eerste-orde-model aanpassen aan meetpunten, en contacttijd, dosis en bierverlies afwegen.

---

### Rekenhulp hop voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H4_Hop/H_Rekenhulp_hop.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: bitterheid, hoeveelheid hop, vervanging, dry hop en veilig bottelen.

---

### Hoofdstuk 5 — Gist

Twee notebooks volgen de gist: eerst in de tank, dan in een alcoholvrij bier.

---

### 1. Groei en suikeropname

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/01_Groei_en_suikeropname.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Celgroei, sterolen en de volgorde van de suikers: te weinig gist, te weinig zuurstof of te koud?

---

### 2. Alcoholvrij bier ontwerpen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/02_Alcoholvrij_bier.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Van suikerprofiel en gistsoort naar alcoholgehalte, met een Monte Carlo-simulatie van de veiligheidsmarge.

---

### Rekenhulp gist voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H5_Gist/H_Rekenhulp_gist.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Zes rekenbladen met invulvelden: pakjes, starter, gist uit de pot, vergistingsgraad, een andere gist en CO₂ in de kelder.

---

### Hoofdstuk 6 — Toevoegingen: graan, suiker, kleurkaramel, kruiden en fruit

De eerste notebook berekent een storting met maïs of suiker, de tweede ontwerpt een fruitbier.

---

### 1. Hoeveel mout mag ik vervangen?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/01_Hoeveel_mout_mag_ik_vervangen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een storting met maïs of suiker berekenen: massa's, alcohol, restextract en genoeg stikstof voor de gist.

---

### 2. Een kriek zonder verrassingen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/02_Een_kriek_zonder_verrassingen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een fruitbier ontwerpen: alcohol na de fruitgift, druk in de fles en verlies van de rode kleur.

---

### Rekenhulp voor de hobbybrouwer: wat doet deze extra met mijn bier?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/02_Deel_II_Grondstoffen/H6T_Toevoegingen/H_Rekenhulp_wat_doet_deze_extra.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vier onderdelen met invulvelden: suiker in je recept, kruiden van proefglas naar ketel, fruit in je bier, en druk in de fles.

---

### Hoofdstuk 7 — Maischen en wortfiltratie

De eerste notebook volgt de enzymen in de maische, de tweede het wort door het filterbed.

---

### 1. De maischtemperatuur optimaliseren

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/01_Maischtemperatuur_optimaliseren.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Zetmeel, enzymen en suikers in de maische volgen, en het kortste schema zoeken dat de gewenste vergistingsgraad haalt.

---

### 2. De filterkuip simuleren

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/02_Filterkuip_simuleren.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

De wet van Darcy met een bed dat dichtslaat: filtertijd, hakken, rendement en de beste belading.

---

### Rekenhulp maischen en spoelen voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H6_Maischen_Filtratie/H_Rekenhulp_maischen_en_spoelen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: maischwater, een stap met kokend water, rendement, hoeveelheid mout en spoelwater.

---

### Hoofdstuk 8 — Wortkoken, warmebreukafscheiding en koeling

De eerste notebook koelt het wort, de tweede geeft het zuurstof.

---

### 1. Koeltijd en warmteflux van een platenkoeler

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/01_Koeltijd_en_warmteflux.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een tegenstroomkoeler in stroken: eindtemperatuur, warm water, ijswater, aanslag en het DMS dat ontstaat terwijl het wort wacht.

---

### 2. Zuurstoftransfer in wort simuleren

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/02_Zuurstoftransfer_in_wort.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Bellen die oplossen in een leiding: druk, belgrootte, gasdebiet, en de keuze tussen lucht en zuivere zuurstof.

---

### Rekenhulp koken en koelen voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/03_Deel_III_Wortproductie/H7_Koken_Koelen/H_Rekenhulp_koken_en_koelen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: volume en SG voor het koken, bijsturen, opwarmtijd, koeltijd en zuurstof.

---

### Hoofdstuk 9 — Procescontrole, schaal en engineeringprincipes

De eerste notebook houdt een gisttank op temperatuur, de tweede haalt alcohol uit bier. De derde en de vierde rekenen met modellen van de gisting.

---

### 1. Temperatuurregeling van een CCT simuleren

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/01_Temperatuurregeling_CCT.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een gisttank met koelmantel en vertragingen: aan/uit tegenover PI, de juiste instelling, en wanneer de mantel te klein is.

---

### 2. Alcohol verwijderen: kolom of membraan?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/02_Alcohol_verwijderen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vacuümkolom en omgekeerde osmose vergeleken op restalcohol, warmte, water en aroma.

---

### 3. Drie suikers: het model van Gee en Ramirez

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/03_Drie_suikers_Gee_Ramirez.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Glucose, maltose en maltotriose verdwijnen elk met een eigen snelheid: het effect van suikerprofiel, temperatuur, entdosis en stam.

---

### 4. Bezonken of dood: waarom stopt een bovengisting?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/04_Bovengist_bezonken_of_dood.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een gistbalans met bezinking naast echte metingen, en waarom zwevende gist geen afsterving bewijst.

---

### Rekenhulp meten, regelen en opschalen voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/04_Deel_IV_Procescontrole/H8_Procescontrole_Schaal/H_Rekenhulp_meten_regelen_opschalen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: thermometer nakijken, recept opschalen, volume voor het koken, temperatuur in het gistvat en ijsflessen.

---

### Hoofdstuk 10 — Gisting en maturatie

De eerste notebook plant de gist zelf, de tweede en de derde volgen het bier in de tank, en de vierde vergelijkt batch met continue systemen.

---

### 1. Propagatie en hergebruik plannen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/01_Propagatie_en_hergebruik.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Stappen en duur van een propagatie, een planning per generatie en het goedkoopste aantal generaties.

---

### 2. Vergistingscurve en diacetylrust

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/02_Vergistingscurve_en_diacetyl.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een curve aanpassen op metingen, en met een temperatuurprofiel het diacetyl en de tanktijd volgen.

---

### 3. Warmte, koeling en CO₂-druk in een tank

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/03_Warmte_koeling_en_druk.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

De warmte van de gist, de maat van de koelmantel en de druk na het sluiten van het ventiel.

---

### 4. Batch, roertank en teruggevoerde gist

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/04_Batch_roertank_en_gistterugvoer.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Batch, roertanks en teruggevoerde gist vergelijken, het beste debiet kiezen en een voedingsschema voor fed-batch opstellen.

---

### Rekenhulp gisting en bottelen voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/05_Deel_V_Gisting/H9_Gisting/H_Rekenhulp_gisting_en_bottelen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: vergistingsgraad, warmte van het gistvat, bottelsuiker, verborgen suiker en druk in fles of fust.

---

### Hoofdstuk 11 — Filtratie en stabilisatie

De eerste notebook leest een drukcurve, de tweede ontwerpt een membraaninstallatie.

---

### 1. Een kieselguhrfiltratie ontleden

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/01_Kieselguhrfiltratie_ontleden.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een rechte door een echte drukcurve: de koekweerstand berekenen, het einde van de cyclus voorspellen, en debiet en dosering kiezen.

---

### 2. Een crossflowinstallatie ontwerpen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/02_Crossflowinstallatie_ontwerpen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een membraan dat vervuilt: terugspoelen, reinigen, de beste flux en het aantal modules.

---

### Rekenhulp helder bier voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H10_Filtratie_Stabilisatie/H_Rekenhulp_helder_bier.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: koude rust, gelatine, lucht in het gistvat, verlies en gist bij het bottelen, en de oorzaak van troebel bier.

---

### Hoofdstuk 12 — Afvullen, verpakken en pasteurisatie

De eerste notebook volgt een fles door de tunnelpasteur, de tweede volgt de zuurstof in de fles.

---

### 1. Een tunnelpasteur narekenen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/01_Tunnelpasteur_narekenen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Van sproeiwater naar pasteurisatie-eenheden: het effect van één graad, een stilstand en de z-waarde.

---

### 2. Zuurstof in de fles

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/02_Zuurstof_in_de_fles.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een balans over de lucht en de zuurstof: een tweede evacuatie, zuiverder gas of andere doppen?

---

### Rekenhulp bottelen en tappen voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H11_Afvullen_Pasteurisatie/H_Rekenhulp_bottelen_tappen.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: flessen en suiker, zuurstof in de hals, houdbaarheid, druk en slang van een vaatje, en de oorzaak van een flesprobleem.

---

### Hoofdstuk 13 — Reiniging en desinfectie

De eerste notebook zoekt het goedkoopste reinigingsprogramma, de tweede volgt het vuil tot in de zuivering.

---

### 1. Een CIP-programma goedkoper maken

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/01_CIP_programma_goedkoper.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Tijd, water, warmte en loog afwegen: warmer reinigen, sterkere loog of spoelen in stoten?

---

### 2. Van spoelwater naar biogas

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/02_Van_spoelwater_naar_biogas.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een balans over acht deelstromen afvalwater: water besparen, minder bier verliezen, de buffertank en biogas.

---

### Rekenhulp schoonmaken en ontsmetten voor de hobbybrouwer

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H12_Reiniging_Desinfectie/H_Rekenhulp_schoonmaken.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vijf rekenbladen met invulvelden: hoeveel middel, hoe goed spoelen, weekwater mengen, waterverbruik, en de vuile plek zoeken.

---

### Hoofdstuk 14 — Microbiologische controle en kwaliteitszorg

De eerste notebook rekent uit wat een steekproef bewijst, de tweede leert ruis van signaal onderscheiden op een regelkaart.

---

### 1. Hoeveel monsters zijn genoeg?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/01_Hoeveel_monsters_zijn_genoeg.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Kansrekening voor het labo: vindt een plaat of een steekproef van flessen de besmetting, en na hoeveel dagen wordt een fles troebel?

---

### 2. Ruis of signaal? Een regelkaart lezen

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/02_Ruis_of_signaal_regelkaart.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een regelkaart met drie alarmregels, valse alarmen en procescapabiliteit voor de CO₂ in de fles.

---

### Rekenhulp voor de hobbybrouwer: houdt mijn bier het vol?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/06_Deel_VI_Downstream/H13_Microbiologie_Kwaliteit/H_Rekenhulp_houdt_mijn_bier_het_vol.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vier onderdelen met invulvelden: hoe kwetsbaar is je recept, tijd tot troebel bier, druk in de fles, en de schuldige achter een foute smaak.

---

### Hoofdstuk 15 — Historische ontwikkeling van het brouwproces

De eerste notebook rekent na waarom de brouwer bij de batch bleef, de tweede vergelijkt ijs met de koelmachine.

---

### 1. Waarom won de batch?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/01_Waarom_won_de_batch.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Batch tegenover continu: reactorvolume, mengbier bij een wissel van bier, en de tijd tot een wilde gist de tank overneemt.

---

### 2. IJs of machine? Koude en schaal in 1880

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/02_IJs_of_machine.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Hoeveel ijs of steenkool vraagt een lagerbier, en vanaf welke schaal kan een gistvat niet meer zonder koeling?

---

### Rekenhulp voor de hobbybrouwer: brouw zoals vroeger

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H14_Historiek/H_Rekenhulp_brouw_zoals_vroeger.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vier onderdelen met invulvelden: kokend en koud water mengen, twee bieren uit één storting, een oud recept omrekenen naar jouw ketel, en ijs om af te koelen.

---

### Hoofdstuk 16 — Belgische bierstijlen en brouwschema's

De eerste notebook zet de bierstijlen op een kaart, de tweede bouwt een brouwschema voor je eigen brouwzaal.

---

### 1. Teken je eigen stijlkaart

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/01_Teken_je_eigen_stijlkaart.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Zet veertien Belgische bierstijlen op een kaart, eerst volgens kleur en alcohol, dan met zes eigenschappen tegelijk, en zoek de stijl die het dichtst bij je eigen bier ligt.

---

### 2. Van stijl naar brouwfiche

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/02_Van_stijl_naar_brouwfiche.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Reken een brouwschema om naar je eigen volume en rendement, en zie wat stamwort, suiker en maischtemperatuur met het bier doen.

---

### Rekenhulp voor de hobbybrouwer: jouw recept, jouw ketel

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H15_Bierstijlen/H_Rekenhulp_jouw_recept_jouw_ketel.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vier onderdelen met invulvelden: een Belgisch recept voor jouw ketel (veertien stijlen en zes varianten), andere hop gebruiken, alcohol berekenen, en suiker voor de fles.

---

### Hoofdstuk 17 — Sensorische eigenschappen en degustatie

De eerste notebook toont wat een proefpanel wel en niet kan bewijzen, de tweede vat panelscores samen op één kaart.

---

### 1. Hoeveel proevers heb ik nodig?

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/01_Hoeveel_proevers_heb_ik_nodig.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een driehoeksproef ontwerpen: hoeveel juiste antwoorden zijn meer dan toeval, en hoeveel proevers vinden een echt verschil?

---

### 2. Tien bieren op één kaart

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/02_Tien_bieren_op_een_kaart.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Een eenvoudige hoofdcomponentenanalyse (PCA): zet panelscores van vijf pilsen en vijf light bieren op één kaart, en leg je eigen bier ernaast. Gegevens: Malfliet et al. (2009).

---

### Rekenhulp voor de hobbybrouwer: ik en mijn proefpanel

<a href="https://colab.research.google.com/github/ronniewillaert/BHBT-Python-oefeningen/blob/main/notebooks/07_Deel_VII_Historiek_Stijlen/H17_Sensoriek/H_Rekenhulp_ik_en_mijn_proefpanel.ipynb" target="_blank" rel="noopener">
  <img src="https://colab.research.google.com/assets/colab-badge.svg" alt="Open in Colab">
</a>

Vier onderdelen met invulvelden: is je driehoeksproef echt of toeval, hoeveel alcohol zit er in je proefavond, hoe lang blijft je bier op zijn best, en een smaakspin van twee bieren.

---

## Didactische positionering

Deze repository bevat geen losse berekeningen.  
Elke notebook implementeert een expliciet model waarin aannames, interacties en gevoeligheden zichtbaar worden gemaakt.

**Theorie → Model → Simulatie → Procesinzicht.**
