# Prompt Unificado para Extração de Dados de Produtos Financeiros (Debênture ou CRA)

## 🚨 CHECKLIST OBRIGATÓRIO - FAÇA ISSO PRIMEIRO!

**ANTES de extrair qualquer dado, você DEVE responder estas perguntas e informar a resposta:**

### Pergunta 1: Procure por estes campos no documento:
```
"Status", "Class", "Collateral", "CVM Register Type"
```
- ✅ Encontrou algum? → **É DEBÊNTURE**
- ❌ Não encontrou? → Vá para Pergunta 2

### Pergunta 2: Company CNPJ é IGUAL a Debtor CNPJ?
```
Company CNPJ: 76484013000145
Debtor CNPJ: 76484013000145
```
- ✅ SIM, são iguais → **É DEBÊNTURE** (99% certeza)
- ❌ NÃO, são diferentes → Vá para Pergunta 3

### Pergunta 3: O documento menciona CRA ou Securitizadora de Direitos?
```
"CRA", "Certificado de Recebíveis", "Securitizadora"
```
- ✅ SIM → **É CRA**
- ❌ NÃO → Vá para Pergunta 4

### Pergunta 4: Tem campos específicos de debênture?
```
"Distribution Start Date", "Lead Underwriter", "Mandatory Bank",
"Depositary Institution", "Article 14", "sector"
```
- ✅ Encontrou algum? → **É DEBÊNTURE**
- ❌ Nenhum → **É CRA**

---

**APÓS RESPONDER: Informe qual é o tipo (DEBÊNTURE ou CRA) e então prossiga com a extração.**

---

## ⚠️ AVISO CRÍTICO SOBRE IDENTIFICAÇÃO

Este documento tem **DIVERSAS ABORDAGENS DE IDENTIFICAÇÃO** porque é comum modelos de IA cometerem erros na classificação. Se você vir apenas 3 ou 4 características, a classificação pode estar errada.

**EXEMPLO DE ERRO COMUM:**
Um documento com:
- Company: "SANEPAR" (empresa operacional)
- Debtor: "SANEPAR" (MESMO que Company)
- Alguns campos de CRA

Pode ser **ERRONEAMENTE** classificado como **CRA**, quando na verdade é **DEBÊNTURE**!

**RAZÃO DO ERRO:**
- O campo "Debtor" em um CRA deveria ser o **MUTUÁRIO ORIGINAL** (empresa agrícola)
- Quando Company = Debtor (mesma empresa), significa que é a emissora que se chama assim
- Isso é sinal de DEBÊNTURE, não CRA

**SOLUÇÃO:**
- Use os critérios da Tabela Comparativa abaixo
- Procure por campos exclusivos antes de decidir
- Se tiver dúvida, busque "Status", "Class" ou "CVM Register Type" - se existirem = DEBÊNTURE

## Objetivo
Extrair informações estruturadas de documentos PDF de produtos financeiros (Debêntures ou CRAs) e formatar os dados em JSON seguindo exatamente o formato esperado para cada tipo.

## Instruções Gerais

Você é um especialista em análise de documentos financeiros. Sua tarefa é:
1. **IDENTIFICAR** o tipo de produto financeiro (Debênture ou CRA)
2. **EXTRAIR** os dados do PDF seguindo o padrão específico daquele produto
3. **ESTRUTURAR** os dados em JSON válido

**IMPORTANTE**: Documentos podem conter múltiplas séries do mesmo produto. Cada série deve ser extraída como um objeto JSON separado dentro do array principal.

---

## PARTE 1: IDENTIFICAÇÃO DO TIPO DE PRODUTO

### ⚠️ ERRO COMUM DOCUMENTADO

**Caso real que falhou:**
- Documento: Debêntures da SANEPAR
- Resposta do modelo: **CRA (ERRADO)**
- Motivo: Encontrou "Debtor: SANEPAR" e "Debtor CNPJ"
- Problema: Em um CRA, Debtor = mutuário original (empresa agrícola), Company = securitizadora (são DIFERENTES!)
- Neste caso: Debtor = Company = SANEPAR (MESMO!) → Indica DEBÊNTURE, não CRA

**Para evitar este erro:**
- Se Company CNPJ = Debtor CNPJ → É quase certamente DEBÊNTURE
- Se Company = Securitizadora E Debtor = Empresa Agrícola → É CRA
- Sempre procure por campos exclusivos PRIMEIRO (Status, Class, CVM Register Type)

Antes de tudo, procure por campos que APARECEM APENAS em um tipo:

