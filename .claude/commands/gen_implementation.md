# Generate Implementation

## Feature/PRD file: $ARGUMENTS

Complete end-to-end implementation from PRD analysis to working code. This command orchestrates both the implementation plan generation and development execution workflows defined in the project's Cursor rules.

## Process Overview

This command executes a two-phase approach:

### Phase 1: Implementation Plan Generation
Following `.cursor/rules/generate.mdc` workflow to:
1. Analyze the PRD/feature specification thoroughly
2. Generate comprehensive implementation plan with tech stack research
3. Create all required documentation files in `/Docs/` folder

### Phase 2: Development Execution
Following `.cursor/rules/workflow.mdc` workflow to:
1. Execute implementation tasks systematically
2. Follow project structure and documentation standards
3. Implement working code with proper testing and validation

## Execution Steps

### Step 1: PRD Analysis & Plan Generation
Execute the **PRD Implementation Plan Generator** workflow:

#### PRD Analysis
- Read and understand the entire PRD/feature document thoroughly
- Extract and list all features mentioned in the PRD
- Categorize features by priority (must-have, should-have, nice-to-have)
- Identify technical requirements and constraints
- Note any integration requirements or dependencies

#### Feature Identification
For each feature identified:
- Provide a clear, concise description
- Identify the user story or use case it addresses
- Note any technical complexity or special requirements
- Determine if it's a frontend, backend, or full-stack feature

#### Technology Stack Research
Before creating the implementation plan:
- Research and identify the most appropriate tech stack
- Search the web for current best practices and documentation
- Provide links to official documentation for all recommended technologies
- Consider project scale, team expertise, performance, scalability, budget, and timeline

#### Implementation Staging
Break down the implementation into logical stages:
1. **Stage 1: Foundation & Setup** - Environment, architecture, infrastructure
2. **Stage 2: Core Features** - Essential functionality, main user flows
3. **Stage 3: Advanced Features** - Complex functionality, integrations
4. **Stage 4: Polish & Optimization** - UI/UX enhancements, performance, testing

#### Documentation Creation
Create the following files in `/Docs/` folder:

**`/Docs/Implementation.md`**
- Complete implementation plan with feature analysis
- Recommended tech stack with documentation links
- All implementation stages with checkboxes using `- [ ]` format
- Resource links and timeline information

**`/Docs/project_structure.md`**
- Detailed folder structure for the entire project
- File organization patterns and module hierarchy
- Configuration file locations and asset organization
- Build and deployment structure

**`/Docs/UI_UX_doc.md`**
- Design system specifications and UI component guidelines
- User experience flow diagrams and responsive design requirements
- Accessibility standards and style guide
- Component library organization and user journey maps

### Step 2: Development Implementation
Execute the **Development Agent Workflow**:

#### Pre-Implementation Setup
- Consult `/Docs/Implementation.md` for current stage and available tasks
- Check task dependencies and prerequisites
- Verify scope understanding

#### Task Execution Protocol
For each implementation task:

1. **Task Assessment**
   - Read subtask from `/Docs/Implementation.md`
   - For complex subtasks: Create todo list using TodoWrite tool
   - For simple subtasks: Implement directly

2. **Documentation Research**
   - Check `/Docs/Implementation.md` for relevant documentation links
   - Read and understand documentation before implementing

3. **UI/UX Implementation**
   - Consult `/Docs/UI_UX_doc.md` before implementing UI/UX elements
   - Follow design system specifications and responsive requirements

4. **Project Structure Compliance**
   - Check `/Docs/project_structure.md` before creating files/folders
   - Follow established patterns for commands and dependencies

5. **Error Handling**
   - Check `/Docs/Bug_tracking.md` for similar issues (create if doesn't exist)
   - Document all errors and solutions in Bug_tracking.md

6. **Task Completion**
   - Mark tasks complete only when fully functional
   - Ensure code follows project structure guidelines
   - Verify UI/UX matches specifications
   - Confirm no errors or warnings remain

#### File Reference Priority
1. `/Docs/Bug_tracking.md` - Check for known issues first
2. `/Docs/Implementation.md` - Main task reference
3. `/Docs/project_structure.md` - Structure guidance
4. `/Docs/UI_UX_doc.md` - Design requirements

## Output Deliverables

### Documentation Files
- **`/Docs/Implementation.md`** - Complete implementation plan with staged tasks
- **`/Docs/project_structure.md`** - Detailed project structure and organization
- **`/Docs/UI_UX_doc.md`** - Design system and user experience specifications
- **`/Docs/Bug_tracking.md`** - Error documentation and solutions (created as needed)

### Implementation Code
- Working codebase following the implementation plan
- Proper project structure as defined in documentation
- UI/UX implementation matching design specifications
- Comprehensive testing and error handling

## Success Criteria

The command succeeds when:
- All documentation files are created and comprehensive
- Implementation plan includes realistic timelines and tech stack research
- All tasks in `/Docs/Implementation.md` are marked complete
- Code follows project structure guidelines
- UI/UX matches specifications in `/Docs/UI_UX_doc.md`
- No errors or warnings remain
- Project is fully functional according to PRD requirements

## Critical Rules
- **NEVER** skip documentation consultation
- **NEVER** mark tasks complete without proper testing
- **NEVER** ignore project structure guidelines
- **NEVER** implement UI without checking UI_UX_doc.md
- **ALWAYS** document errors and solutions in Bug_tracking.md
- **ALWAYS** follow the established workflow process
- **ALWAYS** provide actual links to official documentation
- **ALWAYS** use `- [ ]` format for checkboxes in implementation plan

Remember: The goal is to build a cohesive, well-documented, and maintainable project that fully implements the PRD requirements through systematic execution of both planning and development workflows.