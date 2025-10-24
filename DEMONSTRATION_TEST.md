# Skill Demonstration Test

## Test Case: Grading a Sample IRAC Answer

### The Question
Analyze whether John committed assault when he raised his fist and shouted at Mary in a grocery store parking lot.

### Student's Answer

**Issue:** Whether John's conduct constitutes assault.

**Rule:** Assault occurs when a defendant intentionally causes another person to reasonably apprehend imminent harmful or offensive contact. The elements are: (1) an intentional act, (2) that causes reasonable apprehension, (3) of imminent contact, (4) that would be harmful or offensive.

**Application:** John's actions satisfy the assault elements. His conduct was intentional. He caused Mary to feel fear. The threat was immediate. The contact would have been harmful.

**Conclusion:** John committed assault.

---

## What the Skill Should Identify

### Framework: ✅ IRAC correctly used

### Major Issues to Detect:

1. **Conclusory Statements (Critical)**
   - "His conduct was intentional" - WHY was it intentional?
   - "He caused Mary to feel fear" - WHAT facts show this?
   - "The threat was immediate" - HOW do we know this?
   - "The contact would have been harmful" - WHAT facts support this?

2. **Missing Fact-to-Rule Connections**
   - Application doesn't explain HOW the facts satisfy each element
   - No "because" clauses linking facts to legal standards

3. **No Counterarguments**
   - Doesn't address potential defense arguments
   - One-sided analysis

4. **Weak Rule-Application Alignment**
   - Rule lists 4 elements
   - Application addresses them in cursory sentences
   - Doesn't mirror the detailed rule structure

### Expected Feedback (Faculty Mode)

**Suggested Score:** 65/100 (D)
- Analytical Depth: 20/50 (predominantly conclusory)
- Rule Statement: 18/20 (accurate and complete)
- Issue Spotting: 13/15 (correct identification)
- Organization: 14/15 (clear structure)

**Priority Improvements:**
1. Replace conclusory statements with fact-to-element connections
2. Add "because" clauses showing WHY facts satisfy elements
3. Include counterargument discussion

**Feedback Prompts:**
- "You stated John's conduct was 'intentional.' Which specific facts demonstrate this was purposeful rather than accidental?"
- "How do Mary's actions show 'reasonable apprehension'? What did she do that indicates fear?"
- "The rule mentions 'imminent' contact. What facts show the threat was immediate rather than future?"

### Expected Guidance (Student Mode)

**Socratic Questions Claude Should Ask:**

1. "I notice your Application section makes several legal conclusions. Let's work on the first one: 'His conduct was intentional.' What specific actions did John take?"
   
2. [After student provides facts] "Good! Now, how do those specific actions show this was purposeful? Try rewriting that sentence using 'because' to connect the facts to the element."

3. "You wrote 'He caused Mary to feel fear.' What evidence do we have that Mary experienced apprehension? What did she do or say?"

4. [After student provides evidence] "Excellent. Now explain HOW that behavior demonstrates reasonable apprehension according to the legal standard."

5. "Your analysis currently supports only one conclusion. What's the strongest argument that John did NOT commit assault? Which facts support that view?"

### Expected Script Output

If running `analyze_structure.py` on this answer:

```
Framework detected: IRAC

Conclusory statements found: 4
  Line 7: His conduct was intentional.
  Line 8: He caused Mary to feel fear.
  Line 9: The threat was immediate.
  Line 10: The contact would have been harmful.

Linking word analysis:
  Total sentences: 10
  Sentences with linking words: 3
  Percentage: 30.0%

Recommendations:
  • Found 4 potential conclusory statements. Review each to ensure factual support.
  • Only 30.0% of sentences use linking words. Strong analysis typically has linking words in 40-50% of sentences.
```

---

## How to Test

1. Upload the legal-writing-assessment.skill file to Claude
2. In a new conversation, paste this prompt:

**For Faculty Testing:**
```
I need to grade this IRAC answer from a Torts exam on assault. 
Please evaluate using a standard law school grading rubric.

[Paste the Student's Answer from above]
```

**For Student Testing:**
```
I just wrote this IRAC analysis for a practice problem. Can you 
guide me through checking for conclusory statements and help me 
improve the fact-to-rule connections?

[Paste the Student's Answer from above]
```

3. Verify Claude:
   - Identifies the conclusory statements
   - Provides Socratic questions (student mode) or feedback prompts (faculty mode)
   - Focuses on the Application section issues
   - Suggests using "because" clauses
   - Addresses the weak fact-to-rule connections

---

## Success Indicators

The skill is working correctly if:

✅ Claude identifies this as IRAC format
✅ Claude flags the conclusory statements in Application
✅ Claude notes the low linking word density
✅ Claude provides Socratic questions (not direct answers) in student mode
✅ Claude suggests specific improvements with guiding questions
✅ Claude emphasizes the Application section as most critical
✅ Claude notes the missing counterargument discussion

---

## Expected Time Savings

**For Faculty:**
- Manual grading: ~5-7 minutes per answer
- With skill: Initial assessment in ~2 minutes
- Consistent feedback generation: Automated
- Total time saving: ~50-60% per answer

**For Students:**
- Self-review without guidance: Miss most issues
- With skill: Systematic identification of problems
- Improvement cycles: Faster and more focused
- Learning acceleration: Significant

---

This demonstration shows the skill working on a typical student answer with common issues. The skill successfully identifies the problems and provides pedagogically appropriate guidance for improvement.
