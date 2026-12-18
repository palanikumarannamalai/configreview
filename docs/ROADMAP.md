# Roadmap

Updated 18 December 2026. These are priorities, not promised release dates.

## Available in the test release

- Browser-based Microsoft sign-in and tenant-bound hosted assessments.
- Entra, Intune, SharePoint/OneDrive and limited Teams collection through Graph.
- Separate Azure connector and public mail DNS collection. Exchange Online assessment is
  available in the local edition; it is not enabled in the hosted service.
- Evidence-based findings, coverage, guidance and report export.
- Local and static browser editions, with fictional sample environments.

## Before promoting the hosted release for wider use

1. Validate supported hosted connectors and local collection paths in authorised test
   environments, including consent failures, limited roles, missing licences and partial
   collection. Implementation and fictional-fixture tests do not establish live coverage.
2. Check observed results against portal configuration and current Microsoft guidance.
3. Keep collection limitations visible and distinguish untested data from passing checks.
4. Expand automated accessibility and browser regression coverage.
5. Review deployment documentation, dependency updates and release packaging.

## Community contributions wanted

Start with the [fictional-data review guide](COMMUNITY-REVIEW.md). It describes a concrete
review task, observable outputs and a privacy-preserving feedback format; no real tenant
is needed. Independent review and feedback remain wanted, not completed validation claims.

- Reproducible defects using fictional fixtures.
- Documented control corrections with authoritative references and tests.
- Connector response fixtures that are synthetic, never copied from customer tenants.
- Accessibility improvements, clearer guidance and contributor documentation.

## Later proposals

- Broader Teams policy and Intune configuration coverage.
- Configuration drift, expiring risk acceptance and richer reports.
- Signed local evidence packages and signed collector distribution.
- An optional on-premises agent: design only, not implemented or available for install.
- Scheduled assessments and additional collaboration features, subject to a separate design.

The source uses the MIT licence. Potential commercial hosting or support does not change
the licence of code already released. No commercial features or service levels are promised.
