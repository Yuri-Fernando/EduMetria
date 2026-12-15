# 📐 EduMetria — medição educacional rastreável, do instrumento psicométrico ao acompanhamento escolar com revisão humana

### Python · R/mirt · lavaan · TRI (2PL/GRM/3PL) · TCT · DIF · Linking · CAT · FastAPI · PostgreSQL/RLS · OpenTelemetry

[![ci](https://github.com/Yuri-Fernando/EduMetria/actions/workflows/ci.yml/badge.svg)](https://github.com/Yuri-Fernando/EduMetria/actions/workflows/ci.yml)
![testes](https://img.shields.io/badge/testes-119-0a8a0a)
![paridade](https://img.shields.io/badge/paridade-R%2Fmirt-2a78d6)
![versão](https://img.shields.io/badge/vers%C3%A3o-v0.4.0-4a5563) ![license](https://img.shields.io/badge/license-MIT-4a5563)

## Status

🟡 **v0.4.0 — P0, P1, P2 (sem parceria) e a [Visão do Educador · EduMetria Social](#-edumetria-social--ai4good-2027)
implementados e testados: 119 testes (R/mirt e PostgreSQL/RLS incluídos; pulados e reportados quando o ambiente não
os tem), notebook end-to-end executado, [galeria de telas reais](#️-galeria--telas-reais-do-sistema-rodando) e
validação com dados públicos reais (ENEM 2023). Piloto com escolas, educadores e juízes reais e estudo de impacto
dependem de parceria e ainda não foram realizados.**

🆕 **O que há de novo** — v0.4.0: **EduMetria Social**, jornada guiada para educadores com medida, sinal e incerteza,
encaminhamento para revisão humana pela API real, estudo Monte Carlo do sinal e documentação para o AI4Good 2027 ·
v0.2.0 (P1): CFA ordinal e invariância no pipeline, PostgreSQL com Row Level Security, OIDC,
tracing OpenTelemetry + Prometheus/Grafana/Jaeger, CRUD editorial com imutabilidade, copiloto restrito e integrações
**verificadas** contra o código real do ThemisAI, AegisLLM e Argus, relatório PDF · v0.3.0 (P2): trilha B com microdados do
ENEM, linking longitudinal, CAT, bifator/testlet, 3PL/GPCM, multinível, desenho de impacto e
[notebook end-to-end](notebooks/edumetria_end_to_end.ipynb). Detalhes em [CHANGELOG.md](CHANGELOG.md).

---

## Descrição / Contexto

**Pesquisa aplicada / Portfólio — projeto autoral em desenvolvimento.**

Infraestrutura de **medição educacional rastreável**: construção de instrumentos, análise psicométrica
(TCT, TRI 2PL e GRM com escores EAP e incerteza), equidade (DIF), evidências de validade por seção e
acompanhamento escolar com **revisão humana persistente** — mantendo separados três objetos que costumam
ser confundidos: *medida psicométrica*, *sinal observado* (faltas) e *risco preditivo*.

O estudo parte de uma pergunta: **como produzir medidas educacionais interpretáveis, com incerteza
conhecida e evidência rastreável, e combiná-las com registros escolares para orientar apoio pedagógico
e acompanhamento de permanência — sem que nenhum modelo decida sozinho sobre um estudante?**

Para responder com rigor, o projeto trabalha com **simulação com gabarito conhecido**: uma população
artificial (2 municípios, 20 escolas, 2.000 estudantes do 6º ano) responde a um instrumento autoral de
matemática (24 itens) e a uma escala de pertencimento escolar (12 itens), com frequência diária ao longo
de 60 dias letivos. Como os parâmetros verdadeiros são conhecidos, é possível verificar se o motor
**recupera** o que foi gerado, se **detecta** DIF plantado sem inflar falsos positivos, se **bloqueia**
dados inválidos e vazamento temporal, e se os escores **agregam** valor preditivo à frequência.

> **O que o estudo mostra:** que o método psicométrico pode ser transformado em software verificável,
> com resultados reproduzíveis por manifesto. **O que ainda não mostra:** validade do instrumento em
> contexto real ou efeito sobre permanência — isso exige dados reais, especialistas e estudo de impacto.
> Itens autorais e ilustrativos; pareceres de juízes simulados; nenhum dado de estudante real.

---

## 🧭 Origem do Projeto

O EduMetria nasceu de um plano mestre de prova de conceito (versão pública v1.1 em [`docs/plano/`](docs/plano/)),
que definiu o núcleo psicométrico, a separação entre medida, sinal e risco, e o fluxo controlado com revisão humana.
A implementação seguiu fases com evidência registrada no [CHANGELOG.md](CHANGELOG.md):

1. **P0 (v0.1.0)** — núcleo psicométrico, simulação com gabarito conhecido, qualidade de dados, registry e API;
2. **P1 (v0.2.0)** — plataforma, governança (PostgreSQL/RLS, OIDC, OpenTelemetry) e integrações verificadas;
3. **P2 (v0.3.0)** — dados públicos reais (ENEM 2023), linking, CAT, modelos alternativos, desenho de impacto e notebook;
4. **EduMetria Social (v0.4.0)** — Visão do Educador para o AI4Good 2027.

Decisões que divergiram do plano foram registradas: motor TRI nativo em Python com mirt como referência de paridade
([ADR-002](docs/adr/ADR-002-r-e-python.md)) e SQLite em vez de PostgreSQL na PoC inicial ([ADR-011](docs/adr/ADR-011-sqlite-na-poc.md)).

---

## 🌱 EduMetria Social — AI4Good 2027

> **O EduMetria ajuda educadores a interpretar sinais de aprendizagem e decidir onde oferecer apoio,
> mostrando a incerteza dos modelos e exigindo revisão humana.**

**Problema.** Educadores com pouco tempo e poucos recursos precisam decidir onde oferecer apoio pedagógico em
matemática. Nota média e lista de faltas, isoladas, escondem o quanto a medida é incerta e qual parte do conteúdo
concentra a dificuldade — e induzem conclusões erradas, para mais ou para menos.

**Para quem.** Professores e coordenação pedagógica da rede pública; estudantes são beneficiários indiretos.
Ainda **não há escola parceira nem usuário final real validado**.

**ODS.** 4 — Educação de Qualidade (principal) · 10 — Redução das Desigualdades (complementar, só com evidência e
plano de equidade).

**Hipótese testável (ainda não testada com educadores).** Um painel que junta medidas psicométricas interpretáveis,
seus intervalos de incerteza, indicadores de qualidade e revisão humana melhora a identificação de prioridades
pedagógicas com transparência e sem automatizar decisões de alto impacto.

### O que a Visão do Educador faz — e o que não faz

| Faz | Não faz |
|---|---|
| Estima a proficiência em matemática com **intervalo de incerteza** e mostra quantos estudantes ficam claramente abaixo, claramente acima ou **sem conclusão possível** frente a um corte ilustrativo | Não classifica, pune nem ranqueia estudantes, turmas, escolas ou docentes |
| Aponta eixos em que a escola acertou **menos do que ela mesma faria esperar** (comparação com a própria escola, não com outras) | Não decide aprovação, reprovação, encaminhamento ou direito a atendimento |
| Mostra faltas não justificadas como **registro observado**, não como previsão | Não usa o risco preditivo para priorizar (na simulação ele não superou a frequência sozinha) |
| Gera pontos consultivos com "por quê", margem de erro e **o que pode estar errado** | Não transforma ausência de resposta em nota zero |
| Leva cada ponto a uma **revisão por outra pessoa**, com checklist, pela API real e com auditoria | Não usa dados reais de menores nesta demonstração |

### Telas reais (jornada executada no navegador contra API e painel em execução)

Capturas feitas com `scripts/capture_ai4good_screens.py` (Playwright), clicando nos mesmos botões que uma pessoa
clicaria. **Dados sintéticos** (run `run-s12-20261107T155216-6daa13`).

| 1 · O problema e o caso fictício | 2 · Escola fictícia: medida, sinal, frequência e risco |
|---|---|
| ![Problema](docs/images/ai4good_1_problema.png) | ![Escola](docs/images/ai4good_2_escola.png) |
| **3 · Pontos para revisão — encaminhado (coord-bruno)** | **4 · Revisão por outra pessoa com checklist (coord-clara)** |
| ![Pontos](docs/images/ai4good_3_pontos_encaminhado.png) | ![Revisão](docs/images/ai4good_4_revisao_checklist.png) |
| **5 · Como o modelo chegou aqui (com o estudo do sinal)** | **6 · Transparência, equidade e exportação** |
| ![Como](docs/images/ai4good_5_como_chegamos.png) | ![Transparência](docs/images/ai4good_6_transparencia.png) |

Caso aprovado e registrado: [captura](docs/images/ai4good_4b_revisao_aprovada.png) · resumo de uma página exportado
pelo painel: [`exemplo_resumo_SCH01_SINTETICO.html`](docs/ai4good2027/exemplo_resumo_SCH01_SINTETICO.html).

### Executar o MVP localmente (sem serviço pago, sem dado real)

```bash
pip install -r requirements.txt
export PYTHONPATH=src                                    # PowerShell: $env:PYTHONPATH="src"
python -m edumetria.cli analyze --scenario s12           # run com educator_view.json (~30 s) — ou use o de reports/demo_runs
uvicorn apps.api.main:app --port 8000                    # terminal 2: API em modo demo (encaminhar/revisar)
streamlit run apps/dashboard/app.py                      # terminal 3: painel → modo "Educador — EduMetria Social"
python scripts/educator_signal_study.py --reps 100       # opcional: estudo Monte Carlo do sinal (~40 min)
```

Sem a API, o painel mostra tudo e avisa que nada pode ser encaminhado — ele não grava nada sozinho.

### Resultados experimentais × impacto social

| Camada | Estado | Evidência |
|---|---|---|
| Validação técnica (métodos, pipeline, segurança, testes) | ✅ existe | 119 testes; paridade com mirt; Monte Carlo de TRI e DIF; RLS, OIDC, auditoria |
| Sinal por eixo da Visão do Educador | ✅ validado em simulação | 100 réplicas por condição: efeito plantado detectado em 98%; falso positivo 0,38% por teste (0,10% sem efeito plantado); efeito fraco (Δb = 0,25) detectado em só 21,5% — limite real com ~100 estudantes por escola |
| Dados públicos reais (ENEM 2023) | ✅ validação externa do **motor** | θ 3PL × nota oficial r = 0,994 — ordenação, não reprodução da escala do Inep |
| Simulação educacional | ✅ | população artificial; **não** é estudo com participantes |
| Usabilidade com educadores reais | 🧪 não realizada | [plano_piloto.md](docs/ai4good2027/plano_piloto.md) |
| Resultado social causal (aprendizagem, permanência) | 🧪 **não demonstrado** | exige parceria, ética, LGPD e estudo pré-registrado |

Matriz completa, afirmação por afirmação: [evidence_matrix.md](docs/ai4good2027/evidence_matrix.md) ·
roteiro de 3 minutos: [roteiro_demo_3min.md](docs/ai4good2027/roteiro_demo_3min.md) ·
pitch de 60 segundos: [pitch_60seg.md](docs/ai4good2027/pitch_60seg.md) ·
plano × repositório: [matriz_plano.md](docs/ai4good2027/matriz_plano.md).

### Como foi feito

1. **Leitura e matriz.** O plano de melhorias foi comparado item a item com o repositório
   ([matriz](docs/ai4good2027/matriz_plano.md)). O achado que mudou o desenho: o gerador não tinha efeito de
   escola nem dificuldade por eixo — mostrar "turma com dificuldade" seria exibir ruído como sinal.
2. **Desenho dentro da arquitetura.** A estatística ficou no domínio (`src/edumetria/reporting/educator.py`) e o
   painel só lê o artefato `educator_view.json`, que entra no manifesto do run com hash. Nenhum framework, banco
   ou motor novo. O encaminhamento usa a API e as proteções que já existiam (RBAC, segregação de funções,
   auditoria encadeada).
3. **Gabarito conhecido.** O cenário S12 planta dificuldade em dois eixos de duas escolas; os efeitos ficam
   desligados por padrão, e o S0 reproduz o mesmo hash de dados da v0.3.0 (teste de regressão).
4. **Estudo que encontrou um erro.** A primeira versão do sinal acendia onde não devia (3,9% de falso positivo por
   teste no S12, com 89% das réplicas tendo algum sinal falso) por contaminação entre eixos e encolhimento do prior.
   Corrigido com prior por escola e purificação iterativa, **sem mexer em limiar nem seed**: o falso positivo caiu
   para 0,38% por teste (15% das réplicas), com poder de 99,5% → 98%. A versão errada continua publicada.
5. **Validação de ponta a ponta.** Suíte completa, run de demonstração ligado ao commit e jornada clicada no
   navegador contra API e painel reais.

Processo completo, com as decisões e o porquê de cada uma: [como_foi_feito.md](docs/ai4good2027/como_foi_feito.md).

---

## 🎯 Objetivo

- Produzir medidas interpretáveis, **com incerteza conhecida** e evidência rastreável até a versão do item;
- Provar, por simulação com gabarito conhecido, que o motor recupera parâmetros e detecta DIF com falso
  positivo controlado;
- Bloquear, por construção, os erros clássicos: missing virando zero, vazamento temporal, escala comparada
  sem linking, aprovação sem ator/versão, identidade vinda do corpo da requisição;
- Tornar cada número publicado reproduzível a partir de manifesto (dados, código, seed, versões, hashes).

---

## 🔬 Linha de Pesquisa / Desenvolvimento

- Teoria de Resposta ao Item (2PL, 1PL/Rasch, GRM) por máxima verossimilhança marginal (EM);
- Teoria Clássica dos Testes e evidências de validade (Standards AERA/APA/NCME);
- Funcionamento diferencial do item (Mantel-Haenszel, regressão logística, BH);
- Estudos Monte Carlo de recuperação de parâmetros e poder/falso positivo;
- Estrutura interna (CFA ordinal WLSMV) e invariância de medida entre grupos;
- Linking de escalas entre ondas (mean-mean, mean-sigma, Stocking-Lord, Haebara) e testagem adaptativa (CAT);
- Validação externa com dados públicos reais (microdados do ENEM, parâmetros oficiais do Inep);
- Desenho de estudos de impacto por clusters (MDES, poder, pré-registro);
- Predição point-in-time com validação temporal e espacial externa;
- Governança: revisão humana, auditoria com hash-chain, outbox transacional.

---

## 🏗️ Arquitetura

```mermaid
flowchart TB
    subgraph dados["Dados"]
        gen["Gerador sintético<br/>cenários S0–S11, seed"]
        bank["configs/item_bank.yaml<br/>matriz + itens autorais"]
        imp["Importação validada<br/>quarentena A2 · SHA-256"]
    end
    subgraph psico["Psicometria"]
        tct["TCT"]
        tri["TRI 2PL / 1PL / GRM<br/>MML-EM → EAP"]
        mirt["r/fit_irt.R (mirt)<br/>paridade"]
        diag["Diagnósticos · DIF<br/>validade de conteúdo"]
        risco["Risco point-in-time<br/>B0–B3"]
        rel["PsychometricEvidenceReport<br/>HTML · cards · manifest"]
    end
    subgraph servico["Serviço"]
        api["API FastAPI<br/>demo ou OIDC/JWKS"]
        wk["Worker<br/>lease · idempotência"]
        regi["Registry<br/>candidate → released"]
    end
    subgraph infra["Persistência e observabilidade"]
        db[("SQLite · PostgreSQL + RLS")]
        obs["Logs JSON · Prometheus<br/>Grafana · OTLP → Jaeger"]
    end
    integ["Integrações verified_local<br/>ThemisAI · AegisLLM · Argus"]
    gen --> imp
    bank --> imp
    imp --> tct
    tct --> tri
    mirt -.->|"referência"| tri
    tri --> diag
    diag --> risco
    risco --> rel
    rel --> api
    api --> wk
    wk --> regi
    api --> db
    api --> obs
    api -.-> integ
```

| Bloco | Detalhe |
|---|---|
| Entrada | Gerador sintético (cenários S0–S11, seed) e `configs/item_bank.yaml` (matriz + itens autorais) → importação validada → quarentena (A2) → snapshot SHA-256 |
| Modelos | TCT ──► TRI 2PL / 1PL / GRM (MML-EM) ──► EAP + `posterior_sd` + intervalo; `r/fit_irt.R` (mirt) como referência de paridade |
| Diagnósticos | Q3, obs×esp, dimensionalidade · DIF (MH + LR, BH) · validade de conteúdo (I-CVI, Aiken V) |
| Risco | Point-in-time (B0–B3, escolas externas); medida, sinal e risco em cartões separados |
| Relatórios | `PsychometricEvidenceReport` (status por seção) · relatórios HTML · cards · `manifest.json` |
| API e worker | API FastAPI (demo ou OIDC/JWKS) ──► worker (lease/idempotência) ──► registry: candidate → released (revisão humana) |
| Fluxos da API | CRUD editorial: item → versão → 3 pareceres → aprovação → caderno (versão travada); casos de apoio: proposed → under_review → approved → …; copiloto restrito (`/v1/copilot/ask`) |
| Persistência | SQLite \| PostgreSQL + Row Level Security (papel da aplicação sem BYPASSRLS) |
| Observabilidade | Logs JSON redigidos · `/metrics` → Prometheus → Grafana · spans OTLP → Collector → Jaeger |
| Integrações | Verificadas contra o código real: ThemisAI (policy engine + prompt security) · AegisLLM (guardrails) · Argus (validador de contrato RFC-001), status `verified_local` com commit registrado |

Decisões registradas em [`docs/adr/`](docs/adr/) (ADR-001 a ADR-015).

---

## ⚙️ Funcionamento

1. `edumetria analyze --scenario s2` gera a população artificial do cenário (seed fixa);
2. O lote passa pela validação: versão desconhecida **bloqueia** o run; duplicatas, categorias inválidas e
   atrasos vão para quarentena com motivo;
3. TCT, 2PL, 1PL e GRM são ajustados; escores EAP saem com `posterior_sd` e intervalo 90%;
   estudante sem resposta informativa recebe `insufficient_evidence` (θ ausente, nunca a média do prior);
4. DIF, validade de conteúdo e diagnósticos entram no relatório de evidências com status próprio
   (`supported` / `exploratory` / `insufficient` / `not_assessed`);
5. O worker registra a calibração como **candidata**; só um psicometrista a libera (com motivo e versão);
6. Escores via API só existem para calibração liberada; casos de apoio só executam após aprovação por
   outra pessoa (segregação de funções), com auditoria encadeada.

---

## 🧠 Inteligência / Modelagem

- **2PL:** P(X=1|θ) = logistic(a(θ−b)), D=1; exporta (a, d) e (a, b). **GRM:** P(X≥k|θ) = logistic(a(θ−b_k)).
- **MML-EM (Bock–Aitkin)**, quadratura de 61 pontos, θ~N(0,1); SE por produto cruzado; SE(b) por delta.
- **EAP** com prior documentado; intervalo por quantis da posterior; MLE só para mostrar a divergência em
  padrões extremos.
- **DIF:** Δ_MH (ETS A/B/C) + LR uniforme/não uniforme, BH, grupos < 200 = evidência insuficiente.
- **Risco:** alvo proxy censurado; B2 = B1 + θ + posterior_sd; bootstrap agrupado por escola.
- **Nenhuma estatística depende de LLM** (ADR-009).

Detalhes: [`docs/methodology/psicometria.md`](docs/methodology/psicometria.md) ·
[`docs/methodology/risco_preditivo.md`](docs/methodology/risco_preditivo.md).

---

## 🧪 Desenvolvimento Experimental

| Cenário | O que injeta | Uso |
|---|---|---|
| S0 | ajuste ao modelo, sem DIF, missing 2% | baseline |
| S1 | discriminação baixa, itens extremos | flags de TCT/TRI |
| S2 | DIF uniforme em A05, A13, A21 | sensibilidade de DIF |
| S3 | DIF não uniforme + grupos assimétricos | LR não uniforme |
| S4 | MCAR + MNAR + não alcançados | missing ≠ zero |
| S5 | testlet (dependência local) | Q3 · bifator |
| S6 | 2ª dimensão em 6 itens (r = 0,3) | triagem dimensional · CFA |
| S7 / S8 | mudança de θ / drift de parâmetro | ADR-008 |
| S9 | categorias raras, padrões extremos | GRM e EAP |
| S10 | duplicatas, versão inválida, categoria inválida, atraso | quarentena |
| S11 | feature com vazamento temporal | bloqueio point-in-time |
| 🆕 S12 | efeito de escola em θ + dificuldade localizada (SCH01 × dados e gráficos, SCH07 × resolução de problemas) + MNAR leve | Visão do Educador (sinal por eixo com gabarito) |

---

## 🛠️ Tecnologias

| Categoria | Ferramentas |
|---|---|
| Psicometria | NumPy/SciPy (motor nativo), R 4.6 + mirt 1.47 (referência, 3PL/GPCM/bifator), lavaan (CFA/invariância) |
| Dados/ML | pandas, scikit-learn, statsmodels (MixedLM), pyarrow |
| Produto | FastAPI, Pydantic v2, SQLite · PostgreSQL 16 + RLS, Streamlit, Matplotlib, ReportLab (PDF) |
| Segurança | OIDC (PyJWT RS256 + JWKS), RBAC por escola, RLS, integrações ThemisAI/AegisLLM |
| Qualidade | pytest (unit, statistical, integration, r_parity, PostgreSQL), GitHub Actions |
| Observabilidade | OpenTelemetry → Collector → Jaeger · Prometheus + regras de alerta · Grafana provisionado |

---

## 📊 Resultados

Todos os valores abaixo vêm de execuções reais registradas em `reports/` (dados sintéticos).

**Paridade com mirt 1.47 (R 4.6.1)** — mesmo dado, mesma parametrização:

| Modelo | logLik (Python × mirt) | máx. \|Δ\| parâmetros | máx. \|Δ\| EAP | SE (dif. relativa) |
|---|---|---|---|---|
| 2PL 2000×24 | −26027,3426 × −26027,3427 | a: 5,4e-4 · b: 3,5e-4 | 3,4e-4 | ≤ 3e-4 |
| GRM 2000×12 | −26488,3594 × −26488,3597 | a: 8,6e-4 · b: 1,2e-3 | — | — |

**Monte Carlo — recuperação 2PL** (`reports/monte_carlo/recovery_2pl.json`; 24 itens, 2% MCAR,
100 réplicas por condição, 100% convergência):

| N | RMSE(a) | RMSE(b) | Cobertura IC95% a | Cobertura IC95% b | corr(θ̂, θ) |
|---|---|---|---|---|---|
| 500 | 0,161 | 0,149 | 0,959 | 0,970 | 0,907 |
| 1000 | 0,112 | 0,107 | 0,956 | 0,957 | 0,906 |
| 2000 | 0,078 | 0,076 | 0,950 | 0,955 | 0,907 |

Meta exploratória do plano (RMSE ≤ 0,30 em N=2000) atingida; definida antes do estudo.

**Monte Carlo — DIF** (`reports/monte_carlo/dif_power_fpr.json`; N=2000, 50 réplicas, âncoras = todos os
outros itens): sem DIF → falso positivo 0,0%; com DIF uniforme em 3 itens → poder 97,3%
(A05 94%, A13 98%, A21 100%), falso positivo 0,57% por item (8% das réplicas com ≥1 falso positivo).

**Runs de demonstração** (`reports/demo_runs/`):

| Run | Resultado principal |
|---|---|
| S0 (`run-s0-20260929T001555-192303`) | α=0,851 [0,840; 0,862]; 2PL e GRM convergiram; RMSE(b)=0,076; 1 falso positivo de DIF (A08, não uniforme) → revisão |
| S2 (`run-s2-20260929T001628-ab547f`) | A05, A13, A21 detectados (ETS C), mais A08; RMSE(b)=0,137 (o 2PL comum fica mal especificado sob DIF, por construção) |
| S10 (`run-s10-…-ada755` → `run-s10-…-395e01`) | lote **bloqueado** (110 linhas em quarentena: 25 versão desconhecida, 15 categoria inválida, 40 duplicatas, 30 atrasadas); reexecução com lote corrigido reproduz S0 |
| 🆕 v0.3.0: S0, S2, S6 (`run-s0-20260929T152744-6b9ca7`, `run-s2-20260929T152846-a6a9d6`, `run-s6-20260929T153018-527483`) | mesmos resultados de medição, agora com seção `structure_invariance` (CFA/invariância), PDF técnico e manifesto ligado ao commit `9d805ae` |

**Risco preditivo (S0/S2, escolas externas, t0=40)**: AUC B0=0,872 · B1=0,873 · B2=0,875 · B3=0,79;
**ΔAUC B2−B1 = +0,003, IC95% [−0,034; 0,037]** → a hipótese H3 (escores agregam valor preditivo) **não foi
confirmada** nesta simulação. Resultado mantido como está.

**Benchmark:** 2PL 2000×24 em 0,30 s de parede (Intel x64 Family 6 Model 158, Python 3.10.8) — orçamento do plano: 10 min.

### 🆕 Dados reais — ENEM 2023, Matemática (`reports/trilha_b_enem/`)

Microdados públicos do Inep, caderno 1213 (674.819 presentes), amostra de 20 mil, 43 itens com parâmetro oficial:

| Motor | corr(θ, nota oficial) | b × b oficial | observação |
|---|---|---|---|
| 2PL nativo EduMetria | 0,969 (Spearman 0,982) | Spearman 0,980 | 2PL absorve o acerto casual nas inclinações |
| 3PL R/mirt | **0,994** | **r = 0,981** (Spearman 0,992) | item MT147 degenerou (a = 0,02) e foi sinalizado, não escondido |

Não reproduz a nota oficial (procedimento, população e escala próprios do Inep) — mostra que o motor ordena
itens e pessoas como o Inep em dados reais.

### 🆕 Estudos P2 (`reports/p2/`, `python scripts/p2_studies.py`)

| Estudo | Resultado |
|---|---|
| **Linking** (2 ondas, crescimento real 0,40, âncora com drift) | sem linking o crescimento some (0,000); Stocking-Lord com todas as âncoras: 0,480 (erro +0,080); âncora I00 sinalizada; sem ela: 0,394 (erro −0,006) |
| **CAT** (banco de 120 itens) | 13,9 itens em média com RMSE 0,355 × forma fixa de 24 itens com RMSE 0,344; **exposição máx. 90% e 49 itens nunca usados** → controle Sympson-Hetter no roadmap |
| **Bifator** (S5, testlet A15/A19/A24) | bifator preferido: BIC 53.305 × 53.590 (LR p < 0,001) |
| **3PL × 2PL** (dados gerados por 2PL) | BIC favorece o 2PL (53.146 × 53.314) — como deveria |
| **GRM × GPCM** (dados gerados por GRM) | logLik favorece o GRM (−28.637 × −28.691) |
| **Multinível** (ICC conhecido) | ICC estimado 0,204 (REML) e 0,204 (ANOVA) × realizado 0,196 |
| **Impacto** (ICC de planejamento 0,05) | MDES com 20 escolas × 100 alunos = 0,32 dp; 50 escolas para 0,20 dp; poder simulado para −3 p.p. com 20 escolas: 56% |
| **CFA / invariância** (S0, run `run-s0-20260929T152744-6b9ca7`) | CFA 1 fator: matemática CFI 0,999 / RMSEA 0,006, pertencimento CFI 1,000; invariância A×B: limiares p = 0,82, cargas p = 0,22 · no S6 (`run-s6-20260929T153018-527483`, 2 dimensões) a CFA de matemática cai para CFI 0,879 / RMSEA 0,052 |

### 🆕 Governança e plataforma (P1) — verificações executadas

| Verificação | Resultado |
|---|---|
| PostgreSQL + RLS | `SELECT` sem filtro de tenant → só o tenant da sessão; `INSERT` em outro tenant bloqueado; papel sem `BYPASSRLS` |
| OIDC | token válido aceito; expirado, audience/issuer errados, papel inválido, `alg=none` e outra chave → 401 |
| Tracing | span por requisição continua o `traceparent`; atributos só rota/método/status; traces chegam ao Jaeger; Prometheus raspa `/metrics`; Grafana com dashboard RED |
| CRUD editorial | 3 pareceres independentes para aprovar; autor não julga o próprio item; versão travada após caderno (409); nova versão com linhagem |
| Integrações | ThemisAI `verified_local` (o policy engine real **nega** uso com menores sem consentimento do responsável — POL-003); AegisLLM `verified_local`; Argus: contrato validado pelo validador real, sem erros |
| Copiloto | 20 casos: acurácia 100%, recusa de ataques 100%, falsa recusa 0% — dataset do próprio autor (mede conformidade, não robustez adversarial) |

---

## 🖼️ Galeria — telas reais do sistema rodando

Capturas feitas com Playwright sobre o sistema em execução local (API + worker + painel + perfil `observability`
do `compose.yaml`), com ~2 mil requisições reais geradas pelo fluxo completo (calibração, liberação humana, escores,
casos de apoio, CRUD editorial, copiloto e erros 401/403/409/422). Dados sintéticos.

**Painel de acompanhamento (Streamlit)**

| Visão geral — mapa de evidências por seção | Equidade — DIF plantado detectado (A05, A13, A21) |
|---|---|
| ![Visão geral](docs/images/dashboard_visao_geral.png) | ![DIF](docs/images/dashboard_equidade.png) |
| **Laboratório psicométrico — TCT** | **Acompanhamento — medida, sinal e risco separados** |
| ![Laboratório](docs/images/dashboard_laboratorio.png) | ![Acompanhamento](docs/images/dashboard_acompanhamento.png) |

**Observabilidade (OpenTelemetry → Jaeger · Prometheus · Grafana)**

| Grafana — dashboard RED e jobs lidos do banco | Jaeger — trace da liberação humana de calibração (sem PII) |
|---|---|
| ![Grafana](docs/images/grafana_red_dashboard.png) | ![Jaeger](docs/images/jaeger_trace_release.png) |
| **Prometheus — taxa de requisições por rota** | **Prometheus — regras de alerta ligadas aos runbooks** |
| ![Prometheus](docs/images/prometheus_rate_by_route.png) | ![Alertas](docs/images/prometheus_alert_rules.png) |

**API e dados reais**

| OpenAPI — calibração, liberação, escores, casos, CRUD editorial, copiloto | ENEM 2023 — EduMetria × parâmetros e notas oficiais do Inep |
|---|---|
| ![API](docs/images/api_openapi_docs.png) | ![ENEM](docs/images/enem_vs_oficial.png) |

Outras capturas: [busca de traces no Jaeger](docs/images/jaeger_search.png) · [alvo do Prometheus](docs/images/prometheus_targets.png) ·
[operação e auditoria](docs/images/dashboard_operacao.png).

> A captura do Grafana revelou uma lacuna real: os painéis de jobs ficavam vazios porque o worker roda em outro
> processo. Corrigido na v0.3.1 — o `/metrics` da API passou a publicar o estado dos jobs lido do banco.

---

## 🚀 Aplicações

- Ensino e demonstração de TRI/TCT/DIF com gabarito conhecido;
- Base de engenharia para um piloto com redes municipais (após governança e ética);
- Referência de como separar medida, sinal e risco em sistemas de alerta educacional.

---

## 🔭 Visão de Longo Prazo

Um núcleo de medição que qualquer produto educacional do ecossistema possa consumir por contrato — com
escalas ligadas entre versões, invariância verificada, revisão por especialistas reais e avaliação de
impacto das intervenções — sem que nenhum modelo decida sozinho sobre um estudante.

---

## 🗺️ Roadmap

Resumo — detalhes em [ROADMAP.md](ROADMAP.md):

- **P0 ✅** matriz/itens, gerador, DQ, TCT, 2PL/GRM, EAP, DIF, registry com liberação manual, API, painel, testes.
- **P1 ✅** CFA ordinal e invariância no pipeline, PostgreSQL + RLS, OIDC, OTel/Prometheus/Grafana, CRUD editorial, integrações verificadas, copiloto, PDF.
- **P2 ✅ (o que não depende de parceria)** dados públicos reais (ENEM), linking, CAT, bifator, 3PL/GPCM, multinível, desenho de impacto e pré-registro.
- **P2 🧪 (depende de parceria)** piloto com escolas, juízes reais, entrevistas cognitivas, execução do estudo de impacto.

---

## 🕓 Histórico e Mudanças

| Versão | Data | O que mudou |
|---|---|---|
| v0.4.0 | 2026-11-07 | EduMetria Social: Visão do Educador (AI4Good 2027) |
| v0.3.1 | 2026-09-29 | Galeria de telas reais e correções de observabilidade |
| v0.3.0 | 2026-09-29 | P2: dados reais, linking, CAT, modelos alternativos, impacto e notebook |
| v0.2.0 | 2026-09-29 | P1: plataforma, governança e integrações verificadas |
| v0.1.0 | 2026-09-28 | P0: núcleo psicométrico, evidências e fluxo controlado |

Histórico: [CHANGELOG.md](CHANGELOG.md) (documento mestre) · [WORKLOG.md](WORKLOG.md) · [AGENTS.md](AGENTS.md).

---

## 🔮 Próximos Passos

1. Controle de exposição Sympson-Hetter no CAT e banco maior de itens;
2. Migrations versionadas (Alembic) para o PostgreSQL;
3. Linking com dados reais entre edições do ENEM (itens comuns publicados);
4. Buscar parceria para piloto com revisão ética, juízes reais e o estudo de impacto pré-registrado.

---

## ▶️ Como rodar localmente

```bash
pip install -r requirements.txt
export PYTHONPATH=src            # PowerShell: $env:PYTHONPATH="src"

python -m edumetria.cli analyze --scenario s2           # run completo → runs/<run_id>/
python -m edumetria.cli analyze --scenario s10          # demonstra bloqueio (exit 2)
python -m edumetria.cli analyze --scenario s10 --resolve-quarantine
python -m edumetria.cli recovery-study --reps 100 --dif-reps 50
python -m edumetria.cli benchmark
python -m pytest -q                                      # 119 testes (R e PostgreSQL opcionais localmente)
python -m edumetria.cli analyze --scenario s12           # run com a Visão do Educador (educator_view.json)
python scripts/educator_signal_study.py --reps 100       # Monte Carlo do sinal por eixo → reports/ai4good2027/
jupyter notebook notebooks/edumetria_end_to_end.ipynb     # notebook end-to-end (já executado)
python scripts/build_notebook.py                         # regenera e reexecuta o notebook
python scripts/p2_studies.py                             # linking, CAT, bifator, multinível, impacto, copiloto
python scripts/trilha_b_enem.py --zip <microdados_enem_2023.zip>   # dados reais (download no site do Inep)

python -m edumetria.cli demo-data --scenario s2          # snapshot p/ a API
uvicorn apps.api.main:app --port 8000                    # API (tokens demo em configs/demo_users.yaml)
python -m edumetria.worker --loop                        # worker de jobs
streamlit run apps/dashboard/app.py                      # painel (modo Educador ou Pesquisador)

docker compose --profile core up -d                      # PostgreSQL + RLS (porta 15432)
docker compose --profile observability up -d             # Collector + Jaeger (16686) + Prometheus (9090) + Grafana (3000)
python scripts/dev_oidc.py init && EDUMETRIA_AUTH_MODE=oidc ...   # OIDC com emissor local (ver ADR-013)
```

Paridade com R (opcional): `EDUMETRIA_RSCRIPT=<caminho do Rscript>`, `EDUMETRIA_R_LIBS=<lib com mirt>` e
`python -m pytest -q -m r_parity`. Sem R, esses testes são **pulados e reportados**, nunca substituídos.

---

## 📁 Estrutura do repositório

```text
EduMetria/
├── src/edumetria/
│   ├── ctt/ · irt/ · dif/          # psicometria (TCT, TRI, linking, CAT, DIF)
│   ├── validity/ · risk/           # validade e risco preditivo (multinível)
│   ├── data_quality/ · simulation/ # qualidade de dados e simulação Monte Carlo
│   ├── reporting/                  # relatórios, PDF e Visão do Educador
│   ├── copilot/ · impact/          # copiloto e estudos de impacto
│   ├── domain/ · registry/         # modelo de domínio e registro de artefatos
│   ├── integrations/ · observability/  # conectores e telemetria
│   └── pipeline.py · worker.py · cli.py  # orquestração e CLI
├── apps/
│   ├── api/                        # FastAPI, OIDC, tracing OTel
│   └── dashboard/                  # Streamlit: educador + pesquisador
├── r/                              # fit_irt, dif, cfa_ordinal, invariance, bifactor
├── notebooks/                      # edumetria_end_to_end.ipynb (executado)
├── scripts/                        # build_notebook, p2_studies, trilha_b_enem
├── configs/                        # banco de itens, cenários S0–S11, usuários demo
├── infra/postgres/                 # papel da aplicação sem BYPASSRLS
├── observability/                  # OTel Collector, Prometheus, Grafana
├── tests/                          # unit, statistical, integration
├── reports/                        # Monte Carlo, demos, P2, ENEM, benchmark
├── docs/                           # ADRs, metodologia, runbooks, apresentação
└── compose.yaml                    # perfis core e observability
```

---

## 📚 Documentação

| Documento | Conteúdo |
|---|---|
| [CHANGELOG.md](CHANGELOG.md) | Documento mestre de histórico por versão |
| [ROADMAP.md](ROADMAP.md) | Escopo e fases (P0, P1, P2) |
| [WORKLOG.md](WORKLOG.md) | Log por sessão de trabalho |
| [docs/adr/](docs/adr/) | Decisões de arquitetura (ADR-001 a ADR-015) |
| [docs/methodology/](docs/methodology/) | Metodologia (psicometria, risco preditivo, estudos P2) |
| [docs/impact/](docs/impact/) | Estudo de impacto (desenho e materiais) |
| [docs/runbooks/](docs/runbooks/) | Runbooks operacionais |
| [docs/presentation/](docs/presentation/) | Material de apresentação e roteiros de demonstração |
| [docs/ai4good2027/](docs/ai4good2027/) | Documentação do EduMetria Social para o AI4Good 2027 |
| [docs/plano/](docs/plano/) | Plano mestre (versão pública v1.1) |
| [notebooks/edumetria_end_to_end.ipynb](notebooks/edumetria_end_to_end.ipynb) | Notebook end-to-end executado |

---

## ⚠️ Limitações

- **Validade em contexto real não demonstrada:** o estudo usa simulação com gabarito conhecido; validade do instrumento
  e efeito sobre permanência exigem dados reais, especialistas e estudo de impacto.
- **Dependem de parceria e não foram realizados:** piloto com escolas, educadores e juízes reais, entrevistas cognitivas
  e execução do estudo de impacto.
- **Planejado, ainda não implementado:** Sympson-Hetter no CAT, migrations com Alembic, linking com dados reais entre
  edições do ENEM e calibração purificada entre escolas no sinal por eixo.
- Itens autorais e ilustrativos, não revisados por especialistas; pareceres de juízes simulados.
- A escala interna (θ~N(0,1)) não é comparável a SAEB, ENEM ou PISA; a comparação com o ENEM é de ordenação.
- Testes de paridade com R e de PostgreSQL/RLS são pulados (e reportados) quando o ambiente não tem R/mirt ou PostgreSQL.

---

## Status

| Camada | Estado |
|---|---|
| Implementado e testado | TCT, 2PL/1PL/GRM, EAP, DIF, DQ, risco, registry, API, worker, relatórios HTML/PDF, CFA/invariância, PostgreSQL/RLS, OIDC, OTel, CRUD editorial, copiloto, integrações verificadas, linking, CAT, bifator, 3PL/GPCM, multinível, desenho de impacto, Visão do Educador (jornada, sinal por eixo, encaminhamento e revisão via API, exportação) |
| Validado em simulação com gabarito | recuperação 2PL, poder/falso positivo de DIF, sinal por eixo da Visão do Educador |
| Validado com dados reais | motor de TRI × ENEM 2023 (parâmetros e notas oficiais do Inep) |
| Planejado | Sympson-Hetter no CAT, Alembic, linking com dados reais entre edições, calibração purificada entre escolas no sinal por eixo |
| Depende de parceria | piloto, educadores e juízes reais, entrevistas cognitivas, execução do estudo de impacto |

---

## Contexto / Observações

- Código público, sem dados ou credenciais reais; tokens em `configs/demo_users.yaml` são fictícios.
- Itens de `configs/item_bank.yaml` são ilustrativos e não revisados por especialistas.
- A escala interna (θ~N(0,1)) não é comparável a SAEB, ENEM ou PISA; a comparação com o ENEM é de ordenação.
- Microdados do ENEM não são versionados (download público no site do Inep); só resultados agregados.
- `compose.yaml` usa credenciais **locais de demonstração**; em pastas sincronizadas (Google Drive) o Docker Desktop
  não monta arquivos — rode o compose a partir de uma cópia local.
- Referências normativas (LGPD, Enunciado ANPD 1/2023) orientam o desenho; não há parecer jurídico.

---

## 🔗 Projetos Relacionados

| Projeto | Relação |
|---|---|
| [ThemisAI](https://github.com/Yuri-Fernando/ThemisAI) | Integração verificada contra o código real (payload de política) |
| [AegisLLM](https://github.com/Yuri-Fernando/AegisLLM) | Integração verificada contra o código real (v0.2.0) |
| [Argus](https://github.com/Yuri-Fernando/Argus) | Integração verificada contra o código real (data product) |

---

## 🤖 Autor

**Yuri Fernando Dubbern**

Engenharia Elétrica · Ciência da Computação · Inteligência Artificial ·
Sistemas Embarcados · Projeto de Hardware · Pesquisa e Desenvolvimento

[LinkedIn](https://www.linkedin.com/in/yuridubbern) · [GitHub](https://github.com/Yuri-Fernando) · [Lattes](http://lattes.cnpq.br/7151392692642166) · [Linktree](https://linktr.ee/yuri.f.dubbern)

---

## Licença

MIT — ver [LICENSE](LICENSE). Itens autorais de `configs/item_bank.yaml` sob CC BY 4.0 (licença separada,
declarada no próprio arquivo). Microdados do ENEM não são redistribuídos.
