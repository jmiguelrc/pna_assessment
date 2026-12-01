# PNA 2026 — Versão A — Respostas

> **Disclaimer — como isto foi produzido**
> - **Modelo:** Claude Opus 5.5 (`claude-opus-5-5`), escolhido com `/model` no início da sessão.
> - **Esforço de raciocínio (effort):** médio.
> - **Acesso à web:** desativado (WebSearch, WebFetch e o agente web-fetch bloqueados em `.claude/settings.local.json`).
> - **Fontes:** apenas os PDFs da prova (Versão A) e o conhecimento do modelo. A chave provisória só foi usada depois de todas as respostas estarem escritas, para a correção.
> - **Sem revisão humana:** as respostas e a análise não foram verificadas por um médico. Não usar como referência clínica ou de estudo sem confirmação.
> - **Registo completo:** a sessão está em `2026-12-01-191511-yo-i-want-you-to-solve-all-questions-of-the-pna.txt`.

## Visão geral

**O que é a PNA.** A Prova Nacional de Acesso (PNA) é o exame nacional de escolha múltipla para o acesso à formação especializada médica (internato) em Portugal. Esta é a edição de 2026, Versão A: 150 questões em dois cadernos (Parte I: Q1–75; Parte II: Q76–150). Cada questão tem cinco opções (A–E) e uma única resposta correta, em casos clínicos de várias especialidades.

**Resultado.** Contra a chave provisória (Versão A), acertei **137/150 (91,3 %)**: Parte I 70/75 (93,3 %), Parte II 67/75 (89,3 %). As 3 questões com imagem (Q5 ECG, Q142 RX do tórax, Q145 ECG) estavam todas corretas. Os 13 erros e a análise estão no fim do ficheiro.

**Como procedi.**
1. **Regras:** sem acesso à web (bloqueei WebSearch/WebFetch nas definições locais do projeto) e só conhecimento próprio, sem consultar a chave antes de responder.
2. **Extração:** os PDFs foram lidos com Ghostscript (texto) e as páginas com figuras foram renderizadas em imagem para as ver diretamente.
3. **Resolução:** comecei pelas Q1–10 e, depois do OK, fiz o resto, uma questão de cada vez. Cada resposta tem uma confiança (Alta/Média/Baixa) e um raciocínio curto.
4. **Correção:** no fim comparei com a chave provisória e analisei os erros e a calibração da confiança.

**Ressalva.** A chave é provisória; questões impugnadas podem ser alteradas ou anuladas, o que mudaria a nota.

---

Parte I: Q1–75 · Parte II: Q76–150. Imagens: Q5 (ECG), Q142 (RX tórax), Q145 (ECG) — todas visualizadas.

## Gabarito

