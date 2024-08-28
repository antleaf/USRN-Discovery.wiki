## Description

The repository assigns each resource a unique persistent identifier (PID), such as a digital object identifier (DOI), to support discovery, citation, reporting (e.g., of research progress), and research assessment (e.g., identifying the outputs of Federally funded research). The unique PID points to a persistent location that remains accessible even if the content is de-accessioned or no longer available.

The repository supports PIDs for entities related to the resources, such as authors (e.g., ORCID), funders (e.g., Funder Registry), and organizations (e.g., ROR).

## USRN Adoption Strategies

Persistent Identifiers, known as PIDs, are increasingly understood to be important in scholarly communications. PIDs play a crucial role in unambiguously identifying resources in order help discover them, and to express relationships between them (e.g. when one resource cites or references another).

**Use HTTP URIs as PIDs for resources:** All resources in your repository should be unambiguously identified with a PID, and this should be a PID which can be expressed as a URI. This latter point is important because such a PID is not only unique and persistent, but it can also to be used to actually find and access the resource that it identifies. PIDs which are widely used in scholarly communications include:

- **identifying resources:** DOIs, ARKs and Handles are commonly used to identify resources in repositories. In the context of scholarly communications, DOIs are centrally managed and controlled and are most frequently allocated by one of two registration agencies - [CrossRef](https://www.crossref.org) and [DataCite](https://datacite.org). In the case of ARKs, these are allocated in a highly distributed fashion, giving greater control to the institutions that use them. (see the [ARK Alliance](https://arks.org) for more information).
- **identifying researchers (authors, contributors etc.):** The [ORCID](https://orcid.org) system has been established to provide individual researchers with their own, unique HTTP PID - largely under their individual control.
- **identifying affiliations (research organisations):** The [Research Organization Registry (ROR)](https://ror.org) includes IDs for more than 110,000 research organisations and is a very good choice when needing to identify an organisation - for example in metadata expressing the affiliations of researchers. 
- **identifying funders:** [RORs](https://ror.org) can also be used to identify many funders. An alternative is CrossRef's [Open Funder Registry](https://www.crossref.org/services/funder-registry/).

All of the PID schemes outlined above can be expressed using as HTTP URIs.

**Use the Rioxx metadata format:** [Rioxx](Rioxx) provides metadata properties expressly designed to use PIDs wherever possible, covering the persistent identification of resources, authors/contributors, affiliations, funders, projects IDs etc. 

## Check your repository in the CORE Dashboard

Regarding ROR, CORE provides a way for institutions to indicate their unique identity, using their ROR record. This can be found in the settings section of the dashboard. Institutions can add or check their current ROR ID and registered name and map it with their institutional repository.

![CORE Dashboard settings for ROR](https://i.imgur.com/oIvD9aD.png)


The [USRN Desirable Characteristics report in the CORE Dashboard](https://dashboard.core.ac.uk) offers a measure of the usage of persistent identifiers in the repository. DOIs and RORs are currently supported and additional identifiers for data access statements, source code and ORCID will come soon together with enrichment and monitoring tools. 

![Desirable Characteristics in the CORE Dashboard. PID section](https://i.imgur.com/oa2z6wL.png)

## Related characteristics from the COAR Community Framework

*From the [COAR Community Framework for Good Practices in Repositories](https://doi.org/10.5281/zenodo.7108101)*

| Objective          | **Essential Characteristics**                                | Desired Characteristics                                      |
| ------------------ | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 1. Discoverability | 1.3 In cases where the resource has been withdrawn, the repository provides a tombstone page and the metadata record remains publicly available<br />1.4 The repository assigns persistent identifiers (PIDs) that point to the landing page of the resource | 1.9 The repository facilitates linking in the metadata record between related contents such as preprints, published articles, data, and software (e.g. including PIDs for related resources held elsewhere)<br />1.10 The repository supports PIDs for authors, funders, institutions, funding programmes and grants, and other relevant entities |



## Relevant Resources in this Toolkit

- [Rioxx](Rioxx)

## External Resources

- [The DOI Foundation](https://www.doi.org)
  - [CrossRef](https://www.crossref.org)
  - [DataCite](https://datacite.org)
- [ARK Alliance](https://arks.org)
- [ORCID](https://orcid.org)
- [ROR](https://ror.org)
