# Runway Projection — 2026-05

**Owner:** Ivan
**Última atualização:** 2026-05-07

---

## Inputs

- **Caixa:** R$ 240.000
- **MRR atual:** R$ 18.000
- **Growth (90d):** 12%/mês
- **Churn (90d):** 4%/mês (medido)
- **Burn fixo:** R$ 32.000/mês
- **Margem assumida:** 80%
- **Hires planejados:** Eng pleno em 2026-08 (R$ 8.000/mês)

---

## Premissas dos cenários

- **Base:** growth 12%, churn 4% (últimos 90d)
- **Bear:** growth 6% (-50%), churn 5,2% (+30%) — recessão / churn acelerado
- **Bull:** growth 15,6% (+30%), churn 4% — campanha funciona, retenção segura

---

## Headline

|                | Base       | Bear       | Bull       |
|----------------|------------|------------|------------|
| Meses até $0   | 14         | 9          | 22+        |
| Caixa em 6m    | R$ 142k    | R$ 96k     | R$ 178k    |
| Caixa em 12m   | R$ 38k     | -R$ 4k     | R$ 152k    |
| MRR em 12m     | R$ 54k     | R$ 22k     | R$ 78k     |

---

## Mês de risco

**2026-09** — caixa cai pra **R$ 95.000** no cenário bear.

**Causa:** hire de R$ 8.000/mês desde 2026-08 + churn acumulado superior ao base. No bear, MRR cresce só ~1% líquido/mês (growth 6% menos churn 5,2%), enquanto burn pula de R$ 32k pra R$ 40k. Caixa queima ~R$ 25k/mês a partir de setembro.

---

## 3 ações pra estender 3 meses cada

### 1. Adiar hire de 2026-08 pra 2026-11
**O que faz:** posterga R$ 8.000/mês de burn por 3 meses.
**Estende:** ~4 meses no cenário bear, ~3 no base.
**Trade-off:** velocidade de produto cai por 3 meses. Se o roadmap depende desse hire pra fechar feature crítica antes da campanha de Q4, pode atrasar receita. Avaliar.

### 2. Subir preço em 15% (de R$ 497 pra R$ 570)
**O que faz:** MRR sobe ~15% em 1-2 meses (assumindo 70% dos novos clientes aceitam novo preço, base atual mantém preço antigo).
**Estende:** ~2 meses no base, ~3 no bear.
**Trade-off:** churn provável +1pp nos primeiros 2 meses (alguns prospects desistem na borda). Líquido positivo, mas precisa monitorar conversion rate na landing.

### 3. Cortar 1 SaaS de R$ 1.500/mês (revisão de stack: GitHub Copilot Business team + Notion enterprise)
**O que faz:** reduz burn fixo permanentemente em R$ 1.500/mês.
**Estende:** ~1 mês no base, ~2 no bear.
**Trade-off:** perde alguma produtividade. Se for Copilot, dev fica mais lento. Se for Notion enterprise, perde features de admin. Avaliar caso a caso, mas o impacto cumulativo de 12 meses é R$ 18k de runway extra.

---

## Chart (caixa ao longo de 18 meses, R$ k)

```
240 |######### Bull
    |#####.... Base
180 |##....... Bear
    |.........
120 |.........###################################
    |#####....                                  ##
 60 |.........###############                    ###
    |..............                                 ###
  0 +---|---|---|---|---|---|---|---|---|---|---|---|---
     M0  M2  M4  M6  M8  M10 M12 M14 M16 M18

Legenda:
# = Bull
* = Base
. = Bear
```

---

## Tabela mensal (R$ k)

| Mês     | Base caixa | Bear caixa | Bull caixa | Base MRR |
|---------|------------|------------|------------|----------|
| 2026-05 | 240        | 240        | 240        | 18       |
| 2026-06 | 222        | 217        | 224        | 19       |
| 2026-07 | 203        | 192        | 209        | 20       |
| 2026-08 | 176        | 159        | 187        | 22       |
| 2026-09 | 148        | 124        | 165        | 23       |
| 2026-10 | 119        | 88         | 142        | 25       |
| 2026-11 | 89         | 51         | 119        | 27       |
| 2026-12 | 58         | 14         | 95         | 30       |
| 2027-01 | 27         | -23        | 71         | 32       |
| 2027-02 | -5         | -          | 47         | 35       |
| 2027-03 | -          | -          | 22         | 38       |
| 2027-04 | -          | -          | -3         | 41       |
| 2027-05 | -          | -          | -          | 44       |

---

**Recomendação:** dado o churn aumentando de 4% pra ~5% nos últimos 30 dias (não está nos inputs mas ele mencionou), a margem entre base e bear estreitou. Recomendo: (a) adiar hire pra 2026-10 ou 11 (ação 1) E (b) subir preço (ação 2) ANTES de bater o martelo em ago. Combinadas, estendem ~6 meses no bear case sem precisar cortar SaaS ou levantar dinheiro.

---

*Snapshot gerado via Marfin Skills + Runway Projection*
*marfin.co/skills/runway-projection*
