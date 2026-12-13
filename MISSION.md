
# Mission

Spin the Web provides open-source specifications and tools for building, sharing, and maintaining web portals using shared standards rather than proprietary, single-vendor architectures.

Our mission is to:

- Develop and maintain the Webbase Ontology Language (WBOL) as an open specification for describing web portals, making complex portals easier to construct, maintain, and extend.
- Provide tools such as Webspinner and Spin the Web Studio that enable both technical and non-technical users to design, configure, and manage portal content.
- Maintain an open contributor community where developers, designers, educators, and technical writers can participate in developing and documenting the project.
- Maintain transparent governance, open licensing, and accessible documentation.

Spin the Web is a volunteer-maintained open-source project focused on interoperable, standards-based web portals.

## Integration Principle

Software should integrate directly into web portals. New applications are encouraged to expose a REST backend so they can be composed into portals via WBOL with a consistent, accessible user experience. For example, an ERP with a REST backend and a webbaselet-defined frontend can be added to a portal alongside other systems without rewriting the core application.

## AI-Assisted Development

Because WBOL is a formal, machine-readable description of a portal—its content, connectors, and presentation—automation and AI tools can participate in the development lifecycle. Agents and tools can read WBOL to scaffold webbaselets, propose UX variants, validate configurations, generate tests and documentation, and assist with refactoring portal structures. Combined with standardized REST backends, this keeps interactions predictable, auditable, and reviewable while maintaining code quality and accessibility.
