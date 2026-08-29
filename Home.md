# OK-CANVAS-EXPORT Wiki

Here's the complete wiki content for your GitHub repository. Create each page separately in your GitHub Wiki.

---

## 🏠 Home

# Welcome to the OK-CANVAS-EXPORT Wiki

**OK-CANVAS-EXPORT** is a React library that exports complete SVG diagrams and canvases as high-quality PNG or SVG files, including content outside the visible viewport.

## What is OK-CANVAS-EXPORT?

This library solves a common problem in diagram editors: **viewport culling**. When diagrams are large, many editors only render what's visible to optimize performance. This library forces a full render pass, captures the complete SVG, and exports it as a high-quality image.

## Key Features

- ✅ Export complete SVG content beyond the viewport
- ✅ High-quality PNG rendering with configurable scale
- ✅ SVG format preservation
- ✅ Configurable margins and backgrounds
- ✅ Transparent background support
- ✅ React hook for simple integration
- ✅ TypeScript support
- ✅ Zero runtime dependencies except React

## Quick Navigation

- [Getting Started](/wiki/Getting-Started) - Installation and first export
- [API Reference](/wiki/API-Reference) - Complete API documentation
- [Examples](/wiki/Examples) - Code examples for common use cases
- [Contributing](/wiki/Contributing) - How to contribute to the project

## Why Use This Library?

| Problem | Solution |
|---------|----------|
| Viewport culling hides parts of your diagram | Forces full render before export |
| Low-quality PNG exports | Configurable scale for high resolution |
| Complex SVG manipulation | Automated SVG preparation and serialization |
| CSS custom properties not resolved | Automatic resolution during export |

## Browser Support

Works in all modern browsers that support:
- SVG and `SVGElement.getBBox()`
- Canvas API
- Blob and URL.createObjectURL()
- Image API

## License

MIT - Free for personal and commercial use.

---

## 🚀 Getting Started

# Getting Started with OK-CANVAS-EXPORT

This guide will help you set up and use OK-CANVAS-EXPORT in your React project.

## Installation

### Bun
```bash
bun add ok-canvas-export
```

### npm
```bash
npm install ok-canvas-export
```

### pnpm
```bash
pnpm add ok-canvas-export
```

### Yarn
```bash
yarn add ok-canvas-export
```

## Requirements

- React >= 18
- Browser environment

## Minimal Example

Here's the simplest working example:

```tsx
import { useRef } from 'react';
import { useDiagramExport } from 'ok-canvas-export';

function MyDiagram() {
  const svgRef = useRef<SVGSVGElement>(null);
  
  const { exportDiagram, isExporting } = useDiagramExport({
    svgRef,
    projectName: 'my-diagram',
  });

  const handleExport = async () => {
    await exportDiagram({
      format: 'png',
      background: '#ffffff',
      scale: 2,
    });
  };

  return (
    <div>
      <svg ref={svgRef} width="800" height="600">
        <rect x="50" y="50" width="200" height="100" fill="#4A90E2" />
        <circle cx="400" cy="200" r="80" fill="#E24A4A" />
        <text x="50" y="200">Your diagram content here</text>
      </svg>
      
      <button onClick={handleExport} disabled={isExporting}>
        {isExporting ? 'Exporting...' : 'Export Diagram'}
      </button>
    </div>
  );
}
```

## Using with Diagram Data

If you have structured diagram data:

```tsx
import { useRef } from 'react';
import { useDiagramExport } from 'ok-canvas-export';

interface Table {
  id: string;
  x: number;
  y: number;
  fields: any[];
}

function DiagramEditor() {
  const svgRef = useRef<SVGSVGElement>(null);
  
  const diagramData = {
    tables: [
      { id: 'users', x: 100, y: 100, fields: ['id', 'name', 'email'] },
      { id: 'posts', x: 400, y: 100, fields: ['id', 'title', 'content'] },
    ],
    relationships: [
      { from: 'users', to: 'posts', type: 'one-to-many' },
    ],
  };

  const getTableHeight = (tableId: string) => {
    const table = diagramData.tables.find(t => t.id === tableId);
    return table ? table.fields.length * 30 + 40 : 0;
  };

  const { exportDiagram, isExporting } = useDiagramExport({
    svgRef,
    diagramData,
    getTableHeight,
    projectName: 'database-schema',
  });

  // ... rest of your component
}
```

## What's Next?

