# Internet-Draft Revision Guide

This guide describes how to advance the published ODP Internet-Draft to a new revision and preserve
consistency across its supporting repository artifacts.

An Internet-Draft revision is an immutable publication. Never change the source for an already
published revision and submit it again under the same document name. Advance its numeric suffix and
publish the resulting revision instead.

## 1. Establish The Published Baseline

1. Open the ODP draft's official IETF Datatracker page.
2. Record the latest published revision and publication date.
3. Compare that revision with the repository source and proposed changes.
4. Identify any referenced AEP drafts whose publication state affects the ODP revision.

Do not infer the published revision from the repository filename, website, Git tag, or GitHub
Release. Datatracker is authoritative for the publication state.

## 2. Determine The Publication Order

When ODP refers to an AEP revision that is also being published:

1. Publish the referenced AEP revision first.
2. Verify that revision on Datatracker.
3. Publish the dependent ODP revision with the verified reference metadata.

Changing a reference inside a published ODP draft changes the draft. Give ODP a new revision rather
than rewriting its published source under the existing suffix.

## 3. Advance The Draft Source

1. Rename the Markdown file from `-NN.md` to `-(NN+1).md`.
2. Update the frontmatter `docname` to the same full document name.
3. Set the frontmatter `date` to the intended submission date.
4. Update references to newly published drafts, including their reference `date` and `seriesinfo`
   revision.
5. Re-read the complete draft and confirm the revision contains only intended current-state text.

The filename, `docname`, rendered artifact basename, Datatracker submission name, immutable Git tag,
and immutable GitHub Release name must agree.

## 4. Update ODP Repository References

Search the entire repository for both the old full document name and shortened revision labels such
as `draft-00`. Inspect every match rather than applying an unreviewed global replacement.

Depending on the revision, update:

- the root `README.md` and `ietf/README.md`
- schemas under `ietf/schemas/`
- examples under `ietf/examples/`
- test-vector ownership and version metadata under `ietf/test-vectors/`
- conformance profiles and harness metadata under `ietf/conformance/`
- registry entries under `ietf/registry/`
- validator and publication scripts under `ietf/scripts/`
- workflows containing explicit draft names
- generated and committed support material under `docs/`
- release-asset and website links

Retain an old revision reference only when it intentionally identifies an immutable historical
publication. Confirm that reason during review.

The public pages under `docs/draft/` come from InFlow's website templates, not from `make -C ietf
render`. A stale template can overwrite a corrected page on the next site build. Do not hand-edit
generated HTML.

## 5. Render The Repository Artifacts

From the repository root, run:

```sh
make -C ietf format
make -C ietf render
```

The render target creates ignored XML, text, HTML, and PDF draft files under `artifacts/` and
regenerates committed support artifacts under `docs/`. Review every committed generated-file change.

For every revised draft, check the source template that produces its page under `docs/draft/`:

1. Compare the template with the rendered draft. Check the full document name and revision,
   publication and expiration dates, and the revision and date of each cited Internet-Draft.
2. Correct any differences in the source template and regenerate the page with the website
   publisher. Repeat this step if the submission date changes.
3. Check the generated page against the rendered draft, review `docs/.inflow-manifest` and the Git
   diff, and verify navigation and download links. Confirm unrelated draft pages are unchanged.

## 6. Validate The Revision

Run:

```sh
make -C ietf check
make -C ietf idnits
git diff --check
git status --short
```

Then:

1. Repeat the repository-wide searches for the old full document name and old shortened revision.
2. Confirm every remaining match is intentionally historical.
3. Inspect the rendered text for the expected title, date, revision, references, and abstract.
4. Inspect the complete Git diff, including generated files.
5. Run `make -C ietf render` again and confirm it does not produce additional committed changes.

Do not treat a successful renderer as proof that repository references, schemas, vectors,
registries, or the InFlow-generated draft page are current. The final searches and diff review are
required.

## 7. Review And Merge The Pull Request

The pull request description should identify:

- the old and new ODP revisions
- referenced drafts that changed and the publication order
- the substantive protocol changes
- the commands that passed
- any intentionally retained old-revision references
- the state of the InFlow-generated public draft page

Merge the reviewed pull request before submitting its artifacts to IETF Datatracker. Submit the
exact artifacts rendered from the merged commit.

## 8. Submit And Verify The Draft

Submit the rendered XML file to IETF Datatracker. Then:

1. Confirm Datatracker accepted the intended revision.
2. Confirm the published title, date, abstract, and references.
3. Record the merged repository commit that produced the artifact.

## 9. Preserve The Published Revision

After Datatracker publication, follow `CONTRIBUTING.md` to create the immutable annotated Git tag
and GitHub Release named after the full document revision and attach its XML, text, HTML, and PDF
artifacts.

The deployment workflow separately moves the replaceable `latest` Git tag and GitHub Release to the
deployed `main` commit. `latest` is a convenience snapshot; it does not replace the immutable tag
and release for a submitted revision.

The `latest` release publishes the draft under both its immutable versioned filename and the stable
`draft-kavian-offering-discovery-protocol.*` filenames without the revision suffix. Public website
links use the stable filenames so advancing a revision does not require changing those links.

Final verification requires all of the following:

- Datatracker shows the intended revision.
- The immutable Git tag identifies the merged source commit.
- The immutable GitHub Release contains correctly named artifacts.
- The `latest` release and public website resolve to the current material.
- Repository searches reveal no accidental stale revision references.