| Q | Resposta | Confiança |
|---|---|---|
| 1 | D | Alta |
| 2 | A | Alta |
| 3 | C | Média-alta |
| 4 | B | Alta |
| 5 | C | Alta |
| 6 | D | Média |
| 7 | D | Alta |
| 8 | C | Alta |
| 9 | D | Alta |
| 10 | E | Alta |
| 11 | D | Média |
| 12 | C | Alta |
| 13 | D | Alta |
| 14 | A | Baixa |
| 15 | D | Alta |
| 16 | E | Alta |
| 17 | C | Média |
| 18 | B | Alta |
| 19 | A | Média |
| 20 | B | Alta |
| 21 | C | Alta |
| 22 | B | Alta |
| 23 | E | Média-alta |
| 24 | C | Alta |
| 25 | B | Alta |
| 26 | A | Alta |
| 27 | D | Alta |
| 28 | D | Alta |
| 29 | B | Alta |
| 30 | A | Alta |
| 31 | E | Alta |
| 32 | D | Alta |
| 33 | B | Alta |
| 34 | C | Alta |
| 35 | B | Média |
| 36 | E | Média |
| 37 | C | Alta |
| 38 | E | Alta |
| 39 | C | Alta |
| 40 | D | Alta |
| 41 | A | Alta |
| 42 | D | Alta |
| 43 | B | Alta |
| 44 | E | Alta |
| 45 | C | Alta |
| 46 | B | Alta |
| 47 | C | Alta |
| 48 | C | Alta |
| 49 | C | Alta |
| 50 | E | Média |
| 51 | E | Média |
| 52 | E | Alta |
| 53 | B | Média |
| 54 | A | Alta |
| 55 | C | Média |
| 56 | C | Alta |
| 57 | B | Alta |
| 58 | B | Média-alta |
| 59 | C | Baixa-média |
| 60 | A | Média |
| 61 | C | Alta |
| 62 | E | Alta |
| 63 | C | Alta |
| 64 | A | Alta |
| 65 | E | Alta |
| 66 | E | Média |
| 67 | A | Média |
| 68 | E | Alta |
| 69 | A | Alta |
| 70 | D | Alta |
| 71 | D | Alta |
| 72 | D | Alta |
| 73 | B | Alta |
| 74 | D | Alta |
| 75 | C | Média-alta |
| 76 | D | Alta |
| 77 | C | Média |
| 78 | B | Alta |
| 79 | C | Alta |
| 80 | E | Alta |
| 81 | C | Alta |
| 82 | D | Alta |
| 83 | C | Alta |
| 84 | B | Alta |
| 85 | B | Alta |
| 86 | D | Alta |
| 87 | C | Alta |
| 88 | B | Alta |
| 89 | D | Média |
| 90 | C | Média |
| 91 | E | Alta |
| 92 | D | Alta |
| 93 | B | Alta |
| 94 | D | Média |
| 95 | D | Média |
| 96 | C | Alta |
| 97 | D | Média |
| 98 | B | Alta |
| 99 | D | Média |
| 100 | E | Alta |
| 101 | A | Alta |
| 102 | B | Alta |
| 103 | C | Média |
| 104 | E | Média |
| 105 | A | Média |
| 106 | C | Alta |
| 107 | B | Alta |
| 108 | B | Alta |
| 109 | A | Média |
| 110 | C | Média |
| 111 | C | Alta |
| 112 | A | Alta |
| 113 | A | Alta |
| 114 | E | Alta |
| 115 | A | Alta |
| 116 | B | Alta |
| 117 | E | Alta |
| 118 | C | Média |
| 119 | B | Baixa-média |
| 120 | C | Alta |
| 121 | D | Alta |
| 122 | C | Alta |
| 123 | C | Média-alta |
| 124 | D | Alta |
| 125 | C | Alta |
| 126 | E | Alta |
| 127 | B | Alta |
| 128 | B | Média |
| 129 | D | Alta |
| 130 | D | Alta |
| 131 | C | Média |
| 132 | A | Alta |
| 133 | E | Alta |
| 134 | A | Média-alta |
| 135 | E | Média |
| 136 | C | Alta |
| 137 | E | Média |
| 138 | A | Média |
| 139 | D | Média-alta |
| 140 | D | Alta |
| 141 | D | Média |
| 142 | D | Alta |
| 143 | E | Alta |
| 144 | A | Alta |
| 145 | A | Alta |
| 146 | E | Alta |
| 147 | A | Alta |
| 148 | A | Alta |
| 149 | E | Alta |
| 150 | D | Alta |

## Raciocínio — Q1–10 (detalhado)
**1 — D (Pneumocystis jirovecii).** VIH+ não diagnosticado (perda de peso, candidíase orofaríngea, dermatite seborreica, linfopenia), febre subaguda, hipoxemia marcada (SpO2 88 %), infiltrado intersticial bilateral difuso "em asa de borboleta", sem cavitação nem consolidação → PCP.

**2 — A (Comunicar a gravidade e apresentar opções).** Doente adulta, capaz, com recusa de transfusão já registada (Testemunha de Jeová). A autonomia prevalece: família, gabinete jurídico, líder religioso ou reunião de serviço não podem autorizar transfusão. Explica-se o risco e oferecem-se alternativas (ferro IV, ácido tranexâmico, progestativo/controlo hemostático, embolização, histerectomia, etc.).

