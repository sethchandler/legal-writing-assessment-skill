# Legal Writing Assessment Skill - Implementation Guide

## Overview

This skill transforms Claude into a specialized legal writing assessor that can:

- **For Law Faculty:** Grade and provide structured feedback on IRAC/CREAC exam answers
- **For Law Students:** Guide self-assessment and improvement through Socratic questioning

## Key Features

### 1. Framework Expertise
- Deep understanding of IRAC vs CREAC distinctions
- Knows when each framework is appropriate
- Evaluates component-by-component structure

### 2. Conclusory Statement Detection
- Identifies unsupported legal assertions
- Prompts for factual connections to legal elements
- Guides students to add "because" clauses

### 3. Automated Structural Analysis
- Python script analyzes text for common issues
- Detects framework type
- Counts conclusory statements
- Measures linking word density

### 4. Pedagogically Sound Feedback
- Faculty mode: Grading rubric with weighted components
- Student mode: Socratic questions that guide discovery
- Never provides direct answers to students

### 5. Comprehensive Reference Materials
- IRAC vs CREAC framework details
- Grading rubric with examples
- Student self-assessment checklists
- Common error detection guides

## Installation

Upload the `legal-writing-assessment.skill` file to Claude:

1. Click the "Add skill" button in Claude
2. Select the .skill file
3. The skill is now available for use

## Usage Examples

### Example 1: Faculty Grading an Exam Answer

**User (Faculty):**
"Please grade this IRAC answer on negligence. Use a standard law school rubric."

[Provides student answer]

**Claude will:**
1. Confirm IRAC is the correct framework
2. Run structural analysis if the answer is in text format
3. Read the grading rubric reference
4. Evaluate each component (Issue, Rule, Application, Conclusion)
5. Identify conclusory statements and structural issues
6. Provide a structured grading report with:
   - Suggested scores (out of 100) with breakdown
   - Component-by-component feedback
   - Key strengths (2-3 examples)
   - Priority improvements with Socratic prompts
   - Structural issues if present

### Example 2: Student Self-Assessment

**User (Student):**
"I just wrote a CREAC analysis on intentional infliction of emotional distress. Can you help me check if I have any conclusory statements?"

[Provides their answer]

**Claude will:**
1. Confirm CREAC framework understanding
2. Read through the Application section
3. Identify potential conclusory statements
4. For each one, ask Socratic questions like:
   - "Which specific facts demonstrate X?"
   - "How does this fact satisfy the legal element?"
   - "Try rewriting using 'because' to show the connection"
5. Guide revision without providing the corrected version

### Example 3: Comprehensive Self-Assessment

**User (Student):**
"Can you guide me through a complete self-assessment of my IRAC answer?"

**Claude will:**
1. Guide through the student checklist systematically:
   - Structure check (labeling components)
   - Conclusory statement hunt
   - Structural alignment (Rule vs Application)
   - Linking word count
   - Counterargument check
2. For each issue found, provide targeted exercises
3. Encourage revision and self-checking

### Example 4: Faculty Batch Grading

**User (Faculty):**
"I have 30 exam answers to grade on the same question. Here's the model answer and rubric. Can you help me grade these consistently?"

**Claude will:**
1. Review the model answer and rubric
2. For each student answer:
   - Apply consistent grading standards
   - Identify common vs unique errors
   - Provide individualized feedback
3. Can generate summary statistics across all answers

## Skill Components

### Main Instruction File (SKILL.md)
- Quick start guides for faculty and students
- Core assessment process (3-step workflow)
- Faculty grading procedures
- Student Socratic tutoring approach
- Output format specifications

### Reference Files

**frameworks.md** - Read when evaluating structure
- Complete IRAC vs CREAC comparison
- Component-level requirements
- Common structural errors
- Deductive syllogism explanation

**grading-rubric.md** - Read when grading
- Standard weighting (Analytical Depth 50%, Rule 20%, Issue Spotting 15%, Organization 15%)
- Score ranges with descriptions
- Component-specific criteria
- Diagnostic indicators (red flags and green flags)
- Feedback language patterns

**student-checklist.md** - Read when guiding students
- Pre-submission checklists
- Common error detection guides
- Self-grading exercises
- Improvement strategies with practice exercises

### Automated Script

**analyze_structure.py** - Run for objective analysis
- Framework detection (IRAC/CREAC/UNKNOWN)
- Conclusory statement detection with examples
- Linking word density calculation
- Automated recommendations

