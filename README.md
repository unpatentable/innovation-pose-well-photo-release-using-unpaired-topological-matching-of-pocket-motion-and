# Pose-Well Photo Release Using Unpaired Topological Matching of Pocket Motion and Silhouettes

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Digital Media & Entertainment](https://unpatentable.org/innovation/?domain=digital-media-entertainment)
**Subdomain:** [Heritage Documentation](https://unpatentable.org/innovation/?domain=digital-media-entertainment&subdomain=heritage-documentation)

---

### Why We Invented This Technology
Billions of smartphone users appear in photos and videos on other people's phones that they never receive, and the person who usually takes the pictures, often a parent, is largely missing from their own family's record. The evidence is limited: a vendor survey of 2,000+ US adults found about a third rely on other people's cameras at gatherings and on getting copies afterward, and a small 2004 Microsoft Research study found about a quarter of pictures meant for absent people were never shared. We found no reliable current figure for how many are never received. Each case is a mild annoyance of asking, reminding, scrolling, selecting and sending, but the loss becomes permanent when a phone is replaced, a friendship fades or someone dies and the best picture of them sits unseen on an acquaintance's phone. Shared albums, nearby transfer and event QR codes help only when someone sets them up, everyone joins and the ecosystems match. Face-matching tools raise real privacy concerns, so the everyday, unplanned moment remains poorly served.

### The Innovation
## Abstract
People who pose for a photo stop moving, hold, and relax. Their pocketed phones feel this hold while the camera sees it. This disclosure turns both observations into the same topological object, a "pose well" extracted by persistent homology. It then releases the photo without working out which phone belongs to which person. Borrowing from quantum error-correction decoders, the camera only checks whether each cluster of matching wells balances: as many claims as silhouettes. Balanced clusters receive the photo; unbalanced ones are softened or withheld. No face recognition, account, app or contact exchange is needed. For posed shots with worn phones, the design aims to make receiving your picture automatic, even between strangers.

## Background & Prior Work
TagSense (MobiSys 2011) already showed that a phone's accelerometer reveals a posing pause around the shutter, and used this to tag people. Other work associates video with inertial data: Teixeira et al. (UbiComp 2010) solve for the likeliest phone-to-person pairing, Masullo et al. (2019) embed silhouettes and wearable signals together, and CorVS+ defers ambiguous pairs. US9923941B2 covers proximity-based media sharing. I-Pic (MobiSys 2016) addresses bystander privacy in image capture.

Sensing the pose and fusing motion with video are therefore not claimed as new. Those association systems try to establish *who is who*. This concept never does. It asks only whether a cluster of motion-topology claims balances against a cluster of silhouettes across a range of matching tolerances, and uses that balance to control both delivery and consent masking.

## Competitive Landscape & Strategic Edge
AirDrop and Quick Share need a sender to choose a recipient. Shared albums need membership. Google Photos and event-photography services can group people by face, which requires biometric processing. Messaging apps need contact details. All begin with the photographer deciding to send, so all inherit the chasing problem. The blind spot is treating delivery as an identification task. A group photo is the same file for everyone in it, so confusing two group members causes no delivery error. Only confusing a member with an outsider matters. Dropping the unnecessary question reduces the computation, the private data collected and the number of user steps together.

## Core Concept
**User experience.** The operating system asks one question once: "Receive photos you pose for?" Afterwards, someone poses, a stranger presses the shutter, and the picture appears in the poser's gallery. Holding a pose is the per-photo trigger; the setting is the consent.

**1. Two views of one pose.** An opted-in phone keeps a rolling 30 s accelerometer buffer in its sensor hub (50 Hz, three axes, 16 bits, about 9 kB). The camera buffers low-resolution viewfinder frames at 30 fps from up to 8 s before the shutter to 3 s after. Person segmentation yields anonymous silhouettes for everyone whose head exceeds about 24 pixels. After subtracting background (camera) motion, hip-region optical flow is differentiated once and divided by silhouette height. Both signals pass through the same zero-phase 0.5–6 Hz filter, then become the logarithm of RMS motion over a 0.3 s window.

**2. Pose well by persistent homology.** Zero-dimensional sublevel-set persistence is computed on each log-motion curve. As a threshold rises, each local minimum births a component, and components merge under the elder rule. Components shallower than ln 2 (a twofold amplitude change) are discarded as noise. The deepest surviving component containing the shutter instant is the pose well. Its death level is the lower of its two flanking maxima. Its descriptor is the pair *(t_on, t_off)*, the times at which the curve crosses half the well's log depth, relative to the shutter. Which minima exist and how they merge is unchanged by any strictly increasing amplitude rescaling, so pixels and m/s² need no mutual calibration. Half-depth crossings lie on steep edges, so their times shift little.

**3. Shutter beacon and claim.** For 20 s after the shutter, the camera broadcasts a Bluetooth LE beacon containing a one-time public key and the *shutter age* ("taken 3.42 s ago"), refreshed for each transmission. This removes any need for synchronized clocks, and the phone's buffer tolerates late reception. A phone whose own motion contains no pose well at that instant stays silent. Otherwise it returns an encrypted claim containing:
- its pose well and up to five neighbouring wells;
- a one-time reply key;
- a dependant allowance *d* (default 0), for example a parent speaking for two phoneless children;
- a flag, *receive* or *object*. People who want to be masked choose *object* in the same setting.

**4. Unpaired matching.** For silhouette *s* and claim *c*:

D(s,c) = max(|Δt_on|, |Δt_off|)

If filming stops at time T before the silhouette relaxes, the second term becomes max(0, T − t_off,c). At least two edges must be observed in total, taken from the pose well or neighbouring wells; otherwise the claim is held. Silhouettes and claims form a two-sided graph, linked wherever D ≤ ε. Increasing ε gives a filtration whose connected components are clusters. Each cluster has a charge:

q = (silhouettes) − (claims)

With *A* the sum of allowances in the cluster, it is **closed** only if all of the following hold at both ε₁ = 0.20 s and the guard scale ε₂ = 0.40 s:
- 0 ≤ q ≤ A;
- a matching exists that uses every claim (Hopcroft–Karp test);
- no objection is present.

The guard scale matters. An outsider might fit one silhouette slightly better than its true owner does. At ε₂ the owner joins the cluster, the claims exceed the silhouettes, and automatic release stops.

**5. Release rule.**
- *Closed cluster:* every receiving claimant gets the photo, with that cluster shown clearly.
- *q < 0 (excess claims):* a possible outsider is present. Neighbouring wells are compared to split the cluster; if that fails, its claims are held.
- *q > A (someone unaccounted for):* any silhouette not matched in every maximum matching is softened in delivered copies.
- *Objection:* if it is isolated one-to-one with a silhouette, that person is softened. Otherwise the whole cluster is held.
- *People without a pose well,* such as passers-by, are softened.
- *Claims linked to no silhouette* are discarded.

The photographer's original is untouched. Held cases show the photographer one optional prompt: "Send clear, send softened, or don't send."

**6. Worked example (illustrative numbers).** Silhouettes: S1(−2.9, +1.1), S2(−2.6, +1.3), S3(−1.7, +0.9). Claims: a(−2.8, +1.2), b(−2.6, +1.2), c(−1.8, +1.0), and off-frame x(−6.0, +2.4). At 0.20 s, {S1, S2, a, b} and {S3, c} each have q = 0, and both remain neutral at 0.40 s. Claim x is 3.1 s from its nearest silhouette and is discarded. All three subjects receive the photo. Whether *a* is S1 or S2 is never decided, because it does not matter.

**7. Delivery.** The camera encrypts the image with a random 256-bit key and seals that key to each released claimant's one-time key (HPKE, RFC 9180). The image travels over a direct Wi-Fi link or as an encrypted blob from any web store, deleted after 30 days. Claims are erased after the decision. Further shots within the same pose well reuse the same claims.

**Quantum-hardware insight.** Superconducting and other error-corrected processors measure syndromes that reveal whether errors exist without reading the protected data. Union-find decoders grow clusters until they are neutral, and degenerate errors need not be distinguished because they have the same effect. Here, balance is the syndrome, group members are the degenerate alternatives, and unresolved clusters are treated as flagged erasures. The departure is that neutrality must *persist* across scales rather than stop growth when first reached. No quantum hardware is used.

## Physics & Logical Feasibility
Quiet standing typically produces far smaller body accelerations than shuffling into place, so a twofold depth threshold is plausible for worn phones. LE advertising adds up to 10 ms of random delay per event, small against ε₁, provided the radio stamps the age at transmission. A 3 MB image takes about 0.24 s at 100 Mbit/s.

Suppose a bystander begins standing still once every 10 s. The chance of matching one edge within ±0.20 s is about 0.04, and both edges about 0.0016 if independent. With 20 such bystanders, that is roughly 3% per silhouette; a match causes misdelivery mainly when it fills a phoneless person's place. These are estimates, not measurements. The critical assumption is that hip motion in video and pocket motion rise and fall together closely enough to agree within 0.20 s. The persistence stability theorem protects well depth, not edge timing, so timing needs direct testing.

## Implementation Readiness & Key Constraints
All required components exist: sensor hubs, person segmentation, viewfinder buffers, LE advertising and standard cryptography. Planned roadmap, as estimates:
- **Months 0–6:** collect consented, synchronized video and pocket-motion recordings; measure edge-timing error; tune ε₁, ε₂ and depth.
- **Months 6–12:** build an Android reference implementation and publish an open beacon and claim specification.
- **Months 12–24:** complete security review, cross-vendor tests and operating-system integration.

An estimated $20–60 million would cover this, well below the $1 billion ceiling. The main dependency is not technical: background sensor access and camera hooks must be provided by platform owners, principally Apple and Google. A standalone app can validate the method but cannot deliver the no-app experience. **Go/no-go test:** 95% of true silhouette–phone pairs agree within 0.20 s for standing poses.

## Utility & Purpose
The problem is that a picture belongs by default to whoever pressed the button. Under the stated assumption of 20 seconds per day for one billion people, that costs about 5.6 million hours daily, plus photos never seen by their subjects. Immediate beneficiaries include travellers photographed by strangers, families in which one parent is always behind the camera, wedding guests, school and community groups, and older people unfamiliar with sharing tools. Photographers benefit too: they are no longer asked to send anything. For heritage documentation, participants in ceremonies and oral-history sessions receive their own record immediately, instead of depending on a visitor's promise.

## Potential Applications & Impact
Uses beyond casual photos include community archives that return copies to the people recorded, museum and landmark photo points, sports teams, and video, where longer clips provide several wells and therefore stronger matching. Festival and press photographers could supply subjects without collecting names.

The enabling contribution is broader: *membership without identity*. Any system that must confirm "these devices belong to this visible group" could use persistent cluster neutrality in place of identifying individuals. Examples include shared-screen access, group ticket checks and collaborative augmented reality. If adopted widely, the expectation could shift from "the photographer owns the only copy" to "everyone who posed has one," leaving family and cultural records in more hands and less vulnerable to one lost phone.

## Market/Adoption Feasibility (If Applicable)
There is no added hardware cost, and matching a few dozen short descriptors is computationally trivial beside ordinary photo processing. Sensor buffering should use little power on existing low-power hubs, though this needs measurement per device. Adoption requires both camera and subject phones to support the protocol, so early value will be uneven. Distribution through operating-system updates can address this faster than app downloads. A royalty-free specification reduces the fear of one vendor controlling it. Android could move first, with camera makers and Apple joining later; cross-brand operation is complete only when both major platforms participate. Vendors gain a visible, privacy-friendly feature without running a new account service.

## Risk & Counterarguments
The method fails safely but not invisibly. Phones left in bags or on tables produce no claim; a smartwatch can claim instead. Seated, candid, tightly overlapping or very quick shots may lack usable edges, so friction there is reduced, not eliminated. A phoneless person plus a coincidentally synchronized bystander can cause misdelivery; dependant allowances widen this risk. An attacker could film the group and forge a well, but could then usually photograph it directly. False claims could block automatic delivery. Stillness alone is not legal consent, so the opt-in setting, clear notices, children's protections and local privacy law remain essential. Photographers must be able to disable sharing, especially for sensitive scenes.

## Open Questions & Future Research Directions
Key questions are how edge timing varies with clothing, carrying position, age and mobility impairment, and whether wheelchair users or people with tremor need different thresholds. Researchers should measure real bystander coincidence rates at crowded landmarks. Bluetooth Channel Sounding could add a distance check, comparing each claim's range with silhouette depth. Private set-matching techniques might hide wells even from the camera. Seated groups could use laughter, leaning or glass-raising as additional wells. Further work could learn ε₁ and ε₂ from measured error, and formally bound misdelivery as a function of group size, phoneless subjects and nearby phones.

## Novelty Threshold Justification
**Medium Novelty**, a cross-domain synthesis. The closest prior art is [TagSense](https://sinrg.csl.illinois.edu/papers/TagSense_TMC13.pdf), which discloses the posing pause, and [Teixeira et al.](http://thiagot.com/papers/teixeira_ubicomp10.pdf), which pairs phones with camera detections. New relative to both is the combination of: (1) half-depth persistence wells as a calibration-free descriptor shared by camera and phone; (2) release based on cluster charge remaining balanced across two scales, with pairing deliberately left unresolved; and (3) the sign of that charge selecting delivery, softening or withholding. One limited search found no use of persistent homology or union-find neutrality for this association. That suggests a gap but does not prove one, and full patent claims were not reviewed.

## References & Prior Art Checks
From recall:
- Delfosse and Nickerson, union-find decoding, *Quantum* (2021)
- Cohen-Steiner, Edelsbrunner and Harer, stability of persistence diagrams (2007)
- Aditya et al., I-Pic, MobiSys (2016)
- RFC 9180, HPKE

**Prior art searched** (three searches; extracts reviewed, not full documents):

1. *"TagSense accelerometer posing signature people stand still picture taken phones automatic image tagging without face recognition"*
   - [TagSense journal paper](https://sinrg.csl.illinois.edu/papers/TagSense_TMC13.pdf)
   - [TagSense poster](https://www.cse.sc.edu/~srihari/pubs/TagSense_MobiSys11_Poster.pdf)
2. *"patent automatically share photo with people in the image by matching phone accelerometer motion data to subject movement in camera video, nearby devices, no facial recognition, consent"*
   - [EP3077992B1](https://patents.google.com/patent/EP3077992B1/en), motion–image fusion for locating objects
   - [US9923941B2](https://patents.google.com/patent/US9923941B2/en)
3. *"persistent homology OR union-find decoder cluster neutrality applied to matching inertial sensor signals with people in video anonymous association"*
   - [CorVS+](https://arxiv.org/pdf/2510.26369)
   - [Teixeira et al.](http://thiagot.com/papers/teixeira_ubicomp10.pdf)
   - [Masullo et al.](https://openaccess.thecvf.com/content_ICCVW_2019/papers/CVPM/Masullo_Who_Goes_There_Exploiting_Silhouettes_and_Wearable_Signals_for_Subject_ICCVW_2019_paper.pdf)
   - [60 GHz persistent-homology presence detection](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC9960310/)

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/pose-well-photo-release-using-unpaired-topological-matching-of-pocket-motion-and-silhouettes)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-pose-well-photo-release-using-unpaired-topological-matching-of-pocket-motion-and-silhouettes)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-pose-well-photo-release-using-unpaired-topological-matching-of-pocket-motion-and-silhouettes)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Pose-Well-Photo-Release-Using-Unpaired-Topological-Matching-of-Pocket-Motion-and-Silhouettes.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Pose-Well-Photo-Release-Using-Unpaired-Topological-Matching-of-Pocket-.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Pose-Well-Photo-Release-Using-Unpaired-Topological-Matching-of-Pocke.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/TvQZ2dMgwOAEVivA4LBgBaPhz6k5xIM8McPTvE94N74)
- [View Implementation Guide on Arweave](https://arweave.net/rlrUScMX-mkpGJ9E9_6tkubz8Rbd4qmK4cxrwyXB-ak)

**Suggested Citation:**
> Unpatentable.org (2026). *Pose-Well Photo Release Using Unpaired Topological Matching of Pocket Motion and Silhouettes.* Defensive Publication Series.
> https://unpatentable.org/innovation/pose-well-photo-release-using-unpaired-topological-matching-of-pocket-motion-and-silhouettes

---

```json
{
  "domain": "Digital Media & Entertainment",
  "subdomain": "Heritage Documentation",
  "published": "2026-12-25",
  "arweave_main_tx": "TvQZ2dMgwOAEVivA4LBgBaPhz6k5xIM8McPTvE94N74",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "rlrUScMX-mkpGJ9E9_6tkubz8Rbd4qmK4cxrwyXB-ak",
  "value_unlocked": "$5B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