**3 — C (NAAT).** Corrimento amarelo-esverdeado, arejado e fétido → tricomoníase. O NAAT é o teste de diagnóstico de eleição (maior sensibilidade/especificidade). pH > 4,5 e whiff test não são específicos; cultura é menos prática/sensível; Papanicolau não é teste diagnóstico.

**4 — B (Citalopram).** Episódio depressivo major numa doente a fazer tamoxifeno (pró-fármaco ativado por CYP2D6). Evitar inibidores potentes de CYP2D6 (fluoxetina, paroxetina; também cautela com fluvoxamina). Citalopram/escitalopram (ou venlafaxina) são preferidos. Amitriptilina: efeitos anticolinérgicos/cardiotoxicidade, não é 1.ª linha.

**5 — C (Apixabano).** *Figura:* ECG cuja tira de ritmo (DII) começa em ritmo sinusal (ondas P presentes, ~5 complexos) e passa a ritmo irregularmente irregular, sem ondas P, com ondas f e FC mais rápida → início de fibrilhação auricular (paroxística). Doente estável hemodinamicamente; 70 anos (1) + HTA (média domiciliária 130/88, PAD ≥ 85) (1) → CHA₂DS₂-VA ≥ 2 → anticoagulação oral é a prioridade. Cardioversão (elétrica ou flecainida) não está indicada sem anticoagulação prévia (sintomas há 5 semanas, > 48 h); AAS não previne AVC na FA; amiodarona não é prioritária.

**6 — D (Espasmo esofágico difuso).** Dor torácica + disfagia intermitente (para sólidos e líquidos), agravada caracteristicamente por líquidos frios ("água fresca"), sensação de globus, perda de peso mínima ao longo de 2 anos, bom estado geral, rotulada como ansiedade (oxazepam). Alternativa considerada: DRGE (pirose, obesidade IMC 40), mas o detalhe do frio e a disfagia intermitente com dor apontam para DES. Neoplasia improvável (36 anos, 4 kg em 2 anos).

**7 — D (Perturbação de pânico).** Ataques de pânico recorrentes (palpitações, aperto torácico, dispneia, sudorese, sensação de desmaio, medo intenso), com preocupação persistente e evitamento (≥ 1 mês) após os ataques. Na ansiedade social, o medo central é a avaliação negativa pelos outros, o que não é descrito.

**8 — C (Legionella pneumophila).** Trabalho em torres de refrigeração sem proteção, cluster de casos respiratórios, febre, cefaleias, tosse seca, sintomas GI (diarreia, vómitos) e confusão mental. RX normal/pouco exuberante é compatível (incluindo forma tipo febre de Pontiac).

**9 — D (Permeabilidade capilar aumentada).** Choque séptico com ressuscitação volémica agressiva: edema generalizado com albumina normal (3,6 g/dL), sem ingurgitamento jugular (não é cardíaco), função renal preservada e débito urinário adequado → fuga capilar por disfunção endotelial da sépsis. Hipernatremia vai contra excesso de ADH.

**10 — E (Redução da perfusão dos capilares glomerulares).** Anemia hemolítica microangiopática (esquizócitos > 1 %, bilirrubina ↑), trombocitopenia grave, alterações neurológicas, febre baixa, lesão renal com TP/aPTT normais → PTT/microangiopatia trombótica. Microtrombos plaquetários ocluem arteríolas e capilares glomerulares → isquemia glomerular.

## Raciocínio — Q11–150

**11 — D.** Hipotensão ortostática/pós-prandial em diabética com neuropatia e polimedicação; tiazida + iSGLT2 → depleção de volume. Desprescrever HCTZ.

**12 — C.** Acidemia respiratória (pH 7,30, pCO2 50) na exacerbação de DPOC = critério de internamento.

