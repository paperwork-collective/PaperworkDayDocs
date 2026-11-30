---
layout: default
title: points (coordinate list)
parent: SVG Attributes
parent_url: /paperwork.core/reference/svgattributes/
grand_parent: Paperwork.Reference
grand_parent_url: /paperwork.core/reference/
has_children: false
has_toc: false
---

# points : The SVG Points List Attribute
{: .no_toc }

The `points` attribute defines a list of coordinate pairs for SVG `<polyline>` and `<polygon>` elements, specifying the vertices that form connected line segments. Each point represents an (x,y) coordinate where a line segment begins or ends.

---

<details class='top-toc' markdown="block">
  <summary>
    On this page
  </summary>
  {: .text-delta }
- TOC
{: toc}
</details>

---

## Usage

The `points` attribute accepts a space or comma-separated list of coordinate pairs:

```html
<svg xmlns="http://www.w3.org/2000/svg" width="200" height="100">
    <polyline points="10,50 50,20 90,60 130,30 170,70"
              fill="none" stroke="#2196F3" stroke-width="2"/>
</svg>
```

---

## Supported Values

The `points` attribute value consists of coordinate pairs in one of several flexible formats:

### Format Options

**Comma-separated pairs:**
```html
points="10,20 30,40 50,60 70,80"
```

**Space-separated coordinates:**
```html
points="10 20 30 40 50 60 70 80"
```

**Mixed separators:**
```html
points="10,20, 30,40, 50,60, 70,80"
```

**Minimal spacing:**
```html
points="10,20,30,40,50,60,70,80"
```

### Coordinate Pairs

Each coordinate pair represents:
- **x** - Horizontal position (left to right)
- **y** - Vertical position (top to bottom)

Coordinates can be:
- **Integers:** `50,100`
- **Decimals:** `50.5,100.75`
- **Negative:** `-10,20`
- **Units:** Default is points (pt). Can specify: `10pt,20pt`

### Minimum Requirements

- **Polyline:** At least 2 points required for a visible line
- **Polygon:** At least 3 points required for a closed shape
- Single point or empty list produces no visible output

---

## Supported Elements

| Element | Description | Behavior |
|---------|-------------|----------|
| `<polyline>` | Open path of connected line segments | Lines connect points in order, not automatically closed |
| `<polygon>` | Closed path of connected line segments | Lines connect points in order, automatically closes from last to first point |

---

## Data Binding

The `points` attribute supports dynamic coordinate generation using data binding expressions with `{% raw %}{{expression}}{% endraw %}` syntax.

### Example 1: Simple Bound Points


{% raw %}
```html
<!-- Model: { pointList: "20,30 60,10 100,40 140,20 180,50" } -->
<svg width="200" height="60">
    <polyline points="{{pointList}}"
              fill="none" stroke="#2196F3" stroke-width="2"/>
</svg>
```
{% endraw %}


### Example 2: Generated Line Chart


{% raw %}
```html
<!-- Model: { points: [ {x: 30, y: 120}, {x: 70, y: 105}, {x: 110, y: 115}, {x: 150, y: 90}, {x: 190, y: 100}, {x: 230, y: 80}, {x: 270, y: 95} ] } -->
<svg width="300" height="170">
    <polyline points="{{join(eachOf(points, concat(.x, ',', .y)), ' ')}}"
              fill="none" stroke="#4CAF50" stroke-width="3"/>
</svg>

```
{% endraw %}


### Example 3: Dynamic Polygon Shape


{% raw %}
```html
<!-- Model: { polygonPoints: '60,10 103,35 103,85 60,110 17,85 17,35' } - work the value out in your code and pass it in the data -->
<svg width="120" height="120">
    <polygon points="{{polygonPoints}}"
             fill="#9C27B0" stroke="#6A1B9A" stroke-width="2"/>
</svg>
```
{% endraw %}


### Example 4: Array-based Scatter Points


{% raw %}
```html
<!-- Model: {
    points: [
        {x: 30, y: 40},
        {x: 70, y: 20},
        {x: 110, y: 60},
        {x: 150, y: 35},
        {x: 190, y: 55}
    ]
} -->
<svg width="220" height="80">
    <polyline points="{{join(eachOf(points, concat(.x, ',', .y)), ' ')}}"
              fill="none" stroke="#e74c3c" stroke-width="2"/>
</svg>
```
{% endraw %}


