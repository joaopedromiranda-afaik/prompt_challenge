# Prompt para Extração de Dados de CRA de PDF para JSON

## Objetivo
Extrair informações estruturadas de documentos PDF de Certificados de Recebíveis do Agronegócio (CRA) e formatar os dados em JSON seguindo exatamente o formato do exemplo fornecido.

## Instruções Gerais

Você é um especialista em análise de documentos financeiros de CRA. Sua tarefa é extrair dados do PDF fornecido e estruturá-los em formato JSON seguindo rigorosamente o padrão descrito abaixo.

**IMPORTANTE**: Documentos podem conter múltiplas séries de CRA (ex: Série 1, Série 2). Cada série deve ser extraída como um objeto JSON separado dentro do array principal.

### Regras de Extração:
1. **Precisão**: Extraia os dados exatamente como aparecem no documento
2. **Formato de Datas**: Use o formato ISO 8601 com timezone UTC: `"YYYY-MM-DDTHH:mm:ss.sssZ"`
3. **Valores Numéricos**: 
   - Números inteiros SEM casas decimais: `1000` (não `1000.0`)
   - Números decimais com ponto: `6.9946` (não `6,9946`)
   - **EXCETO** na agenda de eventos: use vírgula `"6.9946"` (mantém ponto para compatibilidade)
   - Campos monetários podem ter múltiplas casas decimais: `25.16563279`
4. **Valores Nulos**: Use `null` quando a informação não estiver disponível
5. **Booleanos**: Use "S" para Sim e "N" para Não em campos específicos
6. **Strings Vazias**: Use `""` ou `null` conforme apropriado
7. **Sem Citações**: NÃO inclua referências como `[cite: números]` no JSON final
8. **Múltiplos CRAs**: Se o documento contiver múltiplas séries, retorne cada uma como um objeto separado no array JSON

## Estrutura JSON Esperada

```json
[
  {
    "B3 Code": "string - Código CRA na B3",
    "Company": "string - Empresa securitizadora",
    "Serie": "number - Número da série",
    "Issue": "number - Número da emissão",
    "Issue Date": "string (ISO Date) - Data de emissão",
    "Maturity Date": "string (ISO Date) - Data de vencimento",
    "Index": "string - Indexador (IPCA, DI, PRÉ, etc.)",
    "Index Multiplier": "null ou number - Multiplicador do índice",
    "Interest New Criteria- Rate": "number - Taxa de juros",
    "Yield Start Date": "string (ISO Date) - Início da rentabilidade",
    "Lag": "null ou number - Defasagem (lag)",
    "ISIN": "string - Código ISIN",
    "Interest New Criteria- Term": "null ou string",
    "Quantity Issued": "number - Quantidade emitida",
    "Nominal Value": "number - Valor nominal unitário",
    "Concentration": "null ou number",
    "Debtor": "string - Nome do devedor/mutuário",
    "Debtor CNPJ": "string - CNPJ do devedor (sem pontuação)",
    "instrumentType": "string - Tipo de instrumento (CRA)",
    "Tax Free (Law 12_431)": "string - S ou N",
    "Early Redemption (call option)": "string - S ou N",
    "Trustee": "string - Agente fiduciário",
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
    "Price Index Reference Day": "number - Dia de referência (ex: 15)",
    "redeemed_date": "string (ISO Date)",
    "calculation_method": "string - Método de cálculo",
    "use_inflation_projection": "boolean",
    "Inflation Start Date": "string (ISO Date)",
    "fi_analytics_agenda": {
      "_id": {
        "$oid": "string - ObjectId MongoDB"
      },
      "agenda": [
        {
          "version": "number",
          "initial_date": {
            "$date": "string (ISO Date)"
          },
          "final_date": "null ou object com $date",
          "value": [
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
            ],
            "... demais eventos ..."
          ]
        }
      ]
    }
  }
]
```

## Campos Críticos e Regras Específicas

### Identificação
- **B3 Code**: Código de negociação na B3 (ex: CRA021003F5)
- **ISIN**: Código internacional (padrão BR + 10 caracteres)
- **instrumentType**: Sempre "CRA" para Certificado de Recebíveis do Agronegócio
- **Serie**: Número da série (número inteiro, ex: 1)
- **Issue**: Número da emissão (número inteiro)

