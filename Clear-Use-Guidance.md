## Description

The repository ensures metadata records for resources include licensing information stipulating reuse conditions. Ideally, machine-readable information on the OA status with the license is embedded in the resource.

## USRN Adoption Strategies

As the funding agencies publish their policy responses to the *Nelson Memo*, requirements for particular licenses may emerge. However, regardless of any particular licensing requirements, the principle requirement for clear licensing of open-access resources in repositories is certain.

**Use the Rioxx metadata format:** [Rioxx](Rioxx) provides the ability to clearly express a license for a *specific* resource within the repository (most other metadata formats commonly used in repositories do not allow this level of granular expression, instead making some imprecise expression of usage rights in the metadata record). Rioxx provides a property called *license_ref* to capture a specific license (identified with a URL) to each resource being described in a Rioxx record (so this might include, for example, a publication and an associated dataset, each *separately* and *explicitly* licensed for use).

Rioxx has been designed to work immediately in an OAI-PMH context, with extensive documentation and examples showing how to serialise it in XML. However, Rioxx is by no means limited to this and can be serialised in any appropriate machine-redable format (e.g. JSON).

The [CORE Dashboard](https://dashboard.core.ac.uk) provides a validation and monitoring tool to test how you expose your record's metadata including *license_ref* and it is also working on more advanced license display report that should help monitor the overall health of the repository. 

**Use the COAR vocabulary for *access rights*:** The [COAR vocabulary for access rights](Controlled-Vocabularies) defines a very simple controlled vocabulary of only four terms: *embargoed access*, *metadata only access*, *open access*, *restricted access*. Rioxx provides a property - *access_rights* -which is constrained to use the canonical URI of one of these terms from this vocabulary. This ensures that this important statement about the resource in the repository is expressed in a widely understood, interoperable and machine-readable way.

## Check your repository in the CORE Dashboard
The CORE Dashboard USRN Desirable Characteristics report allows you to see how many records expose correct and machine-readable licenses at a glance. Additionally, the tool offers recommendations to improve your licensing coverage. 

![CORE USRN report, clear use guidance section](https://i.imgur.com/iPzR4JB.png) 

## Related characteristics from the COAR Community Framework

*From the [COAR Community Framework for Good Practices in Repositories](https://doi.org/10.5281/zenodo.7108101)*

| Objective | **Essential Characteristics**                                | Desired Characteristics                                      |
| --------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| 3. Reuse  | 3.1 The repository includes licensing information in the metadata record which stipulates reuse conditions for the resource | 3.6 The repository provides terms of use for the resources that do not have a standard reuse license, including any reuse terms agreed to at the time of deposit |



## Relevant Resources in this Toolkit

- [Rioxx](Rioxx)
- [Controlled Vocabularies](Controlled-Vocabularies)