### Example 5: Temperature Timeline


{% raw %}
```html
<!-- Model: {
    temperatures: [
        {x: 20, y: 45},
        {x: 80, y: 48},
        {x: 140, y: 32},
        {x: 200, y: 28},
        {x: 260, y: 42}
    ]
} -->
<svg width="280" height="120">
    <polyline points="{{join(eachOf(temperatures, concat(.x, ',', .y)), ' ')}}"
              fill="none" stroke="#FF5722" stroke-width="3" stroke-linecap="round"/>
</svg>

```
{% endraw %}


### Example 6: Multi-Series Chart


{% raw %}
```html
<!-- Model: {
    series: [
        {color: '#e74c3c', points: [{x: 30, y: 100}, {x: 90, y: 85}, {x: 150, y: 90}, {x: 210, y: 70}, {x: 270, y: 75}]},
        {color: '#3498db', points: [{x: 30, y: 110}, {x: 90, y: 95}, {x: 150, y: 80}, {x: 210, y: 75}, {x: 270, y: 60}]},
        {color: '#2ecc71', points: [{x: 30, y: 95}, {x: 90, y: 90}, {x: 150, y: 80}, {x: 210, y: 75}, {x: 270, y: 72}]}
    ]
} -->
<svg width="300" height="150">
    {{#each series}}
        <polyline points="{{join(eachOf(.points, concat(.x, ',', .y)), ' ')}}"
                  fill="none" stroke="{{.color}}" stroke-width="2"/>
    {{/each}}
</svg>
```
{% endraw %}


### Example 7: Grid of Points


{% raw %}
```html
<!-- Model: {
    points: [
        {x: 20, y: 20}, {x: 40, y: 20}, {x: 60, y: 20},
        {x: 20, y: 40}, {x: 40, y: 40}, {x: 60, y: 40},
        {x: 20, y: 60}, {x: 40, y: 60}, {x: 60, y: 60}
    ]
} -->
<svg width="140" height="140">
    <!-- One circle for each point in the data -->
    {{#each points}}
        <circle cx="{{.x}}" cy="{{.y}}" r="3" fill="#2196F3"/>
    {{/each}}
</svg>
```
{% endraw %}


### Example 8: Normalized Data Visualization


{% raw %}
```html
<!-- Model: { chartPoints: '20,110 55,17 90,78 125,10 160,94 195,30 230,62 265,14' } - work the value out in your code and pass it in the data -->
<svg width="300" height="150">
    <polyline points="{{chartPoints}}"
              fill="none" stroke="#9C27B0" stroke-width="2"/>
</svg>
```
{% endraw %}


---

## Notes

### Point Order

Points are connected in the order they appear in the list:
- First point → Second point → Third point → etc.
- For `<polygon>`, an automatic line connects the last point back to the first
- For `<polyline>`, the path remains open unless you manually repeat the first point

### Coordinate System

SVG uses a coordinate system where:
- (0,0) is at the **top-left** corner
- X increases **left to right**
- Y increases **top to bottom**
- Units default to points (1pt = 1/72 inch)

### Duplicate Points

Consecutive duplicate points are valid but create zero-length segments:
- `points="10,10 10,10 20,20"` - valid, but first segment has no length
- May affect stroke rendering at that point

### Number Format

Coordinate values support:
- Integers: `50,100`
- Decimals: `50.5,100.75`
- Scientific notation: `1e2,5e1` (100,50)
- Negative values: `-10,20`

### Separator Flexibility

The parser accepts flexible separators:
- Space-separated: `10 20 30 40`
- Comma-separated: `10,20 30,40`
- Mixed: `10,20, 30,40`
- Tight packing: `10,20,30,40`

### Performance Considerations

- Large point lists (thousands of points) may impact:
  - PDF file size
  - Rendering performance
  - Document load time
- Consider simplifying complex paths or using multiple polylines
- Use path simplification algorithms for large datasets

### Fill Behavior

When fill is applied:
- **Polyline:** An implicit line closes the shape for fill purposes only
- **Polygon:** Shape is automatically closed
- The stroke still follows only the explicit points

