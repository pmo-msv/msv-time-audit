# Portfolio Company Classification Keywords

MSV PitchBook investor ID: `188109-37`
Active portfolio: ~68 companies (as of Mar 2026)

## Keyword Matching Rules

Match against event titles, attendee names/emails, email subjects, and Tana task names.
All matching is case-insensitive. Match the longest keyword first to avoid false positives.

## Company Keywords

| Company | Keywords |
|---------|----------|
| Eden Brew | `eden brew`, `edenbrew`, `jim fader`, `jim.fader` |
| v2food | `v2food`, `v2 food`, `hybrid foods`, `peter chen`, `peter.chen@mseq`, `nick hazell` |
| Samsara Eco | `samsara`, `samsara eco`, `eleanor winmour`, `paul riley` |
| Cauldron Ferm | `cauldron`, `david kestenbaum`, `eva borge` |
| Uluu | `uluu`, `julia reisser` |
| Terria | `terria` |
| Quasar Sat | `quasar`, `quasar sat` |
| EVERY | `[every]`, `every protein`, `every company`, `every <>`, `arturo elizondo` |
| Nourish | `nourish` |
| Coviu | `coviu` |
| Halter | `halter` |
| HydroFlow | `hydroflow` |
| Varden | `varden` |
| Skykraft | `skykraft` |
| Arkeus | `arkeus` |
| ElectraLith | `electralith` |
| Rasa | `rasa` |
| Refood | `refood` |
| Fork & Good | `fork & good`, `fork and good` |
| GroundForce | `groundforce` |

## Category Keywords

### Fundraising / LP
`sakura`, `daiwa`, `nrfc`, `fund and carry`, `opportunity fund`, `lp commitment`,
`fundrais`, `glico`, `ajinomoto`, `mcwin`

### Ecosystem
`wild hearts`, `kate glazebrook`, `blackbird`, `deep tech week`, `dtw`,
`innovation bay`, `phaedon`, `arena`, `anthropic salon`, `commercialisation`,
`pitchfest`, `sky vc`, `fallline`, `peakbridge`, `g2vp`, `chuck templeton`, `s2g`

### Dealflow
`pitch`, `ic meeting`, `investment committee`, `deal review`, `diligence`,
`memo review`, `cinelogic`, `federated biologics`

### Firm / Internal
`main sequence`, `team sync`, `monday meeting`, `exec `, `partner meeting`,
`offsite`, `standup`, `weekly 1:1`, `all-in`, `marketing meetup`,
`production report`, `portfolio review`, `msv update`

### Internal People (classify as Firm unless in portfolio context)
`jo-ann`, `mike nicholls`, `virginia crawter`, `gabrielle`, `emerald`,
`elaine stead`, `bill `, `larry`, `brock csira`

### Internal Domains
`@mseq.vc`, `@csiro.au`

### Tool Building (sub-category of Firm)
`claude`, `attio mcp`, `tana`, `skill build`, `automation`, `plugin`

## Adding New Companies

When a company is not in this list, use PitchBook to verify:
1. `pitchbook_search` with the company name
2. Check if it appears in `pitchbook_get_investor_investments` for MSV (ID: 188109-37)
3. If confirmed, add to this list with key people as keywords
4. If not an MSV portfolio company, classify by context (Dealflow if pitch/diligence, Ecosystem if external)
