# Argonath Systems - Sample Projects Repository

**Complete code examples, templates, and starter projects for Argonath Systems development**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Organization](https://img.shields.io/badge/org-Argonath--Systems-181717?logo=github)](https://github.com/Argonath-Systems)

---

## 📚 Overview

This repository contains ready-to-use code samples, project templates, and complete example implementations to help developers get started with Argonath Systems.

---

## 📁 Repository Structure

```
00-Argonath-Samples/
├── getting-started/               # Beginner-Friendly Examples
│   ├── minimal-quest-mod/        # Simple quest mod
│   ├── minimal-npc-mod/          # Basic NPC implementation
│   └── minimal-ui-mod/           # Simple UI mod
├── intermediate/                  # Intermediate Examples
│   ├── quest-chain-example/      # Multi-quest chain
│   ├── custom-objective-example/ # Custom objective types
│   └── complex-dialog-tree/      # Advanced NPC dialogue
├── advanced/                      # Advanced Examples
│   ├── multi-framework-integration/ # Combining multiple frameworks
│   ├── custom-condition-types/      # Custom condition implementations
│   └── performance-optimized-quest/ # Performance best practices
└── templates/                     # Project Templates
    ├── mod-template/             # Template for new mods
    ├── framework-template/       # Template for new frameworks
    └── bundle-template/          # Template for bundles
```

---

## 🎯 Getting Started Examples

### Minimal Quest Mod
A complete, working quest mod demonstrating:
- Quest definition using the Quest Framework
- Basic objective tracking
- Reward system integration
- Quest state persistence

**Quick Start:**
```bash
cd getting-started/minimal-quest-mod
mvn clean package
# Deploy to Hytale mods directory
```

### Minimal NPC Mod
Simple NPC with dialogue:
- NPC registration
- Dialogue tree creation
- Player interaction handling
- Quest integration

### Minimal UI Mod
Basic UI implementation:
- HyUI integration
- Simple page creation
- Event handling
- State management

---

## 🔧 Intermediate Examples

### Quest Chain Example
Multi-quest storyline with:
- Quest dependencies
- Branching narratives
- Shared state between quests
- Complex reward structures

### Custom Objective Example
Creating custom objective types:
- Extending ObjectiveType
- Custom progress tracking
- Event integration
- UI updates

### Complex Dialog Tree
Advanced NPC dialogue:
- Conditional dialogue options
- Player choice tracking
- Quest integration
- Dynamic dialogue generation

---

## 🚀 Advanced Examples

### Multi-Framework Integration
Combining multiple frameworks:
- Quest + NPC + UI integration
- Cross-framework event handling
- Shared data management
- Performance optimization

### Custom Condition Types
Implementing custom conditions:
- Extending the Condition Framework
- Complex evaluation logic
- Performance considerations
- Testing strategies

### Performance-Optimized Quest
Best practices for quest performance:
- Efficient event handling
- Lazy loading
- Caching strategies
- Database optimization

---

## 📋 Project Templates

### Mod Template
Complete template for creating new mods:
- Maven POM configuration
- Directory structure
- Mod entry point
- Basic configuration
- README template

### Framework Template
Template for new framework libraries:
- API design patterns
- Implementation structure
- Test infrastructure
- Documentation template

### Bundle Template
Template for creating bundles:
- Dependency aggregation
- Shaded JAR configuration
- Version management
- Distribution setup

---

## 🔗 Related Repositories

- [00-Argonath-Wiki](https://github.com/Argonath-Systems/00-Argonath-Wiki) - Documentation
- [00-Argonath-Specifications](https://github.com/Argonath-Systems/00-Argonath-Specifications) - Technical specs
- [00-Argonath-External-Docs](https://github.com/Argonath-Systems/00-Argonath-External-Docs) - HyUI & SDK docs
- [Argonath-Systems](https://github.com/Argonath-Systems) - All frameworks and mods

---

## 🤝 Contributing

### Adding New Samples

1. Choose the appropriate difficulty level
2. Create a complete, working example
3. Include comprehensive README
4. Add code comments explaining key concepts
5. Test thoroughly before submitting

### Sample Requirements

- ✅ Must compile and run successfully
- ✅ Include clear README with setup instructions
- ✅ Code should be well-commented
- ✅ Follow Argonath coding standards
- ✅ Include example data/configurations

---

## 📊 Statistics

- **Getting Started Examples**: 10+
- **Intermediate Examples**: 15+
- **Advanced Examples**: 10+
- **Project Templates**: 5+
- **Quest Examples**: 20+

---

## 📖 Usage

### Cloning a Sample

```bash
# Clone the entire repository
git clone https://github.com/Argonath-Systems/00-Argonath-Samples.git

# Or copy just one example
git clone --depth 1 --filter=blob:none --sparse \
  https://github.com/Argonath-Systems/00-Argonath-Samples.git
cd 00-Argonath-Samples
git sparse-checkout set getting-started/minimal-quest-mod
```

### Building a Sample

```bash
cd getting-started/minimal-quest-mod
mvn clean package
```

### Using a Template

```bash
# Copy template to your project directory
cp -r templates/mod-template ../my-new-mod
cd ../my-new-mod
# Update pom.xml with your mod details
# Start coding!
```

---

## 📜 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

**Part of the Argonath Systems ecosystem**  
[GitHub](https://github.com/orgs/Argonath-Systems/) • [Documentation](https://github.com/Argonath-Systems/00-Argonath-Wiki)
