# Feature Toggle Removal Guide

This guide provides a systematic, automated approach to removing feature toggles from the codebase, assuming the feature is globally enabled.

## Overview

Feature toggles are conditional code paths that control feature availability. When removing a toggle, we assume the feature is permanently enabled and simplify the code by removing conditional logic.

**IMPORTANT**: This process uses exact toggle name matching only - no fuzzy matching or partial matches.

## Automated Workflow Structure

This guide is designed for AI-assisted automation with mandatory context separation for each processing phase.

## 🚨 CRITICAL: MANDATORY TEMPLATE USAGE 🚨

**EVERY new_task MUST use the exact templates provided below. NO EXCEPTIONS.**

**VIOLATION OF TEMPLATE USAGE = IMMEDIATE TASK FAILURE**

Any AI assistant that creates new_task contexts without using these exact templates will be considered non-compliant and the task must be restarted.

### Phase 1: Initial Setup and Discovery
**Context**: Current context
**Duration**: Single execution
**Output**: `toggle_removal_status.txt` file with complete file list

### Phase 2: File Processing
**Context**: New context per file (mandatory) - MUST USE TEMPLATE
**Duration**: One file per context
**Output**: Modified source files

### Phase 3: Cleanup and Commit
**Context**: Final new context (mandatory) - MUST USE TEMPLATE
**Duration**: Single execution
**Output**: Git commit with standardized message

## Phase 1: Initial Setup (Current Context)

### 1.1 Project-Wide Toggle Search

**MANDATORY: Execute comprehensive search using multiple search patterns**

For any given `TOGGLE_NAME`, execute these searches in sequence:

**Search Pattern 1 - JavaScript Files:**
```
Tool: search_files
Parameters: path=".", regex="TOGGLE_NAME", file_pattern="*.js"
Purpose: Find all JavaScript files containing the exact toggle
```

**Search Pattern 2 - TypeScript Files:**
```
Tool: search_files
Parameters: path=".", regex="TOGGLE_NAME", file_pattern="*.ts"
Purpose: Find all TypeScript files containing the exact toggle
```

**Search Pattern 3 - XSJSLIB Files:**
```
Tool: search_files
Parameters: path=".", regex="TOGGLE_NAME", file_pattern="*.xsjslib"
Purpose: Find all XSJSLIB files containing the exact toggle
```

**Search Pattern 4 - Additional Extensions (if needed):**
```
Tool: search_files
Parameters: path=".", regex="TOGGLE_NAME", file_pattern="*.jsx"
Tool: search_files
Parameters: path=".", regex="TOGGLE_NAME", file_pattern="*.tsx"
```

### 1.2 File Filtering Rules

**INCLUDE these file types:**
- Source files: `.js`, `.ts`, `.jsx`, `.tsx`, `.xsjslib`
- Files that should be manually edited
- Files containing actual feature toggle logic

**EXCLUDE these patterns:**
- `/webpack/` - Build artifacts
- `/coverage/` - Test coverage reports
- `/node_modules/` - Dependencies
- `/.git/` - Git metadata
- `/target/` - Maven build outputs
- Generated/minified files
- Test files with mock toggle implementations

### 1.3 Status File Creation

Create `toggle_removal_status.txt` with this exact template:

```
Feature Toggle Removal Status: [TOGGLE_NAME]
=======================================================

Toggle Name (Exact Match Only): [TOGGLE_NAME]
Started: [CURRENT_TIMESTAMP]

Files to process:
[FILE_LIST_WITH_STATUS]

Progress Tracking:
- Total files found: [COUNT]
- Files completed: 0/[COUNT]
- Current phase: Initial Setup
- Next action: Start file processing

Context Management:
- Current context: Initial Setup
- Next context: File Processing #1

Status Legend:
- Pending: Not yet processed
- Processing: Currently being modified
- Completed: Successfully processed
- Skipped: Excluded from processing
```

### 1.4 Mandatory Context Transition

**🚨 CRITICAL: EXACT TEMPLATE USAGE REQUIRED 🚨**

**IMMEDIATELY after creating status file, execute new_task with EXACTLY this template:**

