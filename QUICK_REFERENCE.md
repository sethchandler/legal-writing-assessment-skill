# Legal Writing Assessment Skill - Quick Reference

## What This Skill Does

✅ Grades IRAC/CREAC legal analysis using standard law school rubric  
✅ Identifies conclusory statements (most common error)  
✅ Guides students through Socratic self-assessment  
✅ Checks structural issues (bleeding, bundling, alignment)  
✅ Evaluates fact-to-rule connections and analogical reasoning  

## Quick Start Commands

### For Faculty
```
"Grade this IRAC answer using a standard law school rubric"
"Provide feedback on this CREAC memo analysis"
"Compare this answer to the model answer and grade it"
```

### For Students
```
"Help me check my answer for conclusory statements"
"Guide me through self-assessment of my IRAC answer"
"Does my Application section mirror my Rule structure?"
"Help me improve the analogical reasoning in my analysis"
```

## Key Concepts

### IRAC vs CREAC
| Framework | Use Case | Opening | Explanation |
|-----------|----------|---------|-------------|
| IRAC | Exams, bar prep | Neutral issue | No separate section |
| CREAC | Memos, briefs | Assertive conclusion | Required section with cases |

### Grading Weights (Default)
- **50%** - Analytical Depth (Application section quality)
- **20%** - Rule Statement (completeness, structure)
- **15%** - Issue Spotting (identification, framing)
- **15%** - Organization (structure, transitions)

### Common Errors to Check

**Conclusory Statements** - Legal assertions without factual support  
❌ "The defendant was negligent."  
✅ "The defendant was negligent because he failed to check his blind spot before changing lanes."

**Component Bleeding** - Content in wrong section  
- Current case facts in Rule section  
- New rule statements in Application section  
- New analysis in Conclusion section  

**Bundling** - All rules stated together instead of by sub-issue

**Weak Connections** - Missing "because" clauses linking facts to elements

**No Counterarguments** - Only one side presented

## Student Self-Assessment Checklist

### Quick Structure Check
- [ ] Opening correct for framework? (Issue for IRAC, Conclusion for CREAC)
- [ ] Rule has only abstract law (no case facts)?
- [ ] Application addresses each element from Rule?
- [ ] Conclusion summarizes without new analysis?

### Conclusory Statement Hunt
1. Highlight every sentence making a legal conclusion
2. For each: "What facts prove this?"
3. If facts aren't stated, add them with "because"

### Linking Word Count
Count "because," "since," "as" in Application section  
**Target:** One linking word per 2-3 sentences

### Counterargument Check
- What's the strongest opposing argument?
- Did I address it?
- Did I rebut it?

## Faculty Grading Workflow

1. **Identify Framework** - IRAC or CREAC expected?
2. **Run Script** (optional) - For objective metrics on structure
3. **Evaluate Components** - Use rubric for each section
4. **Identify Issues** - Conclusory statements, bleeding, bundling
5. **Generate Feedback** - Socratic prompts, not direct corrections

## Output Examples

### Faculty Grading Report Structure
```
Overall Assessment: 72/100 (C)
- Analytical Depth: 30/50
- Rule Statement: 16/20
- Issue Spotting: 13/15
- Organization: 13/15

Component Analysis:
[Detailed feedback on each section]

Key Strengths:
[2-3 specific positive examples]

Priority Improvements:
[Ranked issues with guiding questions]
```

### Student Socratic Dialogue
```
Claude: "I notice this sentence: 'The defendant's actions 
were outrageous.' What specific facts make them outrageous?"

Student: [Provides facts]

Claude: "Good! Now, according to your rule, what legal 
standard defines 'outrageous'? How do these facts meet 
that standard?"

Student: [Explains connection]

Claude: "Excellent. Now try rewriting your sentence to 
include those facts and that connection using 'because'."
```

## Advanced Features

### Analogical Reasoning Assessment (CREAC)
- Compares current facts to precedent
- Discusses similarities and differences
- Explains why precedent applies (or doesn't)

### Deductive Syllogism Check
- **Rule** = Major premise
- **Application** = Minor premise
- **Conclusion** = Logical result
- Verifies logical integrity of argument

## Automated Script

```bash
python scripts/analyze_structure.py [filename.txt]
```

**Provides:**
- Framework detection (IRAC/CREAC/UNKNOWN)
- Conclusory statement count and examples
- Linking word density (%)
- Automated recommendations

## Pro Tips

### For Maximum Effectiveness

**Faculty:**
- Provide model answer for consistency
- Specify any custom rubric weights
- Batch similar questions together
- Focus feedback on highest-impact issues

**Students:**
- Work section by section (start with Application)
- Engage fully with Socratic questions
- Actually revise based on prompts
- Use for practice, not during exams

### Common Prompts

**"Focus on..."**
- "Focus mainly on conclusory statements"
- "Focus on whether my Application mirrors my Rule"
- "Focus on my analogical reasoning quality"

**"Compare to..."**
- "Compare to this model answer"
- "Compare to standard bar exam expectations"

**"Be strict about..."**
- "Be strict about conclusory statements"
- "Be strict about component bleeding"

## File Structure

```
legal-writing-assessment.skill
├── SKILL.md (main instructions)
├── scripts/
│   └── analyze_structure.py
└── references/
    ├── frameworks.md (IRAC vs CREAC details)
    ├── grading-rubric.md (scoring guidance)
    └── student-checklist.md (self-assessment)
```

## Remember

✓ IRAC ≠ CREAC (check framework first!)  
✓ Application is 50% of grade (most important)  
✓ Conclusory statements are the #1 error  
✓ "Because" clauses show good analysis  
✓ Students get questions, not answers  
✓ Faculty feedback uses Socratic prompts  

---

**Need help?** See full IMPLEMENTATION_GUIDE.md for detailed examples and troubleshooting.
