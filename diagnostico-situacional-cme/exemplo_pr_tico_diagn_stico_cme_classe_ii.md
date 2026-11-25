# Exemplo Prático de Uso — `diagnostico-situacional-cme`

Este arquivo demonstra uma execução real da skill `diagnostico-situacional-cme`, desde o relato bruto da visita técnica enviado pelo usuário até os três entregáveis estruturados prontos para protocolo.

---

## 📥 Entrada do Usuário (Prompt Bruto)

> "Quero fazer um diagnóstico situacional de uma CME Classe II hospitalar de médio porte que estou assumindo como RT hoje. Na visita técnica observei o seguinte: existe barreira física completa entre a área suja e a área limpa, mas o ar-condicionado da área suja está quebrado há 2 meses. A lavadora ultrassônica está funcionando, porém não tem conector para canulados. Na área limpa, há lupa de 8x com iluminação na bancada e embalagens com registro na ANVISA, mas uma das duas seladoras está sem calibração anual. As 2 autoclaves a vácuo estão operantes, porém sem qualificação térmica há 18 meses. O teste de Bowie & Dick é feito todos os dias no primeiro ciclo, mas o indicador biológico só é realizado 1 vez por semana. Os POPs são de 2019 e nunca foram revisados, e há fila constante de caixas cirúrgicas aguardando esterilização no turno da tarde."

---

## 📤 Saída Gerada pela Skill

### ENTREGÁVEL 1: RELATÓRIO DE DIAGNÓSTICO SITUACIONAL DE CME

* **Instituição / Unidade:** Hospital de Médio Porte — Centro de Material e Esterilização (CME)
* **Classificação (RDC 15/2012):** CME Classe II (processamento de produtos de conformação complexa)
* **Modelo Operacional:** Hospitalar (integrado a Centro Cirúrgico)
* **Objetivo da Avaliação:** Assunção de Responsabilidade Técnica (Relatório de Transição — Resolução COFEN nº 727/2023)
* **Data da Visita Técnica:** `[Inserir Data]`
* **Enfermeiro(a) Responsável Técnico(a):** `[Inserir Nome e COREN]`

---

#### 🚨 ALERTA DE RISCOS SANITÁRIOS CRÍTICOS (AÇÃO / CONTENÇÃO IMEDIATA)

Os itens abaixo representam risco direto à segurança do paciente ou descumprimento crítico da RDC ANVISA nº 15/2012, exigindo comunicação formal imediata à Direção Técnica e plano de contenção:

1. **Frequência inadequada do Indicador Biológico (IB):** Realização apenas 1x por semana, quando a RDC 15/2012 (Art. 99) exige monitoramento **diário** em pacote desafio e em **toda carga com materiais implantáveis**. *Risco de liberação de cargas não estéreis.*
2. **Qualificação térmica das autoclaves vencida (18 meses):** As 2 autoclaves estão fora do ciclo de qualificação anual obrigatória (RDC 15/2012, Art. 37). *Compromete a garantia legal de eficácia da esterilização.*
3. **Ausência de conector para canulados na lavadora ultrassônica:** Em CME Classe II, o processamento de produtos de conformação complexa exige lavadora ultrassônica com conector específico para canulados (RDC 15/2012, Art. 67). *Risco crítico de biofilme e falha de limpeza interna.*

---

#### 📋 MATRIZ DE ACHADOS POR BLOCO (CONFORMIDADE + PERFORMANCE)

##### Bloco 1 — Recepção e Limpeza (Área Suja)
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Barreira física (sujo × limpo) | Barreira física completa existente entre área suja e área limpa. | RDC 15/2012, Art. 44 e 47 | **Conforme (C)** |
| Climatização e exaustão | Ar-condicionado da área suja quebrado há 2 meses. | RDC 15/2012, Art. 48 e 49 | **Não Conforme (NC)** |
| Lavadora ultrassônica (Classe II) | Equipamento operante, mas sem conector para canulados. | RDC 15/2012, Art. 67 | **Não Conforme (NC)** |
| Pistola de água sob pressão e ar comprimido | Não informado durante a visita. | RDC 15/2012, Art. 66 e 73 | **Pendente de verificação in loco** |
| Detergente enzimático e teste de limpeza | Não informado durante a visita. | RDC 15/2012, Art. 69 e 70 | **Pendente de verificação in loco** |
| Qualidade da água e EPIs (NR-32) | Não informado durante a visita. | RDC 15/2012, Art. 74 / NR-32 | **Pendente de verificação in loco** |

##### Bloco 2 — Preparo e Esterilização (Área Limpa)
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Inspeção visual (Lupa 8x) | Bancada possui lupa com aumento de 8x e iluminação adequada. | RDC 15/2012, Art. 52 e 75 | **Conforme (C)** |
| Embalagens | Embalagens utilizadas possuem registro na ANVISA. | RDC 15/2012, Art. 77 | **Conforme (C)** |
| Seladoras térmicas | Uma das duas seladoras está sem calibração anual. | RDC 15/2012, Art. 38 e 81 | **Parcialmente Conforme (PC)** |
| Autoclaves (Qualificação anual) | 2 autoclaves operantes, porém sem qualificação térmica há 18 meses. | RDC 15/2012, Art. 37 | **Não Conforme (NC)** |
| Climatização da área limpa | Não informado durante a visita. | RDC 15/2012, Art. 51 | **Pendente de verificação in loco** |