- Check the [API Reference](/wiki/API-Reference) for all options
- See [Examples](/wiki/Examples) for advanced use cases
- Learn about [Viewport Culling](/wiki/Viewport-Culling) if you use virtualization

---

## 📖 API Reference

# API Reference

Complete API documentation for OK-CANVAS-EXPORT.

## useDiagramExport

The main React hook that provides diagram export functionality.

### Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `svgRef` | `React.RefObject<SVGSVGElement>` | ✅ Yes | Reference to the SVG element to export |
| `diagramData` | `DiagramData` | ❌ No | Optional structured diagram data |
| `getTableHeight` | `GetTableHeight` | ❌ No | Function to calculate table heights |
| `projectName` | `string` | ❌ No | Name used in generated filenames |

### Returns

| Property | Type | Description |
|----------|------|-------------|
| `isExporting` | `boolean` | Whether an export is currently running |
| `exportDiagram` | `Function` | Function to start an export |
| `exportAllTables` | `boolean` | Full rendering mode flag |
| `setExportAllTables` | `Function` | Toggle full rendering mode |

### Example

```tsx
const { exportDiagram, isExporting, setExportAllTables } = useDiagramExport({
  svgRef,
  projectName: 'my-diagram',
});

// Enable full render mode before export
setExportAllTables(true);

// Export
await exportDiagram({
  format: 'png',
  background: '#ffffff',
});
```

## exportDiagram Options

The main export function accepts the following options:

| Option | Type | Default | Description |
|--------|------|---------|-------------|
| `format` | `'png' \| 'svg'` | `'png'` | Output format |
| `background` | `string` | `'white'` | Background color |
| `scale` | `number` | `2` | PNG resolution scale |
| `margin` | `number` | `100` | Space around content |
| `fileName` | `string` | Auto-generated | Custom filename |
| `onProgress` | `Function` | - | Progress callback |

### Background Color Formats

```ts
// Named colors
background: 'white'
background: 'transparent'

// Hex
background: '#C300FF'
background: '#1a1a1a'

// RGB
background: 'rgb(30, 30, 30)'

// HSL
background: 'hsl(260, 80%, 50%)'

// RGBA
background: 'rgba(0, 0, 0, 0.8)'
```

### PNG Export Example

```ts
await exportDiagram({
  format: 'png',
  background: '#ffffff',
  scale: 3,  // 3x resolution
  margin: 50,  // 50px padding
  fileName: 'my-diagram-high-res',
  onProgress: (status) => {
    console.log('Export progress:', status);
  },
});
```

### SVG Export Example

```ts
await exportDiagram({
  format: 'svg',
  background: 'transparent',
  margin: 20,
});
```

## Low-Level API

### calculateDimensions

Calculates diagram dimensions from data.

```ts
const dimensions = calculateDimensions({
  tables: [...],
  getTableHeight: (id) => 100,
});
```

### calculateSvgDimensions

Calculates real graphical bounds of an SVG.

```ts
const bounds = calculateSvgDimensions(svgElement);
// Returns { x, y, width, height }
```

### serializeSvg

Serializes SVG with resolved CSS properties.

```ts
const svgString = serializeSvg(svgElement);
```

### renderHighQuality

Renders SVG to high-resolution canvas.

```ts
const canvas = await renderHighQuality(svgElement, {
  scale: 2,
  backgroundColor: '#ffffff',
  margin: 100,
});
```

### downloadBlob

Downloads a Blob with generated filename.

```ts
await downloadBlob(blob, 'diagram.png');
```

## Type Definitions

### DiagramData

```ts
interface DiagramData {
  tables: Array<{
    id: string;
    x: number;
    y: number;
    fields: any[];
  }>;
  relationships: any[];
}
```

### GetTableHeight

```ts
type GetTableHeight = (tableId: string) => number;
```

---

## 🎯 Examples

# Examples

Practical examples for common use cases.

## Basic Export

```tsx
import { useRef } from 'react';
import { useDiagramExport } from 'ok-canvas-export';

function BasicExport() {
  const svgRef = useRef<SVGSVGElement>(null);
  const { exportDiagram, isExporting } = useDiagramExport({
    svgRef,
    projectName: 'basic-diagram',
  });

  return (
    <>
      <svg ref={svgRef} width="600" height="400">
        <rect x="50" y="50" width="500" height="300" fill="#f0f0f0" />
        <text x="100" y="100">My Diagram</text>
      </svg>
      <button onClick={() => exportDiagram({ format: 'png' })}>
        Export
      </button>
    </>
  );
}
```

## High-Resolution Export

