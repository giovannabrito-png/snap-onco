<!--
  📸 Dica: coloque um screenshot da tela de login em assets/img/login.png
-->
![SNAP-Onco](assets/img/snap-onco.png)

# Manual do Usuário — SNAP-Onco

**Solicitação Nacional de Aprovação Prévia para Dispensação em Oncologia** — Ministério da Saúde / SAES

Este manual explica, passo a passo, como solicitar e acompanhar uma aprovação prévia de dispensação de medicamentos oncológicos no sistema SNAP-Onco. É voltado a **médicos solicitantes** e **profissionais administrativos** habilitados em serviços CACON/UNACON.

> ⚠️ Este material descreve o **protótipo navegável**. Os dados exibidos são fictícios e servem apenas para demonstração e validação do fluxo. Nenhuma informação real é processada ou salva.

## Sumário

1. [Antes de começar](#1-antes-de-começar)
2. [Acessar o sistema (login gov.br)](#2-acessar-o-sistema-login-govbr)
3. [Conhecendo o painel de solicitações](#3-conhecendo-o-painel-de-solicitações)
4. [Criar uma nova solicitação](#4-criar-uma-nova-solicitação)
   - [Etapa 1 — Paciente](#etapa-1--paciente)
   - [Etapa 2 — Registro Clínico](#etapa-2--registro-clínico)
   - [Etapa 3 — Recomendação Terapêutica](#etapa-3--recomendação-terapêutica)
   - [Etapa 4 — Envio](#etapa-4--envio)
5. [Acompanhar a solicitação](#5-acompanhar-a-solicitação)
6. [Consultar detalhes de uma solicitação](#6-consultar-detalhes-de-uma-solicitação)
7. [Cancelar uma solicitação](#7-cancelar-uma-solicitação)
8. [Entendendo as situações](#8-entendendo-as-situações)
9. [Dúvidas frequentes](#9-dúvidas-frequentes)
10. [Glossário](#10-glossário)

## 1. Antes de começar

Você vai precisar de:

- Uma **conta gov.br** (no protótipo, o acesso é simulado).
- Estar vinculado a um **estabelecimento habilitado** (CACON/UNACON).
- Ter em mãos os **dados e documentos do paciente**: CPF ou CNS, laudo anatomopatológico e, quando houver, imunohistoquímica, testes moleculares e exames de imagem.

Formatos de anexo aceitos: **PDF, JPG e PNG** (até 10 arquivos por solicitação).

## 2. Acessar o sistema (login gov.br)

1. Na tela inicial, clique em **"Entrar com gov.br"**.
2. Informe o **CPF** e a **senha** — ou escolha **QR Code**, **seu banco** ou **certificado digital**.
3. Aguarde a autenticação. Você será direcionado ao painel de solicitações.

> 🔑 **Acesso de demonstração:** CPF `123.456.789-00` e qualquer senha. Todas as opções de acesso levam ao mesmo painel neste protótipo.

Para sair, use o botão **"Sair"** no canto superior direito.

## 3. Conhecendo o painel de solicitações

Após entrar, você vê a **Pesquisa de Solicitações**, com:

- **Cartão de filtros** — refine a lista por **Situação, CID, Protocolo, Médico responsável, Paciente** (nome) e **CPF**. A lista é atualizada conforme você seleciona/digita; use **Limpar** para zerar os filtros.
- **Contador** — quantidade de solicitações encontradas.
- **Tabela** — cada linha traz paciente, protocolo, CID, médico responsável, data de envio, situação e as ações disponíveis.
- **Botão "Nova Solicitação SNAP-Onco"** — inicia um novo pedido.

Ações em cada linha:

| Ícone | Ação |
| --- | --- |
| 👁️ | **Visualizar** os detalhes completos |
| 📄 | **Editar / abrir** a solicitação |
| ✕ | **Cancelar** (apenas quando permitido pela situação) |

## 4. Criar uma nova solicitação

Clique em **"Nova Solicitação SNAP-Onco"**. O preenchimento é dividido em **4 etapas**, indicadas pela barra de progresso no topo. Use **Voltar** e **Continuar** para navegar; nenhum dado é perdido ao voltar.

### Etapa 1 — Paciente

1. Escolha buscar por **CPF** ou **CNS**.
2. Digite o número e clique em **Buscar**. O sistema consulta o CADSUS (simulado).
3. Confira os dados retornados (nome, sexo, nascimento, idade, CNS, CPF e nome da mãe).
4. Se precisar trocar, clique em **"Buscar outro"**. Estando correto, clique em **Continuar**.

### Etapa 2 — Registro Clínico

Preencha o diagnóstico e a caracterização clínica:

1. **CID-10 Principal** (obrigatório) — os protocolos serão filtrados por ele.
2. **CID-10 Secundário(s)** — selecione e clique em **Adicionar**; remova pelo **×** na etiqueta.
3. **Topografia** e **Morfologia** tumoral (obrigatórias).
4. **Data do diagnóstico** e **Estadiamento** (obrigatórios).
5. **Biomarcador** — opcional (ex.: HER2 positivo, PD-L1 ≥ 50%, BRCA1/2).

Depois, anexe os exames em cada seção. Informe a **data do exame** e clique em **Anexar**:

- **Laudo Anatomopatológico** — **obrigatório**.
- Imunohistoquímica, Teste Molecular, outros exames complementares e exames de imagem — conforme o caso.

> ⚠️ Sem o laudo anatomopatológico anexado, a solicitação apontará pendência na etapa de envio.

Clique em **Continuar**.

### Etapa 3 — Recomendação Terapêutica

1. **Médico responsável** — selecione o nome; CPF, CBO e CRM são preenchidos automaticamente.
2. **Dados antropométricos** — informe **peso** e **altura**. A **superfície corpórea** é calculada sozinha (fórmula de Mosteller).
3. **Código SIGTAP** — preenchido a partir do protocolo (pode ser ajustado).
4. **Medicamentos** — para cada um:
   - selecione o **medicamento** (as opções vêm do protocolo);
   - escolha a **dose proposta** — a **dose calculada** aparece automaticamente com base no peso/SC;
   - defina **frequência**, **duração** e **via de administração**;
   - informe a **apresentação** (opcional).
   - Use **"Adicionar medicamento"** para incluir mais de um, ou **Remover** para excluir.
5. **Plano Terapêutico Oncológico** — informe o **identificador único**, o **protocolo/diretriz** (filtrado por CID e estadiamento), a **linha de tratamento** e a **finalidade** (neoadjuvante, adjuvante ou paliativo).
6. Confira o **parecer automatizado preliminar** e clique em **Continuar**.

> 💡 Se aparecer **"Nenhum protocolo encontrado"**, revise o CID principal e o estadiamento na Etapa 2.

### Etapa 4 — Envio

1. O sistema mostra a **Sugestão de Parecer** com uma checagem item a item:
   - CID × Protocolo, Estadiamento, Medicamentos, Dose Calculada, Dados Antropométricos, Caracterização Tumoral, Plano Terapêutico e Documentação.
   - **CONFORME** (verde) = tudo certo. **INCONSISTÊNCIA DETECTADA** (amarelo) = há pendências.
2. Havendo inconsistência, preencha a **justificativa obrigatória** para prescrição fora da recomendação de referência.
3. Revise o **Resumo** (paciente, diagnóstico, recomendação e documentos).
4. Clique em **"Submeter para Análise"**.

> ✍️ O relatório deve ser validado com **assinatura de especialista**, conforme aviso na tela.

## 5. Acompanhar a solicitação

Após o envio, aparece a confirmação com o **número da solicitação** (ex.: `SOL-2026-000123`) e a **linha do tempo**:

```
✔ Criada  →  ✔ Validação  →  ⏳ Auditoria  →  ○ Decisão
```

A partir daí você pode ir para o **Dashboard** ou iniciar uma **Nova Solicitação**.

## 6. Consultar detalhes de uma solicitação

No painel, clique no ícone 👁️ da linha desejada. A tela de detalhes reúne:

- Dados cadastrais do paciente;
- Médico responsável e unidade;
- Diagnóstico (CID, estadiamento, protocolo);
- Tratamento indicado (medicamentos, doses, frequência, via);
- **Parecer automatizado**;
- **Histórico/Status** com todas as movimentações e datas.

Use **Voltar** para retornar ao painel.

## 7. Cancelar uma solicitação

1. Só é possível cancelar solicitações com situação **ENVIADA** ou **EM ANÁLISE**.
2. Clique no ícone ✕ (na tabela ou na tela de detalhes).
3. Se quiser, informe o **motivo** e confirme em **Confirmar**. Para desistir, use **Manter**.

O cancelamento fica registrado no histórico da solicitação.

## 8. Entendendo as situações

| Situação | O que significa |
| --- | --- |
| 🔵 **ENVIADA** | Recebida, aguardando triagem |
| 🟡 **EM ANÁLISE** | Em avaliação pela auditoria |
| 🟢 **AUTORIZADA** | Aprovada; gera número de APAC |
| 🔴 **INDEFERIDA** | Recusada, com motivo registrado |
| ⚪ **CANCELADA** | Cancelada pelo solicitante |

## 9. Dúvidas frequentes

**Perdi tudo ao atualizar a página. É normal?**
Sim. Por ser um protótipo, os dados existem apenas durante a sessão e não são salvos.

**A dose calculada não apareceu.**
Verifique se **peso** e **altura** foram preenchidos (a superfície corpórea depende deles) e se a **dose proposta** foi selecionada.

**Não encontro o protocolo do meu paciente.**
Os protocolos são filtrados por **CID principal + estadiamento**. Confira esses campos na Etapa 2.

**Posso enviar mesmo com "inconsistência detectada"?**
Sim, desde que preencha a **justificativa obrigatória**. A decisão final é da auditoria.

**Quais arquivos posso anexar?**
PDF, JPG e PNG, até 10 arquivos por solicitação.

## 10. Glossário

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
| **SC** | Superfície Corpórea (m²) |

---

SNAP-Onco — Ministério da Saúde © 2026 · Consulte também o **[README](README.md)** para informações técnicas.