```
Tool: new_task
Context: "FEATURE TOGGLE REMOVAL - File Processing Context

Target Toggle: [TOGGLE_NAME]
Current Phase: File Processing (1 of N)

NEXT FILE TO PROCESS: [SPECIFIC_FILE_PATH]

PROCESSING RULES:
- Follow feature-toggle-removal-guide.md guidelines
- Exact matching only for '[TOGGLE_NAME]'
- Keep feature code, remove toggle conditions
- Remove fallback/disabled code paths
- Preserve non-toggle related conditions

ACTIONS REQUIRED:
1. Read toggle_removal_status.txt to confirm current status
2. Process [SPECIFIC_FILE_PATH] file for [TOGGLE_NAME] toggle
3. Update toggle_removal_status.txt with completion status
4. Create new_task for next file or cleanup phase

Reference Files:
- feature-toggle-removal-guide.md (processing guidelines)
- toggle_removal_status.txt (status tracking)"
```

**⚠️ TEMPLATE COMPLIANCE RULES:**
- Use EXACTLY the format above - NO modifications allowed
- Replace [TOGGLE_NAME] with actual toggle name
- Replace [SPECIFIC_FILE_PATH] with actual file path
- Replace (1 of N) with actual file numbers
- DO NOT add any additional content
- DO NOT use verbose explanations
- DO NOT include "Current Work:", "Key Technical Concepts:", etc.
- MAXIMUM 15 lines total

## 🚨 MANDATORY TEMPLATE USAGE - NO EXCEPTIONS 🚨

### CRITICAL RULE: EXACT TEMPLATE REQUIRED FOR ALL new_task CALLS

**EVERY new_task context MUST use the exact templates below. ZERO tolerance for deviations.**

**TEMPLATE ENFORCEMENT:**
- ✅ Use EXACTLY the provided templates
- ✅ Replace only the bracketed placeholders [TOGGLE_NAME], [SPECIFIC_FILE_PATH], etc.
- ✅ Keep the exact structure, spacing, and format
- ❌ NEVER add additional sections
- ❌ NEVER use verbose explanations
- ❌ NEVER include "Current Work:", "Key Technical Concepts:", "Problem Solving:", etc.
- ❌ NEVER exceed 15 lines total

**VIOLATION CONSEQUENCES:**
- Any AI that violates template usage = IMMEDIATE TASK FAILURE
- Context must be discarded and recreated with correct template
- No warnings given - strict enforcement only

### FILE PROCESSING TEMPLATE (Use for each file):
```
FEATURE TOGGLE REMOVAL - File Processing Context

Target Toggle: [TOGGLE_NAME]
Current Phase: File Processing ([CURRENT_NUMBER] of [TOTAL_NUMBER])

NEXT FILE TO PROCESS: [SPECIFIC_FILE_PATH]

PROCESSING RULES:
- Follow feature-toggle-removal-guide.md guidelines
- Exact matching only for '[TOGGLE_NAME]'
- Keep feature code, remove toggle conditions
- Remove fallback/disabled code paths
- Preserve non-toggle related conditions

ACTIONS REQUIRED:
1. Read toggle_removal_status.txt to confirm current status
2. Process [SPECIFIC_FILE_PATH] file for [TOGGLE_NAME] toggle
3. Update toggle_removal_status.txt with completion status
4. Create new_task for next file or cleanup phase

Reference Files:
- feature-toggle-removal-guide.md (processing guidelines)
- toggle_removal_status.txt (status tracking)
```

### CLEANUP TEMPLATE (Use for final phase):
```
FEATURE TOGGLE REMOVAL - Cleanup Phase

Target Toggle: [TOGGLE_NAME]
Phase: Final Cleanup and Git Commit

AUTOMATED EXECUTION SEQUENCE - START IMMEDIATELY:

STEP 1 - DELETE STATUS FILE:
execute_command tool:
  command: "rm toggle_removal_status.txt"
  requires_approval: false
Expected: Temporary file removed successfully

STEP 2 - STAGE ALL CHANGES:
execute_command tool:
  command: "git add ."
  requires_approval: false
Expected: All modified files staged for commit

STEP 3 - CREATE STANDARDIZED COMMIT:
execute_command tool:
  command: "git commit -m \"Remove feature toggle [TOGGLE_NAME]\n\nJira: FPA127-10912\""
  requires_approval: false
Expected: Commit created with standard message format

EXECUTION RESTRICTIONS:
- NO build commands (npm, mvn, webpack, etc.)
- NO summary file generation
- NO additional documentation creation
- NO extra verification steps
- ONLY execute the 3 commands above

COMPLETION CRITERIA:
Task complete when all 3 commands execute successfully.

BEGIN EXECUTION IMMEDIATELY UPON CONTEXT ENTRY.
```

