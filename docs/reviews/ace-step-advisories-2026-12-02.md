# ACE-Step dependency advisory review — 2026-12-02

**Scope correction:** this investigation is archived. The proposed dependency
migration and compatibility experiment will not be pursued as NodePhell work.
The existing profiles have confirmed application use. NodePhell export gathers
and flags source information; it does not take on maintenance of ACE-Step's
dependency chain. No pins, locks, or approvals were changed by this review.
The candidate below is an untested historical proposal, not a planned task.

The source audit found five package-level advisory groups in the two recorded
Linux ROCm configurations. Those groups contain **62 distinct advisory
identities** after merging GHSA/PYSEC aliases: 42 for Pillow, five for Starlette,
six for Transformers, seven for Gradio, and two for setuptools.

This is a static review of official advisory records, PyPI release metadata,
and ACE-Step source at `ca1e85fe9430179831e6bc6be790c332190a3866`.
No exploit, application execution, dependency installation, or build was run.
No source-policy approvals were added. The existing validated locks are
preserved. The [machine-readable record](ace-step-advisories-2026-12-02.json)
lists every identity, aliases, reported fixes, source links, and assessment.

## Findings and decisions

| Locked dependency | Assessment for the recorded workflow | Decision |
| --- | --- | --- |
| Pillow 12.3.0, both profiles | Reported decoder, encoder, image-processing, and resource-exhaustion issues. A static search found no direct Pillow/image-component use in ACE-Step, but did not establish that transitive image handling is unreachable. One Windows rendering issue does not describe this Linux platform. | Keep unresolved; evaluate Pillow 13.0.0 with a compatible Gradio release. |
| Starlette 0.52.1, both profiles | Request parsing and request URL handling may affect the web application. A Windows UNC-path issue does not describe this platform. Binding to localhost reduces network exposure but does not fix request handling. | Keep unresolved; evaluate Starlette 1.3.1 or newer. |
| Transformers 4.57.6, both profiles | Model loading and training are used. ACE-Step calls both AutoModel and AutoModelForCausalLM with `trust_remote_code=True`. Exploitation of each issue depends on its specific model, configuration, conversion, or save path; these were not all proven reachable or unreachable. | Keep unresolved; test a supported Transformers 5.x migration. Do not dismiss based only on the default model source. |
| Gradio 6.2.0, both profiles | One issue requires Windows/Python 3.13+, unlike these Linux/Python 3.12 profiles. OAuth, external Space/proxy loading, and FileExplorer prerequisites were not found in the inspected ACE-Step source. The audio UI exists; the inspected output uses file paths, but every cache/callback path was not audited. | Keep the aggregate finding unresolved. New Gradio is also needed to admit fixed Pillow and Starlette versions. |
| setuptools 81.0.0, ROCm 7.2 only | The two described scenarios involve source-distribution file selection on macOS and legacy wheel-to-egg installation on Windows. Neither describes the recorded Linux application runtime. This does not cover reuse of this interpreter for arbitrary packaging tasks. ROCm 6.4 already locks setuptools 84.2.1. | Record platform/operation mismatch as a proposed review conclusion; grant no automatic approval. A future regenerated lock can align on 84.2.1. |

These are preliminary applicability assessments, not a claim that the old
profiles are safe. A package-level approval would accept its entire reported
advisory set; individual inapplicable advisories do not justify approving a
group containing unresolved issues.

## Why adding newer pins alone will not work

At the recorded upstream commit, `requirements-rocm-linux.txt` specifies
`gradio==6.2.0` and `transformers>=4.51.0,<4.58.0`. The upstream
`pyproject.toml` repeats those limits. New lines in an including requirements
file do not override incompatible requirements: pip combines them.

[Gradio 6.2.0 metadata](https://pypi.org/pypi/gradio/6.2.0/json) additionally
requires `pillow<13.0` and `starlette<1.0`. This excludes Pillow 13.0.0 and
Starlette 1.3.1, which contain the reported fixes. Moving to Gradio 6.16.0
would admit newer Starlette but still excludes Pillow 13.

Replacing everything with the latest releases also has a conflict:
Transformers 5.25.0 requires `huggingface-hub>=2.4.0`, whereas the locked
Diffusers 0.39.0 requires `huggingface-hub<2.0`. This was checked against
[Transformers metadata](https://pypi.org/pypi/transformers/5.25.0/json) and
[Diffusers metadata](https://pypi.org/pypi/diffusers/0.39.0/json).

## A concrete candidate for a separate experiment

The following is a candidate set, **not a new validated configuration**:

```text
gradio==6.33.0
pillow==13.0.0
starlette==1.3.1
transformers==5.10.0
setuptools==84.2.1
```

Metadata for these five versions reported no advisories at review time.
That absence is not proof of safety. This is not the result of a complete
resolver run or application test.

Gradio 6.33.0 permits Pillow below 14, Starlette below 2, and Hugging Face Hub
from 1.16 up to but excluding 3. Transformers 5.10.0 and Diffusers 0.39.0
both permit Hub below 2, leaving a possible shared interval from 1.16 to below
2. Other requirements and runtime API compatibility still need validation.
See [Gradio metadata](https://pypi.org/pypi/gradio/6.33.0/json),
[Transformers metadata](https://pypi.org/pypi/transformers/5.10.0/json), and
[PEFT metadata](https://pypi.org/pypi/peft/0.21.3/json).

A separate experiment should copy the recorded upstream ROCm requirements,
replace its two Gradio/Transformers restrictions, and include the revised file
from copies of the two complete ROCm profiles. Keep their matched PyTorch,
torchvision, torchaudio, torchao, xformers, and MSLK selections intact. Do not
edit the proven profiles or claim this experiment has been validated.

The human integration check must resolve the whole set, inspect the resulting
lock and source audit, import the model/UI dependencies, initialize the `pt`
backend, generate music, and exercise the audio UI. LoRA training needs its own
test before claiming training compatibility. Check disk space first; no large
downloads or integration run were performed during this review.

## Evidence for applicability

At the recorded ACE-Step commit:

- `requirements-rocm-linux.txt` lines 3 and 5 contain the incompatible upstream
  restrictions.
- `acestep/llm_inference.py` loads the language model with
  `AutoModelForCausalLM.from_pretrained(..., trust_remote_code=True)`.
- `acestep/core/generation/handler/init_service_loader.py` loads the main model
  with `AutoModel.from_pretrained(..., trust_remote_code=True)`.
- `acestep/ui/gradio/interfaces/result.py` creates a `gr.Audio` output with
  `type="filepath"`.
- The launcher and pipeline default to `127.0.0.1`. Sharing/network binding
  are optional settings; defaults are not an assessment of a deployment that
  changes them.

Relevant upstream records include the
[Starlette form parsing advisory](https://github.com/advisories/GHSA-82w8-qh3p-5jfq),
[Transformers model-loading advisory](https://github.com/advisories/GHSA-29pf-2h5f-8g72),
[Gradio Windows advisory](https://github.com/advisories/GHSA-39mp-8hj3-5c49),
[setuptools macOS advisory](https://github.com/advisories/GHSA-h35f-9h28-mq5c),
and [setuptools Windows advisory](https://github.com/advisories/GHSA-xmj3-9gf7-h52w).
The Transformers X-CLIP conversion issue is separately recorded in
[PyPA's database](https://github.com/pypa/advisory-database/blob/main/vulns/transformers/PYSEC-2025-217.yaml);
it is not a duplicate of the five listed Transformers GHSAs.