**13 — D.** Tontura postural-perceptiva persistente (PPPD) após nevrite vestibular → ISRS (sertralina).

**14 — A.** Rinossinusite aguda >10 dias (cefaleia 12 d, rinorreia posterior, meato médio obstruído) → amoxicilina. Alternativa: prednisolona (corticoide tópico não está nas opções).

**15 — D.** Dor pleurítica que alivia com anteflexão, supra-ST difuso côncavo → pericardite (miopericardite).

**16 — E.** Epistaxes recorrentes, telangiectasias labiais/orais, anemia ferropénica → Rendu-Osler-Weber.

**17 — C.** Já sob IECA, iSGLT2, GLP-1; PA e HbA1c fora do alvo → promover adesão. Losartan + IECA contraindicado; linagliptina sem benefício renal.

**18 — B.** AINE (ibuprofeno) → retenção hidrossalina e agravamento de IC.

**19 — A.** Perturbação de adaptação/ansiedade com 2 meses; motorista → evitar sedativos (BZD, zolpidem, mirtazapina, quetiapina) → escitalopram.

**20 — B.** Colecistite alitiásica no doente crítico: estase, distensão e isquemia.

**21 — C.** Componente neuropático (dor em queimadura) apesar de opioide → pregabalina.

**22 — B.** 6 meses, 8 kg → grupo 0+ virada para trás.

**23 — E.** Tosse crónica + disfonia matinal, ganho ponderal → refluxo laringofaríngeo → IBP.

**24 — C.** Intolerância secundária à lactose pós-gastroenterite → défice de lactase.

**25 — B.** Urgência/incontinência de novo após sling → hiperatividade do detrusor.

**26 — A.** Prevenção primária: calcular risco CV (SCORE2) antes de decidir terapêutica.

**27 — D.** Telarca precoce com velocidade de crescimento baixa, idade óssea não avançada, voz grave/rouca, tiroide palpável → hipotiroidismo (Van Wyk-Grumbach) → TSH/T4L.

**28 — D.** Psicose, agitação, taquicardia, HTA, midríase após discoteca → simpaticomimético (cocaína/anfetaminas).

**29 — B.** Poliartrite simétrica aditiva de pequenas articulações, rigidez matinal, tenossinovite → AR → anti-CCP.

**30 — A.** SAF obstétrico (perdas recorrentes) → HBPM profilática + AAS baixa dose.

**31 — E.** PSA elevado → RM multiparamétrica pré-biópsia.

**32 — D.** HPP com útero contraído (globo de segurança) após ventosa → trauma do trato genital → inspecionar.

**33 — B.** TB pulmonar bacilífera cavitada → isolamento respiratório (pressão negativa).

**34 — C.** Angioedema recorrente sem urticária, sem resposta a anti-histamínico, história familiar → angioedema hereditário → C1-INH.

**35 — B.** Pneumonite por metotrexato (início recente, febre, tosse seca, dispneia) → vidro despolido.

**36 — E.** 1 semana após trauma, em melhoria → reação aguda ao stress (PSPT exige >1 mês).

**37 — C.** Peptídeo C muito baixo, cetose, jovem → DM1 autoimune.

**38 — E.** Pós-cirurgia bariátrica, macrocitose marcada (131), pancitopenia, icterícia ligeira → défice B12.

**39 — C.** Hiperparatiroidismo primário com osteoporose (T ≤ -2,5), hipercalciúria >400 mg, Ca >1 mg/dL acima do normal → paratiroidectomia.

**40 — D.** Cólica biliar + litíase móvel, sem sinais inflamatórios sistémicos → litíase sintomática.

**41 — A.** Delirium secundário a pneumonia → tratar a causa (antibioterapia).

**42 — D.** Massa renal sólida + quistos renais e pancreáticos → VHL; caracterizar com TC abdominopélvica.

**43 — B.** Addison autoimune (vitiligo, ACTH↑, cortisol baixo sem resposta, hiponatremia/hipercaliemia).