##### Bloco 3 — Monitoramento de Ciclos e Rastreabilidade
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Teste de Bowie & Dick | Realizado diariamente no primeiro ciclo do dia. | RDC 15/2012, Art. 97 | **Conforme (C)** |
| Indicador Biológico (IB) | Realizado apenas 1 vez por semana (exigido diariamente + implantáveis). | RDC 15/2012, Art. 99 | **Não Conforme (NC)** |
| Indicadores Químicos (Classes 1, 5/6) | Não informado durante a visita. | RDC 15/2012, Art. 96 e 98 | **Pendente de verificação in loco** |
| Calibração da incubadora e rastreabilidade | Não informado durante a visita. | RDC 15/2012, Art. 25 e 38 | **Pendente de verificação in loco** |

##### Bloco 4 — Armazenamento e Distribuição (Área Estéril)
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Controle de temperatura/umidade, estocagem e transporte | Não informado durante a visita. | RDC 15/2012, Art. 56, 102 e 104 | **Pendente de verificação in loco** |

##### Bloco 5 — Governança, Documentação e Equipe
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Procedimentos Operacionais Padrão (POPs) | POPs datados de 2019 e nunca revisados. | RDC 15/2012, Art. 24 / COFEN 727/2023 | **Não Conforme (NC)** |
| Licença Sanitária, CRT, Dimensionamento e Educação Permanente | Não informado durante a visita. | RDC 15/2012, Art. 28 / COFEN 727/2023 / NR-32 | **Pendente de verificação in loco** |

##### Bloco 6 — Interfaces Externas
| Item Avaliado | Evidência Relatada | Base Normativa | Status |
| :--- | :--- | :--- | :--- |
| Pré-limpeza no Centro Cirúrgico, PGRSS e contratos de manutenção | Não informado durante a visita (embora a demora de 2 meses no ar-condicionado e 18 meses nas autoclaves sinalize fragilidade na manutenção). | RDC 15/2012 / RDC 222/2018 | **Pendente de verificação in loco** |

##### Eixo B — Performance Operacional (Eficiência e Fluxo)
| Dimensão | Achado de Campo | Impacto Operacional | Status |
| :--- | :--- | :--- | :--- |
| Gargalos de processo | Fila constante de caixas cirúrgicas aguardando esterilização no turno da tarde. | Atraso potencial na agenda cirúrgica, sobrecarga da equipe e risco de pressa/erro no preparo. | **Não Conforme / Crítico (NC)** |
| Taxa de retrabalho e capacidade × demanda | Não mensurado/informado durante a visita. | Necessário levantar indicadores de pacotes molhados/rasgados e escala do turno da tarde. | **Pendente de verificação in loco** |

---

#### ✍️ TERMO DE CIÊNCIA FORMAL (RESPALDO COFEN Nº 727/2023)

Em cumprimento às atribuições do Enfermeiro Responsável Técnico previstas na Resolução COFEN nº 727/2023, formalizo o presente Diagnóstico Situacional referente ao recebimento do setor, dando ciência das condições estruturais, operacionais e das não conformidades sanitárias identificadas na data de assunção, bem como dos itens pendentes de auditoria complementar.

**Local e Data:** __________________________, ____ de ______________ de 20____.

| Responsável Técnico (RT) | Ciência do Representante Legal / Direção |
| :--- | :--- |
| __________________________________________ | __________________________________________ |
| Nome: `[Inserir Nome]` | Nome: `[Inserir Nome]` |
| COREN: `[Inserir Registro]` | Cargo: `[Diretor Técnico / Administrativo]` |

---

### ENTREGÁVEL 2: MATRIZ SWOT (FOFA) EXECUTIVA

| **FORÇAS (Interno)** | **FRAQUEZAS (Interno)** |
| :--- | :--- |
| • Barreira física completa entre área suja e limpa já implantada.<br>• Bancada de preparo equipada com lupa 8x e iluminação adequada.<br>• Uso de embalagens com registro na ANVISA.<br>• Rotina diária de Bowie & Dick consolidada.<br>• Duas autoclaves a vácuo operantes. | • Indicador biológico realizado fora da frequência legal (apenas 1x/semana).<br>• Qualificação térmica das autoclaves vencida há 18 meses.<br>• Lavadora ultrassônica sem conector para canulados (exigência Classe II).<br>• Climatização da área suja inoperante há 2 meses.<br>• POPs obsoletos (2019) e fila crônica de caixas cirúrgicas à tarde. |
| **OPORTUNIDADES (Externo)** | **AMEAÇAS (Externo)** |
| • Adequação imediata do protocolo de IB diário com baixo custo operacional.<br>• Mapeamento de horários do Centro Cirúrgico para eliminar gargalo vespertino.<br>• Implantação de calendário preventivo único para calibrações e qualificações.<br>• Padronização da equipe com a revisão dos POPs. | • Risco de interdição parcial ou autuação pela Vigilância Sanitária.<br>• Risco elevado de Infecção Relacionada à Assistência à Saúde (IRAS) em cirurgias.<br>• Responsabilização ética/jurídica da gestão e do RT caso não haja contenção.<br>• Fragilidade aparente nos contratos de manutenção predial e engenharia clínica. |

