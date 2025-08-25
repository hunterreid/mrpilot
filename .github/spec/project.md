# Unit of Measure (UOM) Management System

## Project Overview

The Unit of Measure (UOM) Management System is a web application designed to manage complex unit system collections. The application provides visualization, navigation, and management capabilities for unit systems, with support for API and SI (International System of Units) as default systems, and the ability to create custom unit systems.

## Architecture

This application follows the microfrontend architecture principles as outlined in the [Microfrontend Architecture](./spec/ARCHITECTURE/microfrontend-architecture.md) specification, featuring a simple two-service architecture:

- **Frontend Service**: Modern web application using Module Federation
- **Backend Service**: API service providing business logic and data management

## Core Features

### Phase 1: Visualization and Navigation
- Display and navigate API unit system
- Display and navigate SI unit system
- Browse unit classes within each system
- View unit measures and their relationships
- Data structure preservation (no modification of existing JSON structure)

### Phase 2: Custom Unit System Management
- Create custom unit systems based on API or SI templates
- Delta-based modifications (changes tracked against base systems)
- Add units to unit classes within specific unit systems
- Maintain referential integrity across systems

## Data Structure & Critical Preservation Rules

The application works with a complex JSON structure containing unit systems with **critical enum structure preservation requirements**:

### 🚨 **CRITICAL DATA INTEGRITY RULES** 🚨

**NEVER MODIFY EXISTING ENUM STRUCTURES**: The key-value pairings in the measures array and system identifiers are **immutable** and changing them will cause **breaking changes** across the entire system.

#### **Preservation Requirements:**
1. **Measure Identifiers**: All existing `identifier` values in the measures array are **permanent**
2. **System Identifiers**: All existing system `identifier` values are **permanent**
3. **Unit Class Identifiers**: All existing unit class `identifier` values are **permanent**
4. **Conversion Factors**: All existing `multiplier` and `offset` values are **permanent**

#### **Expansion Rules:**
- **New Measures**: Can ONLY be added at the **END** of the measures array (bottom)
- **New Systems**: Can be added with new identifier values (increment from highest)
- **New Unit Classes**: Can be added to existing systems with proper conversion consideration
- **Conversion Factors**: New measures must have properly calculated conversion factors relative to base units

### **Data Structure Overview**

```json
{
  "systems": [
    {
      "id": "string",                    // Unique system UUID - IMMUTABLE
      "identifier": number,              // System enum ID - IMMUTABLE
      "revision": number,                // Version tracking
      "name": "string",                  // Human readable name
      "description": "string",           // System description
      "protected": boolean,              // True for API/SI, false for custom
      "unitClasses": [
        {
          "id": "string",                // Unique class UUID - IMMUTABLE
          "identifier": number,          // Class enum ID - IMMUTABLE
          "name": "string",              // Class name (e.g., "Length", "Mass")
          "precision": number,           // Default precision for this class
          "fixedPrecision": number,      // Fixed precision (-1 for dynamic)
          "precisionMeasureId": number,  // ID of measure used for precision
          "unitSystemId": "string",      // Parent system UUID
          "selectedMeasureId": number,   // Default selected measure ID
          "unitSystems": {               // Cross-system measure mappings
            "1": {                       // System identifier key
              "measureId": number,       // Measure ID for this system
              "fixedPrecision": number   // Precision override
            }
          },
          "unitMeasures": [number]       // Array of measure IDs in this class
        }
      ]
    }
  ],
  "measures": [
    {
      "identifier": number,             // Measure enum ID - IMMUTABLE
      "name": "string",                 // Unit symbol/name (e.g., "ft", "m")
      "description": "string",          // Human description
      "multiplier": number,             // Conversion factor to base unit - IMMUTABLE
      "offset": number                  // Conversion offset (for temperature, etc.) - IMMUTABLE
    }
  ]
}
          "selectedMeasureId": number,
          "unitSystems": {},
          "unitMeasures": []
        }
      ]
    }
  ]
}
```

### **Data Relationships & Processing Logic**

#### **System-Measure Relationships:**

1. **Systems → Unit Classes → Measures**: Each system contains unit classes, each class references specific measures by their identifiers
2. **Cross-System References**: Unit classes can reference measures across different systems via `unitSystems` mappings
3. **Measure Resolution**: `unitMeasures` arrays contain measure identifiers that must be resolved from the measures array

#### **Key Data Processing Requirements:**

1. **Measure Resolution**: When returning unit class data, `unitMeasures` array IDs must be resolved to full measure objects
2. **Cross-System Compatibility**: Unit classes must properly map measures between API and SI systems
3. **Conversion Calculations**: All unit conversions use `multiplier` and `offset` from the measures array

#### **Current API Issue Root Cause:**