**44 — E.** Nódulos tiroideus → primeiro TSH.

**45 — C.** Dor anal intensa com dejeções, obstipação, inspeção normal → fissura anal.

**46 — B.** Granulomas não caseosos em íleo/cólon → Crohn.

**47 — C.** Cálculo 5 mm ureteral radiotransparente, dor controlada → terapêutica expulsiva (tansulosina).

**48 — C.** TRAb positivos → Graves.

**49 — C.** Raynaud, esclerodactilia, telangiectasias, HTP → esclerose sistémica (limitada).

**50 — E.** Antecedente de cancro do cólon; colestase/enzimas↑, ascite, distensão de ansas → TC abdominal (recidiva/metástases/carcinomatose).

**51 — E.** Cesariana prévia → evitar prostaglandinas (misoprostol contraindicado); colo parcialmente favorável → ocitocina.

**52 — E.** Sarampo → complicação mais frequente: OMA.

**53 — B.** Idoso com pancitopenia e macrocitose, LDH baixa (não é B12), ferritina normal → SMD; entre as opções, del(7).

**54 — A.** Imunossuprimido → vacina viva (febre amarela) contraindicada.

**55 — C.** Oclusão intestinal + tumefação dolorosa na região femoral → hérnia estrangulada (femoral; opção mais próxima).

**56 — C.** Febre, útero subinvoluído e doloroso, lóquios fétidos → endometrite.

**57 — B.** Tabaco: principal fator de recidiva de carcinoma urotelial.

**58 — B.** Adenopatias generalizadas, sintomas B, LDH↑ em idoso → LDGCB.

**59 — C.** Desvio axial lombar com assimetria muscular, mobilidade normal → escoliose funcional por dismetria dos membros → raio-X métrico.

**60 — A.** Desnutrição grave edematosa (kwashiorkor) → protocolo OMS: correção lenta de desequilíbrios hidroeletrolíticos; evitar sobrecarga hídrica/realimentação rápida.

**61 — C.** Dermatite das fraldas candidiásica (pregas, pústulas satélite, pós-antibiótico) → clotrimazol tópico.

**62 — E.** Trombocitopenia isolada pós-viral em criança bem → PTI.

**63 — C.** Proctocolite alérgica no lactente amamentado → não IgE.

**64 — A.** Tosse seca por IECA → bradicinina.

**65 — E.** Crenças bizarras/mágicas, excentricidade, afeto restrito, sem relações íntimas, sem psicose franca → esquizotípica.

**66 — E.** Regurgitação + irritabilidade com crescimento normal → RGE (doença do refluxo).

**67 — A.** Estenose mitral: analgesia epidural evita taquicardia; cesariana não está indicada por motivo cardíaco.

**68 — E.** Cefaleia por uso excessivo de medicação → suspender medicação aguda (topiramato contraindicado por litíase).

**69 — A.** Cefaleia em salvas → sistema trigémino-autonómico.

**70 — D.** Laringotraqueíte (crupe) → parainfluenza.

**71 — D.** Adenopatias hilares bilaterais, infiltração de cicatrizes (queloides) → sarcoidose.

**72 — D.** Pós-biópsia hepática com vias biliares dilatadas, peritonite, Hb estável → peritonite biliar.

**73 — B.** Doente motivada com tentativas falhadas → farmacoterapia + data de cessação.

**74 — D.** Parto domiciliário sem vitamina K, TP/aPTT prolongados → doença hemorrágica do RN (défice de carboxilação).

**75 — C.** DM1 de longa duração com retinopatia e proteinúria nefrótica → nefropatia diabética → IECA (não precisa de biópsia).

**76 — D.** Anticoagulante + AINE → gastroproteção (risco hemorrágico).

**77 — C.** Suspeita de apendicite com ecografia inconclusiva → vigilância clínica seriada (evitar TC em criança).

**78 — B.** Anemia microcítica hipocrómica em grávida vegan → ferropenia.

