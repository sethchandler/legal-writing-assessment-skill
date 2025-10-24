# Legal Writing Assessment Skill - Complete Package

## 📦 What You're Getting

A comprehensive Claude skill that transforms Claude into an expert legal writing assessor for IRAC and CREAC formats. This skill serves both law faculty (for grading) and law students (for self-improvement).

## 🎯 Core Capabilities

### For Faculty
- ✅ Grade exam answers using standard law school rubric
- ✅ Provide consistent, structured feedback across multiple students
- ✅ Identify conclusory statements and structural issues automatically
- ✅ Generate Socratic prompts for student reflection
- ✅ Compare answers to model solutions

### For Students
- ✅ Detect and fix conclusory statements (most common error)
- ✅ Self-assess structure and organization
- ✅ Improve fact-to-rule connections
- ✅ Strengthen analogical reasoning (CREAC)
- ✅ Add effective counterarguments
- ✅ Practice with guided Socratic questions

## 📁 Files in This Package

### 1. **legal-writing-assessment.skill** (14KB)
The actual skill file to upload to Claude.

**How to install:**
1. Open Claude
2. Click "Add skill" 
3. Select this .skill file
4. Start using immediately

### 2. **IMPLEMENTATION_GUIDE.md**
Complete guide covering:
- Overview and key features
- Installation instructions
- Usage examples (faculty and student)
- Skill components description
- Best practices
- Advanced features
- Troubleshooting
- Educational philosophy

**Read this first** for a comprehensive understanding.

### 3. **QUICK_REFERENCE.md**
One-page quick reference with:
- What the skill does
- Quick start commands
- IRAC vs CREAC comparison table
- Common errors checklist
- Grading workflow
- Output examples
- Pro tips

**Print this** or keep it open for quick lookups.

### 4. **EXAMPLE_PROMPTS.md**
15+ example prompts for different scenarios:
- Faculty grading workflows
- Student self-assessment
- Specific improvement areas
- Advanced combinations
- Troubleshooting tips

**Use these** as templates for your own prompts.

## 🚀 Quick Start (3 Steps)

### Step 1: Upload the Skill
Upload `legal-writing-assessment.skill` to Claude

### Step 2: Start a Conversation
Faculty example:
```
"Please grade this IRAC answer on negligence using a standard 
law school rubric."
```

Student example:
```
"Can you help me check my CREAC analysis for conclusory statements?"
```

### Step 3: Follow the Guidance
- Faculty: Receive structured grading reports with feedback prompts
- Students: Work through Socratic questions to improve your analysis

## 🎓 What Makes This Skill Special

### 1. Pedagogically Sound
Built on established legal education principles:
- Socratic method for student learning
- Formative assessment for faculty feedback
- Focus on transferable analytical skills

### 2. Comprehensive Framework Knowledge
Deep understanding of:
- When to use IRAC vs CREAC
- Component-by-component requirements
- Common structural errors
- Grading standards and rubrics

### 3. Automated Tools
Python script for objective analysis:
- Framework detection
- Conclusory statement counting
- Linking word density measurement
- Automatic recommendations

### 4. Dual-Mode Operation
Adapts behavior based on user:
- **Faculty Mode:** Grading focus, rubric-based assessment
- **Student Mode:** Socratic guidance, no direct answers

### 5. Extensive Reference Materials
Three comprehensive reference files:
- **frameworks.md** - IRAC vs CREAC deep dive
- **grading-rubric.md** - Standard weights and scoring
- **student-checklist.md** - Self-assessment tools

## 📊 Key Concepts

### IRAC vs CREAC
| Framework | Purpose | Opening | Explanation Section |
|-----------|---------|---------|-------------------|
| IRAC | Academic exams | Neutral issue | None |
| CREAC | Professional docs | Assertive conclusion | Required (with cases) |

### Standard Grading Weights
- **50%** Analytical Depth (Application quality)
- **20%** Rule Statement
- **15%** Issue Spotting
- **15%** Organization

### Most Common Errors
1. **Conclusory statements** - Assertions without factual support
2. **Component bleeding** - Content in wrong sections
3. **Weak connections** - Missing "because" clauses
4. **No counterarguments** - One-sided analysis
5. **Bundling** - All rules together instead of by sub-issue

## 💡 Usage Tips

### For Faculty
- Provide model answers for consistency
- Specify custom rubric weights if needed
- Focus feedback on highest-impact issues
- Use for formative assessment, not just grades

### For Students
- Work section by section (start with Application)
- Engage fully with Socratic questions
- Actually revise based on prompts
- Use for practice, not during exams
- Be patient - learning takes iteration

