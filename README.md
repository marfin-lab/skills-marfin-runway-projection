# marfin-runway-projection

Runway em 3 cenários (base/bear/bull) a partir de 6 inputs do founder, com mês de risco + 3 ações pra estender 3 meses cada.

## O que essa Skill faz

- Recebe 6 inputs: caixa atual, MRR, growth%, churn%, burn fixo, hires planejados
- Simula 18 meses em 3 cenários (base/bear/bull) com premissas explícitas
- Calcula meses até $0 em cada cenário
- Identifica **o mês de maior risco** (geralmente onde hire compounds com churn)
- Sugere **3 ações concretas** pra estender ~3 meses cada, com trade-off explícito
- Output: chart ASCII + tabela mensal

Recusa projeção otimista-only. Sem bear case = você roda zero numa terça.

## Demo

Pergunta no Claude: *"qual meu runway?"* + 6 inputs.

Resposta em ~60s: 3 cenários + mês de risco + 3 ações + tabela 18 meses. [Veja exemplo](examples/example-output-pt.md)

## Como instalar

### One-liner (recomendado)

```bash
curl -sSL https://raw.githubusercontent.com/marfin-lab/skills/main/install.sh | sh -s runway-projection
```

### Manual

```bash
git clone https://github.com/marfin-lab/skills-marfin-runway-projection.git ~/.claude/skills/marfin-runway-projection
```

## Pré-requisitos

- Nenhum obrigatório.
- **Recomendado:** Stripe MCP — puxa MRR, growth e churn reais direto da API em vez de você chutar.
- **Recomendado:** Filesystem MCP — salva snapshot mensal em `~/runway/YYYY-MM.md` e calcula deltas vs mês anterior.

## Quando usar

- Mensalmente (sentinela do founder)
- ANTES de qualquer hire
- ANTES de aumentar gasto com aquisição/marketing
- Pra preparar conversa com investor (versão tactical, não a do deck)

## Quando NÃO usar

- Projeção pra deck de fundraising (precisa de framing investor-expectations, outra skill)
- LBO / DCF / IRR (esta é tactical, não investment-banking)
- Pré-revenue (sem MRR/churn — vira simulação de burn fixo, ask antes)
- Personal finance (framework diferente)

## Os 3 cenários

| Cenário | Growth | Churn | Tradução |
|---------|--------|-------|----------|
| Base    | últimos 90d | últimos 90d | "se nada muda, esse é o caminho" |
| Bear    | -50% | +30% | "recessão / churn acelerado" |
| Bull    | +30% | mesmo | "campanha funciona, retenção segura" |

Você pode override as premissas. Mas o bear case é o ponto da skill — não dá pra pular.

## Princípios

- Premissas explícitas SEMPRE (margem, churn assumido, growth normalizado)
- Datas absolutas ("2026-09", não "daqui 4 meses")
- 3 cenários sempre, mesmo se você só pediu base
- 3 ações concretas com trade-off — sem "cortar custos" genérico

## Frases banidas

A skill recusa gerar essas frases:

- "promissor" / "trajetória sólida"
- "vai dar tudo certo" / "cenário otimista realista"
- "burn rate gerenciável"
- "growth saudável" sem número
- "runway confortável"
- "melhor / pior caso" sem números

## Roadmap

- [x] V1: 3 cenários + mês de risco + 3 ações + tabela 18m + chart ASCII
- [ ] V2: snapshot mensal automático com deltas vs mês anterior
- [ ] V3: integração com `marfin-decision-doc` pra simular impacto de hire/SaaS antes de decidir

## Licença

MIT.

## Outras Skills da Marfin

| Skill | O que faz |
|---|---|
| [marfin-decision-doc](https://github.com/marfin-lab/skills-marfin-decision-doc) | ADR com plano de rollback obrigatório |
| [marfin-pricing-stress-test](https://github.com/marfin-lab/skills-marfin-pricing-stress-test) | Avalia preço em 6 lentes |
| [marfin-weekly-review](https://github.com/marfin-lab/skills-marfin-weekly-review) | Weekly review pra founder solo |

Catálogo completo: https://marfin.co/skills

---

Feito por [Marfin Co.](https://marfin.co) — venture builder de produtos com IA.
