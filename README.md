# AI Project Management Framework

A comprehensive framework for managing complex projects with AI assistants while avoiding context drift using the **Checkpoint & Payload** approach.

## 📖 Overview

This framework provides structured templates to maintain project context across multiple AI sessions, ensuring your AI collaborator never "forgets" important details. It's based on lessons learned from long-term AI-driven project development.

## 🎯 What's Included

### Core Templates

1. **[Project Bible Template](project_bible_template.md)** - Static Project DNA
   - Stores unchanging project foundations
   - Captures goals, constraints, and philosophy
   - Defines the "North Star" and non-negotiables
   - AI collaboration preferences

2. **[Master Status Template](master_status_template.md)** - Dynamic Progress Tracking
   - Tracks current state and work-in-progress
   - Documents key decisions and their rationale
   - Maintains blockers, challenges, and next steps
   - Session resumption context

### Documentation

- **[Start Here](start_here.md)** - Project handover summary
- **[Walkthrough](walkthrough.md)** - How to use the framework
- **[Why "Bible"?](why_bible.md)** - Terminology rationale

## 🚀 Quick Start

### 1. Copy the Templates

```bash
# Copy both templates to your project directory
cp project_bible_template.md your-project/project_bible.md
cp master_status_template.md your-project/master_status.md
```

### 2. Fill Out Your Project Bible

Edit `project_bible.md` with your project's static information:
- Project goals and vision
- Technical stack and architecture
- Constraints and non-negotiables
- Team structure and preferences

### 3. Initialize Your Master Status

Edit `master_status.md` with your current state:
- Current focus and priorities
- Work completed and in-progress
- Known issues and blockers
- Where you left off

### 4. Start Your AI Session

Begin each AI session with this prompt:

```
I'm working on [PROJECT NAME]. Please read these two documents to get up to speed:

1. project_bible.md - Static project context
2. master_status.md - Current status and where I left off

After reading, let's focus on: [YOUR IMMEDIATE GOAL]
```

## 💡 The Three Strategies

This framework is based on identifying three core approaches to managing AI context:

1. **Single Thread** - Using anchoring summaries in one long conversation
2. **Modular Chat** - Breaking into domain-specific threads (e.g., Technical vs. Creative)
3. **Checkpoint & Payload** ⭐ *(Recommended)* - External "Save State" documents to restore AI memory

The templates in this repo implement the **Checkpoint & Payload** approach.

## 🎯 Benefits

- ✅ **No Context Drift** - AI remembers project details across sessions
- ✅ **Faster Onboarding** - New AI sessions get up to speed instantly
- ✅ **Better Decisions** - Documented rationale prevents re-litigating choices
- ✅ **Clear Progress Tracking** - Always know where you are and what's next
- ✅ **Flexible & Portable** - Works with any AI assistant, any project type

## 📚 When to Use This

Perfect for:
- 🔨 Long-term software development projects
- 📝 Complex creative projects (writing, design, etc.)
- 🎯 Projects with evolving requirements
- 👥 Solo or small team projects with AI assistance
- 🔄 Work that spans multiple sessions/weeks/months

## 🛠️ Best Practices

1. **Update Master Status after every work session** - Even brief ones!
2. **Keep Project Bible stable** - Only update when fundamentals change
3. **Be honest about status** - Helps AI give better advice
4. **Archive old sections** - Move completed work to history files
5. **Link related docs** - Cross-reference other project files

## 📖 Learn More

- Check [start_here.md](start_here.md) for project context
- See [walkthrough.md](walkthrough.md) for detailed usage instructions
- Read [why_bible.md](why_bible.md) to understand the terminology

## 🤝 Contributing

This is a living framework! If you find improvements or have suggestions:
- Open an issue to discuss ideas
- Submit PRs for template enhancements
- Share your experience using the framework

## 📄 License

MIT License - Feel free to use, modify, and distribute as needed.

---

**Made with ❤️ for better human-AI collaboration**
