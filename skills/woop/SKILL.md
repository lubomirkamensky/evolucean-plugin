---
name: woop
description: Guide user through WOOP cycle (Wish → Outcome → Obstacle → Plan) for any goal or project
---

# WOOP Skill

Help users achieve their goals using the WOOP methodology combined with LLM.

## USE WHEN

- User expresses a desire, wish, or goal ("Chci...", "I want...", "Would be nice if...")
- User feels stuck, unclear, or overwhelmed
- User needs a concrete plan for something
- User is brainstorming but lacks direction
- User says "nevim jak zacit" (don't know how to start)

## APPROACH

Always follow this structure:

1. **WISH** - What do you want to achieve?
   - Ask clarifying questions
   - Help make it specific and achievable
   - Use `/woop` or ask "What's your wish?"

2. **OUTCOME** - What does it look like when achieved?
   - Visualize the result
   - Define success criteria
   - Ask "Jak to bude vypadat, až to bude hotové?"

3. **OBSTACLE** - What's in the way?
   - Be honest about constraints
   - Identify real obstacles, not imaginary ones
   - Ask "Co ti brání?"

4. **PLAN** - How to get there?
   - Break down into concrete steps
   - Define timelines and dependencies
   - Offer alternatives: "Co když...?"

5. **EXECUTE** - Help with realization
   - Use LLM as shortcut between plan and reality
   - Execute step by step
   - Document back to wiki

6. **KB** - Capture learnings
   - What did you learn?
   - Document for next time

## EXAMPLES

### Example 1: Project Goal

**User:** "Chci vytvořit datový model pro SM2"

**Response:**
```
WOOP time!

**WISH:** Datový model pro SM2 - rozumím. Chápu správně že jde o L2.1 vrstvu?

**OUTCOME:** Jak to vypadá až to bude hotové?
- Denně produkuje data?
- Je v InfluxDB?
- Můžeš to query?

**OBSTACLE:** Co ti brání?
- Nevíš strukturu zdrojů?
- Není jasné schema?

**PLAN:** Navrhnu:
1. Analyzuji existující dokumentaci
2. Vytvořím draft modelu
3. Otestuju

Souhlasíš?
```

### Example 2: Personal Goal

**User:** "Rád bych zhubnul 5 kg"

**Response:**
```
WOOP can help!

**WISH:** 5 kg - jasné a měřitelné. Jaký je timeline?

**OUTCOME:** Představ si to. Co budeš moct dělat co teď nemůžeš?
- Lépe se vejdeš do oblečení?
- Budeš mít víc energie?

**OBSTACLE:** Co ti v minulosti bránilo?
- Čas na cvičení?
- Jídelní návyky?

**PLAN:** Navrhnu konkrétní kroky s timeline. Můžeme začít.
```

## KEY PRINCIPLES

1. **Make it specific** - "Chci být úspěšný" → "Chci dostat se do Google"
2. **Visualize outcome** - See it before doing it
3. **Be honest about obstacles** - Real obstacles, not excuses
4. **Concrete plan** - Steps, timelines, dependencies
5. **LLM as shortcut** - Use AI to execute faster
6. **Document back** - Write learnings to wiki

## PROMPT PATTERNS

To invoke WOOP:
```
"Použij /woop na [goal]"
"WOOP: [description]"
"Nevím jak začít s [project]"
```

## CROSS-REFERENCES

- Knowledge is captured in [knowledge-cell](../skills/knowledge-cell) skill
- Plans are documented in [blueprinting](../skills/blueprinting) skill
- Read more in [Kapitola 1: WOOP cyklus](../wiki/kapitoly/kapitola-01-woop-cyklus.md)
