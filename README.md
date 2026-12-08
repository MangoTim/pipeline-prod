# pipeline-prod — the PROD tier of the HKU ENGG Intranet

This repository builds **one** environment: **PROD**, on `192.168.147.112`.

It is the **promotion**. It never builds and never pushes. A human starts it,
after the UAT test has passed, and it deploys the **exact bytes** that were
tested — the same tag, the same manifest digest, straight out of the registry.

```
  pipeline-uat.git
        │  promotion.env:  tag, digest, commit, fingerprint, UAT coordinates
        ▼
  ┌───────────────────────┐
  │      pipeline-prod    │  load the record → verify it → APPROVAL → deploy
  │   (192.168.147.110)   │  .112:8093  /  engg_intranet
  └───────────────────────┘
```

---

## The three repositories

The lab is split into **three repositories, one per environment**, so that
each one builds independently and a job can only ever touch the tier it owns:

| Repository | Job | Owns |
|---|---|---|
| `pipeline-dev` | `pipeline-dev` | the CI host (Jenkins, registry, Trivy), the DEV site |
| `pipeline-uat` | `pipeline-uat` | the UAT site, and the promotion record |
| `pipeline-prod` | `pipeline-prod` | the PROD site |

This repository has **no trigger**, and that is the point. A push can never
deploy to production; a person starts this job.

### The branch IS the version

The **same branch name** is used in all three repositories, and it walks from
DEV to UAT to PROD as the release is promoted:

```
  v1.2   in pipeline-dev   →  tested in DEV
  v1.2   in pipeline-uat   →  tested in UAT
  v1.2   in pipeline-prod  →  released to PROD
```

The `BRANCH` parameter names the branch to promote from; left empty, the job
uses the branch its own SCM is configured with.

---

## What this repository owns

| Path | What it is |
|---|---|
| `Jenkinsfile` | the PROD job |
| `app/` | this repository's copy of the application, at the version this branch carries |
| `ansible/` | the Ansible roles, and the PROD inventory — one host group only |
| `ci/` | `apply-job.sh` and the PROD job XML |
| `scripts/` | the scan and report tooling, and `app_hash.sh` |
| `sites/prod/` | the PROD site bundle |
| `docs/` | where the runbooks are |

### The stages

```
Checkout → Load Promotion Record → Verify Promotion → Manual Approval
         → Deploy PROD (Database & Application)
```

### The four checks

1. **The tag still points at the tested bytes.** The registry is asked for
   the manifest digest of the recorded tag and it is compared with the
   recorded digest. A different digest means the tag was overwritten after
   the UAT test.
2. **UAT is still running the tested image.** Not merely "up" — running the
   *same* image reference. If somebody re-ran the UAT job after the human
   tested it, the site still answers but the evidence is gone.
3. **This branch carries the tested source.** A **warning**, not a gate:
   what reaches production is decided by the digest, not by the branch. It
   says whether the PROD branch is the branch that was tested.
4. **The promotion is not stale.** A record older than `MAX_AGE_HOURS`
   (default 72) is refused, and the message names the parameter to raise.

Then a human clicks **Promote to PROD**. The `input` step is core Jenkins —
no plugin needed — and it carries its own 12-hour timeout on top of the
job's.

---

## The job

* SCM: `https://github.com/MangoTim/pipeline-prod.git`, branch `*/main`
* Credentials: **none** — the repository is public on GitHub
* Trigger: **none**
* Parameters: `PROMOTION_ID` (default `latest`), `MAX_AGE_HOURS` (default `72`), `BRANCH` (default empty)

The parameters live in `ci/jobs/pipeline-prod.xml`, **not** in the
Jenkinsfile: a Declarative `parameters` block is re-applied on every run, so
it would rewrite the job's parameter list behind your back — and it would
drop `BRANCH`, because the file does not know about it.

### Applying it

```bash
bash ci/apply-job.sh
```

### Starting it

```bash
curl -u admin:<token> -X POST \
  'http://192.168.147.110:8081/job/pipeline-prod/buildWithParameters?PROMOTION_ID=latest&BRANCH=v1.2'
```

`PROMOTION_ID` is `latest` or `uat-<build number>`.

---

## The addresses

| What | Where |
|---|---|
| Jenkins | `http://192.168.147.110:8081` |
| image registry | `http://192.168.147.110:8082` |
| PROD site | `http://192.168.147.112:8093` |
| PROD database | on the PROD host itself, `engg_intranet` |
| the promotion records | `/var/jenkins_home/promotions/intranet/` |

---

The runbooks are in `MangoTim/hku-calendar`, branch `demo`, `pipeline/docs/`.
See [`docs/README.md`](docs/README.md).
