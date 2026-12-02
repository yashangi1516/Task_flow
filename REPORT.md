# TaskFlow — Single Page Application Simulation
## Week 5 Technical Report

### 1. Objective and project plan
TaskFlow is a small productivity workspace designed to demonstrate client-side navigation, DOM manipulation and persistent state using HTML5, CSS3 and vanilla JavaScript. The plan was to define five routes, build a shared layout, implement the router and state operations, add responsive styling, and validate deployment compatibility.

### 2. Architecture
```text
User interaction / browser history
              |
       Hash-based router
              |
       View rendering functions <---- Application state
              |                              |
        Main DOM container             LocalStorage
```
The HTML document provides a persistent sidebar, header, status region and main content container. CSS controls layout, themes, responsiveness and animation. JavaScript manages routes, templates, event delegation and state. No server, build tool or external dependency is required.

### 3. Routing and dynamic content
The route table maps dashboard, tasks, notes, settings and about to rendering functions. Navigation links update the URL fragment; the hashchange event triggers rendering without fetching a new HTML document. The initial empty fragment is normalized using history.replaceState. Native browser history supports back and forward navigation. Unknown routes display a recovery view with a dashboard link. Relative asset paths support repository subdirectories on GitHub Pages.

### 4. State management
A central state object stores task records (ID, text and completion flag), note records (ID and text), and the theme preference. State changes are serialized to LocalStorage. The dashboard derives counts from the current state. Storage access and JSON parsing are guarded; if persistence fails, the application remains usable in memory and displays a warning. Data is local to the browser and is not synchronized between devices.

### 5. Interface and implementation challenges
- Static hosting: hash routing avoids server-side route rewrites and refresh-related 404 errors.
- Dynamic elements: delegated event listeners on the persistent container handle controls after views are replaced.
- Unsafe input: user text is HTML-escaped before template insertion; blank input is rejected and lengths are limited.
- Navigation feedback: active links use aria-current, route changes move focus to the content region, and status messages communicate changes.
- Visual continuity: shared CSS variables, responsive grid and a short entrance animation create a consistent experience. Reduced-motion preferences are respected.

### 6. Validation and test plan
JavaScript syntax validation with `node --check app.js` passed. Browser automation was attempted but navigation was blocked by the execution environment, so the following functional checks remain to be confirmed in a normal browser. No claim of completed end-to-end testing is made.

| Test | Expected result |
| --- | --- |
| Open index.html or hosted root | Dashboard appears |
| Navigate through all five sections | URL fragment and content change without document reload |
| Back and forward | Previous and next views appear |
| Add, complete and delete task | Task list and dashboard counts update |
| Save and delete note | Note list updates |
| Reload a section | Route and stored data remain |
| Enter whitespace-only input | No empty record is created |
| Enter HTML-like text | Text is displayed literally |
| Visit #/invalid | Recovery view appears |
| Toggle theme and reload | Theme persists |
| Clear workspace | Confirmation precedes deletion |
| Resize to mobile width | Navigation and content adapt |
| Block storage | Session remains usable with warning |

### 7. Deployment
Upload index.html, style.css, app.js, README.md and REPORT.md to the root of a GitHub repository. In Settings > Pages, select Deploy from a branch, choose main and /(root), then save. Open the published URL and test direct navigation to `#/tasks` and refresh. No build step is required.

### 8. Conclusion
TaskFlow demonstrates a single-document architecture, dynamic DOM rendering, URL-aware navigation and local state persistence. The design is suitable for static hosting. Future improvements could include editing existing records, task filters and cloud synchronization.