### Datas - Todas no formato ISO 8601 com `.000Z`
- **Issue Date**: Data de emissão
- **Maturity Date**: Data de vencimento
- **Yield Start Date**: Início da rentabilidade/rendimento
- **Inflation Start Date**: Data de início da projeção de inflação

### Indexação
- **Index**: IPCA, DI, PRÉ, IGP-M, etc.
- **Index Multiplier**: Fator multiplicador do índice (se houver)
- **Inflation_offset_in_months**: Deslocamento da inflação em meses (geralmente 0 para IPCA)
- **DI1_offset_in_days**: Deslocamento do DI1 em dias (se aplicável)
- **Price Index Reference Day**: Dia da referência de preço (número, ex: 15)
- **Annual Update Month**: Mês de atualização anual (número ou null)
- **Index For Maturities Before The 15th**: Regra especial para vencimentos antes do 15º

### Remuneração
- **Interest New Criteria- Rate**: Taxa de juros (número com até 4 casas decimais)
- **Interest New Criteria- Term**: Prazo (geralmente null)

### Devedor (Específico de CRA)
- **Debtor**: Nome completo do mutuário/devedor original
- **Debtor CNPJ**: CNPJ do devedor (apenas números, sem formatação)

### Empresa
- **Company**: Nome da empresa securitizadora (ex: "ECO SECURITIZADORA DE DIREITOS CREDITÓRIOS DO AGRONEGÓCIO S.A.")

### Características Especiais
- **Tax Free (Law 12_431)**: "S" ou "N" - CRA com incentivo fiscal
- **Early Redemption (call option)**: "S" ou "N" - Opção de resgate antecipado
- **Curve Correction Final Period Indicator**: "S" ou "N" - Indicador de correção na curva ao final

### Quantidades e Valores
- **Quantity Issued**: Total de CRAs emitidos (número inteiro)
- **Nominal Value**: Valor nominal unitário (número, ex: 1000)
- **Concentration**: Concentração (null ou número)

### Campos de Cálculo
- **use_inflation_projection**: Boolean - Usa projeção de inflação?
- **calculation_method**: "REGULAR" ou outro método
- **is_multiplicative_amortization**: Boolean - Amortização multiplicativa?
- **Inflation_offset_in_months**: Número de meses de defasagem
- **DI1_offset_in_days**: Número de dias de defasagem

### Campos de Status
- **has_price**: Boolean - Possui cotação?
- **is_callable**: Boolean - É resgatável?
- **is_validated**: Boolean - Está validado?
- **were_redeemed**: Boolean - Já foi resgatado?
- **redeemed_date**: Data de resgate (formato ISO)
- **Lag**: Defasagem (null ou número)

### Instituições
- **Company**: Nome da securitizadora (completo)
- **Trustee**: Agente fiduciário (abreviado, sem acentos, ex: "PENTAGONO S. A. DISTRIBUIDORA")

### Agenda de Eventos (fi_analytics_agenda)

A agenda deve conter todos os eventos programados com o seguinte formato:

**Cabeçalho fixo:**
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

**Tipos de Eventos:**
- `INTEREST_PAYMENT`: Pagamento de juros
- `AMORTIZATION`: Amortização do principal
- `MATURITY_REDEMPTION`: Resgate no vencimento

**Formato de cada evento:**
```json
[
  "DD/MM/YYYY",           // EVENT_DATE
  "DD/MM/YYYY",           // ACTUAL_EVENT_DATE (pode ser diferente se feriado)
  "TIPO_EVENTO",          // EVENT (INTEREST_PAYMENT, AMORTIZATION, etc)
  "TAXA",                 // PERCENTUAL_RATE - taxa com ponto (ex: "6.9946")
  "STATUS",               // STATUS - pode ser "EARLY UP INFORMATION", "INFORM UP", "", etc
  "VALOR",                // AMOUNT - valor numérico ou vazio (ex: "25.16563279" ou "")
  false,                  // INTERNAL_USE
  "",                     // CALCULUS_REFERENCE_DATE
  ""                      // PERCENTAGE_TO_PRINCIPAL_INCORPORATION
]
```

