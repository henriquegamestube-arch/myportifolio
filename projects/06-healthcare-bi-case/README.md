# Healthcare BI Case

A governed KPI framework for a healthcare operation, designed privacy first: every indicator is defined at aggregate grain, computed on pseudonymized keys where patient level linkage is needed, and published without identifiers or clinical free text.

## Design principles

- **Privacy by design:** no patient identifiers in any published table; return rate calculations run on pseudonymized keys and leave the pipeline as aggregate rates only.
- **Governed definitions:** each KPI carries an owner area, a grain, a formula sketch and a privacy note, so two dashboards can never disagree on what a number means.
- **Access, quality and finance in one frame:** operational access metrics sit next to care quality and billing health, giving management a single governed view.

## KPI framework (excerpt)

| KPI | Area | Grain | Formula sketch | Privacy note |
| --- | --- | --- | --- | --- |
| Appointment lead time | Access | encounter | median(encounter_date - booking_date) | Aggregated by unit and period; no patient identifiers |
| No show rate | Access | encounter | missed appointments / scheduled appointments | Aggregated only |
| Return within 30 days | Quality | patient, pseudonymized | patients with a new encounter within 30 days / patients with an encounter | Computed on pseudonymized keys; published as aggregate rate |
| Documentation completeness | Quality | encounter | encounters with all required fields / total encounters | Field presence flags only; no clinical free text |
| Billing rejection rate | Finance | billing item | rejected items / submitted items | Aggregated only |

The complete KPI catalog, dimensional design and dashboard specifications are available on request.

## Stack

BI modeling · KPI governance · data privacy design
