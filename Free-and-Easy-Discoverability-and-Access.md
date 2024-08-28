## Description

The repository provides broad, equitable, and maximally open access to resources and their metadata in both machine- and human-readable formats at no cost to users. This should be done in a timely manner after submission and with limited unscheduled downtime, consistent with legal and policy requirements.

The repository’s content should be discoverable both within the repository (i.e., via a search interface) and externally (i.e., via discovery services and aggregators).

The repository supports access to its content for persons with disabilities and adheres to current web accessibility standards. Provide an accessibility statement describing efforts to increase accessibility of the platform/content and how to seek help if an accessible version of a digital publication is not available.

## USRN Adoption Strategies

Open-access to resources is a core feature of USRN repositories. This implies that resources are *freely* and *easily* discovered and accessed.

**Use established, purpose-built, open-source repository software:** By using one of the established repository platforms you can quickly ensure that many of these desirable characteristics are satisfied - either immediately, or with a little configuration. Some features which are generally available in established repository software:

* Ability to be hosted on the Web, ensuring that access (by human users and software processes) to repository resources from the wider internet is straightforward.
* Search and "browsing" interfaces for human users
* Management of, and access to, metadata records (both human and machine-readable) for resources. At a minimum, any repository system will support basic Dublin Core metadata, but the great majority will be extensible and capable of supporting other metadata formats
* OAI-PMH interface, for harvesting machine-readable metadata
* Interfaces that are configured to be useable by assistive technologies

The [Data providers guidelines](https://core.ac.uk/documentation/data-providers-guide#guideline) provide additional details on how to configure and test your repository software.

**Use the Rioxx metadata format:** [Rioxx](Rioxx) provides a number of benefits. Most relevant in this context is its ability to both describe resources and to express the relationships between resources in the repository, in a machine-readable way.

Rioxx has been designed to work immediately in an OAI-PMH context, with extensive documentation and examples showing how to serialise it in XML. However, Rioxx is by no means limited to this and can be serialised in any appropriate machine-readable format (e.g. JSON).

Using Rioxx, enables aggregators, such as CORE to access and make your content more discoverable to the world. The [Data providers guidelines](https://core.ac.uk/documentation/data-providers-guide#meta-configuration) provide you tips for implementing the metadata profile and you can validate your implementation and get additional recommendations by accessing the [Dashboard](https://dashboard.core.ac.uk).

**Use the standard COAR vocabularies in your metadata:** Metadata becomes more interoperable when standard vocabularies are used. COAR maintains an important set of controlled vocabularies, developed specifically for use in open-access repositories. See the [Controlled Vocabularies](Controlled-Vocabularies) page for more information about these.

**Configure the repository to use signposting.org:** 
Pages that host scholarly articles are designed with human viewers in mind, those pages are not optimised for use by machine agents that navigate the scholarly web. Signposting caters to machine agents by providing metadata, links to documents and more, in a standards-based way, using [Typed Links](https://www.iana.org/assignments/link-relations/link-relations.xhtml) as a means to clarify patterns that occur repeatedly in scholarly portals.
<mark>need a page for the implementation of this</mark>


## Check your repository in the CORE Dashboard
In the [CORE Repository Dashboard](https://dashboard.core.ac.uk) you can access the USRN Desirable Characteristic report that will help you check at a glance the status of your repository, spot any issues and have recommendations on how to fix them. 


![The USRN Dashboard report](https://i.imgur.com/vChnifb.png)


## Related characteristics from the COAR Community Framework

*From the [COAR Community Framework for Good Practices in Repositories](https://doi.org/10.5281/zenodo.7108101)*

| Objective          | **Essential Characteristics**                                | Desired Characteristics                                      |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1. Discoverability | 1.1 The repository enables users to apply basic Dublin Core metadata to its records, as well as more granular elements (e.g. to support multilingualism, FAIR-compliance, discipline-based, and regional metadata schemas)<br />1.2 The repository supports harvesting of metadata using OAI-PMH<br />1.5 The repository offers a search facility<br />1.6 The metadata in the repository are indexed by external academic discovery services and aggregators<br />1.8 The metadata in the repository are available in human-readable and machine-readable formats | 2.9 The repository adheres to the most recent version of the W3C Web Content Accessibility Guidelines |
| 2. Access          | 2.1 The resources in the repository are available at no cost to the user<br />2.3 The repository supports access to its documentation and metadata for persons with disabilities. |                                                              |



## Relevant Resources in this Toolkit

- [Rioxx](Rioxx)
- [Controlled Vocabularies](Controlled-Vocabularies)