---

### ENTREGÁVEL 3: PLANO DE AÇÃO 5W3H

| Horizonte / Prioridade | O quê (What) | Por quê (Why) | Quem (Who) | Onde (Where) | Quando (When) | Como (How) | Quanto custa (How much) | Como mensurar (How to measure) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Imediato (0–30 dias)** | Implantar monitoramento diário com Indicador Biológico (IB) + todas as cargas de implantáveis. | Cumprir Art. 99 da RDC 15/2012 e eliminar risco sanitário crítico. | Enfermeiro RT e Equipe CME | Área Limpa / Esterilização | Imediato (até 48h) | Ajustar rotina, solicitar estoque extra de ampolas de IB e registrar leituras diariamente. | Baixo (insumo de consumo mensal) | 100% dos dias úteis e cargas de implantáveis com registro de IB. |
| **Imediato (0–30 dias)** | Interditar provisoriamente a seladora sem calibração e contratar calibração anual. | Garantir integridade da barreira estéril (RDC 15/2012, Art. 38 e 81). | RT + Engenharia Clínica | Área Limpa | Até 15 dias | Etiquetar seladora como "Em Manutenção", operar apenas com a calibrada e emitir OS de calibração. | Baixo (serviço de calibração) | Certificado de calibração emitido e arquivado. |
| **Imediato (0–30 dias)** | Completar vistoria dos itens marcados como *Pendentes* (Blocos 1 a 6). | Fechar 100% do diagnóstico situacional com evidência documental. | Enfermeiro RT | Toda a CME | Até 15 dias | Aplicar checklist in loco para água, EPIs, área estéril, indicadores químicos e pré-limpeza. | Zero (recurso interno) | 0 itens pendentes na versão revisada do relatório. |
| **Imediato (0–30 dias)** | Reparar ar-condicionado da área suja. | Restaurar conforto térmico e controle ambiental (RDC 15/2012, Art. 48). | Manutenção Predial | Área Suja | Até 30 dias | Abrir chamado emergencial com justificativa sanitária assinada pelo RT e Direção. | Médio (peças/serviço HVAC) | Temperatura e exaustão dentro do padrão registradas diariamente. |
| **Curto/Médio (31–90 dias)** | Realizar qualificação térmica e de desempenho das 2 autoclaves. | Regularizar exigência anual vencida há 18 meses (RDC 15/2012, Art. 37). | Engenharia Clínica / Empresa Terceirizada | Área Limpa | Até 45 dias | Contratar empresa acreditada, agendar parada escalonada das autoclaves e validar laudos. | Médio/Alto (contrato de qualificação) | Laudos de qualificação aprovados para 100% das autoclaves. |
| **Curto/Médio (31–90 dias)** | Adequar ou adquirir conector para canulados na lavadora ultrassônica. | Atender requisito obrigatório de CME Classe II (RDC 15/2012, Art. 67). | RT + Compras / Eng. Clínica | Área Suja | Até 60 dias | Verificar compatibilidade de kit adaptador ou cotar nova lavadora ultrassônica com conectores. | Médio/Alto | Equipamento validado processando 100% dos canulados com fluxo interno. |
| **Curto/Médio (31–90 dias)** | Revisar e atualizar todos os POPs (última versão 2019) e capacitar equipe. | Atender RDC 15/2012 (Art. 24 e 28) e padronizar processos. | Enfermeiro RT | Governança CME | Até 60 dias | Revisar POPs por etapa do fluxo, colher aprovações e realizar treinamento com lista de presença. | Zero (recurso interno) | 100% dos POPs atualizados (ano vigente) e >90% da equipe treinada. |
| **Curto/Médio (31–90 dias)** | Mapear fluxo vespertino e eliminar fila de caixas cirúrgicas à tarde. | Reduzir gargalo operacional e risco de atraso cirúrgico. | RT + Coord. Centro Cirúrgico | Interface CC × CME | Até 60 dias | Medir volume por hora, ajustar grade de ciclos de autoclave e revisar escala do turno da tarde. | Zero a Baixo | Redução do tempo médio de espera na bancada em pelo menos 50%. |
| **Longo Prazo (+90 dias)** | Implantar cronograma anual automatizado de manutenções, calibrações e auditorias internas. | Evitar reincidência de vencimentos (como os 18 meses das autoclaves). | RT + Qualidade / Eng. Clínica | Governança CME | A partir de 90 dias | Criar matriz de vencimentos com alertas de 60 dias de antecedência e auditoria interna anual. | Zero (gestão) | 100% das qualificações/calibrações renovadas antes do vencimento. |