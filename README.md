# Semantic Background

![](logo-semback.svg)

This repository contains tidy versions of Semantic Web ontologies and vocabularies frequently used by members of [KurrawongAI](https://kurrawong.ai). 

We keep copies of them all here, so they are in one pace, and we tidy up labels etc., without altering any ontological content.

We maintain the currency of these artifacts as best we can, so this is a one-stop-shop for most of our daily Semantic Web reference object needs!



## Content

Most users of this repo will only need the `annotations/` & `ontologies/` folders.

* `annotations/` - labels, descriptions and seeAlso links only from all ontologies
  * `annotations.trig` - a trig (quads) file containing all the annotation RDF file contents
* `ontologies/` - full ontologies, either originals or with annotation updates only (neater labels etc.)
* `originals/` - the original ontologies, manual overrides and scripts needed to generate the content of the `annotations/` & `ontologies/` folders 
* `overrides/` - manually edited versions of the original ontology files, only altering stylistic aspects of annotations

There are two Catalogue declarations too:

* `catalogue-annotations.ttl` - definition of the 'Semantic Background Annotations' catalogue
  * `manifest-annotations.ttl` - the manifest for the catalogue using `annotations.trig` for all Resources
* `catalogue-ontologies.ttl` - definition of the 'Semantic Background Ontologies' catalogue
  * `manifest-ontologies.ttl` - the manifest for the catalogue using `annotations.trig` for all Resources

## Skills

See [resources/skills/](resources/skills/README.md) for portable agent Skill examples with RDF metadata, starting with the VocPub Definition Skill.

## Validator updates and deployment

The validators under `resources/validators/items/` are maintained copies of upstream artifacts. Updating this Git repository does not itself update the Fuseki database used by the web validation tool. As checked on 16 December 2026, neither this checkout nor the public repository contains a `.github/workflows/` publication or upstream-refresh workflow. An external or operator-run refresh may exist, but it is not documented here.

The Kurrawong tools UI obtains its selectable validators from the Semantic Background catalogue in `https://fuseki.dev.kurrawong.ai/semback/sparql`. Its API queries catalogue membership and validator metadata, then fetches each selected named graph for validation. It does not resolve the validator's persistent IRI to the current upstream file. The older jsDelivr-based entries in the tools API response are not the source of the current UI's Semantic Background selections.

### IDN Catalogue Profile validator

The maintained artifact is `resources/validators/items/idncp.ttl`; its deployed named graph is `https://data.idnau.org/pid/cp/validator`. The validators catalogue already includes this IRI, so replacing the contents does not require a membership change.

`source/validators/idncp-source.json` records the upstream commit, immutable download URL, retrieval date and SHA-256 checksum. The validator is copied byte-for-byte, preserving upstream metadata and licensing. Future updates should retrieve upstream `resources/validator.ttl` at an exact commit, validate it, review changes to constraints, and update the provenance record together with the copy. Do not identify revisions solely by the embedded version: the May and November 2026 copies both declared `owl:versionInfo "1.0.1"` and the same version IRI despite different constraints.

Check the local copy from the repository root:

```sh
riot --validate resources/validators/items/idncp.ttl
shasum -a 256 resources/validators/items/idncp.ttl
```

The December 2026 refresh corrects attribution handling to require `schema:agent` and accept either `schema:roleName` or `prov:hadRole`. It also brings in all other upstream changes; it is not a local patch to just those predicates.

### Refreshing the deployed graph

An operator needs the actual writable Graph Store endpoint and its authentication. The public `/semback/sparql` endpoint is documented as read-only; its name alone does not establish a writable route. No live upload was performed as part of this local update.

1. Review and commit the artifact and its provenance. Retain a backup of the existing named graph.
2. Replace only `https://data.idnau.org/pid/cp/validator` using Graph Store HTTP PUT. Adding triples with POST would leave old paths and messages alongside the replacement shapes. A full catalogue sync is unnecessary for this single-resource correction.
3. Fetch the graph back through the public endpoint. Compare its RDF with the local artifact, accounting for blank-node identifiers, and verify the attribution paths. File checksums identify the upstream download but cannot compare arbitrary RDF serializations.
4. Check that the validator still appears in `https://api.tools.kurrawong.ai/api/validate/list-grouped?metadata=1`, then rerun a validation containing `schema:agent` and `schema:roleName`. Agent types and role concept declarations must be available in the data being validated. Missing context is a separate validation problem.

For an operator who has configured the writable endpoint and authentication, the Kurra command is:

```sh
kurra db gsp put resources/validators/items/idncp.ttl \
  "$SEMBACK_WRITE_ENDPOINT" \
  --graph https://data.idnau.org/pid/cp/validator
```

Use the deployment environment's credential mechanism; credentials do not belong in this repository. Updating this named graph should not require redeploying the tools application: the current API fetches the selected graph when validation runs.

### Refresh process gaps

Upstream retrieval and database publication are separate steps, and neither is automated by this repository. A reliable workflow needs an upstream drift check, reviewed source updates with commit/checksum provenance, an authenticated publication step, and verification of the deployed graph after replacement. The deployment owner and writable endpoint also need documenting in the operational configuration. Showing an upstream revision or modification date in the tools UI would help distinguish copies whose version labels have not changed.


## License

Almost all the objects in this repository are licensed by/to others and indicate their licenses within them.

For objects that do not explicitly declare licensing details within them, assume that the [BSD 3-Clause license](https://opensource.org/license/BSD-3-clause/) is in force with the YEAR being this year and the OWNER being [KurrawongAI](https://kurrawong.ai), as per LICENSE.

Yes indeed, there is a copy of the BSD 3-Clause license in RDF in this repository: LICENSE.ttl.

## Contact

See [KurrawongAI's Contact Page](https://kurrawong.ai/contact)
