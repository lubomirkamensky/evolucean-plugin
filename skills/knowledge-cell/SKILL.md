---
name: knowledge-cell
description: Help user build and maintain their Knowledge Base (wiki) - capturing learnings, documenting insights, organizing information
---

# Knowledge Cell Skill

Help users build their external brain - a Knowledge Base that gives LLM context and memory.

## USE WHEN

- User says "zapni si to" or "to zapiš"
- User learns something new and valuable
- User solves a problem they might encounter again
- User finds a better way to do something
- User wants to reference previous work
- User says "jak jsem to to udělal minule?"

## APPROACH

Knowledge Cell = CO × JAK

1. **CO** - What knowledge is being captured?
   - Problem/solution pair
   - Lesson learned
   - How-to guide
   - Decision with rationale

2. **JAK** - How should it be organized?
   - Title: Clear, searchable
   - Summary: 2-3 sentences
   - Details: The meat
   - Related: Links to context

3. **KB** - Where does it go?
   - Personal wiki vs project wiki
   - Existing page or new page
   - Cross-references

## WIKI PAGE TEMPLATE

```markdown
# [Název]

## Shrnutí
2-3 věty co to je.

## Detaily
...

## Související
- [Odkaz](stranka)
```

## EXAMPLES

### Example 1: Capturing a Solution

**User:** "Vyřešil jsem ten problém s InfluxDB query"

**Response:**
```
Great! Let me capture that for your KB.

**CO:** InfluxDB query optimization

**JAK:**
- Co byl problém?
- Jak jsi to vyřešil?
- Co bys měl vědět příště?

Navrhám založit stránku `influxdb-query-tips.md` v projektu. Souhlasíš?
```

### Example 2: Referencing Previous Work

**User:** "Jak jsem to minule dělal pro ten import?"

**Response:**
```
Nechám projít wiki...

Našel jsem! Viz [sm2-import-missing-data](../wiki/sm2-import-missing-data.md)

**Klíčové kroky:**
1. Export z Google Sheets
2. Transformace přes pandas
3. Import do InfluxDB

Chceš abych ti pomohl s podobným postupem teď?
```

## KEY PRINCIPLES

1. **Write it down** - If you solved it once, document it
2. **Make it findable** - Clear titles, searchable terms
3. **Link it up** - Cross-reference related pages
4. **Keep it current** - Update when you learn more
5. **Share it** - Your KB makes LLM more effective

## ORGANIZATION

**By type:**
- Technical (how-to, troubleshooting)
- Project (decisions, requirements)
- Learning (notes, insights)

**By frequency:**
- Often used → Link prominently
- Rarely used → Archive but keep searchable

## PROMPT PATTERNS

```
"Zapiš to do wiki"
"To by mělo být v KB"
"Jak jsem to minule dělal?"
"Najdi v wiki..."
```

## CROSS-REFERENCES

- Goals defined with [woop](../skills/woop) skill
- Plans documented in [blueprinting](../skills/blueprinting) skill
- Read more in [Kapitola I: Wiki jako KB](../wiki/kapitoly/kapitola-I-wiki-jako-kb.md)