The `/api/systems` endpoint returns empty `{}` objects in `unitClasses` because:

- **Missing Measure Resolution**: The service loads systems but doesn't resolve measure IDs to full objects
- **Data Structure Mismatch**: Frontend expects populated measure objects, backend returns raw structure
- **Incomplete Data Transformation**: Need to transform `unitMeasures: [1,2,3]` into full measure objects

### **Data File Locations & Hierarchy:**

```
📁 UOM Data Management
├── 📄 edge_uoms.json (root)           # Source template - NEVER MODIFY
├── 📁 apps/backend/data/
│   ├── 📄 edge_uoms.json              # Backup template
│   └── 📁 appdata/
│       ├── 📄 edge_uoms.json          # Working data file
│       └── 📁 backups/                # Timestamped backups
```

### **Critical Data Integrity Workflows:**

#### **Startup Data Initialization:**

1. Check if `apps/backend/data/appdata/edge_uoms.json` exists
2. If missing, copy from `edge_uoms.json` (root template)
3. Validate data structure integrity
4. Load into memory with proper measure resolution

#### **Data Modification Rules:**

1. **Read-Only Template**: Never modify root `edge_uoms.json`
2. **Working Data Only**: All changes go to `appdata/edge_uoms.json`
3. **Backup Before Changes**: Create timestamped backup before any modification
4. **Atomic Operations**: Use temporary files and atomic rename for saves
5. **Validation**: Validate structure before and after any changes

### **Required API Data Transformation Fix**

#### **Problem:**
The `/api/systems` endpoint currently returns:
```json
{
  "systems": [
    {
      "name": "API",
      "unitClasses": [{}, {}, {}]  // Empty objects instead of data
    }
  ]
}
```

#### **Root Cause:**
- UOM Service loads raw data structure correctly
- Missing data transformation layer to resolve measure IDs to objects
- Frontend expects populated unit class objects with resolved measures

#### **Required Solution:**
1. **Enhance UOM Service**: Add measure resolution logic to transform `unitMeasures: [1,2,3]` into full objects
2. **Data Transformation**: Create utility to resolve measure IDs from the measures array
3. **API Response Format**: Ensure unit classes return complete data structures, not empty objects
4. **Testing**: Verify all measure resolutions work correctly across systems

#### **Expected API Response After Fix:**
```json
{
  "systems": [
    {
      "name": "API",
      "unitClasses": [
        {
          "id": "685afb0c2157cc99c8803772",
          "name": "Amps",
          "measures": [
            {
              "identifier": 12,
              "name": "A",
              "description": "amperes",
              "multiplier": 1,
              "offset": 0
            }
          ]
        }
      ]
    }
  ]
}
```

### Default Systems

- **API System**: English unit system (identifier: 1, protected: true)
- **SI System**: International System of Units (identifier: 2, protected: true)

## Technical Requirements

### Frontend Service
- Modern web framework with Module Federation support
- Responsive design with mobile compatibility
- Component-based architecture with shared libraries
- State management for complex data structures
- Real-time UI updates

### Backend Service
- RESTful API design
- Unit system data management
- Business logic for unit conversions
- Data validation and integrity checks
- Support for CRUD operations on custom systems

### Data Management
- Preserve existing JSON enum structure
- Support for delta-based custom systems
- Referential integrity maintenance
- Data validation and constraint enforcement

## User Experience

### Rich Responsive Interface Design

#### Top-Level Navigation
- **System Selection Tabs**: Horizontal tabs at the top for API, SI, and custom unit systems
  - Visual distinction between system types with icons and colors
  - Active tab highlighting with proper contrast
  - Smooth transitions between system selections
- **Create Custom System**: Plus button alongside system tabs for creating new custom systems
  - Clear call-to-action styling with hover effects
  - Accessible focus states and keyboard navigation
- **System Information**: Rich description and metadata display for the currently selected system
  - Informational panel with system details, unit class count, and description
  - Color-coded system type indicators

#### Split-View Layout
- **Left Panel (1/3 width)**: Unit Classes Navigator
  - Modern card-based layout for unit classes with hover effects
  - Click-to-select interaction with visual selection indicators
  - Unit count and class metadata display with proper typography
  - Search and filter capabilities for large class lists (future enhancement)
  - Responsive design that stacks on mobile devices

- **Right Panel (2/3 width)**: Unit Class Details
  - Comprehensive configuration display with organized sections
  - Grid layout for unit class properties and settings
  - Unit measures within the class with individual configurations
  - Visual indicators for selected and precision measures with badges
  - Interactive elements with proper spacing and hierarchy

