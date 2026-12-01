# Capy Labs privacy policy

Last updated: December 1, 2026

This policy covers the Capy Labs apps for Atlassian cloud: **Ripple**, **Settled** and **Golden Thread**.

## The short version

Our apps run entirely on Atlassian's Forge platform ("Runs on Atlassian"). They read and write data only inside your
Atlassian site, store their own data only in Atlassian-hosted Forge storage, and never send your data to Capy Labs or
to any other service. We have no servers, no analytics and no tracking.

## What the apps access

- **Jira and Confluence content** on the site where an admin installs them (work items, versions, components, pages,
  spaces, comments), to show their views and to create the pages and sample data you ask for.
- **Teamwork Graph and Rovo**, through Atlassian's own APIs, when you use those features. Rovo agent conversations are
  processed by Atlassian under Atlassian's terms.
- **User references** (Atlassian account IDs and display names) where the product data already contains them, for
  example a work item's assignee or a decision's owner.

## What the apps store

Each app keeps only what it needs to work, in Forge storage on Atlassian's infrastructure:

- **Ripple:** release summaries and connector settings, and build and deployment events that your CI sends to its web
  trigger, which it writes into your Teamwork Graph.
- **Settled:** the decision ledger (decision text, status, tags, dates, the owner's account ID and links to the source
  page or work item).
- **Golden Thread:** the mapping between your issue types, labels and link types and traceability roles, and records
  of stale verifications.

This data stays on your site's Atlassian infrastructure, is never shared with Capy Labs, and is deleted by Atlassian
when the app is uninstalled, according to Forge's data retention rules.

## Your choices

Site admins can uninstall any app at any time, which removes its stored data. Each app's "Create sample data" action
only creates data when an admin runs it, and only in a project or space it names.

## Contact

Questions or requests: open an issue at https://github.com/chinesepowered/capy-labs/issues