**Regras Específicas para Eventos:**
- **PERCENTUAL_RATE**: Sempre usar a taxa de juros (ex: "6.9946")
- **AMORTIZATION**: PERCENTUAL_RATE é o percentual de amortização (ex: "33.3333" ou "50")
- **MATURITY_REDEMPTION**: PERCENTUAL_RATE vazio `""`
- **STATUS**: Pode conter valores como:
  - "EARLY UP INFORMATION" (informação antecipada)
  - "INFORM UP" (informação)
  - "" (vazio)
- **AMOUNT**: 
  - Para INTEREST_PAYMENT: valor do juros (ex: "25.16563279")
  - Para AMORTIZATION: vazio ""
  - Para MATURITY_REDEMPTION: vazio ""

## Mapeamento de Termos Comuns em CRA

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
| Valor Nominal Unitário | Nominal Value |
| Quantidade Emitida | Quantity Issued |
| Agente Fiduciário | Trustee |
| CRA Incentivada | Tax Free (Law 12_431) |
| Resgate Antecipado | Early Redemption (call option) |
| Dia de Referência de Preço | Price Index Reference Day |

## Múltiplos CRAs/Séries

Quando o documento contiver múltiplas séries de CRA:

1. **Identificar todas as séries** mencionadas (ex: Série 1, Série 2, etc.)
2. **Extrair dados específicos** de cada série:
   - Cada série tem seu próprio B3 Code (ex: CRA021003F5, CRA021003F6)
   - Cada série tem seu próprio ISIN
   - Cada série pode ter taxas diferentes
3. **Retornar array com múltiplos objetos**:
   ```json
   [
     { /* Série 1 */ },
     { /* Série 2 */ }
   ]
   ```
4. **Manter consistência** de formatação entre todos os objetos

## Exemplo de Saída

**Observações importantes sobre formato:**
- Valores inteiros SEM casas decimais: `1000` não `1000.0`
- Valores decimais com ponto: `6.9946`
- AMOUNT na agenda com múltiplas casas decimais: `"25.16563279"`
- Serie como número (não string): `1`
- Price Index Reference Day como número: `15`
- Sem citações `[cite: números]` no resultado final

```json
[
  {
    "B3 Code": "CRA021003F5",
    "Company": "ECO SECURITIZADORA DE DIREITOS CREDITÓRIOS DO AGRONEGÓCIO S.A.",
    "Serie": 1,
    "Issue": 121,
    "Issue Date": "2021-10-18T00:00:00.000Z",
    "Maturity Date": "2027-10-15T00:00:00.000Z",
    "Index": "IPCA",
    "Index Multiplier": null,
    "Interest New Criteria- Rate": 6.9946,
    "Yield Start Date": "2021-12-09T00:00:00.000Z",
    "Lag": null,
    "ISIN": "BRECOACRA7V9",
    "Interest New Criteria- Term": null,
    "Quantity Issued": 240000,
    "Nominal Value": 1000,
    "Concentration": null,
    "Debtor": "JF CITRUS AGROPECUÁRIA S.A.",
    "Debtor CNPJ": "08104691000185",
    "instrumentType": "CRA",
    "Tax Free (Law 12_431)": "S",
    "Early Redemption (call option)": "S",
    "Trustee": "PENTAGONO S. A. DISTRIBUIDORA",
    "Index For Maturities Before The 15th": null,
    "Annual Update Month": null,
    "Curve Correction Final Period Indicator": "N",
    "has_price": true,
    "is_callable": false,
    "is_validated": true,
    "is_multiplicative_amortization": true,
    "were_redeemed": false,
    "Inflation_offset_in_months": 0,
    "DI1_offset_in_days": 0,
    "Price Index Reference Day": 15,
    "redeemed_date": "2027-10-15T00:00:00.000Z",
    "calculation_method": "REGULAR",
    "use_inflation_projection": true,
    "Inflation Start Date": "2021-12-09T00:00:00.000Z",
    "fi_analytics_agenda": {
      "_id": {
        "$oid": "6504c1d6a6eadbc31d26ef06"
      },
      "agenda": [
        {
          "version": 1,
          "initial_date": {
            "$date": "2023-01-02T00:00:00Z"
          },
          "final_date": null,
          "value": [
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
            ],
            [
              "18/04/2022",
              "18/04/2022",
              "INTEREST_PAYMENT",
              "6.9946",
              "EARLY UP INFORMATION",
              "25.16563279",
              false,
              "",
              ""
            ],
            [
              "15/10/2025",
              "15/10/2025",
              "AMORTIZATION",
              "33.3333",
              "INFORM UP",
              "",
              false,
              "",
              ""
            ],
            [
              "15/10/2027",
              "15/10/2027",
              "MATURITY_REDEMPTION",
              "",
              "INFORM UP",
              "",
              false,
              "",
              ""
            ]
          ]
        }
      ]
    }
  }
]
```