#### Custom System Creation Modal
When the plus button is clicked, a modal dialog should appear with:
- **Base System Selection**: Dropdown to choose API or SI as starting point
- **System Name**: Text input for custom system name with validation
- **System Description**: Text area for system description
- **Create/Cancel Actions**: Modal controls with proper validation and error handling
- **Form Validation**: Real-time validation with clear error messages
- **Loading States**: Progress indicators during system creation

### Navigation Features
- Single-click unit class selection with immediate detail display
- Visual feedback for selected items and hover states
- Responsive design that adapts to different screen sizes
- Keyboard navigation support for accessibility

### Visualization
- Clean, modern card-based design with proper spacing
- Color-coded system types (API, SI, Custom) with distinct visual indicators
- Responsive grid layouts that adapt to content
- Loading states and error handling with user-friendly messages
- Interactive elements with smooth transitions and animations

### Management
- Create new custom unit systems with guided workflow
- Delta-based modification tracking for custom systems
- Add/remove units from unit classes within custom systems
- Real-time preview of changes before committing
- Undo/redo capabilities for modifications

## Deployment Architecture

### Development Environment
- Frontend development server (Port: 4201)
- Backend development server
- Hot reloading and rapid iteration
- Docker containerization for consistency

### Production Environment
- Containerized deployment
- CI/CD pipeline integration
- Load balancing and scaling
- Monitoring and logging

## Security Considerations

- API authentication and authorization
- Data validation and sanitization
- Protection of default systems (API/SI)
- Secure communication between services
- User session management

## Success Criteria

### Phase 1 Completion
- [ ] Successfully display API unit system structure
- [ ] Successfully display SI unit system structure
- [ ] Navigate through unit classes and measures
- [ ] Preserve data structure integrity
- [ ] Responsive web interface

### Phase 2 Completion
- [ ] Create custom unit systems based on API/SI
- [ ] Implement delta tracking for modifications
- [ ] Add units to unit classes
- [ ] Maintain referential integrity
- [ ] Data persistence and retrieval

## Technology Stack

Detailed technology stack decisions and rationale are documented in [TECH_STACK.md](./spec/TECH_STACK.md).

## File Structure

```
uom/
├── frontend/           # Frontend service
├── backend/            # Backend service
├── docker-compose.yml  # Multi-service orchestration
├── .github/            # Project documentation
└── edge_uoms.json     # Sample data structure
```

## Development Workflow

1. **Setup**: Initialize both frontend and backend services
2. **Data Integration**: Load and parse edge_uoms.json structure
3. **API Development**: Create endpoints for unit system operations
4. **Frontend Development**: Build navigation and visualization components
5. **Integration**: Connect frontend and backend services
6. **Testing**: Validate data integrity and user workflows
7. **Deployment**: Containerize and deploy services

## Current UI Issues and Enhancement Requirements

### Current State Assessment
The current UI implementation has the following limitations:
- **Basic styling**: Raw HTML appearance with minimal visual enhancement
- **Non-functional buttons**: API and SI system tabs do not respond to user interaction
- **Limited responsiveness**: Interface lacks modern responsive design patterns
- **Poor visual hierarchy**: Information is not well-organized or visually prioritized
- **Missing interactive feedback**: No hover states, transitions, or user feedback mechanisms

### Required UI Enhancements

#### Phase 1: Foundation Improvements
1. **Enhanced Styling System**
   - Implement comprehensive design system with consistent color palette
   - Add proper typography hierarchy with responsive font scaling
   - Create cohesive spacing and layout system
   - Implement modern shadow and border treatments

2. **Interactive Component Library**
   - Enhance existing UI components (Button, Card, Tabs, Dialog)
   - Add hover states, focus indicators, and smooth transitions
   - Implement loading states and progress indicators
   - Add proper accessibility features (ARIA labels, keyboard navigation)

3. **Responsive Design Framework**
   - Mobile-first responsive design approach
   - Flexible grid system for different screen sizes
   - Touch-friendly interface elements for mobile devices
   - Optimized navigation patterns for tablet and desktop

#### Phase 2: Advanced UI Features
1. **Rich Visual Design**
   - Modern card-based layouts with elevation and depth
   - Color-coded system identification (API: blue, SI: green, Custom: purple)
   - Visual indicators for data relationships and hierarchy
   - Smooth animations and micro-interactions

2. **Enhanced Navigation Experience**
   - Breadcrumb navigation for deep system exploration
   - Quick search and filter capabilities
   - Keyboard shortcuts for power users
   - Context-sensitive help and tooltips

3. **Data Visualization**
   - Visual representation of unit relationships
   - Conversion factor displays with interactive elements
   - System comparison views
   - Real-time data updates with optimistic UI patterns

## Next Steps

1. Define detailed technical stack in TECH_STACK.md
2. Create frontend and backend directory structures
3. Set up Docker configuration for both services
4. Implement initial data loading and API endpoints
5. Develop basic navigation and visualization features
