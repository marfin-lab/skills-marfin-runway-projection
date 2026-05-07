---
name: marfin-runway-projection
description: "Use this skill when the user is a founder (typically solo/early-stage) and wants to know how many months until they run out of cash, in 3 scenarios (base/bear/bull), based on current cash, MRR, growth rate, churn, fixed burn, and planned hires. Triggers include: 'qual meu runway', 'quantos meses até quebrar', 'projeção de caixa', 'me ajuda com runway', 'simula bear case', 'antes de fazer esse hire qual o impacto', 'how long do I have', 'runway scenario'. The skill takes 6 inputs (cash, MRR, growth%, churn%, fixed burn, planned hires with date+amount), simulates 18 months in 3 scenarios, identifies the riskiest month, suggests 3 concrete actions to extend runway by 3 months each, and outputs an ASCII chart + monthly table. Do NOT use this skill for fundraising deck-style projections (those need round-trip with investor expectations), full LBO/DCF financial models (this is founder-tactical, not investment-banking), pre-revenue companies (no MRR/churn = simulate-fixed-burn instead, ask first), or for non-business personal-finance projections (different framework entirely)."
license: MIT
version: 1.0.0
author: Marfin Co.
requires_mcp: []
optional_mcps:
  - name: Filesystem
    why: "reads previous month's snapshot from ~/runway/YYYY-MM.md so the user can see deltas vs last month (MRR moved how much? churn changed?)"
  - name: Stripe MCP
    why: "pulls actual MRR + 30d/90d growth rate + churn directly from Stripe so the user doesn't guess inputs"
---

# Marfin Runway Projection

## What this skill does

Takes 6 founder inputs and produces a runway projection in 3 scenarios (base, bear, bull) over 18 months. Identifies the single riskiest month (usually where a planned hire compounds with churn), suggests 3 concrete actions that each extend runway by ~3 months (with explicit trade-offs), and outputs both an ASCII chart for quick scan and a monthly table for deep review.

The skill refuses to produce optimistic-only projections. If the user only inputs "best case", it asks for the bear inputs explicitly — because pretending bear case doesn't exist is how founders run out of cash.

## When to use

Trigger on:
- "qual meu runway / projeção de caixa"
- "quantos meses até quebrar"
- "antes desse hire, simula"
- "estou pensando em aumentar gasto com aquisição, dá pra ver impacto?"
- "preciso de número pra conversar com investor"
- Monthly cadence (the skill is meant to be re-run every month)

Do NOT trigger for:
- Fundraising deck projections (those need investor-expectations framing, different skill)
- Full LBO / DCF / IRR financial models (this is tactical, not investment-banking)
- Pre-revenue companies — ask first: "Sem MRR e churn, faço só projeção de burn fixo. Topa?"
- Personal finance projections (different framework)
- Backfill of historical "what if" analyses (this is forward-looking)

## Required setup

None. Pure-LLM skill.

If Stripe MCP is enabled, pull actual MRR + 30d/90d growth + churn directly. Otherwise, ask the user for the 6 inputs explicitly.

If Filesystem MCP is enabled and `~/runway/YYYY-MM.md` exists from prior runs, read the previous snapshot and surface deltas (MRR moved how much? churn changed? cash burned faster than projected?).

## Workflow

### Step 1: Confirm the 6 inputs (numbers, not vibes)

Ask explicitly:

1. **Caixa atual** — saldo total disponível em R$ (somar contas).
2. **MRR atual** — receita recorrente mensal em R$ (não inclui one-time).
3. **Growth rate dos últimos 90 dias** — em % mensal médio. Se <90 dias de operação, use os disponíveis e flag a baixa confiança.
4. **Churn rate dos últimos 90 dias** — em % mensal médio. Se nunca mediu, ASSUMA 5% (média SaaS B2B early) e marque como assumed.
5. **Burn fixo mensal** — folha + ferramentas + escritório + impostos. Pode ser estimado, mas precisa ser número.
6. **Hires planejados** — lista de `{role, mês, custo total mensal incluindo encargos}`. Se nenhum, marque "nenhum".

If user answers any of the 6 with "não sei / não meço", push back with a default + ask for confirmation:

- "Sem dado de churn, vou assumir 5%/mês (média SaaS B2B inicial). Isso te incomoda? Se sim, mede 1 mês antes da próxima projeção."

### Step 2: Define the 3 scenarios

Produce 3 scenarios with these defaults (user can override):

- **Base** — growth e churn como nos últimos 90 dias.
- **Bear** — growth -50%, churn +30% (recessão / churn acelerado).
- **Bull** — growth +30%, churn igual (campanha funciona, retenção segura).

Show the assumptions explicitly to the user so they can adjust if their world is different.

### Step 3: Simulate 18 months

For each scenario, simulate month-by-month:

```
MRR[mês N+1] = MRR[N] * (1 + growth) * (1 - churn)
caixa[N+1] = caixa[N] + MRR[N+1] * margem - burn_fixo[N+1] - hires[N+1]
```

