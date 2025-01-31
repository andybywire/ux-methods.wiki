# Tasks
## Sanity Studio V3 Upgrade
- Migrate APIs
- Modularize and add error handling & testing to LD API (see heading below)
	- consider creating as V3 plugin?

## 11ty Replatform
- Consider benefits of Nunjucks vs. Liquid vs. 11ty templates
- Install instance
- Create data sources
- Create templating system
- Create page templates
- Create filters & shortcodes

## CI/CD
- Set up 11ty build to dev/staging subdomain
- Set up Studio build to dev subdomain?
- Test dev instances
- Cut over

# Backlog
- Update UXM bookmarklet
- Share and promote UXM Linked Data input
- Add UXM submit resource functionality & form
- Add UXM submit method functionality & form 
- Add encouragement to file issues (cf [11ty e.g.](https://github.com/11ty/eleventy/issues))

## Linked Data Hyperlinks Improvements
- tighten up async/await in unused variable assignments post... files in API
- add testing ([resource](https://hackernoon.com/a-crash-course-on-testing-with-node-js-6c7428d3da02), [resource](https://www.testim.io/blog/node-js-unit-testing-get-started-quickly-with-examples/)) (add [linters w/ --save-dev](https://developer.mozilla.org/en-US/docs/Learn/Server-side/Express_Nodejs/development_environment#development_dependencies))
	- code quality: ESLint, Prettier?
	- testing tools: Jest, Enzyme, React Testing Library, Cypress?
- consider more advanced [error handling w/ Express](https://expressjs.com/en/guide/error-handling.html)
	- URL not found, no data returned

## Content
- Proofread and improve content quality (Methods A-Z, Disciplines A-Z)
- Improve and expand content
- Cf. Ted Goa's [Product Design Process](https://www.tedgoas.com/blog/product-design-process/) article — offers methods, timeframes, and resources
- Automate "last-updated" date, unless overwritten
- Iterate About and How To pages
	-   [About](https://docs.google.com/document/d/1xF-Z_1f8pOT_7U6nPOS90if4OmqtvYOa2CBePdjR5ro): include notes on 18f & [usability.gov](http://usability.gov) content being open source, CC licensed; other sources referenced to respect provenance and authorship.
	-   [How To](https://docs.google.com/document/d/1xF-Z_1f8pOT_7U6nPOS90if4OmqtvYOa2CBePdjR5ro): include examples from [D&B proposal](https://docs.google.com/document/d/1u9Mzvt4jGllW_hHWSwudlGEeUiMOe4owR7hhtMgNenM)
- Expand JSON-LD
- Audit and remediate accessibility
- Add modal + "Top Methods" and "Disciplines" explainer copy
- Add [reference in place](https://www.sanity.io/docs/connected-content#d75c8e50bd59) to Sanity — taxonomy terms, anything else?
- Mine ideas from “People also search for” boxes on Google SERPs
- Integrate share link generation into content scheme ([online tool](https://www.websiteplanet.com/webtools/sharelink/))
- Consider framing "next steps" section as "complementary" (I don't think it's really an "aside")
- Add alternate "credit line" logic for images not sourced from Unsplash (see Method template)
- Consider "Website as API" idea from Jeremey Keith ([post](https://adactio.com/journal/19715), [e.g.](https://thesession.org/api))
- Add page/CTA for installing on phone ([cf. Keith](https://thesession.org/app))
- Allow people to submit methods; consider [form data API](https://12daysofweb.dev/2022/formdata-api/)
## Knowledge Graph
- Domain model — model graphically (Miro) and with RDF; compare approaches?

## UI/UX
- Animating CSS — new properties ([Entry Effects](https://12daysofweb.dev/2024/animating-entry-effects/?utm_source=12daysofweb&utm_medium=email&utm_campaign=day-2-1368), [Starting Style](https://css-tricks.com/almanac/rules/s/starting-style/))
 
## Front End
- [MPA best practices](https://gomakethings.com/how-to-make-mpas-that-are-as-fast-as-spas/)
- Add Linting— [ESLint](https://eslint.org/docs/user-guide/getting-started), [React-Hooks](https://www.npmjs.com/package/eslint-plugin-react-hooks) ... update ESLint packages; prettier?
- Validate core functionality for [baseline browser support](https://gomakethings.com/what-should-your-browser-support-strategy-be-in-2022/) (cf. [here](https://gomakethings.com/vanilla-javascript-and-old-school-ssgs-are-the-best-choices-for-web-performance/) re: 3G v 4G)
- Modularize JSON-LD
- Create Add Resource form & handler ([FormData object (js)](https://gomakethings.com/working-with-forms-with-vanilla-javascript/))
- Create bookmarklet for LD Resource Type
- Set default/automatic [creation and updated dates](https://stackoverflow.com/questions/48816172/how-to-create-a-default-creationdate-for-a-document-in-sanity-io) (with `_createdAt_`, `_updatedAt`
- Integrate quick search into nav bar
- Come up with a more systematic and intuitive "wrapper" system for article and related content in methods, disciplines, and articles.
- abstract out global grid and spacing styles? Then more closely modularize the page type specific stuff.
- Detect when focus leaves mobile nav & close panel (a11y): [S/O](https://stackoverflow.com/questions/13456530/detect-when-container-and-child-elements-lose-focus-with-jquery), [Reddit](https://www.reddit.com/r/angularjs/comments/48nmay/how_to_detect_blur_and_focus_element_on_the/)
- Add [load more/infinite scroll](https://www.erichowey.dev/writing/load-more-button-and-infinite-scroll-in-gatsby/) for web resource links
- Investigate [Preloading hero](https://addyosmani.com/blog/preload-hero-images/)
- Add async/await to form handling function
- Add failed sent state messaging to mail form
- CI/CD: consider limiting
- CI/CD: consider [caching action dependancies](https://docs.github.com/en/actions/advanced-guides/caching-dependencies-to-speed-up-workflows),
- Lint and Prettier scripts are copied from the Sanity-Gatsby starter package and are yet to be meaningfully configured. Look into how best to use these when the need arises.
- Consider adding [status badges](https://docs.github.com/en/actions/monitoring-and-troubleshooting-workflows/adding-a-workflow-status-badge) to repo
- [Set up global nav tracking with Google Analytics](https://www.orbitmedia.com/blog/website-navigation/) (look a few paragraphs down ... could be super outdated by now)