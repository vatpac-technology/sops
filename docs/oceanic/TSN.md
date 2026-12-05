---
  title: Tasman (TSN)
---

--8<-- "includes/abbreviations.md"
## Positions

| Name                | ID      | Callsign            | Frequency            | Login ID       |
| ------------------- | ------- | ------------------- | -------------------- | -------------- |
| **Tasman**          | **TSN** | **Brisbane Radio**  | **124.650 (17.904)** | **BN-TSN_FSS** |
| <span class="indented">Coral :material-information-outline:{ title="Non-standard position"}    | COL | Brisbane Radio    | 133.150 (6.556)  | BN-COL_FSS   |
| <span class="indented">Flinders :material-information-outline:{ title="Non-standard position"} | FLD | Brisbane Radio    | 132.850 (13.318) | BN-FLD_FSS   |
| <span class="indented">*Howe :material-information-outline:{ title="Non-standard position"}^*  | HWE | *Brisbane Centre* | *124.950*        | *BN-HWE_CTR* |

^ Refer to [Howe](#howe-hwe)

!!! abstract "Non-Standard Positions"
    :material-information-outline: Non-standard positions may only be used in accordance with [VATPAC Air Traffic Services Policy](https://vatpac.org/publications/policies){target=new}.  
    Approval must be sought from the **bolded parent position** prior to opening a Non-Standard Position, unless [NOTAMs](https://vatpac.org/publications/notam){target=new} indicate otherwise (eg, for events).

### CPDLC
The Primary Communication Method for TSN is [CPDLC](../../client/cpdlc). Voice may be used in lieu when applicable.

## Airspace

<figure markdown>
![Tasman Airspace](img/tsn.png){width="500" }
  <figcaption>Tasman Airspace</figcaption>
</figure>

#### Extending
!!! warning "Important"
    TSN, COL, and FLD are **not permitted** to [extend](../../controller-skills/extending/#enroute) to any adjacent domestic enroute or international sectors.
	
	HWE **is permitted** to extend to any domestic enroute sector, and vice versa. HWE is not permitted to extend to any international sectors. Due to limitations in VHF/HF coupling, HWE **cannot** extend to adjacent HF units.

### Howe (HWE)
HWE is a non-standard subsector that sits within TSN. Unlike TSN, it operates as a **VHF surveillance** sector when it is open.

### Coral (COL)
The COL subsector includes the AGGG and ANAU FIRs above `F245`.

In the AGGG FIR [AGGG FIS](../../pacific/Solomon-Islands/honiara) provides FIS services below `F245`. Within the ANAU FIR, all airspace below `F245` is uncontrolled and no ATS is provided.

COL is **not permitted** to provide top-down FIS services within the either the AGGG or ANAU FIR. 

!!! phraseology
    **COL**: "RON002, leave controlled airspace descending. Passing `F245` control services terminate, frequency change approved."

## Surveillance Coverage
Limited surveillance coverage exists for aircraft in CTA greater than **250nm** from Lord Howe Island. [Procedural Standards](../../separation-standards/procedural/) must be implemented **prior** to losing surveillance coverage.

## Local Procedures
### Special Use Airspace
There are multiple volumes of [SUA](../../controller-skills/sua) within TSN airspace, mostly associated with military operations in and out of YAMB and YWLM.

AMA (or INL on their behalf) and WLM TCU (or MNN) will coordinate the activation these SUA **prior** to any activity.

## STAR Clearance Expectation
### Handoff
Aircraft being transferred to the following sectors shall be told to Expect STAR Clearance on handoff:

| Transferring Sector | Receiving Sector | ADES | Notes |
| ---- | -------- | --------- | --------- |
| TSN, HWE | MNN(OCN) | YSSY, YSWS, YSBK, YSCN, YSRI | |
| FLD, HWE | INL(SDY) | YBBN, YBCG, YBSU | |
| FLD | KEN(All) | YBCS, YBTL | |

## Coordination
### Domestic Enroute
As per [Standard coordination procedures](../../controller-skills/coordination/#pacific-units), Voiceless, no changes to route or CFL within **15 mins** to boundary.

### TSN Internal
As per [Standard coordination procedures](../../controller-skills/coordination/#pacific-units), Voiceless, no changes to route or CFL within **15 mins** to boundary.

!!! warning "Important"
    Aircraft separated by a surveillance separation standard must be re-established at an applicable procedural standard prior to handoff to a procedural enroute sector. 

Aircraft leaving HWE in it's surveillance configuration must have their identification terminated and be instructed to make a position report on first contact with the next (procedural) sector.

!!! phraseology
    **HWE**: "UAE845, identification terminated, report position to Brisbane Radio, 124.65"
	
### AGGG FIS
#### Leaving CTA
All other aircraft leaving TSN(COL) airspace will be **heads-up** coordinated to AGGG FIS. Upon receiving coordination, AGGG FIS should provide a traffic statement.

!!! phraseology
    <span class="hotline">**COL** -> **AGGG FIS**</span>: "ANG80, left `F360` descending. Estimate PAKMI time 25"  
    <span class="hotline">**AGGG FIS** -> **COL**</span>: "ANG80, no reported IFR traffic"  
	<span class="hotline">**COL** -> **AGGG FIS**</span>: "Copy, no traffic"  
	
#### Entering CTA
Heads-up coordination is required for **all aircraft** entering TSN(COL) CTA from AGGG Glass G airspace. Heads-up coordination must be completed prior to handoff however, best practice is to complete the coordination as soon as possible.

!!! phraseology
    <span class="hotline">**AGGG FIS** -> **COL**</span>: "QFA358 departed AGGH time 15, estimate RIPNA time 20"  
    <span class="hotline">**COL** -> **AGGG FIS**</span>: "QFA358."  

### NWWWA/NVVVA
The vertical limits of CTA within TSN and NWWWA/NVVVA mean it is not possible for an aircraft to transit directly from either TCU into TSN CTA and vice versa. As per [Standard coordination procedures](../../controller-skills/coordination/#octa-coordination) no coordination is required, provided there are no changes to route or level within **5 mins** to boundary.

### Pacific Oceanic + AYPM
As per [Standard coordination procedures](../../controller-skills/coordination/#pacific-units), Voiceless, no changes to route or CFL within **15 mins** to boundary.

!!! warning "Important"
    Aircraft separated by a surveillance separation standard must be re-established at an applicable procedural standard prior to handoff to a procedural enroute sector. Aircraft entering VATNZ airspace on the same track must be either vertically separated or laterally separated by a 10 minute longitudinal standard prior to handoff.

Aircraft leaving HWE in it's surveillance configuration must have their identification terminated and be instructed to make a position report on first contact with the next (procedural) sector.

!!! phraseology
    **HWE**: "QFA121, identification terminated, report position to Auckland Radio, 129.0"
