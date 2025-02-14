## Window Naming Conventions
To ensure uniformity across all window names, follow this naming pattern:
`%Window Type% Window`

### **Examples:**
- `Floor Window`
- `Roof Window`
- `Left Window` (Abbreviations like this are fine, if the meaning is clear)

## Window Type Conventions
To maintain consistency and prevent conflicts, follow these rules when defining window types:
- Use UpperCamelCase
- Be specific (e.g. `SideLeft`)
- Follow official names whenever possible

## Official Window Types
ShipWindow officially uses the following types:

| Part       | GameObject  |
| ---------- | ----------  |
| Roof       | `Roof`      |
| Floor      | `Floor`     |
| Door       | `Door`      |
| Left Wall  | `SideLeft`  |
| Right Wall | `SideRight` |
| Back Wall  | `SideBack`  |

## Defining Custom Window Types

For modified ships, you might need to "invent" new window types.
Follow the existing pattern when doing so.

### **Example Custom Window Types**
| Custom Part  | Example |
|----------------|---------------------|
| Upper Left Wall | `SideUpperLeft`     |
| Second Floor | `FloorSecondStory`    |

Before thinking of new types, check the respected wiki to avoid conflicts!