# Wabanaki V2 - Multi-Page Explorer

## Overview

Wabanaki V2 is a restructured version of the Wabanaki Confederacy Explorer designed for better context management with LLMs and seamless viewing through Microsoft Teams.

## Key Features

- **Separate HTML Pages**: Each content section (Nations, Map, Council, Timeline, Worldview, Lifestyle, Quiz) is now a standalone HTML file
- **Self-Contained Pages**: Each page works independently and includes all necessary styling and data
- **Teams-Friendly**: Students can view individual pages through Teams without downloading the entire folder
- **LLM-Optimized**: Single-topic pages help with context management when using LLMs for tutoring and learning support
- **Fallback Data**: Each page includes embedded data, so they work even offline
- **No External Dependencies**: All content is self-contained (except for the embedded Native Land Digital map on the map page)

## Pages Included

### Core Pages
1. **index.html** - Main menu with links to all pages
2. **nations.html** - Meet the five Wabanaki Nations
3. **map.html** - Interactive territory map (links to Native Land Digital)
4. **council.html** - The Council Fire and governance
5. **timeline.html** - Historical timeline from pre-contact to today

### New Pages
6. **worldview.html** - Wabanaki values, beliefs, and spiritual traditions
7. **lifestyle.html** - Traditional ways and contemporary practices

### Assessment
8. **quiz.html** - Interactive knowledge check with immediate feedback

## How to Use in Teams

### For Teachers:
1. Upload individual pages to Teams as files or web links
2. Share specific pages based on what students are studying
3. Students can view pages directly in Teams without downloading
4. Each page works independently - no need for the whole folder

### For Students:
1. Click on any page link in Teams
2. The page opens in your browser
3. All navigation and content works within that single page
4. You can freely move between different pages using the breadcrumb menu

## Technical Details

### Page Architecture
- **index.html**: Hub page with navigation grid
- Individual content pages: Self-contained with embedded styles and data
- All pages include: Header with title/breadcrumb, main content, footer
- Responsive design works on desktop, tablet, and mobile

### Data Management
- Fallback data is embedded in each page (no external JSON dependency)
- Data includes: Nations info, timeline events, quiz questions
- Pages can be easily updated by editing embedded data

### Navigation
- All pages include breadcrumb "← Back to Main Menu" link
- Main menu (index.html) links to all content pages
- No JavaScript frameworks required - vanilla JS only

## Updates Made from Original

### From Original Single-Page to V2:
- ✅ Converted 5 tabs to 5 separate pages
- ✅ Added new Worldview page
- ✅ Added new Lifestyle page
- ✅ Maintained all content and styling
- ✅ Made each page self-contained
- ✅ Optimized for LLM context windows
- ✅ Improved Teams compatibility

## File Structure

```
Wabanaki V2/
├── index.html          (Main navigation hub)
├── nations.html        (🌲 Nations)
├── map.html           (🗺️ Interactive Map)
├── council.html       (🔥 Council Fire)
├── timeline.html      (📅 Timeline)
├── worldview.html     (🌍 Worldview)
├── lifestyle.html     (🏕️ Lifestyle)
├── quiz.html          (✏️ Quiz)
└── wabanaki-data.json (Reference data file)
```

## Using with LLMs

Each page is designed to be a self-contained unit that can be:
- Pasted into an LLM for tutoring or study assistance
- Used to create focused learning conversations
- Shared with students for AI-assisted learning
- Combined with other pages for comprehensive study sessions

## Customization

To modify content:
1. Open the HTML file in a text editor
2. Find the data section (look for `const` declarations)
3. Edit the content as needed
4. Save the file

All styling is included in each page's `<style>` section.

## Browser Compatibility

- Works on all modern browsers (Chrome, Firefox, Safari, Edge)
- Responsive design adapts to screen size
- No plugins or special software required
- JavaScript enabled required for interactive features

## Tips for Teachers

1. **Start with index.html** - Use it as your entry point
2. **Link individual pages** - Share specific pages based on learning objectives
3. **Use the quiz page** - For assessment and review
4. **Combine with other resources** - Each page works well alongside traditional teaching
5. **Reference the worldview/lifestyle pages** - For cultural context and real-world applications

## Future Enhancements

Potential additions:
- PDF export functionality for pages
- Student annotation tools
- Progress tracking
- Interactive quizzes with score tracking per student
- Video integration
- Student reflection prompts

---

**Created**: 2025
**For**: Educational use by students and teachers learning about the Wabanaki Confederacy
**Access**: Through Teams, web browser, or local file system

🌿 **Remember**: This is an educational tool with approximate territorial representations. For authoritative information, please consult with Wabanaki Nations directly.
