# ADR: Website Source Code Availability and Deployment Management

- **Status:** Accepted
- **Date:** 2026-10-15
- **Decision Makers:** Harim Project Maintainers
- **Scope:** Official Harim Website

## Context

Harim maintains an official website at [https://harimncii.ir/](https://harimncii.ir/) to publish educational resources, provide guidance, introduce relevant support and security tools, and facilitate collaboration with volunteers.

The website is built using WordPress and deployed on a web hosting infrastructure.

Although Harim is an open-source initiative, publishing the complete operational website in the public repository is not necessary for fulfilling the project's mission. The deployed website may contain environment-specific configuration, infrastructure details, operational files, and other information that should not be exposed without a clear need.

Additionally, maintaining a publicly distributed copy of the complete website would introduce additional responsibilities for synchronizing changes, separating environment-specific settings, and preventing accidental disclosure of sensitive information.

A distinction must therefore be made between the project's commitment to openness and the public availability of every file used in its production infrastructure.

## Decision

The complete operational instance of the Harim website will not be published in the public Git repository.

The website will continue to be maintained and deployed through its existing hosting environment.

The public repository may contain documentation, architectural decisions, contribution guidelines, and independently distributable resources related to the website, provided that their publication does not expose sensitive information or compromise operational security.

This decision applies specifically to the deployed website and its operational files. It does not prohibit publishing reusable code, original components, documentation, or other assets that can be safely separated from the production environment.

## Security Considerations

The following principles will guide website maintenance and any future publication of related files:

- Credentials, API keys, database passwords, authentication secrets, and private configuration must never be committed to the public repository.
- Production-specific configuration and infrastructure details must be reviewed before publication.
- Database dumps, user data, backups, logs containing sensitive information, and private uploads must not be published.
- Access to the hosting environment and administrative interfaces must be restricted to authorized individuals.
- WordPress core, themes, and plugins must be maintained according to appropriate security practices.
- Any code or resource proposed for public release must be reviewed to ensure that it can be distributed safely and legally.

Keeping the complete deployed website private is an additional operational precaution, not a substitute for proper security controls.

## Consequences

### Positive Consequences

- Reduces the risk of accidentally exposing production configuration and sensitive operational information.
- Keeps the public repository focused on the project's shareable resources and documentation.
- Separates production deployment responsibilities from public project development.
- Reduces the need to synchronize a public repository with every operational change made to the website.

### Negative Consequences

- Contributors cannot directly inspect or reproduce the complete production website using the public repository alone.
- Reviewing implementation details and reproducing certain issues may require coordination with authorized maintainers.
- Website maintenance and deployment remain dependent on access to the existing hosting environment and the availability of authorized personnel.

### Neutral Consequences

- The public website remains accessible at [https://harimncii.ir/](https://harimncii.ir/).
- The website's development status and collaboration opportunities will be documented publicly.
- Future decisions about publishing individual components can be made independently of this ADR.

## Alternatives Considered

### 1. Publish the Complete Website

**Rejected.**

Publishing the complete deployed instance would require additional safeguards to remove environment-specific configuration, sensitive operational information, and unnecessary production artifacts. There is no current requirement to publish the entire deployed website.

### 2. Keep All Website-Related Documentation Private

**Rejected.**

This would unnecessarily restrict transparency and make it harder for potential contributors to understand the website's purpose, development needs, and collaboration opportunities.

### 3. Publish Only Safe, Independently Distributable Resources

**Accepted as the preferred complementary approach.**

Documentation, architectural decisions, contribution guidelines, and suitable reusable components may be published without exposing the complete production environment.

## Review Conditions

This decision may be reconsidered if:

- The website is migrated to a deployment workflow that can be safely managed through a public repository.
- A reproducible development environment is established with appropriate separation from production.
- The project determines that publishing additional source code would materially improve transparency or collaboration.
- The security and maintenance implications of a different publication model are evaluated and accepted.

Any revision should preserve the confidentiality of sensitive information and the security of the production environment.

## References

- Official website: [https://harimncii.ir/](https://harimncii.ir/)
- Website documentation: [`website/README.md`](../../website/README.md)


