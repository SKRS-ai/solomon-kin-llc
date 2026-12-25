# Solomon Kin LLC — Corporate Parent Website

Official corporate website of **Solomon Kin LLC**, to be served at
[solomonkinllc.com](https://solomonkinllc.com) once cutover is approved.

Solomon Kin LLC is an **Industrial Management & Technology Group** headquartered
in Philadelphia, PA — the parent company above five operating divisions:

1. **Heavy Machinery & Equipment** (a Solomon Kin LLC division)
2. **REALAiiD** — identity technology: RoboSign, Bio-Sign, GeoLayer VC, REALAi Machines
3. **HarborLink Partners** — port solutions (awarded PhilaPort #26-152-P)
4. **Solomon Kin Construction LLC** — construction company (solomonkinconstruction.com)
5. **Government Contracting** — (solomonkinrecords.com)

This site's design (charcoal / platinum / bronze, division-led) is deliberately
distinct from solomonkinrecords.com, which remains the group's dedicated
government-contracting site and is **not** changed by this project.

## Structure

- `index.html` — home: group overview, divisions grid, group standing,
  leadership, contact block with FormSubmit form (to infobus@solomonkinllc.com)
- `heavy-machinery.html` — Division 01
- `realaiid.html` — Division 02
- `harborlink.html` — Division 03
- `construction.html` — Division 04 (links out to solomonkinconstruction.com)
- `government-contracting.html` — Division 05 + Japan Operations
  (links out to solomonkinrecords.com)
- `styles.css` — shared stylesheet (no build step)
- `CNAME` — custom domain for GitHub Pages: `solomonkinllc.com`
- `assets/solomon-kin-seal.png` — U.S. lion seal (optimized 480px)
- `assets/solomon-kin-japan-seal.png` — Japan Operations seal (optimized 480px)

Every page carries the network footer linking the full domain family:
solomonkinllc.com · solomonkinrecords.com · solomonkinconstruction.com ·
realaimachines.com · realaiterravc.com · gcjcoffee.com (Global Citizen Joe —
affiliated company).

## Assets (binary files)

The HTML references the two seal PNGs by filename:
`assets/solomon-kin-seal.png` and `assets/solomon-kin-japan-seal.png`
(optimized 480px copies, ~360–400 KB each, staged locally in
`~/workspace/solomon-kin-llc-site/assets/`).

⚠️ **Still owed:** the PNGs are **not yet in this repo**. The connector's
`push-files` path accepts UTF-8 text only and rejected the PNGs
("snapshot file `assets/solomon-kin-seal.png` is not UTF-8"), and no git
credentials are stored on the build machine for a direct binary push.
Upload both PNGs via the GitHub web UI (Add file → Upload files) into
`assets/`, keeping the exact filenames above. Source originals:
`~/workspace/email/gmail/solomon-kin-logo/solomon-kin-seal.png` and
`~/workspace/goals/solomon-kin-japan-branch-expansion/files/solomon-kin-japan-seal.png`.

## Preview

- Project preview URL (once GitHub Pages is enabled on main / root):
  https://skrs-ai.github.io/solomon-kin-llc/
- The `CNAME` file is deliberately **held back** from the repo until DNS
  cutover, so the preview URL works cleanly on the github.io subdomain.

## GitHub Pages settings needed

- Repository: `SKRS-ai/solomon-kin-llc` (public)
- Settings → Pages → Source: **Deploy from a branch**
- Branch: **main**, folder: **/ (root)**
- Custom domain: **solomonkinllc.com** (from the `CNAME` file)
- Enforce HTTPS: enable after the certificate provisions (post-cutover)

## ⏳ PENDING CUTOVER CHECKLIST — DO NOT EXECUTE until Neo reviews this build

solomonkinllc.com currently **forwards** to solomonkinrecords.com at IONOS.
Cutover replaces the forward with this site. Nothing below has been done.

1. [ ] Neo reviews and approves this site build.
2. [x] Repo `SKRS-ai/solomon-kin-llc` created (public) — Dec 25, 2026.
3. [x] Text files pushed — Dec 25, 2026 (remote commit `5d7dddf`:
       README, styles.css, all six HTML pages). `CNAME` held back on
       purpose until cutover. ⚠️ The two `assets/*.png` seals are NOT
       pushed yet — see the Assets section above.
4. [ ] GitHub Pages enabled (main / root) — **not yet enabled**: the
       GitHub CLI/connector exposes no Pages action, so this needs the
       repo's Settings → Pages page (web UI). Preview URL once enabled:
       https://skrs-ai.github.io/solomon-kin-llc/ — custom domain step
       comes at cutover with the `CNAME` file.
5. [ ] At IONOS (domain solomonkinllc.com): **remove the forwarding** to
       solomonkinrecords.com.
6. [ ] At IONOS DNS for solomonkinllc.com:
   - Apex (`@`) A records → GitHub Pages:
     `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
     (remove any conflicting apex A/AAAA records)
   - `www` CNAME → `skrs-ai.github.io`
   - Leave MX / SPF / DKIM / DMARC records untouched (mail must not break).
7. [ ] Verify https://solomonkinllc.com and https://www.solomonkinllc.com serve
       this site; enable **Enforce HTTPS** in Pages settings once the
       certificate is issued.
8. [ ] Submit the contact form once and click the FormSubmit activation email
       in the infobus@ inbox (first-submission activation, same as the
       Construction site), then confirm a test inquiry arrives.
9. [ ] Confirm solomonkinrecords.com is unchanged and still serving.

## Truthfulness standard (site copy)

- Only "minority-owned small business" is claimed — no MBE/SBC certification,
  no 8(a) certification (not certified).
- SAM.gov wording: "registration active; All Awards update in process."
- No invented clients, revenue, or figures. The PhilaPort #26-152-P award and
  the UEI (H8YDYLEK6283) are the group's verified public facts.

## Contact

1880 John F. Kennedy Blvd, Suite 104 PMB 1126, Philadelphia, PA 19103 ·
Office (267) 326-0268 · infobus@solomonkinllc.com