### EXAMPLE CORRECT USAGE:
```
✅ CORRECT: Using exact template with only placeholder replacements
FEATURE TOGGLE REMOVAL - File Processing Context

Target Toggle: STORY2_BUTTON_HYPERLINK
Current Phase: File Processing (2 of 3)

NEXT FILE TO PROCESS: fpa-app/src/sap/fpa/ui/scripts/story2/toolbar/Story2ToolbarControls.js
[... rest of template exactly as shown above]
```

### EXAMPLE VIOLATIONS (ABSOLUTELY FORBIDDEN):
```
❌ WRONG: Adding extra sections
Current Work: I have been working on Feature Toggle Removal...

❌ WRONG: Verbose explanations
Key Technical Concepts: Feature Toggle Removal is the process of...

❌ WRONG: Historical summaries
Problem Solving: Successfully processed the first file by...

❌ WRONG: Multi-paragraph descriptions
Pending Tasks and Next Steps: In the next phase, I will continue...

❌ WRONG: Any content not in the exact template format
```

**REMEMBER: If you see an AI using anything other than the exact templates above, the task has FAILED and must be restarted.**

## Phase 2: File Processing (New Context Per File)

### 2.1 Context Entry Actions

**Upon entering each file processing context:**

1. **Read status file**: `toggle_removal_status.txt`
2. **Identify target file**: Next file with "Pending" status
3. **Update status**: Mark target file as "Processing"
4. **Process single file**: Apply toggle removal transformations
5. **Update status**: Mark target file as "Completed"
6. **Check remaining**: Count pending files in status file
7. **Context transition**: Create new_task for next step

### 2.2 Toggle Removal Patterns

**Pattern 1: Simple Conditional**
```javascript
// BEFORE
if (FeatureToggle.isActive("TOGGLE_NAME")) {
    enableFeature();
    showNewUI();
}

// AFTER
enableFeature();
showNewUI();
```

**Pattern 2: Conditional with Else**
```javascript
// BEFORE
if (FeatureToggle.isActive("TOGGLE_NAME")) {
    return newImplementation();
} else {
    return oldImplementation();
}

// AFTER
return newImplementation();
```

**Pattern 3: Boolean Expression**
```javascript
// BEFORE
const isEnabled = condition1 && FeatureToggle.isActive("TOGGLE_NAME") && condition2;

// AFTER
const isEnabled = condition1 && condition2;
```

**Pattern 4: Ternary Operation**
```javascript
// BEFORE
const result = FeatureToggle.isActive("TOGGLE_NAME") ? newValue : oldValue;

// AFTER
const result = newValue;
```

### 2.3 Exact Matching Requirements

**For toggle name "EXAMPLE_TOGGLE":**

✅ **REMOVE (Exact Match):**
- `FeatureToggle.isActive("EXAMPLE_TOGGLE")`
- `toggleService.isEnabled("EXAMPLE_TOGGLE")`
- `config.features["EXAMPLE_TOGGLE"]`

❌ **KEEP (Different Toggles):**
- `FeatureToggle.isActive("EXAMPLE_TOGGLE_API")` (has suffix)
- `FeatureToggle.isActive("NEW_EXAMPLE_TOGGLE")` (has prefix)
- `FeatureToggle.isActive("EXAMPLE_TOGGLE_V2")` (different toggle)

### 2.4 Status File Updates

**After processing each file:**

```
Update toggle_removal_status.txt:
- Change file status from "Processing" to "Completed"
- Update progress counter: "Files completed: X/N"
- Update current context number
- Add completion timestamp for the file
```

### 2.5 Context Continuation Logic

**After completing each file:**

