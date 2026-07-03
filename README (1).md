<!--
  📸 Dica: coloque um screenshot da tela inicial em assets/img/snap-onco.png
  e ele aparecerá aqui como banner (igual ao repositório e-SUS PEC Docker).
-->
![SNAP-Onco](assets/img/snap-onco.png)

# Solicitação Nacional de Aprovação Prévia para Dispensação em Oncologia

**SNAP-Onco** — Ministério da Saúde / SAES

![tipo](https://img.shields.io/badge/tipo-prot%C3%B3tipo%20naveg%C3%A1vel-blue)
![react](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=white)
![babel](https://img.shields.io/badge/Babel-Standalone-F9DC3E?logo=babel&logoColor=black)
![govbr](https://img.shields.io/badge/Login-gov.br-1351B4)
![status](https://img.shields.io/badge/status-em%20valida%C3%A7%C3%A3o%20de%20requisitos-orange)

> ⚠️ **Protótipo navegável para validação de requisitos. Nenhum dado real é processado.** Todos os pacientes, CPFs, médicos e solicitações são fictícios e existem apenas em memória (nenhuma informação é enviada a servidor).

O **SNAP-Onco** é a interface (front-end) de uma plataforma nacional para **aprovação prévia de dispensação de medicamentos oncológicos** no SUS, com rastreabilidade, padronização por protocolo (PCDT), cálculo automático de doses e autenticação via [gov.br](https://www.gov.br/). O pedido aprovado é operacionalizado pelo instrumento de APAC. Este repositório contém o protótipo navegável usado para validar o fluxo com médicos solicitantes e auditores antes da implementação do sistema definitivo.

## Como rodar — TL;DR

Todo o protótipo cabe em **um único arquivo HTML**. Não há build, backend nem instalação de dependências. A forma mais simples é abrir o arquivo no navegador:

```bash
# 1. clone o repositório
git clone https://github.com/<sua-org>/snap-onco.git
cd snap-onco

# 2. abra o arquivo no navegador (Linux)
xdg-open snap-onco-solicitacao.html
# macOS: open snap-onco-solicitacao.html
# Windows: start snap-onco-solicitacao.html
```

Se algum navegador bloquear os scripts via `file://`, sirva a pasta com um servidor local:

```bash
# opção Python (já vem no Linux/macOS)
python3 -m http.server 8000

# ou opção Node
npx serve .
```

Depois acesse **http://localhost:8000/snap-onco-solicitacao.html**.

> 🌐 O protótipo carrega React e Babel via CDN (unpkg), então é preciso estar **conectado à internet** na primeira execução.

**Acesso de demonstração** → clique em **"Entrar com gov.br"** e use os dados fictícios:
**CPF:** `123.456.789-00` · **Senha:** qualquer valor (a autenticação é simulada).

Dúvidas? Sugestões? Abra uma [issue](../../issues) ou entre em contato com a equipe do projeto.

## Sumário

1. [Alinhando conhecimentos](#alinhando-conhecimentos)
2. [Funcionalidades](#funcionalidades)
3. [Fluxo do sistema](#fluxo-do-sistema)
4. [Estrutura do projeto](#estrutura-do-projeto)
5. [Stack e arquitetura](#stack-e-arquitetura)
6. [Modelos de dados (mock)](#modelos-de-dados-mock)
7. [Regras e cálculos automáticos](#regras-e-cálculos-automáticos)
8. [Situações da solicitação](#situações-da-solicitação)
9. [Como personalizar](#como-personalizar)
10. [Limitações conhecidas / FAQ](#limitações-conhecidas--faq)
11. [Glossário](#glossário)
12. [Créditos](#créditos)

## Alinhando conhecimentos

Para mexer neste protótipo é útil conhecer o básico de:

- **HTML/CSS**: toda a interface e o estilo (paleta do design system gov.br) estão dentro do próprio arquivo.
- **React** ([o que é](https://react.dev/)): a tela é construída com componentes React (`useState`, `useEffect`). Aqui o React é carregado direto pelo navegador via CDN, sem `npm install`.
- **Babel Standalone**: compila o JSX (`<div>` dentro do JavaScript) **no próprio navegador**, em tempo de execução. É o que permite não ter etapa de build.

Se você só quer **usar** o protótipo (não editar), basta abrir no navegador — nenhum conhecimento técnico é necessário. Nesse caso, veja o **[Manual do Usuário](MANUAL-DO-USUARIO.md)**.

## Funcionalidades

- 🔐 **Login gov.br** simulado (OAuth 2.0 / OpenID Connect), com opções de CPF+senha, QR Code, banco e certificado digital.
- 🗂️ **Dashboard de solicitações** com pesquisa e filtros por situação, CID, protocolo, médico responsável, nome do paciente e CPF.
- ➕ **Nova solicitação SNAP-Onco** em fluxo guiado de 4 etapas + acompanhamento.
- 🔎 **Integração CADSUS** simulada: busca do paciente por CPF ou CNS.
- 🧬 **Caracterização clínica**: CID-10 principal e secundários, topografia, morfologia, estadiamento e biomarcadores.
- 📎 **Anexos por tipo de exame** (laudo anatomopatológico, imunohistoquímica, teste molecular, imagem etc.) com data do exame.
- 💊 **Esquema terapêutico** com múltiplos medicamentos, cálculo automático de dose e vínculo ao PCDT/SIGTAP.
- 🤖 **Parecer automatizado preliminar**: checagem de conformidade entre CID, protocolo, estadiamento, doses e documentação.
- 📈 **Acompanhamento** por linha do tempo (Criada → Validação → Auditoria → Decisão).
- 👁️ **Detalhes** completos da solicitação e **cancelamento** com registro de motivo.

## Fluxo do sistema

```
Landing → Login gov.br → Dashboard
                              │
                              ├── Visualizar / Editar / Cancelar solicitação
                              │
                              └── Nova Solicitação
                                    1. Paciente       (busca CADSUS por CPF/CNS)
                                    2. Registro Clínico (diagnóstico + anexos)
                                    3. Recomendação     (médico, antropometria, esquema/doses)
                                    4. Envio            (parecer automatizado + resumo)
                                    → Acompanhamento    (protocolo gerado + timeline)
```

## Estrutura do projeto

```
snap-onco/
├── snap-onco-solicitacao.html   # o protótipo inteiro (React + CSS + dados mock)
├── README.md                    # este arquivo
├── MANUAL-DO-USUARIO.md         # passo a passo para médicos/operadores
└── assets/
    └── img/                     # banner e screenshots do sistema
```

Dentro do HTML, o código está organizado em blocos comentados: ícones (`I`), dados mock, CSS, componente principal `SolicitanteApp` e, dentro dele, as telas (`StepLogin`, `Dashboard`, `StepPaciente`, `StepClinico`, `StepPlano`, `StepEnvio`, `StepStatus`, `Detalhes`).

## Stack e arquitetura

| Item | Descrição |
| --- | --- |
| **Front-end** | React 18 (UMD, via unpkg) |
| **JSX** | Babel Standalone (compilação no navegador) |
| **Estilo** | CSS puro, paleta do design system gov.br (azul institucional `#1351B4`) |
| **Estado** | Hooks nativos do React (`useState`, `useEffect`) — sem Redux/Context |
| **Dados** | Mock em memória (arrays no próprio arquivo) |
| **Backend** | Nenhum — nada é persistido nem enviado |
| **Autenticação** | gov.br simulado (nenhuma credencial real é validada) |
| **Distribuição** | Arquivo único `.html`, sem build |

## Modelos de dados (mock)

Os dados de exemplo ficam no topo do arquivo e podem ser editados livremente.

| Coleção | Conteúdo |
| --- | --- |
| `protocolos` | PCDTs disponíveis: código, nome, CIDs, estadiamentos elegíveis, medicamentos, código SIGTAP e data de publicação |
| `diagnoses` | Lista de CID-10 principais |
| `cidSecOpts` / `topoOpts` / `morfoOpts` | Opções de CID secundário, topografia e morfologia (CID-O) |
| `servicesList` | Estabelecimentos habilitados (CACON/UNACON) com CNES, tipo, município e UF |
| `registeredMedicos` | Médicos cadastrados: nome, CPF, CBO e CRM |
| `mockSols` | Solicitações de exemplo já cadastradas, com histórico e status |

## Regras e cálculos automáticos

O protótipo já implementa as principais automações previstas para o sistema:

| Cálculo | Como é feito |
| --- | --- |
| **Idade** | Derivada da data de nascimento retornada na busca CADSUS |
| **Superfície corpórea (SC)** | Fórmula de Mosteller: `SC = √((peso × altura) / 3600)` |
| **Dose calculada** | Dose por peso (`mg/kg × peso`) ou por superfície (`mg/m² × SC`); doses fixas em `mg` são mantidas |
| **Protocolos elegíveis** | Filtrados automaticamente pelo CID **e** pelo estadiamento informados |
| **Parecer automatizado** | Verifica CID × protocolo, estadiamento, medicamentos, dose calculada, dados antropométricos, caracterização tumoral, plano terapêutico e documentação obrigatória |

Quando o parecer aponta **inconsistência**, o sistema exige **justificativa obrigatória** para prescrição fora da recomendação de referência.

## Situações da solicitação

| Situação | Significado | Pode cancelar? |
| --- | --- | --- |
| `ENVIADA` | Recém-submetida, aguardando triagem | ✅ |
| `EM ANÁLISE` | Em avaliação pela auditoria | ✅ |
| `AUTORIZADA` | Aprovada; gera número de APAC | ❌ |
| `INDEFERIDA` | Recusada, com motivo registrado | ❌ |
| `CANCELADA` | Cancelada pelo solicitante | ❌ |

## Como personalizar

- **Adicionar um protocolo/PCDT**: inclua um objeto em `protocolos` com `cids`, `estadiamentos`, `medicamentos` e `sigtap`.
- **Adicionar um estabelecimento**: inclua um item em `servicesList`.
- **Adicionar um médico**: inclua um item em `registeredMedicos`.
- **Trocar cores/identidade visual**: edite as variáveis CSS em `:root` (bloco `CSS`).
- **Alterar as regras do parecer**: ajuste o array `checks` dentro de `StepEnvio`.

## Limitações conhecidas / FAQ

- **Nada é salvo.** Ao recarregar a página, todas as solicitações criadas na sessão são perdidas (dados apenas em memória).
- **A autenticação é fictícia.** Qualquer CPF/senha entra; o usuário logado é sempre "Dr. João Carlos Médico".
- **Precisa de internet** na primeira carga porque React e Babel vêm de CDN.
- **Babel no navegador é lento** para produção — adequado a um protótipo, mas o sistema definitivo deve ter build (ex.: Vite) e back-end real.
- **Botão "Pesquisar" do dashboard** é ilustrativo: os filtros já se aplicam automaticamente ao digitar/selecionar.
- **Não substitui os sistemas oficiais** (SIGTAP, CADSUS, gov.br); as integrações são apenas simuladas.

## Glossário

| Sigla | Significado |
| --- | --- |
| **SNAP-Onco** | Solicitação Nacional de Aprovação Prévia para Dispensação em Oncologia |
| **APAC** | Autorização de Procedimentos Ambulatoriais de Alta Complexidade/Custo |
| **PCDT** | Protocolo Clínico e Diretrizes Terapêuticas |
| **SIGTAP** | Sistema de Gerenciamento da Tabela de Procedimentos do SUS |
| **CADSUS** | Cadastro Nacional de Usuários do SUS |
| **CACON / UNACON** | Centro / Unidade de Assistência de Alta Complexidade em Oncologia |
| **CID-10 / CID-O** | Classificação Internacional de Doenças / de Oncologia |
| **CNS** | Cartão Nacional de Saúde |
| **CBO** | Classificação Brasileira de Ocupações |
| **SAES** | Secretaria de Atenção Especializada à Saúde |

## Créditos

Protótipo desenvolvido para o **Ministério da Saúde / SAES** como instrumento de validação de requisitos do sistema SNAP-Onco (Solicitação Nacional de Aprovação Prévia para Dispensação em Oncologia).

> Este é um material de trabalho. Ajuste os nomes, logos e contatos institucionais conforme a política de comunicação do seu órgão antes de publicar.

---

SNAP-Onco — Ministério da Saúde © 2026
