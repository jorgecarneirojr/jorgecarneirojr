<div align="center">

# Jorge Luis Carneiro Junior

**Engenheiro de Software** · Backend Python · Dados & Busca · IA aplicada

Fundador da [Parquet Sistemas](https://parquetsistemas.com.br) · Lorena/SP · remoto ou híbrido

[![LinkedIn](https://img.shields.io/badge/LinkedIn-carneirojunior-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/carneirojunior)
[![Site](https://img.shields.io/badge/Site-parquetsistemas.com.br-0B5FA5)](https://parquetsistemas.com.br)
[![Falou AI](https://img.shields.io/badge/Produto-Falou%20AI-128C7E)](https://falouai.com.br)
[![E-mail](https://img.shields.io/badge/E--mail-jorge%40carneirojunior.com.br-444)](mailto:jorge@carneirojunior.com.br)

</div>

---

## Sobre

Construo e opero sistemas **em produção**, do desenho da arquitetura à operação. Combino engenharia (Python, dados, IA) com domínio **jurídico-tributário** para transformar regra de negócio complexa em software que resolve problema real.

- **Backend & APIs** — Python (FastAPI, Flask, Celery), PostgreSQL/MySQL, filas, webhooks e integrações.
- **Dados & Busca** — Elasticsearch 8 (Percolator, fuzzy, facetas), Apache Solr, Parquet/DuckDB, ETL em escala e **CDC (Debezium + Kafka)** para sincronização de dados.
- **IA aplicada** — LLMs em produto (tool calling, structured output), OCR, Whisper e RAG.
- **Infra & Operação** — Docker, Linux, Nginx, Cloudflare, AWS/Oracle Cloud e observabilidade com ELK.
- **Arquitetura de microsserviços** — APIs pequenas e especializadas (CNPJ, consulta processual, transcrição, busca, logs), com deploy independente em Docker e comunicação HTTP/JSON.
- **Integrações & Google Cloud** — Google Cloud (Vertex AI/Gemini) e Google Workspace (Sheets, Drive, Calendar, Gmail, Meet), com automações e CRM em planilhas.
- **Dashboards & monitoramento** — painéis gerenciais e de infraestrutura com KPIs (filas, latência, cobertura, erros), em Next.js/React + FastAPI, com dados de PostgreSQL/Elasticsearch (ELK) e atualização em tempo real.

## Em produção hoje

- **[Falou AI](https://falouai.com.br)** — SaaS multi-tenant de atendimento no WhatsApp com IA: onboarding que monta o fluxo, funis com roteamento inteligente, agenda, integrações e cobrança recorrente. Stack: FastAPI, PostgreSQL, Redis e Next.js.
- **Automações Google Workspace** — CRM em Google Sheets, relatórios no Drive, integrações com Calendar/Gmail/Meet e IA via Vertex AI/Gemini.
- **Dashboards de monitoramento** — KPIs gerenciais e de infraestrutura (filas, latência do pipeline, cobertura, erros) em Next.js + FastAPI, com atualização em tempo real (WebSocket) e dados do ELK.
- **Motor de busca e clipping de mídia** — ingestão de MySQL (~300 GB) para Elasticsearch com **CDC (Debezium + Kafka)** — latência ~0,5 s e lag 0 —, extração de impressos com OCR + LLM e clipping de TV com Whisper + LLM; fila PostgreSQL com claim atômico, gateway com pool de chaves e rate governor.
- **Malha de microsserviços próprios** — APIs de consulta de **CNPJ**, **consulta processual**, **transcrição (Whisper)**, busca e logs, consumidas por produtos internos; cada uma com deploy independente (Docker) e contrato HTTP/JSON.
- **API unificada de consulta processual** — roteamento por CNJ com fallback entre e-SAJ/TJSP (certificado A1), PJe (mTLS + TOTP), e-Proc, DataJud e Comunica/DJEN.
- **Parquet Signer** — assinatura eletrônica com OTP via WhatsApp, hash SHA-256, trilha de auditoria e evidências em PDF.

## Números

| Case | Resultado |
|---|---|
| **API de clipping** (FastAPI + Elasticsearch) | p50 de **959 ms → 69 ms** (~14×) com paridade exata (12.217 notícias) |
| **Sincronização MySQL → Elasticsearch** (CDC) | **Debezium + Kafka**: latência de ~0,5 s e lag 0, sem MySQL no caminho de leitura |
| **Extração de impressos** (Gemini + OCR + fila) | **184× mais rápido** e zero contaminação de texto em 144/144 matérias |
| **CNPJ Fácil** (Parquet/DuckDB + Elasticsearch) | **72,8 milhões** de CNPJs, respostas em 1–2 s |
| **Automação fiscal** (SPED/ECF/EFD) | milhões de registros, laudos com memória de cálculo rastreável |

## Projetos em destaque

**Busca & dados**
- [**cnpj**](https://github.com/jorgecarneirojr/cnpj) — CNPJ Fácil: 72,8 milhões de CNPJs com data lake em Parquet/DuckDB + Elasticsearch (fuzzy, facetas e geo-CEP).
- [**cruzar-termos**](https://github.com/jorgecarneirojr/cruzar-termos) — cruzamento de termos com Elasticsearch Percolator, claim atômico multi-worker e bulk MySQL/RDS.
- [**iclipping-api-es**](https://github.com/jorgecarneirojr/iclipping-api-es) — APIs de clipping (34 endpoints) com MySQL como fonte da verdade e **CDC (Debezium + Kafka)** → Elasticsearch.
- [**central-logs**](https://github.com/jorgecarneirojr/central-logs) — API de logs centralizados (FastAPI + PostgreSQL + Elasticsearch + Kibana/Logstash).
- [**geoprocessamento-jacarei-risco**](https://github.com/jorgecarneirojr/geoprocessamento-jacarei-risco) — estudo de caso de **GIS aplicado a política pública**: loteamentos × áreas de risco em Jacareí (SP) com Python/GeoPandas/QGIS, 204 loteamentos e 83 mil lotes analisados, mapa interativo, análise de sensibilidade e relatório reprodutível.

**Mídia & IA**
- [**clipping-tv**](https://github.com/jorgecarneirojr/clipping-tv) — pipeline de clipping de TV: DVBViewer + Whisper + LLM + FFmpeg, com painel Flask.
- [**extrator-noticias-impressos**](https://github.com/jorgecarneirojr/extrator-noticias-impressos) — PDFs de jornais → matérias estruturadas com OCR + LLM e fila PostgreSQL.
- [**egw-rag**](https://github.com/jorgecarneirojr/egw-rag) — RAG sobre bibliografia e Bíblia (KJV).

**APIs, automação & infraestrutura**
- [**consulta-processual**](https://github.com/jorgecarneirojr/consulta-processual) — API unificada de consulta processual: roteamento por tribunal (CNJ) com fallback encadeado entre e-SAJ/TJSP (A1), PJe (mTLS + TOTP), e-Proc, DataJud e Comunica/DJEN.
- [**monitor-pncp**](https://github.com/jorgecarneirojr/monitor-pncp) — bot de monitoramento de licitações no PNCP, com alertas no Telegram/WhatsApp e download do edital em PDF.
- [**bot-99freelas**](https://github.com/jorgecarneirojr/bot-99freelas) — bot de propostas com rotação de proxies, login autônomo e sessão persistente.
- [**App-de-entrega**](https://github.com/jorgecarneirojr/App-de-entrega) — plataforma de delivery (Next.js, FastAPI, PostgreSQL, Leaflet/OSRM, Docker e acessibilidade).
- [**evolution-api**](https://github.com/jorgecarneirojr/evolution-api) — stack da Evolution API em produção na Oracle Cloud: Docker Compose, PostgreSQL, Redis e manager.
- [**dashboard-logs**](https://github.com/jorgecarneirojr/dashboard-logs) — painel de logs e KPIs em Next.js, integrado à Central de Logs (Elasticsearch/Kibana).

## Geoprocessamento

Além do backend/dados, aplico engenharia a **GIS e análise espacial** — base da especialização em andamento na UFABC:

- **[geoprocessamento-jacarei-risco](https://github.com/jorgecarneirojr/geoprocessamento-jacarei-risco)** — triagem territorial de loteamentos em áreas de risco (escorregamento/inundação) com **GeoPandas, Shapely, Folium e QGIS via Python**; interseção espacial, reprojeção de CRS, mapa interativo e relatório. Case de política pública (piloto para o MPSP no Vale do Paraíba).
- **Cartografia & MDE** — geração de mapas com a API Python do QGIS (simbologia Jenks, layouts), mosaico de elevação (Terrarium/AWS) e altitude média por município com NumPy/PIL.
- **Stack geo:** GeoPandas · Shapely · PyProj · Fiona · Folium · Matplotlib · QGIS (Python) · GeoPackage/Shapefile · CRS (SIRGAS 2000 / UTM 23S).

## Stack

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?logo=mysql&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?logo=elasticsearch&logoColor=white)
![Apache Kafka](https://img.shields.io/badge/Apache%20Kafka-231F20?logo=apachekafka&logoColor=white)
![Debezium](https://img.shields.io/badge/Debezium-CDC-FF6A00)
![Redis](https://img.shields.io/badge/Redis-DC382D?logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?logo=amazonaws&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Google%20Cloud-4285F4?logo=googlecloud&logoColor=white)
![Google Workspace](https://img.shields.io/badge/Google%20Workspace-4285F4?logo=google&logoColor=white)
![Kibana](https://img.shields.io/badge/Kibana-005571?logo=kibana&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![Next.js](https://img.shields.io/badge/Next.js-000?logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![GeoPandas](https://img.shields.io/badge/GeoPandas-139C5A?logo=geopandas&logoColor=white)
![QGIS](https://img.shields.io/badge/QGIS-589632?logo=qgis&logoColor=white)

## Experiência

| Período | Onde | Papel |
|---|---|---|
| 2026–atual | **iClipping** (retainer) | Engenheiro de Software — clipping e monitoramento de mídia |
| 2024–atual | **Parquet Sistemas (JLCJ)** | Fundador & Engenheiro de Software |
| 2022–2026 | **Ministério Público de SP (MPSP)** | Auxiliar de Promotoria I — automação e sistemas |
| 2017–2022 | **Câmara Municipal de Potim** | Controlador Interno — TI, compliance e automação |

## Formação e certificações

- **Bacharelado em Tecnologia da Informação** — UNIVESP (em conclusão, 2027)
- **Tecnólogo em Gestão Pública** — Universidade Metodista (2025) · CRA-SP nº 6-009168
- **Pós-graduações (360h):** Direito Tributário · Ciências Contábeis · Auditoria e Perícia Contábil · Auditoria e Controladoria no Setor Público
- **Especialização em Geoprocessamento** — UFABC (em andamento)
- **Certificações:** Python Avançado (100%) · AWS Avançado (100%) · Linux Avançado — Nerdin, 2026
- **Segurança do trabalho:** NR-10, NR-10 SEP e NR-35

## Vamos conversar

Aberto a **PJ remoto/alocação** e **CLT**. Se você precisa de backend Python, busca/dados ou IA aplicada em produção, me chama:

[LinkedIn](https://www.linkedin.com/in/carneirojunior) · [e-mail](mailto:jorge@carneirojunior.com.br) · [parquetsistemas.com.br](https://parquetsistemas.com.br)
