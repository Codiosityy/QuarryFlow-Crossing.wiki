# UI Styling System (style.css)

Loading...


# UI Styling System (style.css)

Relevant source files

  * (app/style.css)(https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css)



The UI Styling System for QuarryFlow Crossing defines the visual identity and component architecture of the Streamlit dashboard. It utilizes a custom CSS design system to override default Streamlit aesthetics, implementing a "dark-mode" industrial aesthetic that aligns with the simulation's technical nature.

### CSS Custom Properties (Design Tokens)

The system is built upon a set of CSS custom properties defined in the `:root` selector. These tokens ensure consistency across background colors, border intensities, and semantic text colors (e.g., success/green, warning/amber, error/red).

Variable| Value| Purpose  
---|---|---  
`--bg-main`| `#08110f`| Primary application background  
`--bg-panel`| `rgba(10, 24, 21, 0.88)`| Standard component background with transparency  
`--bg-panel-strong`| `rgba(14, 32, 28, 0.94)`| High-contrast panel background (e.g., for Judge cards)  
`--line-soft`| `rgba(80, 255, 173, 0.18)`| Subtle borders and separators  
`--line-strong`| `rgba(80, 255, 173, 0.4)`| Prominent borders (e.g., Hero section)  
`--text-main`| `#dbf8ea`| High-readability body and heading text  
`--text-soft`| `#8fd4b5`| De-emphasized secondary text  
`--accent-green`| `#55f0a6`| Success metrics and primary branding  
`--accent-amber`| `#ffbf4d`| Warnings, notes, and judge highlights  
`--accent-red`| `#ff6a6a`| Critical risks and errors  
  
**Sources:** [app/style.css:1-12](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L1-L12)

* * *

### Global Overrides and Layout

The styling system targets specific Streamlit internal classes to modify the global layout and background behavior.

  * **`.stApp`** : Overrides the main application container with a complex background consisting of two radial gradients (top-left and top-right) layered over a linear vertical gradient [app/style.css:14-20](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L14-L20)
  * **`.block-container`** : Adjusts the default Streamlit padding to provide a tighter, more professional dashboard feel, specifically setting top padding to `1.6rem` and bottom to `2.4rem` [app/style.css:22-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L22-L25)



#### CSS to Code Mapping: Global Layout

The following diagram maps the CSS classes to the structural components of the Streamlit interface.

**Diagram: Layout Style Mapping**

```mermaid
graph TD
    subgraph "Streamlit DOM"
        ST_APP[".stApp"]
BLOCK[".block-container"]
end

    subgraph "Visual Implementation"
        GRADIENT["Radial + Linear Gradients"]
PADDING["Specific Padding (1.6rem / 2.4rem)"]
TEXT_COLOR["var(--text-main)"]
end

 
   ST_APP --> GRADIENT
 
   ST_APP --> TEXT_COLOR
 
   BLOCK --> PADDING
```



**Sources:** [app/style.css:14-25](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L14-L25)

* * *

### Component Classes

The system defines several high-level component classes used to wrap Streamlit's `st.markdown` or `st.container` outputs.

#### 1\. Hero and Branding

  * **`.hero-shell`** : A large, bordered container used for the dashboard header. It features a `135deg` linear gradient and a heavy box shadow for depth [app/style.css:27-34](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L27-L34)
  * **`.eyebrow`** : Small, uppercase text with high letter spacing (`0.24em`) used for labels above main titles [app/style.css:36-42](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L36-L42)
  * **`.tag-chip`** : Rounded pill-style labels used in `.tag-row` containers to display simulation metadata or scenario tags [app/style.css:65-72](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L65-L72)



#### 2\. Information Panels

  * **`.metric-panel`** : Designed for numerical data display. It includes specific styling for the label (uppercase), value (bold, `1.8rem`), and delta (green text for improvements) [app/style.css:74-102](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L74-L102)
  * **`.judge-card`** : A specialized panel for the "Judge" persona feedback. It uses `--bg-panel-strong` to differentiate it from standard metrics and `--accent-amber` for its title [app/style.css:110-124](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L110-L124)
  * **`.story-card`** : A lighter container for narrative elements or qualitative simulation descriptions [app/style.css:146-152](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L146-L152)



#### 3\. Content Formatting

  * **`.section-note`** : A utility class for highlighting important caveats or assumptions. It uses a `3px` left border colored with `--accent-amber` to draw attention [app/style.css:139-144](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L139-L144)



#### CSS to Code Mapping: Component Architecture

This diagram associates the CSS class names with the functional roles they play within the application UI.

**Diagram: Component Class Hierarchy**

```mermaid
graph TD
    subgraph "style.css Class Entities"
        HERO[".hero-shell"]
METRIC[".metric-panel"]
JUDGE[".judge-card"]
NOTE[".section-note"]
CHIP[".tag-chip"]
end

    subgraph "Dashboard UI Role"
        HEADER["Main Header / Branding"]
DATA["Quantitative Results"]
FEEDBACK["Qualitative Analysis"]
CAVEAT["Technical Assumptions"]
META["Scenario Metadata"]
end

 
   HERO --> HEADER
 
   METRIC --> DATA
 
   JUDGE --> FEEDBACK
 
   NOTE --> CAVEAT
 
   CHIP --> META
```



**Sources:** [app/style.css:27-167](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L27-L167)

* * *

### Technical Implementation Details

Class| Key Attributes| Implementation  
---|---|---  
`.metric-value`| `font-size: 1.8rem`, `font-weight: 700`| Displays primary simulation KPIs [app/style.css:91-96](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L91-L96)  
`.judge-text`| `line-height: 1.55`, `font-size: 0.98rem`| Optimized for readability of AI-generated feedback [app/style.css:126-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L126-L131)  
`.hero-title`| `font-size: 2.25rem`, `line-height: 1.05`| Large, tight heading for dashboard branding [app/style.css:44-50](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L44-L50)  
`.tag-row`| `display: flex`, `gap: 0.5rem`| Flexbox container for horizontal chip alignment [app/style.css:59-63](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L59-L63)  
  
**Sources:** [app/style.css:44-131](https://github.com/Codiosityy/QuarryFlow-Crossing/blob/0a221d16/app/style.css#L44-L131)