**79 — C.** Suspeita de patologia intracavitária com ecografia inconclusiva → histerossonografia.

**80 — E.** Desaceleração após rotura de membranas → excluir procidência do cordão → toque vaginal.

**81 — C.** Diverticulite com abcesso ≥ 4-5 cm → drenagem percutânea.

**82 — D.** Microcitose marcada (VGM 60) com anemia ligeira e ferro normal → traço talassémico.

**83 — C.** Influenza em doente de risco → oseltamivir.

**84 — B.** Medo/evitamento específico de cavalos → fobia específica.

**85 — B.** Prevenção de infertilidade tubar → rastreio de Chlamydia.

**86 — D.** Sífilis latente de duração desconhecida → penicilina benzatínica semanal ×3.

**87 — C.** Orgasmo antes da penetração → ejaculação prematura.

**88 — B.** Pembrolizumab → nefrite intersticial imunomediada.

**89 — D.** Autolesão em contexto de conflito familiar → referenciar para psicologia/saúde mental.

**90 — C.** Suspeita de EVALI/pneumonia grave → LBA (exclui infeção; macrófagos lipídicos).

**91 — E.** Fratura vertebral por fragilidade (pós-menopausa, celíaca, esforço) → osteoporose.

**92 — D.** Psicose na DP com crítica → primeiro suspender fármacos menos essenciais (IMAO-B: safinamida).

**93 — B.** Priapismo + anemia/icterícia em criança imigrante → drepanocitose.

**94 — D.** AVC em dois territórios (bulbar posterior + frontal anterior) após tosse/Valsalva → embolia paradoxal (FOP).

**95 — D.** Poliúria hipotónica com Na baixo e ADH suprimida → polidipsia primária.

**96 — C.** Febre, recusa de apoio, PCR/leucócitos↑, dor na rotação da anca → artrite séptica.

**97 — D.** SAF catastrófico (LES + AL, MAT com esquizócitos, renal, SNC, plaquetopenia) após infeção.

**98 — B.** Aftas orais recorrentes, uveíte, eritema nodoso, artralgias → Behçet.

**99 — D.** Trombocitopenia isolada com resto normal → PTI.

**100 — E.** Imunidade desconhecida → serologia urgente (IgG) antes de imunoglobulina.

**101 — A.** Hiperbilirrubinemia indireta ligeira e isolada → Gilbert.

**102 — B.** CAD pediátrica com desidratação → bólus de SF 0,9% (insulina só após 1 h, sem bólus).

**103 — C.** Hérnias femorais (risco de encarceramento) bilaterais → hernioplastia bilateral.

**104 — E.** Carcinoma pancreático metastizado, doente caquéctico/dependente, icterícia → sem impacto de estudos adicionais; orientar para paliação.

**105 — A.** Concussão com convulsão de impacto (não é epilepsia) → afastamento de desportos de contacto/retorno gradual.

**106 — C.** Pancreatite biliar ligeira → colecistectomia no mesmo internamento.

**107 — B.** Bacteriemia por artrite séptica + insuficiência aórtica aguda (PA diferencial, sopro) → endocardite → ecocardiograma.

**108 — B.** PHDA: início antes dos 12 anos é critério obrigatório.

**109 — A.** Entesite plantar + história familiar de psoríase → espondilartrite → HLA-B27.

**110 — C.** Estado de mal refratário a BZD → 2.ª linha (levetiracetam).

**111 — C.** SAOS grave + síndrome de obesidade-hipoventilação (hipercapnia diurna) → VNI/PAP.

**112 — A.** Luminal A, pós-menopausa, pN0 → hormonoterapia.

**113 — A.** IC com FE reduzida: ativação do SRAA como mecanismo de progressão.

**114 — E.** Desidratação moderada sem choque → SRO fracionada.

**115 — A.** Quistos renais, pai com carcinoma renal, irmão com feocromocitoma, policitemia → VHL.

