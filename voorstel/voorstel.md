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
generation* (RAG) kan technici helpen door de antwoorden te baseren op
eigen bedrijfsdocumenten ([Lewis et al.]{.nocase} 2020). Dit onderzoek
is gericht op technici en operators bij Volvo Cars Gent die
onderhoudsinformatie opzoeken, in samenwerking met co-promotor Joris
Mussche.

## Probleemstelling

## Onderzoeksvragen

## Doelstelling

Het eindresultaat is een onderbouwd advies met cijfers en/of
meetresultaten een proof-of-concept van een RAG-chatbot op de
documentatie van Volvo Cars Gent. De bachelorproef is geslaagd als de
configuraties objectief vergeleken zijn en als duidelijk is waar
hallucinaties vandaan komen.

# Literatuurstudie {#sec:literatuurstudie}

## Probleemdomein

#### Technische documentatie en zoekgedrag.

Technische onderhoudsdocumentatie in de productiesector bestaat
doorgaans uit ongestandaardiseerde en statische formaten (zoals PDF's)
die verspreid zijn over verschillende systemen en leveranciers. Ook
bevatten deze veel domeinspecifiek jargon (Koch et al. 2026). Uit
onderzoek van Elkelä (2024) blijkt dat technici en supportmedewerkers
centrale documentatiesystemen in de praktijk vaak omzeilen en
terugvallen op persoonlijke archieven of collega's, omdat het doorzoeken
van officiële kanalen te ingewikkeld is. Wanneer documentatie
versnipperd is of moeilijk vindbaar blijkt te zijn, belemmert dit zowel
het efficiënt oplossen van technische storingen als geautomatiseerde
informatieverwerking (Elkelä 2024; Koch et al. 2026). Bovendien tonen
Lukens et al. (2025) aan dat technische handleidingen door hun
specifieke structuur en opbouw vaak extra uitdagingen vormen voor
RAG-systemen bij foutdiagnose.

#### Hallucinaties en risico's.

Hallucinaties zijn gegenereerde antwoorden die niet overeenkomen met de
bron of feitelijk onjuist zijn ([Ji et al.]{.nocase} 2023). [Huang et
al.]{.nocase} (2025) onderscheiden hierbij hallucinaties op het vlak van
feitelijkheid en trouw aan de bron, en bespreken hun oorzaken en
mogelijke maatregelen. In een context waar veiligheid centraal staat,
zoals industrieel onderhoud, kan een foutief antwoord ernstige gevolgen
hebben. Het nauwkeurig meten en het beperken van hallucinaties zijn
daarom een kernpunt van dit onderzoek.

#### Eisen van een industriële omgeving.

In een productieomgeving gelden strenge eisen rond de vertrouwelijkheid
van data en de beveiliging van informatie, omdat technische documentatie
en machinegegevens vaak gevoelige bedrijfsinformatie en intellectueel
eigendom bevatten. Het versturen van dergelijke data naar externe
omgevingen brengt risico's met zich mee op het vlak van datalekken,
privacyschendingen en ongeautoriseerde toegang tot gevoelige
productiegegevens, waardoor modellen en bedrijfsdata in industriële
toepassingen vaak lokaal (*on-premise*) binnen de eigen infrastructuur
verwerkt moeten worden (Xia et al. 2024). Deze lokale uitvoering brengt
echter beperkingen met zich mee. Zo is de beschikbare rekencapaciteit
lager dan bij externe cloudoplossingen, waardoor gekozen moet worden
voor compactere open-source taalmodellen die op eigen hardware kunnen
draaien zonder afhankelijkheid van externe API's. Daarnaast moet de
organisatie zelf instaan voor de installatie, configuratie, updates en
stabiliteit van de modelserver en vectordatabank. Tot slot ontbreken
automatische externe updates: een lokaal model heeft geen directe
toegang tot het internet, waardoor alle domeinkennis volledig uit de
lokaal aangeleverde documentatie moet komen ([Gao et al.]{.nocase}
2024).

## Oplossingsdomein

#### Retrieval-augmented generation.

RAG combineert een generatief taalmodel met een externe kennisbron,
zodat het model relevante passages kan opzoeken in plaats van enkel te
steunen op wat het tijdens de training leerde ([Lewis et al.]{.nocase}
2020). [Gao et al.]{.nocase} (2024) onderscheiden naïeve, geavanceerde
en modulaire RAG en beschrijven de bouwstenen van de pijplijn: het
opdelen van documenten in chunks, het omzetten ervan naar embeddings,
het ophalen van relevante passages en het genereren van het antwoord.

#### Configuratiekeuzes.

De belangrijkste variabelen zijn de chunkingstrategie (vaste grootte,
recursief, semantisch), het embeddingmodel, en de retrievalmethode
(dense, sparse/BM25, hybride, eventueel met reranking) ([Gao et
al.]{.nocase} 2024). \[TODO: bron toevoegen over embeddingmodellen voor
Nederlands en over lokaal hostbare modellen.\]

#### Evaluatie.

Het framework RAGAs biedt metrieken om RAG-systemen automatisch te
evalueren, onder meer de trouw van een antwoord aan de opgehaalde
context en de relevantie van het antwoord (Es et al. 2024). Deze
metrieken worden aangevuld met een vergelijking met
referentieantwoorden.

#### Gelijkaardig onderzoek.

Lukens et al. (2025) stellen een evaluatiekader voor foutdiagnose met
technische handleidingen in RAG-systemen voor. Dit onderzoek verschilt
doordat het zich richt op Nederlandstalige documentatie, een lokaal
gehost taalmodel en een systematische vergelijking van configuraties
binnen een concrete bedrijfscasus.

#### GraphRAG.

GraphRAG bouwt een kennisgraaf uit de documenten op en gebruikt die om
vragen te beantwoorden die verbanden tussen verschillende delen van het
corpus vereisen ([Edge et al.]{.nocase} 2024). Dit sluit aan bij de
visie van de co-promotor om kennisgrafen, RAG en ontologieën te
combineren en wordt als extra vergelijkingsconfiguratie opgenomen.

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

::::::::::::: {#refs .references .csl-bib-body .hanging-indent}
::: {#ref-Edge2024 .csl-entry}
[Edge, Darren et al.]{.nocase} 2024. *From Local to Global: A Graph RAG
Approach to Query-Focused Summarization*.
<https://arxiv.org/abs/2404.16130>.
:::

::: {#ref-Elkela2024 .csl-entry}
Elkelä, Atte. 2024. "Effectiveness of Knowledge Flow in Technical
Documentation: A Knowledge Management Perspective." Master\'s thesis,
Tampere University of Applied Sciences.
<https://www.theseus.fi/items/f5c55f12-03b8-4ce8-8077-5b73b7efa4b6>.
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
Processing Systems (NeurIPS 2020)*. <https://arxiv.org/abs/2005.11401>.
:::

::: {#ref-Lukens2025 .csl-entry}
Lukens, S., M. Bishof, N. Siddiqui, and D. West. 2025. "An Evaluation
Framework for Fault Diagnosis Using Technical Manuals in
Retrieval-Augmented LLMs." *PHM Society Annual Conference*.
<https://papers.phmsociety.org/index.php/phmconf/article/view/4549>.
:::

::: {#ref-Xia2024 .csl-entry}
Xia, Yingjie, Yuhan Chen, Yunxiao Zhao, et al. 2024. "FCLLM-DT:
Empowering Federated Continual Learning with Large Language Models for
Digital Twin-Based Industrial IoT." *IEEE Internet of Things Journal*,
ahead of print. <https://doi.org/10.1109/JIOT.2024.3510553>.
:::
:::::::::::::
