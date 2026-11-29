# SAR — Sistema de Automação de Recolocação

Plataforma web com IA generativa integrada para automatizar a jornada de recolocação profissional no mercado jurídico. Desenvolvida como projeto acadêmico da disciplina de Desenvolvimento Pessoal e Trabalhabilidade (DPT) — Área: Direito — UNINASSAU Campina Grande.

> **⚠️ Projeto descontinuado em 29/11/2026 — mantido apenas como legado.**
> O SAR nasceu como projeto acadêmico e cumpriu esse papel. Seguir com qualidade exigiria autorização formal do Peixe 30 para usar a descrição completa das vagas (ver *Limitações conhecidas*). O ambiente de produção foi desligado e os dados de demonstração foram retirados do servidor.

**Status:** fora do ar desde 29/11/2026.
**Infraestrutura (enquanto esteve no ar):** Oracle Cloud (Ubuntu) · HTTPS via Certbot/Let's Encrypt · Domínio próprio

---

## O que o sistema faz

O SAR automatiza o processo operacional de candidatura para que o profissional foque no que a IA não substitui: raciocínio jurídico, capacidade argumentativa e relações profissionais.

**Fluxo completo:**

1. **Cadastro e perfil** — o candidato registra resumo profissional, experiências, habilidades com nível de proficiência e links (GitHub, portfólio)
2. **Importação de vagas** — 1.300+ vagas sincronizadas com a API pública da Peixe 30, com filtros por tipo de contrato (CLT, PJ, Estágio, Autônomo) e modalidade (Presencial, Remoto, Híbrido)
3. **Entrevista conduzida por agente LLM** — o Recrutador SAR lê o perfil do candidato, cruza com os requisitos da vaga e conduz entrevista personalizada
4. **Dosimetria de aderência** — barra de progresso visual com meta em 75%; o currículo só é gerado ao atingir a meta
5. **Geração de currículo premium** — documento personalizado para cada vaga, produzido com base nos dados apurados pelo agente durante a entrevista

---

## Stack técnica

| Camada | Tecnologias |
|---|---|
| Backend | Python 3.12 · FastAPI · Uvicorn (assíncrono) |
| Frontend | JavaScript Vanilla · HTML/CSS |
| Banco de dados | SQLite |
| IA / LLMs | Google Gemini 2.5 Flash · Groq API (fallback) |
| Comunicação | REST/HTTP — camada única em `integracao/rotas/api.js` |
| Segurança | Token de sessão (UUID, expiração 24h) · bcrypt · SSL/HTTPS |
| Infraestrutura | Oracle Cloud Ubuntu · Certbot/Let's Encrypt · Domínio próprio |

---

## Incidentes reais em produção

Três incidentes diagnosticados e corrigidos durante operação real com usuários:

- **Viés de modelo** — o agente favorecia perfis com determinado padrão de resposta; corrigido via ajuste de prompt e critérios de avaliação
- **Alucinação de contexto** — o LLM perdia referência ao perfil do candidato em sessões longas; corrigido com injeção de contexto controlada por turno
- **Fallback incompleto** — falha silenciosa na troca entre Gemini e Groq sem notificação ao usuário; corrigido com tratamento explícito de estado e log auditável

Diário de bordo completo disponível no repositório.

---

## Arquitetura

O sistema opera com quatro motores independentes:

- **Motor de vagas** — captura, normalização e filtragem de oportunidades do Peixe 30
- **Motor de identidade e acesso** — autenticação por token de sessão, registro e gerenciamento de sessão
- **Motor de perfil** — cadastro estruturado do candidato com habilidades categorizadas e níveis de proficiência
- **Motor de geração** — agente LLM recrutador + dosimetria de aderência + produção do currículo premium

Comunicação entre frontend e backend via REST/HTTP, centralizada em `integracao/rotas/api.js` — única camada que sabe como os dados trafegam, sem dependência de bibliotecas externas de integração.

---

## Limitações conhecidas

- **Descrição das vagas incompleta** — a API pública de busca do Peixe 30 entrega só um resumo de 150 caracteres de cada vaga. Requisitos decisivos (como idioma) podem ficar de fora, e a aderência é calculada sobre informação parcial. Não existe endpoint público de detalhe da vaga.
- **Termos de Uso do Peixe 30 (item 9.1.1)** — proíbem extrair, por robô e sem consentimento escrito, parte substancial da plataforma para reutilização. A sincronização em lote só seria regular com autorização formal.
- **Regras da nota de aderência** — a nota nunca diminui ao longo da entrevista e não há requisito eliminatório: faltar um requisito obrigatório não limita a nota.
- **Chamadas de IA bloqueiam o servidor** — as rotas são assíncronas, mas executam chamadas de IA e acesso ao banco de forma bloqueante, num único processo; durante uma chamada longa, as demais requisições esperam.
- **Pendências de segurança não corrigidas** — upload da foto do desenvolvedor sem autenticação (`POST /dev/foto`), `GET /logs` expõe registros de todos os candidatos, e trechos de texto externo são inseridos na página como HTML sem escape.

---

## Contexto de desenvolvimento

Desenvolvido por um desenvolvedor autodidata com formação em Direito, usando IA como ferramenta de execução dentro de escopo fechado e documentado. Toda arquitetura, lógica e decisão técnica é do desenvolvedor — validada fisicamente contra resultado esperado antes de aceitar qualquer entrega como pronta.

**Autor:** Ricardo Alisson Dantas Macedo · [LinkedIn](https://linkedin.com/in/ricardo-alisson-macedo) · [GitHub](https://github.com/ricardopolpas-max)
