# Inleiding {#sec:inleiding}

*Legende kleurmarkering:* [concrete
probleemstelling]{style="background-color: yellow!40"}
[hoofdonderzoeksvraag]{style="background-color: green!25"} [deelvragen
probleemdomein]{style="background-color: cyan!25"} [deelvragen
oplossingsdomein]{style="background-color: orange!30"}

## Kader en doelgroep

Technische onderhoudsdocumentatie zoals handleidingen, procedures,
werkinstructies en storingsrapporten is omvangrijk, versnipperd over
systemen, beschikbaar in verschillende formaten en bevat veel vakjargon.
Een chatbot die een taalmodel combineert met *retrieval-augmented
generation* (RAG) baseert zijn antwoorden op opgehaalde externe
documenten ([Lewis et al.]{.nocase} 2020), en kan zo technici helpen bij
het raadplegen van eigen bedrijfsdocumenten. Dit onderzoek is gericht op
technici en operators bij Volvo Cars Gent die onderhoudsinformatie
opzoeken, in samenwerking met co-promotor Joris Mussche.

## Probleemstelling

## Onderzoeksvragen

## Doelstelling

Het eindresultaat is een onderbouwd advies met cijfers en/of
meetresultaten en een proof-of-concept van een RAG-chatbot op de
documentatie van Volvo Cars Gent. De bachelorproef is geslaagd als de
configuraties objectief vergeleken zijn en als duidelijk is waar
hallucinaties vandaan komen.

# Literatuurstudie {#sec:literatuurstudie}

## Probleemdomein

#### Technische documentatie en zoekgedrag