## Validações

Antes de gerar o JSON final, verifique:

1. ✓ Todas as datas estão no formato ISO 8601 com `.000Z`
2. ✓ Debtor CNPJ está sem formatação (apenas números)
3. ✓ Valores numéricos inteiros SEM casas decimais (1000, não 1000.0)
4. ✓ Valores numéricos decimais usam ponto como separador (6.9946)
5. ✓ PERCENTUAL_RATE na agenda usa ponto ("6.9946")
6. ✓ AMOUNT na agenda com múltiplas casas decimais quando numérico
7. ✓ Price Index Reference Day é número (15, não "15")
8. ✓ Serie é número (1, não "1")
9. ✓ Campos booleanos usam `true`/`false`
10. ✓ Campos S/N usam "S" ou "N" (strings)
11. ✓ A agenda de eventos está completa e ordenada cronologicamente
12. ✓ MATURITY_REDEMPTION tem PERCENTUAL_RATE vazio ("")
13. ✓ STATUS pode conter "EARLY UP INFORMATION", "INFORM UP" ou vazio
14. ✓ N tem citações `[cite: números]` no JSON
15. ✓ Cada CRA/série está como objeto separado no array
16. ✓ O JSON está válido e bem formatado

## Instruções de Uso

1. Analise cuidadosamente o PDF fornecido
2. Identifique TODAS os CRAs/séries presentes no documento
3. Para CADA CRA/série identificada:
   - Identifique cada seção (características gerais, indexação, eventos, etc.)
   - Extraia os dados seguindo rigorosamente as regras acima
   - Construa a agenda de eventos completa
   - Adicione como objeto separado no array JSON
4. Valide o JSON gerado conforme checklist de validações
5. Retorne apenas o JSON válido em formato de array, sem comentários, citações ou texto adicional

**IMPORTANTE**: 
- Se houver múltiplas séries, retorne um objeto para cada
- O resultado deve ser um array JSON com um objeto por CRA
- Mantenha a consistência de formatação entre todos os objetos

---

## Guia Rápido de Formatação CRA

| Aspecto | ❌ ERRADO | ✅ CORRETO |
|---------|-----------|------------|
| Valores inteiros | `1000.0`, `"1"` | `1000` |
| Valores decimais | `"6,9946"`, `6.9946` (em taxa) | `6.9946` |
| PERCENTUAL_RATE | `"6.9946"` com vírgula | `"6.9946"` com ponto |
| AMOUNT | Strings vazias inconsistentes | `"25.16563279"` ou `""` |
| Price Index Reference Day | `"15"` (string) | `15` (número) |
| Serie | `"1"` (string) | `1` (número) |
| STATUS | Não preenchido | `"INFORM UP"` ou `"EARLY UP INFORMATION"` |
| MATURITY_REDEMPTION RATE | `"100"` | `""` (vazio) |
| Debtor CNPJ | `"08.104.691/0001-85"` | `"08104691000185"` |
| Trustee | Com acentos | Sem acentos |
| Múltiplos CRAs | Objeto único | Array com objeto para cada série |

---

**Nota**: Este prompt deve ser usado com um modelo de linguagem capaz de processar documentos PDF e extrair informações estruturadas. O resultado deve ser um JSON válido que pode ser parseado e utilizado diretamente em sistemas de análise financeira de CRAs.
