[Rioxx](https://rioxx.net) is a metadata profile, designed to aid open-access repositories to share metadata about the scholarly resources they contain.

## Important Features

There are several metadata profiles of this sort available. However, in its [latest revision (v3)](https://rioxx.net/profiles/v3-0-final/), Rioxx has been optimised to meet certain objectives.

### Discoverability and machine-interoperability

Rioxx 3 introduces some changes to make repository resources more easily discoverable, and the metadata describing them more easily traversed, by remote systems such as indexers, harvesters and aggregators. It introduces the concept of "custodianship" to the domain of repository metadata profiles.

A Rioxx record is a collection of properties:

- general properties: directly describe the resource held **in the repository**
- `dc:relation`:
  - expresses a relationship with a resource held **in the repository**
- `rioxxterms:ext_relationship`:
  - expresses a relationship with a resource **held elsewhere** (not under the same custodianship as the repository)

![Rioxx relationships conceptual diagram](./rioxx-conceptual-1.png)

With this structure, the main Rioxx record can include references to multiple, related resources, such as:
- author's accepted manuscript
- published version of an article
- supporting datasets
- etc...

For example, if a remote service (e.g. an indexer, aggregator etc.) has a machine-readable Rioxx record, then it can **automatically** resolve the following:

- how to access the primary resource(s) of interest - e.g. for a pre-print repository this would often be a PDF
- how to access directly related/supplementary resources - e.g. for a pre-print this might be a related data-set or some software source-code
- how to access other related resources - e.g. for a pre-print this might be a published version of the same paper

Rioxx also makes more use of PIDs, which are used in Rioxx metadata properties wherever possible and appropriate.

### Providing evidence of open-access policy compliance to funders

Rioxx is optimised to facilitate clear and unambiguous reporting of the "open-access" aspects of resources contained in repositories, helping those repositories provide clear evidence of compliance with common funder policy requirements. It does this by:
- Capturing and expressing some life-cycle "event" dates, such as:
  - `dateAccepted`: The date on which *the primary resource* was accepted for publication.
  - `deposit_date`: the date on which this resource was first deposited, irrespective of any relevant embargoes.
  - `resource_exposed_date`: when metadata about the resource was first made publicly visible (which may be following an embargo period)
  - etc...
- Capturing and expressing clear, unambiguous licensing information about individual resources
- The introduction of new properties `<rioxxterms:grant>` and `<rioxxterms:project>`, to better distinguish between funded research work and ongoing (potentially unfunded) research projects.



## Applying Rioxx to USRN requirements

The USRN Discovery team have identified Rioxx as the best fit for US repositories in addressing two important requirements:

1. Increasing the interoperability of US-based repositories, enabling them to participate directly in the emerging, global, distributed open-access infrastructure
2. Helping US-based repositories to meet the anticipated requirements from US funding agencies following the [OSTP's "Nelson" memorandum](https://www.whitehouse.gov/wp-content/uploads/2022/08/08-2022-OSTP-Public-Access-Memo.pdf), as well as other international funders.