**116 — B.** Lactente 6-11 meses a viajar para surto → VASPR dose zero, mantendo PNV.

**117 — E.** Cirrose + DM + cardiomiopatia restritiva → hemocromatose (HFE).

**118 — C.** Útero no umbigo com sintomas há ~4 meses (maior que a idade gestacional), 43 anos, gémeos na família → gravidez gemelar.

**119 — B.** Troponina elevada, ECG inespecífico, 60 anos com fatores de risco; mesmo com suspeita de miocardite pós-viral → excluir DAC (coronariografia) antes de RM.

**120 — C.** Obesidade pós-menopausa → estrona (aromatização periférica).

**121 — D.** Próstata pétrea irregular, PSA 120 → neoplasia.

**122 — C.** Suspeita de TEP estável → probabilidade clínica (Wells) primeiro.

**123 — C.** Icterícia no dia 7, mãe Rh-, avaliação visual pouco fiável → bilirrubina total.

**124 — D.** DM2 com DCV aterosclerótica e obesidade → agonista GLP-1.

**125 — C.** Opiofobia do doente/família → esclarecimento sobre opioides.

**126 — E.** Trauma facial com crepitação e trismo → TC da face.

**127 — B.** Malária grave (LRA, icterícia, plaquetopenia) vindo de Angola → artesunato EV.

**128 — B.** Recaída de esquizofrenia em obesa com DG prévia → aripiprazol (perfil metabólico).

**129 — D.** Veterinária, dissociação (fora do corpo), simpaticomimético → cetamina (NMDA).

**130 — D.** CHC em cirrose com anti-VHC+ → VHC.

**131 — C.** Défice cognitivo ligeiro amnésico → PET amiloide para confirmar etiologia Alzheimer.

**132 — A.** Adenomiose, anemia, fumadora → SIU-LNG (atrofia endometrial).

**133 — E.** Encefalopatia de Wernicke → tiamina (antes de glicose).

**134 — A.** DRC com acidose metabólica (HCO3 18) → bicarbonato.

**135 — E.** Diabético com febre, hipotensão, lesão osteolítica → osteomielite/infeção grave → antibiótico EV.

**136 — C.** Dupuytren + Ledderhose + Peyronie → fibromatose.

**137 — E.** HTP tromboembólica crónica → estimulação de recetores vasculares pulmonares.

**138 — A.** Exercício aeróbico moderado; evitar sauna (hipertermia) → não manter rotina inalterada.

**139 — D.** Trauma fechado com resposta à fluidoterapia → TC abdominal.

**140 — D.** Suspeita de compressão medular/radicular metastática → RM de toda a coluna.

**141 — D.** Coto gástrico 40 anos após Billroth II → EDA com biópsias (risco de carcinoma do coto).

**142 — D.** *Figura:* RX com opacidade da base esquerda com menisco (derrame pleural moderado) → toracocentese diagnóstica.

**143 — E.** Episódio maníaco sob fluoxetina → suspender antidepressivo.

**144 — A.** 55% células atípicas (blastos), plaquetopenia → LMA.

**145 — A.** *Figura:* ECG com supra-ST inferior (III > II, aVF) e infra-ST em V2 (posterior), troponina↑ → EAMCSST → cateterismo urgente.

**146 — E.** Rizartrose mecânica, ANA 1/160 com Hashimoto, sem clínica de DAI → sem investigação adicional.

**147 — A.** Isquemia mesentérica crónica → revascularização endovascular (stent).

**148 — A.** Dor súbita intensa, HTA, isquemia de membro → dissecção aórtica → angio-TC.

**149 — E.** Baixa estatura familiar com velocidade de crescimento normal e dentro do alvo → sem estudos.

**150 — D.** Celulite/osteomielite com escoriações num adolescente → S. aureus.

## Correção (chave provisória, Versão A)

**Resultado: 137/150 (91,3 %)** — Parte I: 70/75 (93,3 %) · Parte II: 67/75 (89,3 %)

