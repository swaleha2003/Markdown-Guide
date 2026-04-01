# Markdown Guide

### **1. Headings**
  **How to use:** Add one to six hash symbols (#) followed by a space before your text. The number of hashes dictates the heading level (e.g., # for H1, ## for H2, up to ###### for H6).

  **When to use:** Use headings to divide your document into logical, digestible chunks so readers can easily navigate your content.

  **Best practice:** Use a single H1 (#) for the document title, and use H2 (##) and deeper for subsequent sub-sections.

**Example:**
    
    # - H1 (Larget)
    ## - H2
    ### - H3
    #### - H4
    ##### - H5
    ###### - H6 (Smallest)

### **2.Paragraphs and Line Breaks**

  **How to use:** Simply type normal text to create a paragraph. To create a new paragraph, separate your text with a single empty line. If you want a line break without starting a new paragraph, place two spaces or a backslash (\) at the end of the line before hitting enter.

  **When to use:** Use paragraphs for standard body text. Use line breaks when you need text on a new line but want to avoid the larger vertical gap of a new paragraph.
  
**Example**

    I really like using Markdown.<br> I think I'll use it to format all of my documents from now on.

### **3. Text Formatting (Emphasis)**

**How to use:**
- **Bold**: Surround text with double asterisks (**text**) or double underscores (__text__).
- **Italic**: Surround text with a single asterisk (*text*) or underscore (_text_).
- **Bold & Italic**: Use three asterisks (***text***) or underscores (___text___).
- **Strikethrough**: Surround text with double tildes (~~text~~).
- **Highlight**: Surround text with double equal signs (==text==). Note: This is an extended syntax and may not be supported in all editors.

**When to use**: Use bold for crucial terms or UI elements. Use italics for emphasis, book titles, or variables. Use strikethrough to indicate outdated, removed, or completed information.

**Example**

**This text is bold** (You can also use __double underscores__)
<br>

*This text is italicized* (You can also use _single underscores_)<br>

***This text is both bold and italicized***

~~This text is crossed out (strikethrough)~~

==This text is highlighted==

### **4. Lists**
**How to use:**
Unordered Lists: Use a dash (-), asterisk (*), or plus sign (+) followed by a space.

- **Ordered Lists:** Use numbers followed by a period (e.g., 1. , 2. ). You can actually use 1.  for every item, and Markdown will automatically number them sequentially for you—this is called "lazy numbering" and makes rearranging long lists easier.

- **Task Lists:** Create a checklist by formatting list items as - [ ] for incomplete and - [x] for completed tasks.
- **Nested Lists:** Hit Tab or type 4 spaces before your list marker to nest it under the previous item.

**When to use:** Use ordered lists for step-by-step instructions and unordered lists for grouping related items or features. Task lists are ideal for tracking to-dos, project milestones, or pull request requirements.

**Example**

**A. Unordered List:**
* Apples
* Bananas
  * Nested item (indented with a tab or 4 spaces)
- Oranges (dashes work too)

**B. Ordered List:**
1. First step
2. Second step
1. Third step (using "lazy numbering" allows you to just use 1. for everything)

**C. Task List:**
- [x] Completed task
- [ ] Incomplete task

### **5. Links**
**How to use:** Enclose the clickable text in square brackets, immediately followed by the URL in parentheses: `[Link Text](https://url.com).`

- **Reference Links:** For cleaner source text, you can use reference links [Link Text][id] and define the URL elsewhere (usually at the bottom of the document) with `[id]: https://url.com.`

- **Internal Links (Wikilinks):** In specialized apps like Obsidian, you can link to other notes using double brackets: [[Note Name]].

**When to use:** Use standard links to reference external web pages, APIs, or internal file paths. Use reference links when a document contains many long URLs that make the raw Markdown hard to read.
  
**Example**

Standard Link: 
[Visit Google](https://google.com)

Reference Link (defining the URL later in the document):
Here is a link to an [example site][site1].
[site1]: http://google.com/excessively/long/path/example_site_1

Internal Link / Wikilink (Specifically for apps like Obsidian): 
[[My Other Note Name]]

### **6. Images**

**How to use:** The syntax is identical to a link, but preceded by an exclamation mark: `![Alt Text](path/to/image.jpg).`

**When to use:** To embed diagrams, screenshots, or logos.Always include descriptive Alt Text to ensure your document is accessible to screen readers and optimized for search engines.

**Example**

![Google Logo](image.png)

*(Note: The syntax is exactly like a standard link, but starts with an exclamation mark !)*

### **7. Code**
**How to use:**
- **Inline Code:** Wrap snippets in single backticks (`code`).
- **Code Blocks:** Wrap multiple lines of code in triple backticks (). You can specify the programming language immediately after the first set of backticks (e.g., javascript) to enable syntax highlighting.
  
**When to use:** Use inline code to refer to file names, variables, keyboard shortcuts, or generic file types in a sentence.Use code blocks for multiline examples, API request/response payloads, and terminal commands.

**Example**

Inline code: Use the `console.log("Hello")` command to print to the console.

Code Block (with JavaScript syntax highlighting):
```javascript

const x = 3;
let y = 4;
[29-34] 
```
### **8.Blockquotes and Callouts**

**How to use:** Start a line with the greater-than symbol followed by a space (> )
.In some apps like Obsidian, you can create colored "Callouts" using syntax like > [!info] or > [!warning].

**When to use:** Use standard blockquotes when quoting external sources or drawing attention to a specific excerpt.Use callouts to highlight important warnings, tips, or edge cases in your documentation.

**Example**
```markdown
Standard Blockquote:
> This is a quote.
>> This is a nested quote.

Callout (Supported in Obsidian, GitHub, etc.):
> [!info] Note Title
> This is the content inside the callout box.

```
### **9. Horizontal Rules**
**How to use:** Place three or more hyphens (---), asterisks (***), or underscores (___) on a new line with empty lines above and below it.

**When to use:** To act as a visual divider, separating major sections of a long document.

**Example**

---

***
___
 *(Note: Using three or more of any of these symbols on their own line creates a horizontal divider).*

### **10.Tables (Extended Syntax)**

**How to use:** Use pipes (|) to define columns and hyphens (-) to create the header row.You can control column alignment by adding colons to the hyphens: :--- (Left), :---: (Center), or ---: (Right).

**When to use:** When you need to display structured data, API parameters, feature comparisons, or tabular metrics.

**Example**

**Tables**
   
| Name | Age | Status |
| :--- |:---:| ---:   |
| Kyle | 28  | Active |
| Sally| 45  | Away   |
 
*(Note: The colons in the second row control column alignment: left-aligned :---, center-aligned :---:, and right-aligned ---:).*


### ***11. Advanced / Niche Formatting (Extended Syntax)**

*Note: These features rely on Markdown extensions and may not render in all standard editors.*

**1. Math Equations (LaTeX):** Use a single dollar sign $equation$ for inline math, and double dollar signs $$equation$$ for a dedicated equation block.Use this for academic papers, engineering docs, or data science notebooks.

**2. Diagrams (Mermaid):** Use a code block with the mermaid language specifier to generate flowcharts and sequence diagrams directly from text.Ideal for software architecture and infrastructure planning.

**3. Footnotes:** Place [^1] in your text, and define the footnote at the bottom of the document using [^1]: Your footnote text here
.Useful for adding citations or extra context without breaking the flow of a paragraph.

**4. Subscript & Superscript:** Use ~text~ (or ~~) for subscript (e.g., H₂O) and ^text^ for superscript (e.g., X²).Useful for scientific formulas or mathematical expressions.

**Example**

**Math Equations (LaTeX):**
Inline equation: $x = \frac{-b \pm \sqrt{b^2 - 4ac}}{2a}$
Display equation (on its own line): 
$$ \sum_{i=1}^{n} i = \frac{n(n+1)}{2} $$

**Diagrams (Mermaid):**

```mermaid
flowchart TD
    A[Start] --> B{Decision}
    B -->|Yes| C[End]

```
**Footnotes:** Here is a sentence that needs a footnote.[^1] [^1]: This is the text of the footnote that will appear at the bottom.

**Subscript and Superscript:** Water is H2O. E = mc^2^
[11, 19, 29, 41-44]