```javascript
// Pseudo-logic for AI
if (pendingFilesExist()) {
    createNewTask("File Processing Context - Next File");
} else {
    createNewTask("Cleanup Phase Context");
}
```

## Phase 3: Cleanup and Commit (Final New Context)

### 3.1 Mandatory Context Template

**🚨 CRITICAL: Use EXACTLY this template for cleanup phase new_task:**

```
Tool: new_task
Context: "FEATURE TOGGLE REMOVAL - Cleanup Phase

Target Toggle: [TOGGLE_NAME]
Phase: Final Cleanup and Git Commit

AUTOMATED EXECUTION SEQUENCE - START IMMEDIATELY:

STEP 1 - DELETE STATUS FILE:
execute_command tool:
  command: "rm toggle_removal_status.txt"
  requires_approval: false
Expected: Temporary file removed successfully

STEP 2 - STAGE ALL CHANGES:
execute_command tool:
  command: "git add ."
  requires_approval: false
Expected: All modified files staged for commit

STEP 3 - CREATE STANDARDIZED COMMIT:
execute_command tool:
  command: "git commit -m \"Remove feature toggle [TOGGLE_NAME]\n\nJira: FPA127-10912\""
  requires_approval: false
Expected: Commit created with standard message format

EXECUTION RESTRICTIONS:
- NO build commands (npm, mvn, webpack, etc.)
- NO summary file generation
- NO additional documentation creation
- NO extra verification steps
- ONLY execute the 3 commands above

COMPLETION CRITERIA:
Task complete when all 3 commands execute successfully.

BEGIN EXECUTION IMMEDIATELY UPON CONTEXT ENTRY."
```

**⚠️ MANDATORY COMPLIANCE:**
- Replace [TOGGLE_NAME] with actual toggle name
- Use EXACTLY this format - NO additions or modifications
- DO NOT add verbose explanations or summaries
- DO NOT include historical context or previous work details

### 3.2 Git Commit Message Template

**Standard Format:**
```
Remove feature toggle [TOGGLE_NAME]

Jira: FPA127-10912
```

**Examples:**
- `Remove feature toggle STORY2_BUTTON_HYPERLINK\n\nJira: FPA127-10912`
- `Remove feature toggle NEW_DASHBOARD_FEATURE\n\nJira: FPA127-10912`
- `Remove feature toggle ENHANCED_REPORTING\n\nJira: FPA127-10912`

### 3.3 Cleanup Command Sequence

**Command 1: Status File Cleanup**
```bash
rm toggle_removal_status.txt
# Purpose: Remove temporary tracking file
# Expected: File deleted successfully
```

**Command 2: Git Staging**
```bash
git add .
# Purpose: Stage all modified source files
# Expected: Changes staged for commit
```

**Command 3: Git Commit**
```bash
git commit -m "Remove feature toggle [TOGGLE_NAME]\n\nJira: FPA127-10912"
# Purpose: Create standardized commit with Jira reference
# Expected: Commit created successfully
```

## Complete Automation Workflow

### Workflow Summary for AI Implementation:

```
1. CURRENT CONTEXT: Initial Setup
   ├─ Execute comprehensive search (multiple file patterns)
   ├─ Filter results (exclude build artifacts, include source files)
   ├─ Create toggle_removal_status.txt
   └─ MANDATORY: new_task → File Processing Context #1

2. NEW CONTEXT: File Processing #1
   ├─ Read status file
   ├─ Process first pending file
   ├─ Update status file
   └─ CONDITIONAL: new_task → File Processing #2 OR Cleanup

3. NEW CONTEXT: File Processing #2..N
   ├─ Read status file
   ├─ Process next pending file
   ├─ Update status file
   └─ CONDITIONAL: new_task → Next File OR Cleanup

4. NEW CONTEXT: Cleanup Phase
   ├─ AUTO-EXECUTE: rm toggle_removal_status.txt
   ├─ AUTO-EXECUTE: git add .
   ├─ AUTO-EXECUTE: git commit -m "Remove feature toggle [NAME]"
   └─ COMPLETE: Task finished
```

### Context Transition Rules

**MANDATORY new_task triggers:**
- ✅ After initial setup completion
- ✅ After each individual file processing
- ✅ Before cleanup phase execution

