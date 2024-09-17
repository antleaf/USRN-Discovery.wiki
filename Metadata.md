## Description

The repository ensures publications are accompanied by metadata to enable discovery, reuse, and citation, using schema that are appropriate to, and ideally widely used across, the communities that the repository serves.

Metadata for the resource is recorded in a standard, interoperable, non-proprietary format.

The repository assigns a CC0 public domain license to all metadata for resources in the repository.

## USRN Adoption Strategies

Good quality, interoperable metadata is at the heart of any open-access repository.

**Use standard metadata profiles where possible:** There is a very large set of metadata standards in use in repositories - probably as a result of their origin and, in many cases, current position in institutional library services. The default standard for basic bibliographic metadata is the [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/), known as the "Dublin Core". This is a ubiquitous standard in metadata and has been in use for decades. The use of Dublin Core will ensure a level of broad interoperability, at the expense of more specific, semantically rich description.

**Use the Rioxx metadata format:** [Rioxx](Rioxx) provides a number of benefits. Most relevant in this context is its ability to both describe resources, and to express the relationships between resources in the repository, in a machine-readable way.

Rioxx makes use of properties from the  [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) (Dublin Core) where appropriate and where their use will facilitate greatest interoperability, but it also introduces new properties optimised for repository-specific use-case.

Rioxx has been designed to work immediately in an OAI-PMH context, with extensive documentation and examples showing how to serialise it in XML. However, Rioxx is by no means limited to this and can be serialised in any appropriate machine-redable format (e.g. JSON).

## Check your repository in the CORE Dashboard

CORE supports and promotess the use of the RIOXXv2 and RIOXXv3 metadata standard. In the Dashboard using the Metadata validator you can visualise and validate your repository implementation and find recommendations on how to improve your metadata representation.

![CORE Dashboard metadata Validation results](https://i.imgur.com/ceDETbP.png)

In the USRN Desirable Characteristics report tab, you can see at a glance if your repository supports various technologies that enhance metadata discovery. In particular, the report enables to recognise the repository use of:

- COAR vocabularies
- FAIR signposting
- Embargo records

![CORE Dashboard USRN Desirable Characteristics report, metadata section](https://i.imgur.com/HUcqsWg.png)




## Related characteristics from the COAR Community Framework

*From the [COAR Community Framework for Good Practices in Repositories](https://doi.org/10.5281/zenodo.7108101)*

| **Essential Characteristics**                                | Desired Characteristics                                      |
| ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1.1 The repository enables users to apply basic Dublin Core metadata to its records, as well as more granular elements (e.g. to support multilingualism, FAIR-compliance, discipline-based, and regional metadata schemas)<br />1.3 In cases where the resource has been withdrawn, the repository provides a tombstone page and the metadata record remains publicly available<br />1.8 The metadata in the repository are available in human-readable and machine-readable formats<br/>3.1 The repository includes licensing information in the metadata record which stipulates reuse conditions for the resource | 1.11 The metadata in the repository are made available under a Creative Commons public domain dedication / waiver (CC0)<br />1.13 The repository facilitates the use of controlled vocabularies in its metadata records<br />1.14 The metadata in the repository are available for download in a standard bibliographic format at no cost to the user<br/>3.2 The landing pages in the repository include metadata required for citation of the resources and are in machine-readable format<br />3.3 The repository adopts Signposting to support machine access to the resources |



## Relevant Resources in this Toolkit

- [Rioxx](Rioxx)

- [Controlled Vocabularies](Controlled-Vocabularies)

## External Resources

-  [DCMI Metadata Terms](https://www.dublincore.org/specifications/dublin-core/dcmi-terms/) (Dublin Core)