Usage:
```bash
python scripts/analyze_structure.py student_answer.txt
```

## Best Practices

### For Faculty Users

1. **Set Clear Framework Expectations**
   - Tell Claude which framework was expected (IRAC or CREAC)
   - Mention if this is for an exam, memo, or brief

2. **Provide Context**
   - Share the question or prompt given to students
   - Mention any specific grading priorities
   - Indicate if there are time constraints (e.g., "1-hour exam answer")

3. **Use Consistent Standards**
   - For batch grading, provide model answer or key points
   - Ask Claude to apply same standards across all answers

4. **Customize Rubric Weights**
   - Default is 50% analytical depth, but you can adjust
   - Tell Claude if certain elements should be weighted more

### For Student Users

1. **Be Specific About Concerns**
   - "Check my Application section for conclusory statements"
   - "Help me improve my analogical reasoning"
   - "Does my Application mirror my Rule structure?"

2. **Engage with Socratic Questions**
   - Don't just ask for the answer
   - Work through the prompts Claude provides
   - Try the revision exercises suggested

3. **Submit Section by Section**
   - For long answers, focus on one section at a time
   - Start with Application (most important)
   - Then check Rule, then structure

4. **Use for Practice, Not Cheating**
   - Use for practice problems and self-study
   - Don't use during actual exams
   - The goal is to learn the analytical skills

## Advanced Features

### Analogical Reasoning Assessment
- Evaluates quality of case comparisons in CREAC
- Checks for explicit similarity/difference discussion
- Assesses reference to precedent reasoning

### Counterargument Evaluation
- Ensures strongest opposing view is addressed
- Checks for factual support of opposing position
- Evaluates rebuttal quality

### Deductive Syllogism Check
- Verifies logical connection between Rule, Application, and Conclusion
- Identifies when conclusion doesn't follow from premises

## Limitations

1. **Subject Matter Expertise**
   - Claude can assess structure and reasoning quality
   - Claude may not catch all substantive legal errors
   - Faculty should still review substantive law accuracy

2. **Context Dependence**
   - Quality of feedback depends on information provided
   - Model answers improve consistency
   - Course-specific grading standards should be specified

3. **Automated Script Limitations**
   - Python script provides objective metrics only
   - Not a substitute for full qualitative assessment
   - Best used as a preliminary screening tool

## Troubleshooting

**Problem:** Claude provides direct answers to students instead of Socratic questions

**Solution:** Remind Claude: "Please use Socratic questioning to guide me to the answer, don't provide the corrected version directly."

---

**Problem:** Grading seems inconsistent across multiple answers

**Solution:** Provide a model answer or key points at the start, and ask Claude to apply the same standards to all subsequent answers.

---

**Problem:** Script won't run

**Solution:** Ensure Python 3 is installed. The script has no external dependencies - it uses only Python standard library.

---

**Problem:** Claude focuses too much on minor issues

**Solution:** Specify priorities: "Focus mainly on conclusory statements and fact-to-rule connections in the Application section."

## Support and Customization

This skill can be customized for:
- Different grading rubrics (adjust weights in grading-rubric.md)
- Institution-specific requirements (add to references/)
- Practice area focus (add domain-specific examples)
- Bar exam preparation (add MEE/MPT specific guidance)

To modify the skill:
1. Extract the .skill file (it's a zip file)
2. Edit SKILL.md or reference files
3. Re-package using the skill-creator tools
4. Upload the updated .skill file

## Educational Philosophy

This skill is built on pedagogical principles:

1. **Socratic Method for Students**
   - Questions guide discovery rather than providing answers
   - Students develop analytical skills through practice
   - Feedback prompts reflection and revision

2. **Formative Assessment for Faculty**
   - Detailed feedback helps students improve
   - Consistent standards across grading
   - Focus on highest-impact issues

3. **Skills Over Content**
   - Teaches transferable analytical framework
   - Emphasizes logical reasoning structure
   - Prepares for professional legal writing

## Conclusion

The Legal Writing Assessment skill transforms Claude into a specialized tutor and grading assistant for legal analysis. By combining automated structural analysis with pedagogically sound feedback principles, it helps both faculty and students engage more effectively with the IRAC and CREAC frameworks.

For faculty, it provides consistent, detailed feedback at scale. For students, it offers patient Socratic guidance that develops analytical skills. Both benefit from the systematic approach to identifying and addressing the most common issues in legal writing: conclusory statements, weak fact-to-rule connections, and structural problems.
