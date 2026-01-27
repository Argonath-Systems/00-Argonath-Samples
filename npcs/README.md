# NPC Template Samples

This directory contains example NPC configurations demonstrating the full capabilities of the Argonath NPC Framework.

## Templates

| Template | Description | Wealth | Origin |
|----------|-------------|--------|--------|
| [blacksmith-template.yml](blacksmith-template.yml) | Dwarven craftsman with full config | 3 | City/Dwarven |
| [merchant-template.yml](merchant-template.yml) | Wealthy traveling trader | 4 | Foreign/Byzantine |
| [guard-template.yml](guard-template.yml) | Town patrol guard | 1 | City/Francia |

## Usage

### Loading from YAML

```java
// Load YAML into Map
YamlConfiguration config = YamlConfiguration.loadConfiguration(file);
Map<String, Object> data = config.getValues(true);

// Parse into NPCDefinition
NPCDefinitionParser parser = new NPCDefinitionParser();
NPCDefinition npc = parser.parse("blacksmith_thorin", data);
```

### Loading Multiple NPCs

```java
// Load all NPCs from a directory
Path npcDir = Path.of("config/npcs");
Map<String, NPCDefinition> npcs = new HashMap<>();

Files.list(npcDir)
    .filter(p -> p.toString().endsWith(".yml"))
    .forEach(path -> {
        String id = path.getFileName().toString().replace(".yml", "");
        Map<String, Object> data = loadYaml(path);
        npcs.put(id, parser.parse(id, data));
    });
```

## Configuration Sections

### Required Fields

- `display_name` - The NPC's visible name
- `profession` - Their job/role

### Recommended Fields

- `origin` - Multi-dimensional background
- `personality_traits` - Character traits
- `appearance` - Visual configuration
- `sounds` - Audio feedback

### Optional Fields

- `schedule` - Time-based activities
- `combat` - Combat AI settings
- `trade` - Merchant configuration
- `loot` - Death drops

## Creating New Templates

1. Copy an existing template as a starting point
2. Modify the core identity (name, profession, backstory)
3. Configure origin dimensions for narrative generation
4. Set up appearance with appropriate equipment
5. Add sounds and animations
6. Configure loot if applicable
7. Set spawn location and type

## See Also

- [NPC Framework API Reference](../../00-Argonath-Wiki/docs/api-reference/npc-framework.md)
- [Origin Configuration](../config/origins.yml)
- [Personality Traits](../config/personality-traits.yml)