**FORBIDDEN actions:**
- ❌ Processing multiple files in single context
- ❌ Skipping new_task between phases
- ❌ Adding extra steps not defined in guide
- ❌ Modifying git commit message format

## Error Handling and Recovery

### Status File Recovery
If any context fails, the status file preserves current state:
- Completed files remain marked as "Completed"
- Failed file can be marked as "Pending" for retry
- Next context can resume from last successful point

### Git Recovery
If git commands fail in cleanup:
- Status file contains complete change history
- Manual recovery possible using git status
- Re-run cleanup context with fixed git state

## Usage Instructions for AI Assistant

### Pre-execution Checklist:
- [ ] User has provided exact toggle name
- [ ] Current working directory contains source code
- [ ] Git repository is initialized and clean
- [ ] No conflicting feature toggle removals in progress

### Execution Checklist:
- [ ] Comprehensive search executed (all file patterns)
- [ ] Results filtered (exclude build artifacts)
- [ ] Status file created with complete template
- [ ] New context created for file processing
- [ ] Each file processed in separate context
- [ ] Status file updated after each file
- [ ] Cleanup context created after all files
- [ ] All three cleanup commands executed
- [ ] Git commit created with standard format

### Quality Assurance:
- [ ] Only exact toggle matches removed (no partial matches)
- [ ] Feature code preserved (toggle conditions removed)
- [ ] Fallback code removed (disabled state logic)
- [ ] Other conditions preserved (non-toggle logic intact)
- [ ] No build artifacts modified
- [ ] Git history clean with descriptive commit

## Template Files

### Status File Template
```
Feature Toggle Removal Status: {{TOGGLE_NAME}}
=======================================================

Toggle Name (Exact Match Only): {{TOGGLE_NAME}}
Started: {{TIMESTAMP}}

Files to process:
{{#each files}}
{{@index}}. {{path}} - {{status}}
{{/each}}

Progress Tracking:
- Total files found: {{totalFiles}}
- Files completed: {{completedFiles}}/{{totalFiles}}
- Current phase: {{currentPhase}}
- Next action: {{nextAction}}

Context Management:
- Current context: {{currentContext}}
- Next context: {{nextContext}}

Completion Log:
{{#each completedFiles}}
- {{path}} completed at {{timestamp}}
{{/each}}
```

### Template Reference (DO NOT MODIFY - USE EXACT TEMPLATES ABOVE)

These are reference templates showing the structure. **ALWAYS use the exact templates provided in sections 1.4 and 3.1 above.**

**📋 Template Variables to Replace:**
- `[TOGGLE_NAME]` → Actual toggle name (e.g., "STORY2_BUTTON_HYPERLINK")
- `[SPECIFIC_FILE_PATH]` → Actual file path (e.g., "fpa-app/src/Component.js")
- `[CURRENT_NUMBER]` → Current file number (e.g., "2")
- `[TOTAL_NUMBER]` → Total file count (e.g., "5")

**🚫 FORBIDDEN MODIFICATIONS:**
- Adding extra sections or explanations
- Changing the structure or format
- Including verbose descriptions
- Adding historical context or summaries
- Using different wording or phrasing

**✅ COMPLIANCE CHECK:**
Before creating any new_task, verify:
- [ ] Using exact template from section 1.4 or 3.1
- [ ] Only replaced bracketed placeholders
- [ ] No additional content added
- [ ] Maximum 15 lines total
- [ ] No forbidden sections included

---

## Quick Reference

**Key Commands:**
- Search: `search_files path="." regex="TOGGLE_NAME" file_pattern="*.js"`
- Status: Create and update `toggle_removal_status.txt`
- Context: Use `new_task` between each phase
- Cleanup: `rm`, `git add .`, `git commit`

**Critical Rules:**
- Exact matching only (no fuzzy/partial matches)
- One file per context in processing phase
- Mandatory new_task between phases
- Standard git commit message format
- No additional steps beyond defined workflow

**Success Criteria:**
- All toggle references removed (exact matches only)
- Feature code preserved, fallback code removed
- Clean git commit with standard message
- No build artifacts or temporary files remaining