```tsx
async function exportHighResolution() {
  await exportDiagram({
    format: 'png',
    scale: 4,  // 4x resolution for printing
    background: '#ffffff',
    margin: 200,
  });
}
```

## Transparent Background for SVG

```tsx
async function exportTransparentSVG() {
  await exportDiagram({
    format: 'svg',
    background: 'transparent',
    margin: 50,
  });
}
```

## Export with Progress Tracking

```tsx
function ExportWithProgress() {
  const [status, setStatus] = useState('');
  const [progress, setProgress] = useState(0);

  const handleExport = async () => {
    await exportDiagram({
      format: 'png',
      onProgress: (msg) => {
        setStatus(msg);
        // Update progress based on status
        if (msg.includes('Rendering')) setProgress(50);
        if (msg.includes('Downloading')) setProgress(100);
      },
    });
  };

  return (
    <div>
      <button onClick={handleExport}>Export</button>
      <div>Status: {status}</div>
      <progress value={progress} max="100" />
    </div>
  );
}
```

## Custom Filename with Timestamp

```tsx
async function exportWithTimestamp() {
  const timestamp = new Date().toISOString().replace(/[:.]/g, '-');
  
  await exportDiagram({
    format: 'png',
    fileName: `diagram-${timestamp}`,
  });
}
```

## Multiple Format Export

```tsx
async function exportAllFormats() {
  // Export PNG
  await exportDiagram({
    format: 'png',
    fileName: 'diagram',
  });
  
  // Export SVG
  await exportDiagram({
    format: 'svg',
    fileName: 'diagram',
  });
}
```

## Export with Custom Margin

```tsx
async function exportWithCustomMargin() {
  await exportDiagram({
    format: 'png',
    margin: 150,  // 150px padding around content
    background: '#f5f5f5',
  });
}
```

## Using with Viewport Culling

```tsx
function DiagramWithCulling() {
  const svgRef = useRef<SVGSVGElement>(null);
  const [isVisible, setIsVisible] = useState({});
  
  const { 
    exportDiagram, 
    exportAllTables, 
    setExportAllTables 
  } = useDiagramExport({
    svgRef,
    projectName: 'large-diagram',
  });

  // Enable full render before export
  const handleExport = async () => {
    setExportAllTables(true);
    await exportDiagram({ format: 'png' });
    setExportAllTables(false);
  };

  return (
    <svg ref={svgRef}>
      {tables.map(table => (
        // Only render visible tables unless exporting
        {(exportAllTables || isVisible[table.id]) && (
          <Table key={table.id} {...table} />
        )
      })}
    </svg>
  );
}
```

## Integration with UI Libraries

### With Material-UI

```tsx
import Button from '@mui/material/Button';
import CircularProgress from '@mui/material/CircularProgress';

function MUIExport() {
  const { exportDiagram, isExporting } = useDiagramExport({ svgRef });
  
  return (
    <Button
      variant="contained"
      onClick={() => exportDiagram({ format: 'png' })}
      disabled={isExporting}
      startIcon={isExporting ? <CircularProgress size={20} /> : null}
    >
      {isExporting ? 'Exporting...' : 'Export Diagram'}
    </Button>
  );
}
```

### With Tailwind CSS

```tsx
function TailwindExport() {
  const { exportDiagram, isExporting } = useDiagramExport({ svgRef });
  
  return (
    <button
      onClick={() => exportDiagram({ format: 'png' })}
      disabled={isExporting}
      className="px-4 py-2 bg-blue-500 text-white rounded hover:bg-blue-600 disabled:opacity-50"
    >
      {isExporting ? 'Exporting...' : 'Export Diagram'}
    </button>
  );
}
```

---

## 🔧 Viewport Culling

# Viewport Culling

This guide explains how OK-CANVAS-EXPORT handles viewport culling and virtualization.

## What is Viewport Culling?

Viewport culling is a performance optimization technique used in diagram editors and large SVGs. Only elements visible in the current viewport are rendered, which improves performance for large diagrams.

### The Problem

When using viewport culling, elements outside the visible area are not rendered. This means:

Visible Area: 800x600
Diagram Size: 5000x4000

Rendered: Only elements in the 800x600 viewport
Hidden: ~90% of the diagram

When you take a screenshot, you only get what's visible - not the complete diagram.

### How OK-CANVAS-EXPORT Solves This

The library provides `exportAllTables` flag that forces full rendering before export:

```tsx
const { exportDiagram, exportAllTables, setExportAllTables } = useDiagramExport({
  svgRef,
});

// Enable full render
setExportAllTables(true);

// Export the complete diagram
await exportDiagram({
  format: 'png',
});

// Restore normal rendering
setExportAllTables(false);
```

## Implementation Example

### Basic Viewport Culling

```tsx
function DiagramWithCulling() {
  const svgRef = useRef<SVGSVGElement>(null);
  const [visibleTables, setVisibleTables] = useState([]);
  const { exportAllTables, setExportAllTables } = useDiagramExport({
    svgRef,
  });

  const isVisible = (table) => {
    // Your visibility logic (e.g., check if within viewport)
    return visibleTables.includes(table.id);
  };

  return (
    <svg ref={svgRef}>
      {tables.map(table => {
        // Only render if visible OR during full export
        if (!exportAllTables && !isVisible(table)) {
          return null;
        }
        return <Table key={table.id} {...table} />;
      })}
    </svg>
  );
}
```

### Advanced: Virtual Scrolling

```tsx
function VirtualizedDiagram() {
  const svgRef = useRef<SVGSVGElement>(null);
  const { exportAllTables, setExportAllTables } = useDiagramExport({
    svgRef,
  });

  return (
    <div style={{ height: '600px', overflow: 'auto' }}>
      <svg ref={svgRef} width="2000" height="2000">
        {tables.map(table => {
          // Only render tables near the viewport
          const isNearViewport = checkVisibility(table, viewport);
          if (!exportAllTables && !isNearViewport) {
            return null;
          }
          return <Table key={table.id} {...table} />;
        })}
      </svg>
    </div>
  );
}
```

### Export Flow

The export process handles culling automatically:

1. **Enable Full Render**: `setExportAllTables(true)`
2. **Wait for Render**: All elements become visible
3. **Calculate Bounds**: Real SVG dimensions are calculated
4. **Create SVG Clone**: Complete SVG is cloned
5. **Export**: High-quality export is generated
6. **Restore**: `setExportAllTables(false)` restores normal rendering

### Best Practices

1. **Always reset after export**
```tsx
const handleExport = async () => {
  setExportAllTables(true);
  // Wait for React to re-render
  await new Promise(resolve => setTimeout(resolve, 100));
  await exportDiagram({ format: 'png' });
  setExportAllTables(false);
};
```

2. **Handle loading states**
```tsx
const [isFullRender, setIsFullRender] = useState(false);

const handleExport = async () => {
  setIsFullRender(true);
  setExportAllTables(true);
  await exportDiagram({ format: 'png' });
  setExportAllTables(false);
  setIsFullRender(false);
};
```

3. **Use with virtualization libraries**
```tsx
import { useVirtual } from 'react-virtual';

// Works with any virtualization library
function VirtualizedExport() {
  const rowVirtualizer = useVirtual({
    size: tables.length,
    parentRef: containerRef,
  });

  return (
    <svg ref={svgRef}>
      {rowVirtualizer.virtualItems.map(virtualRow => {
        const table = tables[virtualRow.index];
        if (!exportAllTables && !virtualRow.isVisible) {
          return null;
        }
        return <Table key={table.id} {...table} />;
      })}
    </svg>
  );
}
```

## Performance Considerations

- Full render mode may be slow for very large diagrams
- Use with caution on diagrams with 1000+ elements
- Consider showing a loading indicator during export

## Troubleshooting

### Issue: Export is cutting off content

**Solution**: Check if `exportAllTables` is set correctly

```tsx
// Wrong
const handleExport = async () => {
  setExportAllTables(false); // ❌ This disables full render
  await exportDiagram({ format: 'png' });
};

// Correct
const handleExport = async () => {
  setExportAllTables(true);  // ✅ Enable full render
  await exportDiagram({ format: 'png' });
};
```

### Issue: Export shows blank areas

**Solution**: Wait for render to complete

```tsx
const handleExport = async () => {
  setExportAllTables(true);
  // Wait for DOM update
  await new Promise(resolve => requestAnimationFrame(resolve));
  await exportDiagram({ format: 'png' });
  setExportAllTables(false);
};
```

### Issue: Performance is slow during export

**Solution**: Consider caching or progressive rendering

```tsx
// Export in chunks for very large diagrams
async function exportInChunks() {
  setExportAllTables(true);
  
  // Wait for initial render
  await new Promise(resolve => setTimeout(resolve, 500));
  
  // Export with lower scale for performance
  await exportDiagram({
    format: 'png',
    scale: 1.5, // Lower resolution for faster export
  });
  
  setExportAllTables(false);
}
```