### Data Resolution

For charts and graphs:
- Match point count to data resolution
- Too many points may create visual noise
- Too few points may lose important details
- Consider data smoothing or sampling for clarity

---

## Examples

### Example 1: Simple Triangle

```html
<svg width="100" height="100">
    <polygon points="50,10 90,80 10,80"
             fill="#4CAF50" stroke="#2E7D32" stroke-width="2"/>
</svg>
```

### Example 2: Open Zigzag Line

```html
<svg width="200" height="100">
    <polyline points="10,50 30,20 50,50 70,20 90,50 110,20 130,50 150,20 170,50 190,20"
              fill="none" stroke="#FF9800" stroke-width="3"/>
</svg>
```

### Example 3: Pentagon

```html
<svg width="120" height="120">
    <polygon points="60,15 110,50 90,100 30,100 10,50"
             fill="#2196F3" stroke="#1565C0" stroke-width="2"/>
</svg>
```

### Example 4: Line Chart

```html
<svg width="300" height="200">
    <!-- Axes -->
    <line x1="40" y1="20" x2="40" y2="180" stroke="#333" stroke-width="2"/>
    <line x1="40" y1="180" x2="280" y2="180" stroke="#333" stroke-width="2"/>

    <!-- Data line -->
    <polyline points="60,150 100,120 140,140 180,90 220,110 260,70"
              fill="none" stroke="#2196F3" stroke-width="3"/>
</svg>
```

### Example 5: Star Polygon

```html
<svg width="100" height="100">
    <polygon points="50,10 61,40 93,40 68,58 79,88 50,68 21,88 32,58 7,40 39,40"
             fill="#FFC107" stroke="#F57F17" stroke-width="2"/>
</svg>
```

### Example 6: Mountain Silhouette

```html
<svg width="300" height="150">
    <polyline points="0,150 30,120 60,80 100,110 140,50 180,90 220,70 260,100 300,150"
              fill="#4A90E2" stroke="none"/>
</svg>
```

### Example 7: Arrow Pointer

```html
<svg width="150" height="100">
    <polygon points="10,50 80,50 80,30 140,55 80,80 80,60 10,60"
             fill="#4CAF50" stroke="#2E7D32" stroke-width="2"/>
</svg>
```

### Example 8: Hexagon

```html
<svg width="120" height="120">
    <polygon points="60,10 100,35 100,75 60,100 20,75 20,35"
             fill="#9C27B0" stroke="#6A1B9A" stroke-width="2"/>
</svg>
```

### Example 9: Lightning Bolt

```html
<svg width="100" height="150">
    <polygon points="50,10 30,60 55,65 40,110 70,70 50,65 65,30"
             fill="#FFC107" stroke="#F57F17" stroke-width="2"/>
</svg>
```

### Example 10: Staircase Line

```html
<svg width="200" height="200">
    <polyline points="20,180 20,160 40,160 40,140 60,140 60,120 80,120 80,100 100,100 100,80 120,80 120,60 140,60 140,40 160,40 160,20"
              fill="none" stroke="#4CAF50" stroke-width="3"/>
</svg>
```

### Example 11: Heart Rate Monitor

```html
<svg width="300" height="100">
    <polyline points="10,50 40,50 50,30 60,70 70,50 100,50 110,30 120,70 130,50 160,50 170,30 180,70 190,50 220,50 230,30 240,70 250,50 280,50"
              fill="none" stroke="#4CAF50" stroke-width="2"/>
</svg>
```

### Example 12: Diamond Shape

```html
<svg width="100" height="100">
    <polygon points="50,10 90,50 50,90 10,50"
             fill="#E91E63" stroke="#AD1457" stroke-width="2"/>
</svg>
```

### Example 13: Envelope Icon

```html
<svg width="120" height="80">
    <polygon points="10,20 60,50 110,20"
             fill="none" stroke="#2196F3" stroke-width="2"/>
    <polygon points="10,20 10,70 110,70 110,20 60,50"
             fill="none" stroke="#2196F3" stroke-width="2"/>
</svg>
```

### Example 14: Play Button Triangle

