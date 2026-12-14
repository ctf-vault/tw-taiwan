# Licensing and attribution policy

## MIT as the default

Archived challenge materials are distributed under the MIT license (see the root `LICENSE` file) unless a narrower, explicitly recorded statement says otherwise.

This is a deliberate policy decision by the archive maintainers, not an assertion that upstream authors granted MIT. When a challenge carries no upstream license or notice, record the archive default rather than `unknown`:

```yaml
licensing:
  declared_license: MIT
  redistribution: permitted
  attribution_required: true
  permission_reference: MIT default per docs/licensing-policy.md
```

The scope of that decision is recorded once in `LICENSE`; it is not repeated per challenge.

## Precedence

A per-challenge finding overrides the default in this order:

1. A license in the challenge directory, or a license known to cover it;
2. A notice or explicit permission from the rights holder;
3. The archive MIT default.

If an applicable license forbids redistribution, record `prohibited` and do not archive the files, even though MIT is the default. A grant of a different license is recorded as written; do not overwrite it with MIT.

## Per-challenge assessment

For each challenge, record:

- `declared_license`: the license identifier or exact source wording, if known;
- `redistribution`: `permitted`, `prohibited`, or `unknown`;
- `attribution_required`: whether attribution is required or explicitly requested, where known;
- `attribution`: the attribution text or details, where available;
- `copyright_holder`: the named rights holder, when the source states one;
- `permission_reference`: the license file, notice, or applied policy that supports `redistribution`, when known.

A missing upstream license is not a blocker: it takes the archive MIT default described above. Public access to a GitHub repository, website, or downloadable file is still not itself permission to redistribute, so do not cite access as the `permission_reference`; cite the applied policy instead.

## Evidence

Use the narrowest applicable evidence:

1. A license file clearly covering the challenge;
2. A license or notice in the challenge directory;
3. Explicit permission from the author or rights holder;
4. Clear competition terms that address redistribution of challenge materials.

A repository-wide license may not cover third-party challenge content included in that repository. Do not assume it does.

## When the files are archived

Archive the files when the only problem is *absence* of an upstream license — the MIT default covers that case.

Do not copy the challenge files when the evidence actually points the other way: an applicable license or notice prohibits redistribution, or the rights holder has refused permission. Record the source in `archives/repositories.yaml` where useful, set `redistribution: prohibited`, and document the reason. Ask for further evidence when the status genuinely cannot be determined.

## Attribution

Preserve author names, team names, original challenge titles, and source links where known. Do not infer authorship from a Git commit author without corroborating evidence.

## Takedown and correction requests

Treat credible rights-holder requests seriously. Flag the affected material for human review and do not independently make legal determinations. Keep a record of what was changed or removed and why.