## 🔧 Technical Details

### Skill Structure
```
legal-writing-assessment/
├── SKILL.md (main instructions - 8KB)
├── scripts/
│   └── analyze_structure.py (automated analysis)
└── references/
    ├── frameworks.md (IRAC/CREAC details)
    ├── grading-rubric.md (scoring guide)
    └── student-checklist.md (self-assessment)
```

### Script Usage
```bash
python scripts/analyze_structure.py [filename.txt]
```

**Output:**
- Framework: IRAC/CREAC/UNKNOWN
- Conclusory statements: count and examples
- Linking words: density percentage
- Recommendations: automated suggestions

### No External Dependencies
The Python script uses only standard library - no pip installs needed.

## 📚 Educational Context

### Based On
The skill incorporates pedagogical research on:
- Legal reasoning frameworks
- Socratic teaching methods
- Formative assessment principles
- Bar exam preparation standards

### Suitable For
- Law school courses (1L-3L)
- Bar exam preparation (MEE, MPT)
- Legal writing workshops
- Moot court preparation
- Professional development

### Learning Outcomes
Students who use this skill will:
- Write more rigorous legal analysis
- Eliminate conclusory statements
- Strengthen fact-to-rule connections
- Develop analogical reasoning skills
- Learn to anticipate counterarguments

## ⚠️ Important Notes

### What This Skill Does
✅ Assess structure and reasoning quality
✅ Identify common analytical errors
✅ Provide pedagogically sound feedback
✅ Guide improvement through questions

### What This Skill Doesn't Do
❌ Replace substantive legal instruction
❌ Guarantee accuracy of legal conclusions
❌ Substitute for professor feedback
❌ Work during actual exams (students!)

### Best Used For
- Practice problems
- Self-assessment
- Formative feedback
- Consistent grading standards
- Developing analytical skills

## 🔄 Customization

The skill can be modified for:
- Different rubric weights
- Institution-specific standards
- Practice area focus
- Bar exam prep emphasis
- Course-specific requirements

To customize:
1. Extract .skill file (it's a zip)
2. Edit SKILL.md or reference files
3. Re-package with skill-creator tools
4. Upload updated version

## 📞 Support

For issues or questions:
1. Check IMPLEMENTATION_GUIDE.md (detailed)
2. Review QUICK_REFERENCE.md (fast lookup)
3. Try EXAMPLE_PROMPTS.md (templates)
4. Adjust your prompt specificity

Common fixes:
- Be specific about framework (IRAC/CREAC)
- Provide context (exam, memo, time limit)
- State your priorities clearly
- For students: Request Socratic guidance explicitly

## 🎯 Success Metrics

You'll know the skill is working well when:

**Faculty:**
- Grading becomes more consistent
- Feedback takes less time to generate
- Students receive actionable guidance
- Common errors are systematically identified

**Students:**
- Fewer conclusory statements over time
- Stronger fact-to-rule connections
- More thorough counterargument discussion
- Better exam and assignment grades
- Increased analytical confidence

## 🏁 Getting Started Checklist

- [ ] Upload legal-writing-assessment.skill to Claude
- [ ] Read QUICK_REFERENCE.md
- [ ] Review EXAMPLE_PROMPTS.md for your role
- [ ] Try first prompt with sample text
- [ ] Review detailed guide if needed
- [ ] Adjust prompts based on results
- [ ] Integrate into workflow

## 📖 Additional Resources in Package

1. **IMPLEMENTATION_GUIDE.md** - Full documentation
2. **QUICK_REFERENCE.md** - One-page reference card
3. **EXAMPLE_PROMPTS.md** - 15+ prompt templates
4. **README.md** (this file) - Package overview

## 🎓 Conclusion

This skill represents a comprehensive approach to legal writing assessment that:
- Respects pedagogical principles
- Provides actionable feedback
- Develops transferable skills
- Scales to multiple users
- Adapts to different contexts

Whether you're a faculty member grading 100 exams or a student preparing for the bar, this skill provides structured, consistent, pedagogically sound guidance for IRAC and CREAC analysis.

**Ready to begin?** Upload the .skill file and start with one of the example prompts!

---

## Version Information

**Skill Version:** 1.0  
**Created:** October 2025  
**Based on:** Legal writing pedagogy and IRAC/CREAC frameworks  
**Python Script:** No external dependencies (Python 3.6+)  
**File Size:** 14KB packaged  

---

**Questions?** Check the IMPLEMENTATION_GUIDE.md for comprehensive details and troubleshooting.