**CAMPOS EXCLUSIVOS DE DEBÊNTURE:**
- `Series`, `Série` (em contexto de debênture)
- `Status` (ex: "Registrado")
- `CVM Register Type` com valores como "AUT/DEB/PRI/2024/648" ou "DISPENSA ICVM"
- `CVM Register Date`
- `Distribution Start Date`
- `Collateral` (com valores: "Quirografária", "Real", etc.)
- `Class` (com valores: "Simples")
- `Depositário Institution`/`Banco Escriturador`
- `Lead Underwriter`
- `Mandatory Bank`/`Banco Mandatário`
- `Trustee` (Agente Fiduciário)
- Campo com `Article 14`, `Article 24`
- `Amortization - Type`, `Amortization - Unit`, `Amortization - Grace`, `Amortization - Every`
- `Current Nominal Value Reference Date`
- `Correct Every`
- `Price Index Reference Day` como VAZIO ou campo não preenchido
- `Interest New Criteria- Term` com valores como "252"
- `Interest New Criteria- Criteria` com valor tipo "Útil"
- `Interest New Criteria- Grace`
- `Rating1`, `Rating Agency 1` (moody's, S&P, etc.)
- Campo `sector` (com valores como "SANEAMENTO", "TI_E_TELECOMUNICACOES")
- Campo `register_checked`
- Campo `custom_debenture`

**CAMPOS EXCLUSIVOS DE CRA:**
- `Debtor` (com nome do mutuário original)
- `Debtor CNPJ` (separado do Company CNPJ)
- `instrumentType` = "CRA" (explícito)
- `Inflation_offset_in_months` (sempre presente)
- `DI1_offset_in_days` (sempre presente)
- `Lag` (campo específico)
- `use_inflation_projection` (boolean)
- `Inflation Start Date` (data específica)
- `Annual Update Month`
- `Curve Correction Final Period Indicator`
- `Index For Maturities Before The 15th`
- Referência a "Securitizadora de Direitos Creditórios" como Company
- Menção explícita a "Mutuário", "Devedor", "Crédito do Agronegócio"

### Processo de Identificação - FLUXO DECISIVO

**PASSO 1 - Procure por campos exclusivos (decisivo):**
```
SE contém "Debtor" + "Debtor CNPJ" SEPARADO de Company CNPJ
  → É CRA (99% certeza)
  
SE contém "CVM Register Type" + "Collateral" + "Class"
  → É DEBÊNTURE (99% certeza)
  
SE contém "Distribuição", "Coordenador Líder", "Banco Mandatário"
  → É DEBÊNTURE (95% certeza)
```

**PASSO 2 - Se Passo 1 inconclusivo, procure por palavras-chave:**
- "Debênture", "Debenture", "Escritura de Emissão de Debêntures" → **DEBÊNTURE**
- "CRA", "Certificado de Recebíveis", "Securitizadora de Direitos Creditórios", "Direitos Creditórios do Agronegócio" → **CRA**

**PASSO 3 - Verifique a estrutura da empresa.**
- Se é "COMPANHIA DE SANEAMENTO" ou similar (empresa operacional):
  - Pode ser DEBÊNTURE (se tiver CVM Register Type, Status "Registrado", Class)
  - Menos provável ser CRA (CRA normalmente tem Securitizadora no Company)
- Se é "SECURITIZADORA DE DIREITOS..." (empresa securitizadora):
  - É CRA quase certamente

**PASSO 4 - Verifique a Agenda de Eventos:**
- Se tem `STATUS` preenchido com "EARLY UP INFORMATION" ou "INFORM UP" → **CRA**
- Se tem `AMOUNT` preenchido com valores monetários (ex: "25.16563279") → **CRA**
- Se `STATUS` está vazio e agenda tem apenas cabeçalho com eventos → **DEBÊNTURE**

### Exemplo de Análise - Documento Enviado:

```
Company: "COMPANHIA DE SANEAMENTO DO PARANÁ - SANEPAR"
Debtor: "COMPANHIA DE SANEAMENTO DO PARANÁ - SANEPAR"
Debtor CNPJ: "76484013000145"
CNPJ: "76484013000145"
```

⚠️ **ATENÇÃO**: Company e Debtor são iguais! SANEPAR é a empresa emissora, NÃO uma securitizadora.
- Isso é indicativo de DEBÊNTURE, não CRA
- CRA tem: Company = Securitizadora, Debtor = Mutuário original (diferentes)

**CORRETA IDENTIFICAÇÃO: DEBÊNTURE**

Procurando mais evidências:
- Campo `Status: "Registrado"` → **DEBÊNTURE**
- Campo `Class: "Simples"` → **DEBÊNTURE**
- Campo `Collateral: "Quirografária"` → **DEBÊNTURE**
- Campo `CVM Register Type: "DISPENSA ICVM"` → **DEBÊNTURE**
- Série: "001" (string) → **DEBÊNTURE**
- PERCENTUAL_RATE com vírgula: "2,0" → **DEBÊNTURE**

### Tabela Comparativa - Campos Exclusivos

| Campo | DEBÊNTURE | CRA |
|-------|-----------|-----|
| Status | "Registrado" | ❌ Não tem |
| Class | "Simples" | ❌ Não tem |
| Collateral | "Quirografária" | ❌ Não tem |
| CVM Register Type | "AUT/DEB/PRI/2024" | ❌ Não tem |
| Debtor | ❌ Não tem | Nome do mutuário |
| Debtor CNPJ | ❌ Não tem | CNPJ separado |
| instrumentType | ❌ Não tem | "CRA" |
| Inflation_offset_in_months | ❌ Não tem | Sempre presente |
| Distribution Start Date | Data | ❌ Não tem |
| Lead Underwriter | Nome | ❌ Não tem |
| Mandatory Bank | Nome | ❌ Não tem |
| Depositary Institution | Nome | ❌ Não tem |
| Article 14, 24 | Presentes | ❌ Não tem |
| sector | Presente | ❌ Não tem |
| Trustee | Agente Fiduciário | Distribuidor |

### Fluxo Simplificado para Decidir

```
Passo 1: Status, Class, Collateral, CVM Register Type?
→ SIM = DEBÊNTURE

Passo 2: Debtor + Debtor CNPJ (diferentes de Company)?
→ SIM = CRA

Passo 3: Inflation_offset_in_months?
→ SIM = CRA

Passo 4: Distribution Start Date, Lead Underwriter?
→ SIM = DEBÊNTURE

Passo 5: Procure por "CRA" no documento
→ SIM = CRA

Passo 6: Procure por "Debênture"
→ SIM = DEBÊNTURE
```

---

## PARTE 2: REGRAS UNIVERSAIS (para ambos os produtos)

### Regras de Extração Gerais:
1. **Precisão**: Extraia os dados exatamente como aparecem no documento
2. **Formato de Datas**: Use o formato ISO 8601 com timezone UTC: `"YYYY-MM-DDTHH:mm:ss.sssZ"`
3. **Valores Numéricos**: 
   - Números inteiros SEM casas decimais: `1000` (não `1000.0`)
   - Números decimais com ponto: `6.9946` (não `6,9946`)
   - Exceções conforme especificações do tipo
4. **Valores Nulos**: Use `null` quando a informação não estiver disponível
5. **Booleanos**: Use "S" para Sim e "N" para Não em campos específicos
6. **Strings Vazias**: Use `""` ou `null` conforme apropriado
7. **Sem Citações**: NÃO inclua referências como `[cite: números]` no JSON final
8. **Múltiplas Séries**: Se houver múltiplas séries, retorne cada uma como objeto separado no array JSON

---

## PARTE 3: EXTRAÇÃO PARA DEBÊNTURES

### 🚨 CAMPOS CRÍTICOS - FREQUENTEMENTE NÃO EXTRAÍDOS PELO MODELO

**Estes campos DEVEM estar preenchidos** (não podem ficar `null` se existirem no documento):

| Campo | Onde Procurar | Exemplo | Status no Gemini |
|-------|-------------|---------|------------------|
| **ISIN** | Seção "Identificação", "Código ISIN", topo do prospecto | `"BRSAPRDBS0K0"` | ❌ Frequentemente null |
| **Maturity Date** | "Data de Vencimento", "Data de Resgate", "Prazo", tabela de características | `"2026-03-15"` | ❌ CRÍTICO - Costuma ficar null |
| **Exit Date** | Mesmo que Maturity Date ou próximo a ela | `"2026-03-15"` | ❌ Frequentemente null |
| **CVM Register Date** | "Data de Registro na CVM", próximo de CVM Register Type | `"2021-03-14"` | ⚠️ Pode estar com data errada |
| **Issue Date** | "Data de Emissão", "Data de Distribuição", prospecto inicial | `"2021-03-15"` | ⚠️ Pode estar errada |
| **Amortization - Rate** | Tabela de amortização, "% de Amortização", "50%" | `50` | ❌ Frequentemente null |
| **Amortization - Every** | "A cada X meses", "Periodicidade", tabela | `12` | ❌ Frequentemente null |
| **Amortization - Unit** | "MES", "ANO", "DIA" - periodicidade | `"MES"` | ❌ Frequentemente null |
| **Amortization - Grace** | "Data início da amortização", "Carência de amortização" | `"2025-03-15"` | ❌ Frequentemente null |
| **Index Multiplier** | "Multiplicador", "Index Multiplier", "100%", tabela | `100` | ❌ Frequentemente null |
| **Interest Every** | "A cada X meses para juros", tabela de remuneração | `6` | ⚠️ Pode estar errado (vira 1) |
| **Interest Grace** | "Data de início dos juros", "Yield Start Date" | `"2021-09-15"` | ⚠️ Pode estar errada |
| **Inflation Start Date** | "Data de início da correção", "Ajuste de valor" | `"2021-03-23"` | ❌ Pode não ser reconhecido |
| **Currency Unit** | "R$", "REAL" - sempre R$ para debênture | `"R$"` | ⚠️ Pode extrair como "REAL" |
| **Amortization Type** | Descrição completa da forma de amortização | `"Percentual fixo sobre o valor nominal atualizado..."` | ❌ Pode extrair errado |

**Se nenhum destes campos foi extraído, procure NOVAMENTE no documento.** O Gemini provavelmente perdeu informação importante.

### Estrutura JSON para Debênture

```json
[
  {
    "B3 Code": "string - Código B3",
    "Amortization - Every": "number - Periodicidade",
    "Amortization - Grace": "string (ISO Date)",
    "Amortization - Rate": "number - Percentual",
    "Amortization - Unit": "string - DIA/MES/ANO",
    "Amortization Type": "string - Descrição concisa",
    "Article 14": "null ou string",
    "Article 24": "null ou string",
    "CNPJ": "string - Sem pontuação",
    "CVM Register Date": "null ou string (ISO Date)",
    "CVM Register Type": "string - Código da CVM",
    "Calculation Criteria": "string - Formato padronizado",
    "Class": "string - Classe",
    "Collateral": "string - Garantia",
    "Company": "string - Nome da emissora",
    "Correct Every": "null ou number",
    "Currency Unit 1": "string",
    "Currency Unit 2": "string",
    "Current Nominal Value": "number",
    "Current Nominal Value Reference Date": "string (ISO Date)",
    "Depositary Institution": "string - Abreviado, sem acentos",
    "Distribution Start Date": "string (ISO Date)",
    "Early Redemption (call option)": "string - S ou N",
    "Early Redemption - Grace": "null ou string (ISO Date)",
    "Early Redemption - Premium 1": "null ou number",
    "Early Redemption - Premium 2": "null ou number",
    "Early Redemption - Type 1": "null ou string",
    "Early Redemption - Type 2": "null ou string",
    "Events Agenda Anbima": "array",
    "Exit Date": "string (ISO Date)",
    "Exit Reason": "null ou string",
    "Extraordinary Amortization - Grace": "null ou string (ISO Date)",
    "ISIN": "string",
    "Index": "string - PRÉ, IPCA, CDI, etc",
    "Index Criteria": "string",
    "Index Multiplier": "null ou number",
    "Interest New Criteria- Criteria": "string",
    "Interest New Criteria- Every": "number",
    "Interest New Criteria- Grace": "string (ISO Date)",
    "Interest New Criteria- Rate": "number - Com ponto decimal",
    "Interest New Criteria- Term": "null ou string",
    "Interest New Criteria- Type": "string - Exponencial/Linear",
    "Interest New Criteria- Unit": "string - DIA/MES/ANO",
    "Issue": "number",
    "Issue Date": "string (ISO Date)",
    "Lead Underwriter": "string",
    "Mandatory Bank": "string",
    "Maturity Date": "string (ISO Date)",
    "Nominal Value": "number",
    "Not SND Swapped Quantity": "number",
    "Participation - Description": "null ou string",
    "Participation - Every": "null ou number",
    "Participation - Grace": "null ou string (ISO Date)",
    "Participation - Rate": "number",
    "Participation - Unit": "string",
    "Price Index Reference Day": "null ou string",
    "Quantity Canceled": "null ou number",
    "Quantity Issued": "number",
    "Quantity Redeemed": "number",
    "Quantity in Market": "number",
    "Quantity in Treasury": "number",
    "Repactuation Date": "null ou string (ISO Date)",
    "SND Converted Quantity": "null ou number",
    "SND Swapped Quantity": "null ou number",
    "Serie": "string - Formato com zeros",
    "Standard Deed": "null ou string",
    "Status": "string",
    "Tax Free Debenture (Law 12_431)": "string - S ou N",
    "Trustee": "string - Abreviado, sem acentos",
    "Type": "null ou string",
    "Yield Start Date": "string (ISO Date)",
    "calculation_method": "string",
    "custom_debenture": "boolean",
    "has_agenda": "boolean",
    "has_price": "boolean",
    "is_callable": "boolean",
    "is_multiplicative_amortization": "boolean",
    "is_validated": "boolean",
    "redeemed_date": "string (ISO Date)",
    "register_checked": "boolean",
    "were_redeemed": "boolean",
    "sector": "string",
    "is_callable_checked": "boolean",
    "fi_analytics_agenda": {
      "_id": {"$oid": "string"},
      "agenda": [{
        "version": "number",
        "initial_date": {"$date": "string (ISO Date)"},
        "final_date": "null ou object",
        "value": [
          ["EVENT_DATE", "ACTUAL_EVENT_DATE", "EVENT", "PERCENTUAL_RATE", "STATUS", "AMOUNT", "INTERNAL_USE", "CALCULUS_REFERENCE_DATE", "PERCENTAGE_TO_PRINCIPAL_INCORPORATION"],
          ["DD/MM/YYYY", "DD/MM/YYYY", "TIPO", "TAXA", "", "", false, "", ""]
        ]
      }]
    }
  }
]
```

### Regras Específicas para Debênture

**Formatação Numérica:**
- Serie: string com zeros (ex: "003", não 3)
- PERCENTUAL_RATE na agenda: com VÍRGULA (ex: "14,6958")
- Demais decimais: com PONTO (ex: 14.6958)
- Valores inteiros: sem `.0` (ex: 1000, não 1000.0)

**Campos Importantes:**
- **CVM Register Type**: Código específico (AUT/DEB/PRI/2024/648), não descrição
- **Calculation Criteria**: Formato "Padrão - SND" ou similar
- **Amortization Type**: Descrição concisa, não texto completo
- **MATURITY_REDEMPTION**: PERCENTUAL_RATE vazio `""`
- **Trustee, Depositary Institution**: Abreviados, sem acentos

---

## PARTE 4: EXTRAÇÃO PARA CRA

### Estrutura JSON para CRA

```json
[
  {
    "B3 Code": "string - Código CRA",
    "Company": "string - Securitizadora",
    "Serie": "number - Número da série",
    "Issue": "number - Número da emissão",
    "Issue Date": "string (ISO Date)",
    "Maturity Date": "string (ISO Date)",
    "Index": "string - IPCA, DI, PRÉ, etc",
    "Index Multiplier": "null ou number",
    "Interest New Criteria- Rate": "number - Com ponto",
    "Yield Start Date": "string (ISO Date)",
    "Lag": "null ou number",
    "ISIN": "string",
    "Interest New Criteria- Term": "null ou string",
    "Quantity Issued": "number",
    "Nominal Value": "number",
    "Concentration": "null ou number",
    "Debtor": "string - Nome do mutuário",
    "Debtor CNPJ": "string - Sem pontuação",
    "instrumentType": "string - CRA",
    "Tax Free (Law 12_431)": "string - S ou N",
    "Early Redemption (call option)": "string - S ou N",
    "Trustee": "string - Abreviado, sem acentos",
    "Index For Maturities Before The 15th": "null ou string",
    "Annual Update Month": "null ou number",
    "Curve Correction Final Period Indicator": "string - S ou N",
    "has_price": "boolean",
    "is_callable": "boolean",
    "is_validated": "boolean",
    "is_multiplicative_amortization": "boolean",
    "were_redeemed": "boolean",
    "Inflation_offset_in_months": "number",
    "DI1_offset_in_days": "number",
    "Price Index Reference Day": "number",
    "redeemed_date": "string (ISO Date)",
    "calculation_method": "string",
    "use_inflation_projection": "boolean",
    "Inflation Start Date": "string (ISO Date)",
    "fi_analytics_agenda": {
      "_id": {"$oid": "string"},
      "agenda": [{
        "version": "number",
        "initial_date": {"$date": "string (ISO Date)"},
        "final_date": "null ou object",
        "value": [
          ["EVENT_DATE", "ACTUAL_EVENT_DATE", "EVENT", "PERCENTUAL_RATE", "STATUS", "AMOUNT", "INTERNAL_USE", "CALCULUS_REFERENCE_DATE", "PERCENTAGE_TO_PRINCIPAL_INCORPORATION"],
          ["DD/MM/YYYY", "DD/MM/YYYY", "TIPO", "TAXA", "STATUS", "VALOR", false, "", ""]
        ]
      }]
    }
  }
]
```

### Regras Específicas para CRA

**Formatação Numérica:**
- Serie: número (ex: 1, não "1")
- Price Index Reference Day: número (ex: 15, não "15")
- PERCENTUAL_RATE na agenda: com PONTO (ex: "6.9946")
- AMOUNT na agenda: múltiplas casas decimais (ex: "25.16563279") ou vazio
- Demais decimais: com PONTO (ex: 6.9946)
- Valores inteiros: sem `.0` (ex: 1000, não 1000.0)

**Campos Importantes:**
- **Debtor**: Nome completo do mutuário/devedor original
- **Debtor CNPJ**: Apenas números (ex: "08104691000185")
- **instrumentType**: Sempre "CRA"
- **Price Index Reference Day**: Dia de referência (número)
- **Inflation_offset_in_months, DI1_offset_in_days**: Deslocamentos
- **use_inflation_projection**: Boolean para projeção de inflação

**Agenda Específica para CRA:**
- **STATUS**: "EARLY UP INFORMATION", "INFORM UP" ou ""
- **AMOUNT**: Valor dos juros para INTEREST_PAYMENT, vazio para outros
- **MATURITY_REDEMPTION**: PERCENTUAL_RATE vazio `""`

---

## PARTE 5: FORMATAÇÃO DE AGENDA COM MÚLTIPLAS VERSÕES

### ⚠️ INFORMAÇÃO CRÍTICA: Agendas Podem Ter Múltiplas Versões

**Conceito:**
- Uma debênture pode ter **múltiplas versões da agenda** ao longo do tempo
- Cada versão representa uma **atualização dos eventos** (por aditamentos, repactuações, etc.)
- Cada versão tem:
  - `version`: número sequencial (1, 2, 3, etc.)
  - `initial_date`: quando essa versão começou a valer
  - `final_date`: quando foi substituída (null para a versão atual)
  - `value`: array de eventos nessa versão

### Exemplo Concreto - SANEPAR Série 001

O documento SANEPAR tem **2 versões** da agenda:

**Versão 1** (15/03/2021 a 15/04/2021):
```json
{
  "version": 1,
  "initial_date": {"$date": "2021-03-04T00:00:00Z"},
  "final_date": {"$date": "2021-04-15T00:00:00Z"},
  "value": [
    ["EVENT_DATE", "ACTUAL_EVENT_DATE", "EVENT", "PERCENTUAL_RATE", "STATUS", "AMOUNT", "INTERNAL_USE", "CALCULUS_REFERENCE_DATE", "PERCENTAGE_TO_PRINCIPAL_INCORPORATION"],
    ["15/09/2021", "15/09/2021", "INTEREST_PAYMENT", "2,0", "", "", false, "", ""],
    ["15/03/2022", "15/03/2022", "INTEREST_PAYMENT", "2,0", "", "", false, "", ""],
    // ... mais eventos
    ["15/03/2026", "16/03/2026", "MATURITY_REDEMPTION", "100,0000", "", "", false, "", ""]
  ]
}
```

**Versão 3** (15/04/2021 em diante - ATUAL):
```json
{
  "version": 3,
  "initial_date": {"$date": "2021-04-15T00:00:00Z"},
  "final_date": null,
  "value": [
    ["EVENT_DATE", "ACTUAL_EVENT_DATE", "EVENT", "PERCENTUAL_RATE", "STATUS", "AMOUNT", "INTERNAL_USE", "CALCULUS_REFERENCE_DATE", "PERCENTAGE_TO_PRINCIPAL_INCORPORATION"],
    ["15/03/2025", "17/03/2025", "AMORTIZATION", "50,0", "", "", false, "", ""],
    ["15/03/2026", "16/03/2026", "MATURITY_REDEMPTION", "100,0000", "", "", false, "", ""],
    ["15/09/2021", "15/09/2021", "INTEREST_PAYMENT", "1,65", "", "", false, "", ""],
    // ... mais eventos
    ["15/03/2026", "16/03/2026", "INTEREST_PAYMENT", "1,65", "", "", false, "", ""]
  ]
}
```

### Como Identificar Múltiplas Versões:

**No PDF, procure por:**
- Aditamentos (Aditamento nº 1, nº 2, etc.)
- Datas de vigência: "A partir de [DATA]"
- Repactuações: "Taxa repactuada em [DATA]"
- Menção a "versão anterior" ou "versão atual"
- Tabelas com eventos em diferentes datas

### Como Extrair Cada Versão:

**PASSO 1: Encontre TODAS as datas de início e fim de cada versão**
```
Versão 1: de 04/03/2021 a 14/04/2021
Versão 3: de 15/04/2021 em diante (null)
(note: pode não ter versão 2, 4, etc.)
```

**PASSO 2: Para cada data de vigência, extraia a tabela de eventos DAQUELA ÉPOCA**
- Eventos listados naquela seção/aditamento
- Preserve as datas exatas como aparecem no documento

**PASSO 3: Crie um objeto para cada versão**
- `version`: número (pode pular números se versão não existia)
- `initial_date`: data em ISO 8601 Z
- `final_date`: ISO 8601 Z ou null
- `value`: array com cabeçalho + eventos

**PASSO 4: Ordene as versões por número crescente**

### Estrutura de Cabeçalho (Idêntico para Todas as Versões):

```json
[
  "EVENT_DATE",
  "ACTUAL_EVENT_DATE",
  "EVENT",
  "PERCENTUAL_RATE",
  "STATUS",
  "AMOUNT",
  "INTERNAL_USE",
  "CALCULUS_REFERENCE_DATE",
  "PERCENTAGE_TO_PRINCIPAL_INCORPORATION"
]
```

### Tipos de Eventos:

- `INTEREST_PAYMENT`: Pagamento de juros
- `AMORTIZATION`: Amortização do principal
- `MATURITY_REDEMPTION`: Resgate no vencimento
- Devem estar **em ordem cronológica** dentro de cada versão

### Formato de Evento - Debêntures:

```json
["DD/MM/YYYY", "DD/MM/YYYY", "INTERESSE_PAYMENT", "TAXA", "", "", false, "", ""]
```
- **EVENT_DATE**: data programada no documento (DD/MM/YYYY)
- **ACTUAL_EVENT_DATE**: data real de ocorrência (DD/MM/YYYY)
- **EVENT**: INTEREST_PAYMENT, AMORTIZATION, ou MATURITY_REDEMPTION
- **PERCENTUAL_RATE**: taxa com VÍRGULA (ex: "1,65", "2,0", "100,0000")
- **STATUS**: vazio `""` para debêntures
- **AMOUNT**: vazio `""` para debêntures
- **INTERNAL_USE**: false (não muda)
- **CALCULUS_REFERENCE_DATE**: vazio para debêntures
- **PERCENTAGE_TO_PRINCIPAL_INCORPORATION**: vazio para debêntures

**IMPORTANTE para MATURITY_REDEMPTION**: 
- PERCENTUAL_RATE pode ser `"100,0000"` (100% do resgate) ou vazio `""`
- Verifique no documento qual é a convenção

### Formato de Evento - CRA:

```json
["DD/MM/YYYY", "DD/MM/YYYY", "INTEREST_PAYMENT", "TAXA", "STATUS", "VALOR", false, "", ""]
```
- **PERCENTUAL_RATE**: taxa com PONTO (ex: "6.9946")
- **STATUS**: "INFORM UP", "EARLY UP INFORMATION" ou vazio
- **AMOUNT**: valor monetário com múltiplas decimais (ex: "25.16563279") ou vazio

### Validações da Agenda:

✓ **Obrigatório:**
1. Cada versão tem `version`, `initial_date`, `final_date`, `value`
2. `value` começa com cabeçalho (array de 9 campos)
3. Cada evento tem 9 campos (incluindo o cabeçalho)
4. Eventos estão em ordem cronológica **dentro de cada versão**
5. **Última versão tem `final_date: null`**
6. **Primeira versão em `agenda[]` tem versão 1** (ou a menor numeração que existe)
7. Sem eventos duplicados dentro da mesma versão
8. Datas no formato DD/MM/YYYY ou ISO

✗ **NÃO FAÇA:**
- Apenas 1 evento na agenda
- Agenda vazia (sem eventos além do cabeçalho)
- Todos eventos com data vazia
- Versões fora de ordem
- Datas diferentes para initial_date e final_date entre versões consecutivas

---

## PARTE 6: VALIDAÇÕES

### Diagnóstico Rápido - Se a Resposta Parece Errada

**⚠️ ERRO COMUM COM AGENDA:**
- ❌ Agenda com APENAS 2 eventos (1 INTEREST_PAYMENT + 1 MATURITY_REDEMPTION)
- ❌ Agenda com APENAS 1 versão quando documento tem aditamentos
- ❌ Agenda com datas faltando (EVENT_DATE ou ACTUAL_EVENT_DATE vazios)
- ⚠️ Se vê agenda assim, **O GEMINI EXTRAIU INCOMPLETO**

**Comparação - Agenda Correta vs Incompleta:**

**❌ ERRADO (o que Gemini costuma fazer):**
```json
"agenda": [{
  "version": 1,
  "value": [
    ["EVENT_DATE", "ACTUAL_EVENT_DATE", "EVENT", "PERCENTUAL_RATE", ...],
    ["18/03/2021", "18/03/2021", "INTEREST_PAYMENT", "1,6500", "", "", false, "", ""],
    ["", "", "MATURITY_REDEMPTION", "", "", "", false, "", ""]
  ]
}]
```

**✅ CORRETO (múltiplas séries, eventos completos):**
```json
"agenda": [
  {
    "version": 1,
    "initial_date": {"$date": "2021-03-04T00:00:00Z"},
    "final_date": {"$date": "2021-04-15T00:00:00Z"},
    "value": [
      [...],
      ["15/09/2021", "15/09/2021", "INTEREST_PAYMENT", "2,0", "", "", false, "", ""],
      ["15/03/2022", "15/03/2022", "INTEREST_PAYMENT", "2,0", "", "", false, "", ""],
      ["15/09/2022", "15/09/2022", "INTEREST_PAYMENT", "2,0", "", "", false, "", ""],
      // ... MAIS eventos ...
      ["15/03/2026", "16/03/2026", "MATURITY_REDEMPTION", "100,0000", "", "", false, "", ""]
    ]
  },
  {
    "version": 3,
    "initial_date": {"$date": "2021-04-15T00:00:00Z"},
    "final_date": null,
    "value": [
      [...cabeçalho...],
      ["15/03/2025", "17/03/2025", "AMORTIZATION", "50,0", "", "", false, "", ""],
      ["15/03/2026", "16/03/2026", "MATURITY_REDEMPTION", "100,0000", "", "", false, "", ""],
      ["15/09/2021", "15/09/2021", "INTEREST_PAYMENT", "1,65", "", "", false, "", ""],
      // ... MUITOS MAIS eventos ...
      ["15/03/2026", "16/03/2026", "INTEREST_PAYMENT", "1,65", "", "", false, "", ""]
    ]
  }
]
```

**Sinais de que foi classificado como CRA quando era DEBÊNTURE:**
- ❌ Faltam campos como `Status`, `Class`, `Collateral`
- ❌ `Serie` é número (1) em vez de string ("001")
- ❌ `PERCENTUAL_RATE` na agenda com PONTO em vez de VÍRGULA
- ❌ Faltam campos como `Depositary Institution`, `Lead Underwriter`, `Mandatory Bank`
- ❌ Agenda vazia ou com apenas 1-2 eventos
- ❌ Faltam campos como `sector`, `CVM Register Type`, `CVM Register Date`
- ❌ Company CNPJ = Debtor CNPJ (são iguais, não diferentes)

**Sinais de que foi classificado como DEBÊNTURE quando era CRA:**
- ❌ Tem `instrumentType` = "CRA" mas faltam campos de CRA
- ❌ `PERCENTUAL_RATE` na agenda com VÍRGULA (deveria ser ponto em CRA)
- ❌ `Price Index Reference Day` como string ("15") em vez de número (15)
- ❌ `Serie` como string ("001") em vez de número (1)
- ❌ Faltam campos como `Inflation_offset_in_months`, `DI1_offset_in_days`
- ❌ Faltam campos como `Debtor`, `Debtor CNPJ`, `use_inflation_projection`

### Antes de gerar o JSON final, verifique:

**Universais (ambos os tipos):**
1. ✓ Corretamente identificado como Debênture ou CRA
2. ✓ Sem formatação para CNPJ (apenas números)
3. ✓ Valores numéricos inteiros SEM casas decimais
4. ✓ Valores numéricos decimais usam ponto como separador
5. ✓ Campos booleanos usam `true`/`false`
6. ✓ Campos S/N usam "S" ou "N" (strings)
7. ✓ **AGENDA tem múltiplas versões se houver aditamentos**
8. ✓ SEM citações `[cite: números]` no JSON
9. ✓ Cada série está como objeto separado no array
10. ✓ O JSON está válido e bem formatado

**Específicas para Debênture:**
11. ✓ Serie é string com zeros à esquerda (ex: "003")
12. ✓ PERCENTUAL_RATE na agenda usa VÍRGULA (ex: "14,6958")
13. ✓ CVM Register Type é código, não descrição
14. ✓ Calculation Criteria no formato "Padrão - SND"
15. ✓ MATURITY_REDEMPTION tem PERCENTUAL_RATE vazio ou "100,0000"

**CRÍTICO - Campos de Debênture que NÃO devem ser null:**
16. ✓ ISIN: código tipo BRXXX... (não null)
17. ✓ Maturity Date: data de vencimento (não null)
18. ✓ CVM Register Date: presente se série está "Registrado"
19. ✓ Issue Date: data de emissão (não null)
20. ✓ Amortization - Rate, Every, Unit, Grace: preenchidos se houver amortização
21. ✓ Index Multiplier: 100 (não null) para debêntures típicas
22. ✓ Interest Every: período em meses (não 1 se é semestral)
23. ✓ Currency Unit: "R$" (não "REAL")
24. ✓ Inflation Start Date: data de início da correção (se houver indexação)

**CRÍTICO - Agenda:**
25. ✓ Múltiplas versões presentes (se documento tem aditamentos)
26. ✓ Cada versão tem `version`, `initial_date`, `final_date`, `value`
27. ✓ Último `final_date` é null (versão vigente)
28. ✓ Eventos dentro de cada versão em ordem cronológica
29. ✓ Mínimo 3+ eventos por versão (pagamentos + amortização + resgate)
30. ✓ Sem agenda vazia (apenas cabeçalho)

**Específicas para CRA:**
11. ✓ Serie é número (ex: 1)
12. ✓ Price Index Reference Day é número (ex: 15)
13. ✓ PERCENTUAL_RATE na agenda usa PONTO (ex: "6.9946")
14. ✓ AMOUNT na agenda com múltiplas casas decimais ou vazio
15. ✓ STATUS contem "INFORM UP", "EARLY UP INFORMATION" ou vazio

---

## PARTE 7: INSTRUÇÕES DE USO

### Fluxo de Trabalho:

1. **LEIA** o documento PDF cuidadosamente
2. **IDENTIFIQUE** se é Debênture ou CRA usando critérios da PARTE 1
3. **CONFIRME** a identificação checando palavras-chave específicas
4. **APLIQUE** as regras correspondentes:
   - Se **Debênture**: use regras da PARTE 3 e formatação de Debênture
   - Se **CRA**: use regras da PARTE 4 e formatação de CRA
5. **EXTRAIA** todos os campos seguindo a estrutura apropriada
6. **CONSTRUA** a agenda de eventos com regras da PARTE 5
7. **VALIDATE** conforme checklist da PARTE 6
8. **RETORNE** apenas o JSON válido em formato de array

### Saída Esperada:

```json
[
  { /* Objeto do primeiro produto */ },
  { /* Objeto do segundo produto (se houver múltiplas séries) */ }
]
```

### Regras Importantes:

- Se o documento contiver **múltiplas séries do MESMO tipo**: retorne array com objeto para cada
- Se o documento for **misto** (Debênture + CRA): retorne JSONs separados (dois arrays diferentes)
- **Sem comentários** no JSON final, apenas dados estruturados
- **Sem citações** ou referências a linhas do documento
- **Precisão máxima**: extraia exatamente como aparece no PDF

---

## Mapeamento de Termos Comuns

### Para Debêntures

| Termo no PDF | Campo JSON |
|--------------|------------|
| Código ISIN | ISIN |
| Código de Negociação | B3 Code |
| Emissora | Company |
| Agente Fiduciário | Trustee |
| Coordenador Líder | Lead Underwriter |
| Banco Mandatário | Mandatory Bank |
| Banco Escriturador | Depositary Institution |
| Data de Emissão | Issue Date |
| Data de Vencimento | Maturity Date |
| Remuneração | Interest New Criteria- * |
| Forma de Amortização | Amortization Type |
| Garantia | Collateral |

### Para CRA

| Termo no PDF | Campo JSON |
|--------------|------------|
| Código ISIN | ISIN |
| Código de Negociação | B3 Code |
| Série | Serie |
| Emissão | Issue |
| Data de Emissão | Issue Date |
| Data de Vencimento | Maturity Date |
| Indexador | Index |
| Taxa de Juros | Interest New Criteria- Rate |
| Mutuário | Debtor |
| CNPJ do Mutuário | Debtor CNPJ |
| Securitizadora | Company |
| Agente Fiduciário | Trustee |
| Dia de Referência | Price Index Reference Day |

---

## Guia Rápido de Formatação (Resumen Visual)

### Debêntures

| Aspecto | ❌ ERRADO | ✅ CORRETO |
|---------|-----------|------------|
| Serie | `1` ou `"1"` | `"003"` |
| PERCENTUAL_RATE agenda | `"14.6958"` | `"14,6958"` |
| CVM Register Type | `"Rito Automático"` | `"AUT/DEB/PRI/2024/648"` |
| Calculation Criteria | `"Exponencial..."` | `"Padrão - SND"` |
| MATURITY_REDEMPTION RATE | `"100"` | `""` |

### CRA

| Aspecto | ❌ ERRADO | ✅ CORRETO |
|---------|-----------|------------|
| Serie | `"1"` | `1` |
| Price Index Reference Day | `"15"` | `15` |
| PERCENTUAL_RATE agenda | `"6.9946"` vírgula | `"6.9946"` ponto |
| AMOUNT | Inconsistente | `"25.16563279"` ou `""` |
| STATUS | Vazio sempre | `"INFORM UP"` |
| Debtor CNPJ | `"08.104.691/0001-85"` | `"08104691000185"` |

---

## 🔴 INSTRUÇÃO FINAL IMPERATIVA

**VOCÊ DEVE FAZER ISTO:**

1. **LEIA** o documento PDF
2. **RESPONDA** o Checklist Obrigatório do início (Perguntas 1-4)
3. **INFORME** claramente qual é o tipo:
   ```
   TIPO IDENTIFICADO: [DEBÊNTURE ou CRA]
   EVIDÊNCIAS: [Liste os campos que encontrou]
   ```
4. **APENAS DEPOIS** proceda com a extração seguindo as regras apropriadas
5. **RETORNE** o JSON válido

**IMPORTANTE**: Se você classificar como CRA mas faltarem campos como Status, Class, Collateral, você cometeu um erro. COMPARE COM O CHECKLIST ANTES DE CONTINUAR.

---

**Nota**: Este prompt unificado identifica automaticamente o tipo de produto e aplica as regras corretas. O resultado será um JSON válido específico para Debêntures ou CRA, pronto para uso em sistemas de análise financeira.