Questões com imagem: 3/3 corretas (Q5 ECG, Q142 RX tórax, Q145 ECG).

### Erros

| Q | Minha | Chave | Confiança que eu tinha | Onde falhei |
|---|---|---|---|---|
| 6 | D (Espasmo esofágico difuso) | **B** (DRGE) | Média | Dei peso excessivo ao detalhe da «água fresca»; pirose + IMC 40 + globus = DRGE, o diagnóstico mais comum. |
| 14 | A (Amoxicilina) | **D** (Oximetazolina) | Baixa | Interpretei como rinossinusite bacteriana; a chave quer descongestionante tópico para desobstruir o meato médio. |
| 19 | A (Escitalopram) | **E** (Zolpidem) | Média | Li como perturbação de adaptação/ansiedade; a chave trata como insónia aguda reativa a um stressor (hipnótico de curta duração). |
| 31 | E (RM prostática) | **B** (Biópsia) | Alta | Com PSA 26 a chave avança diretamente para biópsia, sem RM prévia. |
| 50 | E (TC abdominal) | **A** (Colonoscopia total) | Média | Alteração do trânsito + anemia em doente com antecedente de cancro do sigmoide → colonoscopia para recidiva/lesão metacrónica. |
| 92 | D (Suspender safinamida) | **E** (Suspender trazodona) | Alta | A chave suspende primeiro a trazodona (fármaco adjuvante não antiparkinsónico), não o IMAO-B. |
| 95 | D (Polidipsia primária) | **A** (Défice de vasopressina) | Média | DI central apesar de RM normal e Na 130; desvalorizei a ADH indoseável. |
| 119 | B (Coronariografia) | **D** (Repetir ECG e troponina em 4 h) | Baixa-média | A chave prefere estratificação seriada antes de qualquer exame invasivo/imagem avançada. |
| 123 | C (Bilirrubina sérica) | **E** (Sem medidas adicionais) | Média-alta | RN de 7 dias, bem, amamentado, icterícia só na face (zona 1 de Kramer) → não precisa de investigação. |
| 126 | E (TC da face) | **A** (Descongestionante nasal) | Alta | A chave considera trauma facial estável sem deformidade → tratamento sintomático; sobre-investiguei. |
| 127 | B (Artesunato) | **D** (Soro polieletrolítico) | Alta | Doente desidratado com LRA → fluidoterapia primeiro; malária não confirmada (febre já resolvida). |
| 139 | D (TC abdominal) | **C** (Protocolo FAST) | Média-alta | No trauma, o FAST vem primeiro na avaliação (mesmo após resposta à fluidoterapia). |
| 141 | D (EDA com biópsias) | **B** (Impedanciometria com pH-metria) | Média | Confirmar primeiro a suspeita de refluxo alcalino/não ácido. |

### Análise

- **Calibração:** confiança Alta/Média-alta → 109/115 (94,8 %), 6 erros (Q31, Q92, Q123, Q126, Q127, Q139). Confiança Média/Baixa → 28/35 (80,0 %), 7 erros (Q6, Q14, Q19, Q50, Q95, Q119, Q141). A confiança previu bem o acerto, mas houve erros «confiantes» nas questões de passo seguinte.
- **Padrão principal de erro:** escolher um passo seguinte mais agressivo ou mais especializado do que a chave pretende (Q31, Q119, Q123, Q126, Q127, Q139, Q141). A chave tende a preferir a abordagem inicial mais simples e conservadora.
- **Diagnósticos:** em Q6 e Q95 escolhi o diagnóstico «de manual» sugerido por um detalhe isolado em vez do mais provável no conjunto do caso.
- **Ressalva:** a chave é provisória e questões impugnadas podem ser alteradas ou anuladas. Q14, Q19 e Q126 parecem as mais discutíveis.

## Licença

MIT — ver [LICENSE](LICENSE). A licença cobre as respostas e a análise deste repositório, não os PDFs da prova nem a chave provisória, que pertencem aos seus autores originais.