Use a margem default de 80% pra SaaS (custo de servir mínimo). Se for produto físico ou serviço, ASK margem antes de simular.

Stop the simulation when caixa[N] < 0. Record the month.

### Step 4: Surface the headline metrics

For each scenario, output:

- **Meses até $0** (ou "18+" se o cenário sobrevive)
- **Caixa em 6 meses**
- **Caixa em 12 meses**
- **MRR em 12 meses**

Format as a table side-by-side (base/bear/bull).

### Step 5: Identify the single riskiest month

Find the month where caixa is at its minimum across scenarios (especially bear). This is usually where a planned hire compounds with churn.

Output:

```
Mês de risco: 2026-09
Caixa: R$ 95k no cenário bear
Causa: hire de R$ 8k/mês desde 2026-08 + churn acumulado
```

### Step 6: Suggest 3 actions to extend runway by ~3 months each

Each action should be:

- **Concrete** (não "cortar custos")
- **Quantified** (extends X months, custa Y)
- **Trade-off explicito** (que dor traz)

Examples by category:

- **Pricing** — subir preço em N% (extende N meses, churn provável +X%)
- **Hire timing** — adiar hire de mês A pra mês B (extende N meses, perde velocidade em Y)
- **Cost cut** — cortar SaaS específico de R$ Z/mês (extende N meses, perde Y)
- **Revenue bump** — adicionar R$ W em receita não-recorrente em 30d (extende N meses, custa Q horas)

Ranqueie pelo balanço extensão/dor.

### Step 7: Output ASCII chart + monthly table

ASCII chart: caixa ao longo de 18 meses, 3 linhas (base/bear/bull). Largura ~60 chars.

Tabela mensal: por mês: caixa base, caixa bear, caixa bull, MRR base. 18 linhas.

End with: "Topa que eu salve esse snapshot em `~/runway/YYYY-MM.md` pra você comparar mês que vem?" (apenas se Filesystem MCP estiver disponível).

## Output rules (Marfin voice)

- **Português brasileiro por padrão.** Inglês se o usuário escrever em inglês.
- No emojis. No hashtags. No em-dash (— ou –). Use dois pontos ou parênteses.
- **Banned phrases** (instant rewrite if found): "promissor", "trajetória sólida", "vai dar tudo certo", "cenário otimista realista", "melhor caso", "pior caso" sem números, "burn rate gerenciável", "growth saudável" sem número, "runway confortável".
- **Sempre 3 cenários, mesmo se user só pede base.** Bear case é o ponto da skill.
- **Premissas explícitas.** "Margem 80%, churn assumido 5% por falta de dado" sempre vem antes do output.
- **Datas absolutas, não relativas.** "2026-09", não "daqui 4 meses".
- **R$ por extenso, não k abreviado em decisões críticas.** "R$ 95.000" pra mês de risco; pode usar k em tabelas longas.
- **Sem fortune-telling.** "Nesse cenário, caixa zera em 9 meses" é OK; "vai dar bom" não.

## Error handling

| Situation | Action |
|---|---|
| User só passa 4 dos 6 inputs | Ask the 2 missing. Don't simulate without them. |
| User passa "growth = 50%/mês" sustentado por 18 meses | Push back: "50%/mês por 18 meses é >2000x. Se isso é real, parabéns; mas vou simular base com 50% nos primeiros 3 meses e regredindo pra 15% (média SaaS healthy) depois. OK?" |
| User passa churn 0% | Flag: "Churn 0% existe, mas é raro. Em quantos meses você mediu? Se foi 1, vou usar 0% no base mas 5% no bear." |
| User passa burn fixo abaixo de hires planejados | Refuse: "Burn fixo (R$ X) menor que custo dos hires (R$ Y). Os hires não estão dentro do burn fixo? Cola tudo." |
| User pre-revenue (MRR = 0) | Switch mode: "Sem receita, isso vira projeção de burn fixo (caixa / burn = meses). Pula scenarios de growth/churn. Topa?" |
| User wants 36+ months projection | Refuse: "Acima de 18 meses, o churn/growth viram chute. Pra esse horizonte, faça revisão a cada 6m e use só o headline 'meses até $0' base case." |
| User wants to use this for investor pitch | Flag: "Pra deck de investor, narrativa precisa de upside. Esse output é tactical pra você. Posso adaptar pra slide depois, mas não vai ser o mesmo formato." |

## Examples

See `examples/` folder:
- `example-input-pt.md` — input fictício (founder solo, R$ 240k caixa, R$ 18k MRR, growth 12%, hire planejado em 2026-08)
- `example-output-pt.md` — runway 3 cenários completo + tabela 18 meses + chart ASCII + 3 ações

## Files in this skill

```
marfin-runway-projection/
├── SKILL.md
├── README.md
├── templates/
│   └── runway.md
└── examples/
    ├── example-input-pt.md
    └── example-output-pt.md
```