---

## 🛠️ Contributing

# Contributing to OK-CANVAS-EXPORT

Thank you for your interest in contributing! 🎉

## Code of Conduct

By participating in this project, you agree to maintain a respectful and inclusive environment for everyone.

## How to Contribute

### Reporting Issues

If you find a bug or have a suggestion:

1. Check if the issue already exists in [GitHub Issues](https://github.com/Manu-OK-code/ok-canvas-export/issues)
2. If not, create a new issue with:
   - Clear title and description
   - Steps to reproduce
   - Expected vs actual behavior
   - Environment information (browser, OS, React version)

### Submitting Pull Requests

1. **Fork the repository**
2. **Clone your fork**
```bash
git clone https://github.com/your-username/ok-canvas-export.git
cd ok-canvas-export
```

3. **Install dependencies**
```bash
bun install
# or
npm install
```

4. **Create a branch**
```bash
git checkout -b feature/your-feature-name
```

5. **Make your changes**
   - Follow the existing code style
   - Add tests for new features
   - Update documentation

6. **Run tests**
```bash
bun test
npm test
```

7. **Build the project**
```bash
bun run build
npm run build
```

8. **Commit with conventional commit messages**
```bash
git add .
git commit -m "feat: add new export option"
# Types: feat, fix, docs, style, refactor, test, chore
```

9. **Push and create PR**
```bash
git push origin feature/your-feature-name
```

## Development Setup

### Available Scripts

```bash
# Build
npm run build

# Run tests
npm test

# Test with coverage
npm run test:coverage

# Watch mode
npm run test:watch

# Build types only
npm run build:types
```

### Code Style

- Use TypeScript
- Follow ESLint rules (if configured)
- Write meaningful comments
- Use descriptive variable names

### Testing Guidelines

- Write tests for new features
- Test edge cases
- Use descriptive test names
- Mock external dependencies

```ts
// Example test
import { describe, it, expect } from 'bun:test';
import { calculateDimensions } from './utils';

describe('calculateDimensions', () => {
  it('should calculate correct dimensions', () => {
    const result = calculateDimensions({
      tables: [
        { id: '1', x: 0, y: 0, fields: [] },
        { id: '2', x: 100, y: 100, fields: [] },
      ],
      getTableHeight: () => 50,
    });
    
    expect(result.width).toBe(150);
    expect(result.height).toBe(150);
  });
});
```

## Documentation Updates

When adding features, update:
1. **README.md**: Quick overview
2. **Wiki**: Detailed documentation
3. **TypeScript types**: Add new types if needed

## Release Process

1. Update version in `package.json`
2. Update CHANGELOG.md
3. Create a PR with the changes
4. After merge, tag the release
5. Publish to npm

## Getting Help

- Open an issue
- Join discussions
- Check existing documentation

Thank you for contributing! 🙏

---

## 📄 License

# License

OK-CANVAS-EXPORT is released under the MIT License.

## MIT License

Copyright (c) 2024 Manu-OK-code

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

## Commercial Use

You can use OK-CANVAS-EXPORT in commercial projects without restrictions.

## Attribution

Attribution is appreciated but not required:

OK-CANVAS-EXPORT by Manu-OK-code

---

This license applies to all code and documentation in this repository.

---

## Instructions to Create the Wiki

1. **Go to your GitHub repository**
   https://github.com/Manu-OK-code/ok-canvas-export

2. **Click on "Wiki" tab**

3. **Create the "_Sidebar" page** (this appears on all pages)
   
   Content:
   # Navigation
   
   - [Home](/wiki/Home)
   - [Getting Started](/wiki/Getting-Started)
   - [API Reference](/wiki/API-Reference)
   - [Examples](/wiki/Examples)
   - [Viewport Culling](/wiki/Viewport-Culling)
   - [Contributing](/wiki/Contributing)
   - [License](/wiki/License)

4. **Create each page** using the content provided above:
   - Home
   - Getting-Started
   - API-Reference
   - Examples
   - Viewport-Culling
   - Contributing
   - License

5. **Optional: Create "_Footer" page**
   ```markdown
   ---
   [OK-CANVAS-EXPORT](https://github.com/Manu-OK-code/ok-canvas-export) • MIT License
   ```

The wiki will now be live at:
```
https://github.com/Manu-OK-code/ok-canvas-export/wiki
```

Would you like me to adjust any section or add more content?