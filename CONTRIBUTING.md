![Contributors Wanted](https://img.shields.io/badge/contributors-wanted-brightgreen)

We welcome contributions across protocols, education, communication, UX design, programming, accessibility, information architecture, standards development, technical writing, security, data visualization, linked data, automation, and related areas.

# Contributing to Spin the Web

Thank you for your interest in contributing. Contributions are expected to follow these principles:

- **Integrity, transparency, and respect**
- **Open collaboration and inclusivity**
- **No conflicts of interest**
- **Respect for privacy and open licensing**


## How to Contribute

Spin the Web relies on contributors across several technical and documentation disciplines.

### WBOL Schema

WBOL (Webbase Ontology Language) is the core specification language of Spin the Web, serving a role comparable to HTML for the traditional web. Contributors can propose new schema elements, refine existing definitions, or improve specification clarity and validation rules. Contributions to the WBOL schema help keep the specification clear, extensible, and maintainable.

### Webspinner Architecture

A webspinner acts as a server-side runtime that interprets WBOL (Webbase Ontology Language) and renders portal interfaces. The Spin the Web project's reference Webspinner implementation uses Node.js, though webspinners can be implemented in any language. Webspinners handle routing, user authorization, content rendering, and dynamic behaviors defined in WBOL, enabling server-rendered, data-driven portals to be delivered to any client.

Contributors interested in server architecture, runtime environments, or declarative web-portal infrastructure can participate in developing and testing webspinners.

### Spin the Web Studio

Spin the Web Studio is a webbaselet for editing webbases through an interactive interface. Defined in WBOL and executed by the webspinner, the Studio provides tools for editing, configuring, and managing webbase structure and content without writing XML manually.

Contributors interested in visual editing tools, collaborative workflows, or Studio usability can help develop and refine Spin the Web Studio.

### Design

Diagrams, illustrations, and animations help explain how Spin the Web works. Contributors in visual design can produce architecture diagrams, explainer videos, or interactive demos that clarify core concepts for users and developers.

### UI/UX

In Spin the Web, a "content" unit communicates with a connector, receives a JSON response, and renders in a specific format—such as a table, list, Gantt chart, plot, tree, or graph. UI/UX contributors design and prototype adaptable, accessible, and consistent components for these content types, improve user flows, and conduct usability testing with real data.

### Communication

Spin the Web is an open project for describing, implementing, and running web portals using WBOL. By separating content, data connectors, and presentation, it allows both technical and non-technical contributors to work on portal definitions.

Contributors can also assist by writing release notes or technical articles, sharing project updates, participating in discussions, and answering questions.

### Teaching

The project aims to make web portal development easier to learn and adopt. Contributors can create tutorials, record instructional videos, lead workshops, or mentor new contributors.

### Documentation

A web portal aggregates data, services, and tools from multiple sources into a single interface.

The core components of a web portal typically include:
- **Content units**: Dynamic modules that fetch and display data from connectors, such as tables, lists, charts, or custom visualizations.
- **Navigation**: Menus, links, and structures for moving between portal sections and features.
- **User management**: Authentication, authorization, and role-based configuration.
- **Integration points**: Connectors to external systems, APIs, or services that extend portal functionality.
- **Presentation layer**: Layout and visual styling that present content in an accessible, consistent way.

Clear explanations, worked examples, and architecture diagrams are welcome in the documentation.

---

To report bugs, propose changes, or improve documentation, open an issue or submit a pull request.

## Code of Conduct
All contributors must follow our [Code of Conduct](CODE_OF_CONDUCT.md).