```html
<svg width="80" height="80">
    <polygon points="20,15 20,65 65,40"
             fill="#4CAF50" stroke="#2E7D32" stroke-width="2"/>
</svg>
```

### Example 15: Bar Chart Outline

```html
<svg width="280" height="180">
    <polyline points="30,160 30,100 70,100 70,160"
              fill="#4CAF50" stroke="#2E7D32" stroke-width="2"/>
    <polyline points="90,160 90,70 130,70 130,160"
              fill="#2196F3" stroke="#1565C0" stroke-width="2"/>
    <polyline points="150,160 150,90 190,90 190,160"
              fill="#FF9800" stroke="#E65100" stroke-width="2"/>
    <polyline points="210,160 210,50 250,50 250,160"
              fill="#f44336" stroke="#c62828" stroke-width="2"/>
</svg>
```

### Example 16: Network Connection Path

```html
<svg width="250" height="150">
    <polyline points="30,30 80,50 130,40 180,70 230,60"
              fill="none" stroke="#2196F3" stroke-width="2" stroke-dasharray="5,5"/>

    <circle cx="30" cy="30" r="8" fill="#4CAF50"/>
    <circle cx="80" cy="50" r="8" fill="#2196F3"/>
    <circle cx="130" cy="40" r="8" fill="#2196F3"/>
    <circle cx="180" cy="70" r="8" fill="#2196F3"/>
    <circle cx="230" cy="60" r="8" fill="#f44336"/>
</svg>
```

### Example 17: Roof Outline

```html
<svg width="200" height="150">
    <rect x="50" y="90" width="100" height="60" fill="#FFF8E1" stroke="#333" stroke-width="2"/>
    <polyline points="40,90 100,40 160,90"
              fill="#8D6E63" stroke="#5D4037" stroke-width="2"/>
</svg>
```

### Example 18: Area Chart (Filled Polyline)

```html
<svg width="300" height="150">
    <!-- Filled area -->
    <polyline points="10,140 50,110 90,120 130,80 170,95 210,70 250,90 290,75 290,140 10,140"
              fill="#2196F3" fill-opacity="0.3" stroke="none"/>

    <!-- Line -->
    <polyline points="10,140 50,110 90,120 130,80 170,95 210,70 250,90 290,75"
              fill="none" stroke="#2196F3" stroke-width="2"/>
</svg>
```

### Example 19: Traffic Sign (Octagon)

```html
<svg width="120" height="120">
    <polygon points="40,10 80,10 110,40 110,80 80,110 40,110 10,80 10,40"
             fill="#f44336" stroke="#c62828" stroke-width="3"/>
    <text x="60" y="70" font-size="24" fill="#fff" text-anchor="middle">STOP</text>
</svg>
```

### Example 20: Sparkline Chart


{% raw %}
```html
<!-- Model: { sparkData: [{x: 5, y: 23}, {x: 20, y: 17}, {x: 35, y: 20}, {x: 50, y: 13}, {x: 65, y: 16}, {x: 80, y: 10}] } -->
<svg width="150" height="40">
    <polyline points="{{join(eachOf(sparkData, concat(.x, ',', .y)), ' ')}}"
              fill="none" stroke="#4CAF50" stroke-width="2"/>
</svg>
```
{% endraw %}


---

## See Also

- [polyline element](/paperwork.core/reference/svgelements/elements/svg_polyline_element.html) - SVG polyline element for open paths
- [polygon element](/paperwork.core/reference/svgelements/elements/svg_polygon_element.html) - SVG polygon element for closed shapes
- [path element](/paperwork.core/reference/svgelements/elements/svg_path_element.html) - SVG path element for curves and complex shapes
- [d attribute](/paperwork.core/reference/svgattributes/attributes/svg_attr_d.html) - Path data for complex curves
- [line element](/paperwork.core/reference/svgelements/elements/svg_line_element.html) - SVG line element for single segments
- [stroke attributes](/paperwork.core/reference/cssproperties/properties/css_prop_stroke.html) - Stroke styling attributes
- [fill attributes](/paperwork.core/reference/cssproperties/properties/css_prop_fill.html) - Fill styling attributes
- [Data Binding](/paperwork.core/reference/binding/) - Data binding and expressions guide

---
