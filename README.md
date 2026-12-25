# 🏥 `diagnostico-situacional-cme`

[![ANVISA](https://img.shields.io/badge/ANVISA-RDC%2015%2F2012-005CA9?style=flat-square)](https://bvsms.saude.gov.br/bvs/saudelegis/anvisa/2012/rdc0015_15_03_2012.html)
[![COFEN](https://img.shields.io/badge/COFEN-Res.%20727%2F2023-007A33?style=flat-square)](https://www.cofen.gov.br/)
[![NR-32](https://img.shields.io/badge/Seguran%C3%A7a-NR--32%20%7C%20RDC%20222%2F2018-D97706?style=flat-square)](#base-normativa)
[![Agent Skill](https://img.shields.io/badge/AI%20Agent-SKILL.md-6366F1?style=flat-square)](#como-usar)
[![License: MIT](https://img.shields.io/badge/License-MIT-gray?style=flat-square)](LICENSE)

> **Skill de Agente de IA para elaboração de Diagnóstico Situacional, Auditoria Interna e Plano de Ação 5W3H em Centros de Material e Esterilização (CME).**

Desenvolvida para **Enfermeiros Responsáveis Técnicos (RTs)**, auditores da qualidade, gestores de saúde e consultores, esta skill transforma anotações brutas de visitas técnicas em documentos estruturados e revisáveis, com referências normativas brasileiras, para apoiar a transição de responsabilidade técnica ou a preparação para inspeções sanitárias.

Funciona em **qualquer modelo de CME**: hospitalar, ambulatorial, clínica cirúrgica/odontológica ou central municipal (com rede de unidades satélites).

## 👤 Autor e contato

**Boaz Melo** — enfermeiro, Responsável Técnico da UCEM (Unidade Central de Esterilização de Materiais) de Marília/SP e consultor em CME e biossegurança para consultórios.

📷 Instagram (contato preferencial): [@enf.boazmelo](https://www.instagram.com/enf.boazmelo/)

Se esta ferramenta ajudar no seu serviço, deixe uma ⭐ no repositório — isso ajuda outros profissionais a encontrá-la.

---

## 🎯 Por que este projeto existe?

Ao assumir a Responsabilidade Técnica de uma CME, o enfermeiro precisa registrar formalmente o estado real em que recebeu o serviço. Embora existam frameworks internacionais de IA para técnicos de esterilização (*CSSD/SPD*), há uma lacuna de ferramentas abertas adaptadas à **legislação sanitária brasileira** e ao papel gerencial do RT.

Esta skill une dois mundos:
* **Conformidade Regulatória + Performance Operacional:** não olha apenas se a norma é cumprida, mas também identifica gargalos de fluxo, retrabalho e capacidade instalada.
* **Trava anti-invenção:** o agente é instruído a não inventar achados. Tudo o que não foi relatado na visita é registrado como *"Pendente de verificação in loco"*.

---

## 📚 Base Normativa

A lógica de auditoria embutida no `SKILL.md` cruza os achados de campo com:

* **RDC ANVISA nº 15/2012:** Requisitos de boas práticas para o processamento de produtos para saúde (diferenciação dinâmica entre CME Classe I e Classe II).
* **Resolução COFEN nº 727/2023:** Atribuições do Enfermeiro Responsável Técnico, Planejamento/Programação de Enfermagem e comunicação formal de irregularidades.
* **NR-32 (MTE):** Segurança e saúde no trabalho em serviços de saúde (EPIs, imunização e controle de riscos biológicos).
* **RDC ANVISA nº 222/2018:** Boas práticas de gerenciamento dos resíduos de serviços de saúde (PGRSS).
* **Diretrizes SOBECC:** Boas práticas em Centro Cirúrgico, Recuperação Anestésica e CME.

---

## ⚙️ Arquitetura da Skill (4 Módulos)

```text
[ Módulo 1: Triagem ] ──▶ [ Módulo 2: Auditoria ] ──▶ [ Módulo 3: Rigor ] ──▶ [ Módulo 4: Entregáveis ]
  • Classe I ou II          • Eixo A: 6 Blocos RDC 15   • Fato → Norma → C/PC/NC  • Relatório + Termo de Ciência
  • Porte / Modelo          • Eixo B: Performance       • Anti-invenção         • Matriz SWOT (FOFA)
  • Objetivo da visita      • Fluxo unidirecional       • Priorização por Risco   • Plano de Ação 5W3H
```

### Módulo 1 — Triagem de Perfil (Filtro Dinâmico)
Calibra automaticamente o rigor das exigências conforme:
1. **Classificação:** **CME Classe I** ou **CME Classe II** (ativa requisitos obrigatórios para conformação complexa, como barreira física, lavadora ultrassônica com conector para canulados e pistola de água sob pressão).
2. **Modelo Operacional:** Hospitalar, Ambulatorial/Clínica ou Centralizada/Municipal (ativa peso dobrado para auditoria de unidades satélites e transporte externo).
3. **Objetivo:** Assunção de RT (transição), Auditoria Interna, Pré-Inspeção da Vigilância Sanitária ou Consultoria.

### Módulo 2 — Motor de Auditoria em 2 Dimensões
* **Eixo A — Conformidade Regulatória (6 Blocos do Fluxo Unidirecional):**
  1. Recepção e Limpeza (Área Suja)
  2. Preparo e Esterilização (Área Limpa)
  3. Monitoramento de Ciclos e Rastreabilidade
  4. Armazenamento e Distribuição (Área Estéril)
  5. Governança, Documentação e Equipe
  6. Interfaces Externas (manutenção, água, PGRSS e unidades solicitantes)
* **Eixo B — Performance Operacional:**
  * Gargalos físicos e filas de processo, taxa de retrabalho (pacotes molhados/rasgados/vencidos), capacidade × demanda e qualidade da pré-limpeza na origem.

### Módulo 3 — Regras de Rigor
* **Classificação padronizada:** `Conforme (C)`, `Parcialmente Conforme (PC)`, `Não Conforme (NC)` e `Não se Aplica (NA)`.
* **Trava de evidência:** Itens não informados pelo usuário nunca são presumidos — recebem o status `Pendente de verificação in loco`.
* **Priorização:** Separação imediata entre **Risco Sanitário Crítico** (ação/bloqueio imediato) e melhorias estruturais ou de fluxo.

### Módulo 4 — Entregáveis Estruturados para Revisão do RT
1. **Relatório de Diagnóstico Situacional** estruturado por bloco, com **Termo de Ciência Formal para assinatura do Representante Legal** (referência: COFEN 727/2023).
2. **Matriz SWOT (FOFA)** executiva do serviço.
3. **Plano de Ação 5W3H** segmentado em horizontes: **Imediato (0–30 dias)**, **Curto/Médio Prazo (31–90 dias)** e **Longo Prazo (+90 dias)**.

---

## 📂 Estrutura do Repositório

```text
diagnostico-situacional-cme/
├── SKILL.md          # Definição completa da skill (instruções, regras de rigor e templates)
├── README.md         # Documentação do projeto
├── LICENSE           # Licença MIT
└── diagnostico-situacional-cme/
    └── exemplo_pr_tico_diagn_stico_cme_classe_ii.md  # Exemplo prático de execução
```

---

## 🚀 Como Usar

### Opção 1: Agentes compatíveis com `SKILL.md` (Claude Code, Gemini CLI, Cursor, etc.)
Clone o repositório ou copie a pasta para o diretório de skills do seu agente:

```bash
git clone https://github.com/BoazMelo/diagnostico-situacional-cme.git
mkdir -p ~/.claude/skills/diagnostico-situacional-cme
cp diagnostico-situacional-cme/SKILL.md ~/.claude/skills/diagnostico-situacional-cme/
```

### Opção 2: Uso direto em Chats de IA (Gemini, ChatGPT, Claude)
1. Abra o arquivo `SKILL.md` deste repositório.
2. Copie todo o conteúdo e cole nas **Instruções do Sistema** (Gems do Gemini, Custom GPTs ou Projects do Claude).
3. Inicie uma nova conversa enviando o contexto da sua unidade ou pedindo para iniciar o Módulo 1.

---

## 💬 Exemplo de Uso

**Entrada do usuário:**
> *"Quero fazer um diagnóstico situacional de uma CME Classe II hospitalar que estou assumindo como RT. Na visita observei: barreira física presente, mas ar-condicionado da área suja quebrado há 2 meses; lavadora ultrassônica sem conector para canulados; 2 autoclaves sem qualificação térmica há 18 meses; Bowie & Dick diário, porém indicador biológico feito apenas 1x por semana; POPs de 2019 sem revisão e fila constante de caixas cirúrgicas no turno da tarde."*

**O que a skill retorna:**
* Enquadramento automático em **CME Classe II / Assunção de RT**.
* Tabela de achados classificados (`C`, `PC`, `NC`, `Pendente`) com a citação dos artigos da **RDC 15/2012** e **COFEN 727/2023**.
* Alerta de **Risco Sanitário Crítico** para a frequência do indicador biológico, ausência de qualificação térmica e processamento de canulados sem conector adequado.
* **Matriz SWOT** + **Plano de Ação 5W3H** priorizado por prazo + **Termo de Ciência** estruturado para revisão, assinatura e protocolo pelo RT junto à diretoria.

---

## ⚠️ Aviso de Responsabilidade Técnica

Esta ferramenta tem caráter **auxiliar e estruturador**. O diagnóstico gerado por inteligência artificial **não substitui** a inspeção técnica *in loco*, o julgamento clínico-sanitário nem a responsabilidade ética e legal exclusiva do Enfermeiro Responsável Técnico perante o COREN e a Vigilância Sanitária. Sempre revise as referências normativas vigentes no seu município/estado antes de protocolar documentos oficiais.

---

## 🤝 Contribuições

Contribuições de enfermeiros de CME, engenheiros clínicos, auditores e desenvolvedores são muito bem-vindas!

1. Faça um *fork* do projeto.
2. Crie uma *branch* para sua melhoria (`git checkout -b feat/atualizacao-normativa`).
3. Envie um *Pull Request* descrevendo a alteração (ex.: atualização para nova RDC substituta da RDC 15/2012, checklists específicos de odontologia ou novos indicadores de performance).

---

## 📄 Licença

Distribuído sob a licença **MIT**. Consulte o arquivo `LICENSE` para mais informações.

## 🌎 English summary

Open AI skill (in Brazilian Portuguese) for situational diagnosis, internal audit, SWOT analysis and a 5W3H action plan for Sterile Processing Departments (SPD/CSSD), based on Brazilian regulations (ANVISA RDC 15/2012 and COFEN Resolution 727/2023). It turns technical-visit notes into structured, reviewable documents and flags anything not reported as "pending on-site verification" instead of assuming compliance. A full English version is planned. If it helps you, please star ⭐ this repository.

## Ferramenta online gratuita

Use direto no celular, sem instalar nada: https://boazmelo.github.io/diagnostico-situacional-cme/
