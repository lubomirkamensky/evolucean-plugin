---
name: blueprinting
description: Help user create blueprints - documented procedures that can be executed by LLM
---

# Blueprinting Skill

Help users create blueprints - documented procedures that make LLM execution repeatable and reliable.

## USE WHEN

- User wants to document a procedure
- User repeats a task and wants to automate it
- User says "jak se to dělá" about a process
- User needs to hand off work to others (or future self)
- User wants to scale their capabilities

## APPROACH

Blueprint = PLAN that can be executed by LLM

1. **Identify** - What procedure needs blueprints?
   - Recurring task
   - Complex workflow
   - Multi-step process

2. **Structure** - Blueprint template:
   ```markdown
   # [Název Blueprintu]

   ## Purpose
   Co tento blueprint dělá

   ## Prerequisites
   Co musí být hotovo předem

   ## Steps
   1. Step 1
   2. Step 2
   ...

   ## Verification
   Jak poznáš že je to hotové

   ## Troubleshooting
   Co může jít špatně
   ```

3. **Refine** - Test and improve
   - Run it yourself
   - Hand to LLM
   - Iterate

## EXAMPLES

### Example 1: Creating a Blueprint

**User:** "Pořád dělám ten samej process pro deploy, zapiš mi to"

**Response:**
```
Great candidate for blueprinting!

**Procedure:** Deploy workflow

Let me document:

```markdown
# Deploy Workflow Blueprint

## Purpose
Deploy changes to production safely

## Prerequisites
- Tests passing
- Review approved
- Environment ready

## Steps
1. Checkout main branch
2. Pull latest changes
3. Run tests
4. Build image
5. Deploy to staging
6. Verify staging
7. Deploy to production
8. Smoke tests

## Verification
- Production is serving traffic
- Error rates normal
- Monitoring green

## Troubleshooting
- Rollback if smoke tests fail
- Check logs in...
```

Mám to správně? Co chybí?
```

### Example 2: Executing a Blueprint

**User:** "Deployuju podle toho blueprintu"

**Response:**
```
Executing deploy workflow blueprint...

**Step 1:** Checkout main branch
[Action]

**Step 2:** Pull latest changes
[Action]

...

**Verification:** Smoke tests passed?
- ✓ Error rates normal
- ✓ Monitoring green

Deploy complete! Co dál?
```

## KEY PRINCIPLES

1. **Make it executable** - LLM should be able to follow it
2. **Be specific** - Exact commands, not vague instructions
3. **Include verification** - How to know it worked
4. **Document failures** - What goes wrong and how to fix
5. **Version control** - Blueprints evolve, keep history

## BLUEPRINT VS DOCUMENTATION

| Blueprint | Documentation |
|-----------|---------------|
| Executable procedure | Reference material |
| Step-by-step actions | Conceptual understanding |
| For LLM execution | For human reading |
| Focused on HOW | Focused on WHAT/WHY |

## PROMPT PATTERNS

```
"Vytvoř blueprint pro [procedure]"
"Postupuj podle [blueprint-name]"
"Tohle se dělá pořád dokola, zapiš to"
```

## CROSS-REFERENCES

- Goals from [woop](../skills/woop) skill become blueprints
- Knowledge captured in [knowledge-cell](../skills/knowledge-cell) skill
- Blueprints are PLAN part of WOOP

## LEVELS OF DETAIL

**Level 1: Checklist**
- Simple tasks
- Linear steps
- No decisions

**Level 2: Flowchart**
- Branching paths
- Decision points
- Conditional logic

**Level 3: Intelligent**
- LLM makes judgment calls
- Context-aware execution
- Self-correcting

Choose appropriate level for the procedure.