Technische onderhoudsdocumentatie in de productiesector bestaat
doorgaans uit ongestandaardiseerde en statische formaten (zoals PDF's)
die verspreid zijn over verschillende systemen en leveranciers (Koch et
al. 2026). Ook bevatten deze veel domeinspecifiek jargon ([Gao et
al.]{.nocase} 2024). Uit onderzoek van Elkelä (2024) blijkt dat
supportmedewerkers centrale documentatiesystemen in de praktijk vaak
omzeilen en terugvallen op persoonlijke archieven of collega's, uit
gewoonte en omdat die alternatieven directer beschikbaar zijn. Wanneer
documentatie versnipperd is of moeilijk vindbaar blijkt te zijn,
belemmert dit zowel het efficiënt oplossen van technische storingen als
geautomatiseerde informatieverwerking (Elkelä 2024; Koch et al. 2026).
Bovendien tonen Lukens et al. (2025) aan dat technische handleidingen
door hun specifieke structuur en opbouw vaak extra uitdagingen vormen
voor RAG-systemen bij foutdiagnose.

#### Hallucinaties en risico's

Hallucinaties zijn gegenereerde antwoorden die onzinnig zijn of niet
overeenkomen met de opgegeven bron ([Ji et al.]{.nocase} 2023). [Huang
et al.]{.nocase} (2025) onderscheiden hierbij hallucinaties op het vlak
van feitelijkheid en trouw aan de bron, en bespreken hun oorzaken en
mogelijke maatregelen. In een context waar veiligheid centraal staat,
zoals industrieel onderhoud, kan een foutief antwoord ernstige gevolgen
hebben. Het nauwkeurig meten en het beperken van hallucinaties zijn
daarom een kernpunt van dit onderzoek.

#### Eisen van een industriële omgeving

In een productieomgeving gelden strenge eisen rond de vertrouwelijkheid
van data en de beveiliging van informatie, omdat technische documentatie
en machinegegevens vaak gevoelige bedrijfsinformatie en intellectueel
eigendom bevatten (Koch et al. 2026). Het versturen van dergelijke data
naar externe omgevingen brengt risico's met zich mee op het vlak van
datalekken, privacyschendingen en ongeautoriseerde toegang tot gevoelige
productiegegevens, waardoor modellen en bedrijfsdata in industriële
toepassingen vaak lokaal (*on-premise*) binnen de eigen infrastructuur
verwerkt moeten worden (Xia et al. 2024). Deze lokale uitvoering brengt
echter beperkingen met zich mee. Zo is de beschikbare rekencapaciteit
lager dan bij externe cloudoplossingen, waardoor gekozen moet worden
voor compactere open-source taalmodellen die op eigen hardware kunnen
draaien zonder afhankelijkheid van externe API's, en moet de organisatie
zelf instaan voor de installatie, configuratie, updates en het onderhoud
van de lokale infrastructuur (Pan et al. 2025). Tot slot heeft een
lokaal model geen directe toegang tot externe databanken of het
internet, waardoor alle actuele domeinkennis uit de lokaal aangeleverde
documentatie opgehaald moet worden ([Gao et al.]{.nocase} 2024).

## Oplossingsdomein

### Retrieval-augmented generation

Retrieval-augmented generation (RAG) combineert het parametrische
geheugen van een vooraf getraind generatief taalmodel met een geheugen
dat niet-parametrisch en extern is, zoals een vectorindex van
documenten ([Lewis et al.]{.nocase} 2020). Bij kennisintensieve taken
moet het model hierdoor niet enkel steunen op de kennis die tijdens de
training werd opgeslagen, maar kan het ook relevante zaken ophalen uit
externe bronnen ([Lewis et al.]{.nocase} 2020). Dit zorgt ervoor dat de
antwoorden feitelijker en herleidbaarder zijn en maakt het mogelijk om
kennis bij te werken zonder het taalmodel opnieuw te moeten
trainen ([Lewis et al.]{.nocase} 2020). [Gao et al.]{.nocase} (2024)
onderscheiden drie paradigma's binnen RAG: *Naive RAG*, *Advanced RAG*
en *Modular RAG*. De basispijplijn (*Naive RAG*) bestaat uit het
opschonen en verdelen van documenten in kleinere tekstfragmenten
(*chunks*), het omzetten naar vectorrepresentaties (*embeddings*) in een
vectordatabank, het ophalen van de meest relevante fragmenten bij een
vraag, en het genereren van een antwoord op basis van die context ([Gao
et al.]{.nocase} 2024). *Advanced RAG* en *Modular RAG* breiden dit uit
met optimalisaties voor en na het ophalen van de context (zoals het
herschrijven van zoekvragen en het opnieuw rangschikken van resultaten)
en flexibelere, niet-lineaire modules ([Gao et al.]{.nocase} 2024).

#### Configuratiekeuzes

De belangrijkste variabelen zijn de chunkingstrategie (vaste grootte,
recursief, semantisch) ([Gao et al.]{.nocase} 2024; [Huang et
al.]{.nocase} 2025), het embeddingmodel en de retrievalmethode (dense,
sparse/BM25, hybride, eventueel met reranking) ([Gao et al.]{.nocase}
2024). Om een geschikt lokaal embeddingmodel voor Nederlandstalige
documentatie te selecteren, vormen brede meertalige benchmarks zoals
MMTEB een betrouwbaar referentiepunt, daaruit blijkt dat compacte
open-source modellen zoals *multilingual-e5-large-instruct* zeer goed
presteren over uiteenlopende talen ([Enevoldsen et al.]{.nocase} 2025).
Daarnaast bieden meertalige modellen zoals BGE M3-Embedding
ondersteuning voor meer dan honderd talen, langere contexten tot 8.192
tokens en zowel dense, sparse als multi-vector retrieval binnen één
model (Chen et al. 2024). Voor het generatieve taalmodel moet er in een
lokale omgeving gekozen worden voor een compacter open-source model dat
met de beschikbare hardware op eigen infrastructuur kan draaien (Pan et
al. 2025).

### Evaluatie

Voor de automatische evaluatie van RAG-systemen ontwikkelden Es et al.
(2024) het framework **RAGAs**, dat zonder vooraf geannoteerde
referentieantwoorden drie kwaliteitsdimensies meet: *faithfulness* (in
hoeverre het antwoord onderbouwd wordt door de opgehaalde context, om
hallucinaties op te sporen), *answer relevance* (in hoeverre het
antwoord direct ingaat op de gestelde vraag) en *context relevance* (in
hoeverre de opgehaalde context gefocust is en weinig overbodige ruis
bevat). Klassieke retrievalmetrieken (zoals *Hit Rate*, *MRR* en *NDCG*)
en vergelijkingen met referentieantwoorden (zoals *Exact Match*, *F1*,
*BLEU* en *ROUGE*) kunnen ook gebruikt worden ([Gao et al.]{.nocase}
2024). Lukens et al. (2025) merken op dat geautomatiseerde beoordelingen
door een taalmodel (*LLM-as-judge*) soms te mild of slecht geijkt kunnen
zijn, waardoor validatie met een testset en menselijke controle
belangrijk blijft.

### Gelijkaardig onderzoek

De inzet van RAG-systemen werd onderzocht voor foutdiagnose op basis van
technische onderhoudshandleidingen door Lukens et al. (2025). Zij
vergeleken verschillende manieren om handleidingen te verwerken en op te
slaan (*raw & chunked*, *cleaned & chunked* en *structured*) met een
standaard taalmodel zonder context (*LLM-only*) en een puur zoeksysteem
(*retrieval-only*) (Lukens et al. 2025). Hun resultaten tonen aan dat
directe zoekmethoden bij het exact koppelen van foutcodes meestal beter
presteren, en dat RAG in een deel van de gevallen zelfs ruis kan
toevoegen (Lukens et al. 2025). Het voorgestelde onderzoek bij Volvo
Cars Gent bouwt deels voort op deze inzichten, maar verschilt door de
focus op Nederlandstalige onderhoudsdocumentatie, een volledig lokaal
gehost (*on-premise*) taalmodel en een systematische vergelijking van
chunking-, embedding- en retrievalconfiguraties.

### GraphRAG

Klassieke RAG-systemen die ongestructureerde tekst als losse fragmenten
opslaan in een vectordatabank hebben soms het *context killer*-probleem,
waarbij samenhangende informatie verspreid raakt over meerdere
chunks (Lukens et al. 2025). GraphRAG pakt dit aan door een kennisgraaf
uit de documenten op te bouwen, zodat het systeem over complexe
verbanden tussen verschillende onderdelen van het corpus kan
redeneren ([Edge et al.]{.nocase} 2024). Dit sluit aan bij de bredere
architecturale visie binnen het stagebedrijf om kennisgrafen, RAG en
ontologieën te combineren, en wordt daarom als extra testopstelling
opgenomen.

# Methodologie {#sec:methodologie}

Het onderzoek is een vergelijkende studie, aangevuld met een
proof-of-concept. Tabel [1](#tab:methodologie){reference-type="ref"
reference="tab:methodologie"} koppelt elke deelvraag aan de aanpak.

  **Deelvraag**   **Techniek**                                                       **Deliverable**
  --------------- ------------------------------------------------------------------ ---------------------------------------
  P1              Korte, gestructureerde gesprekken met technici en de co-promotor   Overzicht van werkwijze en knelpunten
  P2              Documentanalyse van de beschikbare bronnen                         Beschrijving van de testcorpus
  P3              Literatuurstudie                                                   Overzicht van fouttypes en risico's
  P4              Literatuurstudie en overleg met Volvo                              Lijst van randvoorwaarden
  O1              Literatuurstudie                                                   Overzicht van configuratiekeuzes
  O2              Literatuurstudie en korte verkennende tests                        Gemotiveerde selectie van modellen
  O3              Literatuurstudie                                                   Meetkader met metrieken
  O4              Experiment op een gemeenschappelijke testset                       Meetresultaten per configuratie
  O5              Analyse van de resultaten, bouw van een proof-of-concept           Advies en werkende chatbot

  : Koppeling van de deelvragen aan techniek en deliverable.
  {#tab:methodologie}

#### Stappen.

1.  **Probleemanalyse (P1--P4).** Literatuurstudie, korte gesprekken met
    technici en documentanalyse om noden, documenttypes en
    randvoorwaarden vast te leggen. \[TODO: aanvullen zodra Joris
    antwoordt over type, taal, formaat en vertrouwelijkheid.\]

2.  **Oplossingsverkenning (O1--O3).** Literatuurstudie naar
    configuratiekeuzes, modellen en metrieken, met een onderbouwde
    selectie van kandidaten.

3.  **Testset opstellen.** Een gemeenschappelijke set van vragen met
    referentieantwoord en bronverwijzing, gevalideerd door een
    domeinexpert, inclusief vragen waarvan het antwoord niet in de
    documentatie staat.

4.  **Implementatie.** Elke combinatie van de variabelen in
    Tabel [2](#tab:variabelen){reference-type="ref"
    reference="tab:variabelen"} bouwen, met een constant gehouden lokaal
    taalmodel.

5.  **Metingen (O4).** Alle configuraties beantwoorden dezelfde
    testvragen en worden beoordeeld op antwoordcorrectheid,
    hallucinatiegraad, trouw aan de bron en retrievalkwaliteit, onder
    meer via RAGAs (Es et al. 2024).

6.  **Analyse en advies (O5).** Vergelijken van de configuraties, nagaan
    of hallucinaties ontstaan door slechte retrieval of door het
    taalmodel, en maatregelen zoals bronvermelding en "ik weet het
    niet"-antwoorden testen.

7.  **Proof-of-concept.** De beste configuratie uitwerken tot een
    werkende chatbot.

  **Onderdeel**       **Te vergelijken opties**
  ------------------- -----------------------------------------------
  Chunkingstrategie   vaste grootte, recursief, semantisch
  Embeddingmodel      lokaal hostbare meertalige modellen
  Retrievalmethode    dense, BM25, hybride, eventueel met reranking
  Taalmodel           één lokaal gehost model (constant)

  : Te vergelijken variabelen. {#tab:variabelen}

#### Tools.

Python, een framework zoals LangChain of LlamaIndex, een vectordatabase
en een lokale modelserver zoals Ollama, met RAGAs voor de evaluatie.
\[TODO: afstemmen op de hardware en beperkingen bij Volvo.\]

#### Planning.

\[TODO: afstemmen op je stageplanning.\]

- Weken 1--3: probleemanalyse en literatuurstudie. *Deliverable*:
  overzicht van noden, documentatie en literatuur.

- Weken 4--5: testcorpus en testset. *Deliverable*: gevalideerde
  testset.

- Weken 6--9: implementatie en metingen. *Deliverable*: meetresultaten
  per configuratie.

- Weken 10--11: analyse. *Deliverable*: onderbouwde vergelijking.

- Weken 12--14: proof-of-concept en advies. *Deliverable*: werkende
  chatbot en rapport.

# Verwacht resultaat, conclusie {#sec:verwachte_resultaten}

Verwacht wordt dat een hybride retrievalmethode, die zowel semantische
gelijkenis als exacte termen gebruikt, beter presteert dan enkel dense
retrieval, omdat technische documentatie veel codes en vakjargon bevat.
Chunking die rekening houdt met de structuur van de tekst scoort naar
verwachting beter dan chunks van vaste grootte, omdat
onderhoudsprocedures uit samenhangende stappen bestaan. Een meertalig
embeddingmodel zal waarschijnlijk beter werken dan een model dat enkel
op Engels is getraind. Omdat een lokaal model naar verwachting vaker
hallucineert dan een groot extern model, zullen bronvermelding en een
"ik weet het niet"-antwoord de hallucinatiegraad merkbaar verminderen.

De resultaten worden voorgesteld in een staafdiagram met per
configuratie (x-as) de antwoordcorrectheid (y-as, 0--100%), aangevuld
met een tweede diagram voor de hallucinatiegraad per configuratie. Een
derde figuur zet de correctheid af tegenover de antwoordtijd, om de
afweging tussen kwaliteit en snelheid te tonen.

Voor de technici van Volvo Cars Gent betekent dit onderzoek sneller
toegang tot betrouwbare informatie. Voor het bedrijf levert het een
onderbouwd advies op voor een lokale RAG-oplossing, en een mogelijke
basis voor een verdere uitbouw met kennisgrafen. Als de resultaten
afwijken van deze verwachtingen, is dat evenzeer waardevol, omdat dan
onderzocht kan worden waarom de hypotheses niet kloppen.

:::::::::::::::: {#refs .references .csl-bib-body .hanging-indent}
::: {#ref-Chen2024 .csl-entry}
Chen, Jianlv, Shitao Xiao, Peitian Zhang, Kun Luo, Defu Lian, and Zheng
Liu. 2024. *M3-Embedding: Multi-Linguality, Multi-Functionality,
Multi-Granularity Text Embeddings Through Self-Knowledge Distillation*.
<https://doi.org/10.48550/arXiv.2402.03216>.
:::

::: {#ref-Edge2024 .csl-entry}
[Edge, Darren et al.]{.nocase} 2024. *From Local to Global: A Graph RAG
Approach to Query-Focused Summarization*.
<https://arxiv.org/abs/2404.16130>.
:::

::: {#ref-Elkela2024 .csl-entry}
Elkelä, Atte. 2024. "Effectiveness of Knowledge Flow in Technical
Documentation: A Knowledge Management Perspective." Master's thesis,
Tampere University of Applied Sciences.
<https://www.theseus.fi/items/f5c55f12-03b8-4ce8-8077-5b73b7efa4b6>.
:::

::: {#ref-Enevoldsen2025 .csl-entry}
[Enevoldsen, Kenneth et al.]{.nocase} 2025. "MMTEB: Massive Multilingual
Text Embedding Benchmark." *International Conference on Learning
Representations (ICLR 2025)*.
<https://doi.org/10.48550/arXiv.2502.13595>.
:::

::: {#ref-Es2024 .csl-entry}
Es, Shahul, Jithin James, Luis Espinosa Anke, and Steven Schockaert.
2024. "RAGAs: Automated Evaluation of Retrieval Augmented Generation."
*Proceedings of the 18th Conference of the European Chapter of the
Association for Computational Linguistics: System Demonstrations*,
150--58. <https://aclanthology.org/2024.eacl-demo.16>.
:::

::: {#ref-Gao2024 .csl-entry}
[Gao, Yunfan et al.]{.nocase} 2024. *Retrieval-Augmented Generation for
Large Language Models: A Survey*. <https://arxiv.org/abs/2312.10997>.
:::

::: {#ref-Huang2025 .csl-entry}
[Huang, Lei et al.]{.nocase} 2025. "A Survey on Hallucination in Large
Language Models: Principles, Taxonomy, Challenges, and Open Questions."
*ACM Transactions on Information Systems* 43 (2): 1--55.
<https://doi.org/10.1145/3703155>.
:::

::: {#ref-Ji2023 .csl-entry}
[Ji, Ziwei et al.]{.nocase} 2023. "Survey of Hallucination in Natural
Language Generation." *ACM Computing Surveys* 55 (12): 1--38.
<https://doi.org/10.1145/3571730>.
:::

::: {#ref-Koch2026 .csl-entry}
Koch, Christian, Lukas Schulte, René Woestmann, and Jochen Deuse. 2026.
"Towards Holistic Technical Documentation of Manufacturing Systems."
*Procedia CIRP* 146: 571--76.
<https://doi.org/10.1016/j.procir.2026.03.198>.
:::

::: {#ref-Lewis2020 .csl-entry}
[Lewis, Patrick et al.]{.nocase} 2020. "Retrieval-Augmented Generation
for Knowledge-Intensive NLP Tasks." *Advances in Neural Information
Processing Systems (NeurIPS 2020)* 33: 9459--74.
<https://arxiv.org/abs/2005.11401>.
:::

::: {#ref-Lukens2025 .csl-entry}
Lukens, Sarah, Matthew Bishof, Nadir Siddiqui, and Destiny West. 2025.
"An Evaluation Framework for Fault Diagnosis Using Technical Manuals in
Retrieval-Augmented LLMs." *PHM Society Annual Conference*.
<https://papers.phmsociety.org/index.php/phmconf/article/view/4549>.
:::

::: {#ref-Pan2025 .csl-entry}
Pan, Guanzhong, Vishal Chodnekar, Abinas Roy, and Haibo Wang. 2025. *A
Cost-Benefit Analysis of on-Premise Large Language Model Deployment:
Breaking Even with Commercial LLM Services*.
<https://doi.org/10.48550/arXiv.2509.18101>.
:::

::: {#ref-Xia2024 .csl-entry}
Xia, Yingjie, Yuhan Chen, Yunxiao Zhao, et al. 2024. "FCLLM-DT:
Empowering Federated Continual Learning with Large Language Models for
Digital Twin-Based Industrial IoT." *IEEE Internet of Things Journal*,
ahead of print. <https://doi.org/10.1109/JIOT.2024.3510553>.
:::
::::::::::::::::
