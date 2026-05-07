# Runway Projection — {{snapshot_month}}

**Owner:** {{owner}}
**Última atualização:** {{snapshot_date}}

---

## Inputs

- **Caixa:** R$ {{cash_brl}}
- **MRR atual:** R$ {{mrr_brl}}
- **Growth (90d):** {{growth_pct}}%/mês
- **Churn (90d):** {{churn_pct}}%/mês {{churn_assumed_flag}}
- **Burn fixo:** R$ {{fixed_burn_brl}}/mês
- **Margem assumida:** {{margin_pct}}%
- **Hires planejados:** {{planned_hires}}

---

## Premissas dos cenários

- **Base:** growth {{base_growth}}%, churn {{base_churn}}%
- **Bear:** growth {{bear_growth}}%, churn {{bear_churn}}% (recessão / churn acelerado)
- **Bull:** growth {{bull_growth}}%, churn {{bull_churn}}% (campanha funciona)

---

## Headline

|                | Base       | Bear       | Bull       |
|----------------|------------|------------|------------|
| Meses até $0   | {{months_base}} | {{months_bear}} | {{months_bull}} |
| Caixa em 6m    | R$ {{cash_6m_base}} | R$ {{cash_6m_bear}} | R$ {{cash_6m_bull}} |
| Caixa em 12m   | R$ {{cash_12m_base}} | R$ {{cash_12m_bear}} | R$ {{cash_12m_bull}} |
| MRR em 12m     | R$ {{mrr_12m_base}} | R$ {{mrr_12m_bear}} | R$ {{mrr_12m_bull}} |

---

## Mês de risco

**{{risk_month}}** — caixa cai pra **R$ {{risk_cash}}** no cenário {{risk_scenario}}.

**Causa:** {{risk_cause}}

---

## 3 ações pra estender 3 meses cada

### 1. {{action_1_title}}
**O que faz:** {{action_1_what}}
**Estende:** {{action_1_extends}}
**Trade-off:** {{action_1_tradeoff}}

### 2. {{action_2_title}}
**O que faz:** {{action_2_what}}
**Estende:** {{action_2_extends}}
**Trade-off:** {{action_2_tradeoff}}

### 3. {{action_3_title}}
**O que faz:** {{action_3_what}}
**Estende:** {{action_3_extends}}
**Trade-off:** {{action_3_tradeoff}}

---

## Chart (caixa ao longo de 18 meses)

```
{{ascii_chart}}
```

---

## Tabela mensal (R$ k)

| Mês | Base caixa | Bear caixa | Bull caixa | Base MRR |
|-----|------------|------------|------------|----------|
{{monthly_table_rows}}

---

*Snapshot gerado via Marfin Skills + Runway Projection*
*marfin.co/skills/runway-projection*
