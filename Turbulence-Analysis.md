# Analysis of the six turbulence bundles (TR, TRG, DTG, TRI, FSTAR, DFSTAR)

All six are declared in `GEOSturbulence_GridComp/GEOS_TurbulenceGridComp.F90`. The three imports are at lines 562-592 and the three exports are at lines 1130-1160. They are filled in `GEOS_PhysicsGridComp.F90` `Initialize` (about lines 2200-2420). Each bundle is a list of fields keyed by a tracer name `NAME`, plus a suffix.

## The six bundles

| Bundle | Direction | Per-field key | What it holds | Source |
|---|---|---|---|---|
| **TR** | import | `NAME` | The diffused quantity (S, U, V, Q and tracers) | Physics import S, U, V; turbulence exports TKESHOC and QT2; friendlies from Physics, Moist and Chem |
| **TRG** | import | `NAME//'HAT'` | Effective surface (ground) value of the quantity | Surface exports/internals: SHAT, UHAT, VHAT, QHAT, THAT |
| **DTG** | import | `NAME//'DEL'` | Change in the surface value during the step | Surface exports DELSS, DELUS, DELVS, DELQS |
| **TRI** | export | `NAME//'IT'` | Tendency of the quantity (pressure-weighted if `WeightedTendency`) | Fields are the Physics export (`QVIT` for Q, otherwise `<NAME>IT`) |
| **FSTAR** | export | `NAME//'FLX'` | Surface flux of the quantity | Same field objects as Surface imports SH, TAUX, TAUY, EVAP |
| **DFSTAR** | export | `NAME//'DFL'` | d(flux)/d(surface value) | Same field objects as Surface imports DSH, DFU, DFV, DEVAP |

The name mapping in Physics Initialize for S, U, V, Q is:
- **TRG:** `SHAT`, `UHAT`, `VHAT`, `QHAT`.
- **DTG:** `DELSS`, `DELUS`, `DELVS`, `DELQS`.
- **FSTAR:** `SH`, `TAUX`, `TAUY`, `EVAP`.
- **DFSTAR:** `DSH`, `DFU`, `DFV`, `DEVAP`.
- Any other tracer name maps to itself. Surface has no such field, so the pointer ends up unassociated.

## Wiring: how the bundles are shared

- Bundle fields are shared field objects, not copies. Physics adds Surface's field into the Turbulence bundle with `ESMFL_StateGetField`. Both components then see the same memory.
- **TRG and DTG:** these come from Surface exports, so Surface writes them and Turbulence reads them.
- **FSTAR and DFSTAR:** these are Turbulence exports, but the fields are Surface's own import fields (`GIM(SURF)`). Turbulence writes them and Surface reads them (`SH`, `TAUX`, `EVAP`, `DSH` and so on at `GEOS_SurfaceGridComp.F90:6225-6229`). This is the reverse direction of the usual flow.
- **TRI:** these fields are Physics exports, so Turbulence writes them directly into Physics export memory.
- **Unwired tracers:** the turbulence default is a friendly tracer with zero surface flux. Tracers with no `HAT`, `FLX` or `DFL` field get unassociated pointers and are treated as having zero flux and no tendency.
- **Terminate imports:** Physics calls `MAPL_TerminateImport` for TR, TRG and DTG (`GEOS_PhysicsGridComp.F90:1942`). They are therefore not required from the parent and are filled internally.

## Run sequence in Physics

1. **Surface Run1** (`GEOS_PhysicsGridComp.F90:3211`) produces the effective surface values.
   - `SHAT = cp*TH + PHIS` (`SurfaceGridComp:4979`), so S's surface value is dry static energy.
   - `QHAT`, `THAT`, `UHAT` and `VHAT` are divided by the exchange coefficients CQ, CT and CM (lines 4974-4977).
2. **Turbulence Run1** (line 3242) computes a preliminary solve at the unchanged surface value. It reads TR and TRG, and writes TRI, FSTAR and DFSTAR.
3. **Surface Run2** (line 3356) uses FSTAR and DFSTAR to advance the land, ocean and ice surface. It exports DELSS, DELQS, DELUS and DELVS (`SurfaceGridComp:8724-8727`).
   - `DELSS = cp*DTS`
   - `DELQS = DQS`
   - `DELUS = DELVS = 0`
   - It also uses the flux and derivative: `EVAPO = EVAP + DEVAP*DQS`, `SHO = SH + DSH*DTS*cp`.
4. **Turbulence Run2** (line 3370) corrects the solution for the surface change. It reads TR and DTG, and updates TRI, FSTAR and DFSTAR.

This is an implicit coupling in which Turbulence and Surface exchange a linearised flux.

## How each bundle is used inside Turbulence

**Run1** (`GEOS_TurbulenceGridComp.F90:5385-5650`):
- For each TR field it reads the attributes `DiffuseLike` (U, S or Q, which picks the exchange coefficients and diffusivities), `FriendlyToTURBULENCE` and `WeightedTendency`.
- It gets the pointers S (TR), SOI (TRI), SRG (TRG), SF (FSTAR) and SDF (DFSTAR). Only S must exist.
- If TRG is missing, it allocates a zero-size SG, so the flux is 0.
- It does the tridiagonal solve to get the new value SX, using SG as the lower boundary condition.
- FSTAR: `SF = CX*(SG - SX(LM))`. Sea spray (SH_SPRAY, LH_SPRAY) is added for S and Q. SCM options override the flux.
- TRI: `SOI = (SX - S)/DT`, multiplied by `DP` if weighted.
- DFSTAR: `SDF = CX*(1 - DX(LM))`. `DX` is the diffusion-matrix elimination factor, so this is the sensitivity of the flux to the surface value.
- If the field is FRIENDLY, `S = SX` is written back in place.

**Run2** (lines 6162-6420):
- It does not use TRG. It uses DTG (`DSG`) instead.
- `SX = S + DKX*DSG` at every level. `DKX` is the per-level sensitivity (`DKS`, `DKQ` or `DKV`).
- The tendency is incremented: `SOI += DKX*DSG/DT`, times `DP` if weighted.
- The flux is corrected: `SF = SF + DSG*SDF`. This is the linearised update of FSTAR and why DFSTAR exists.
- `DPDTTRB(LM) = g*SF` for Q.
- DTG is also used for the dissipation terms and the SHVC parameterisation.

## Relationships

- **TR is the index.** Every other bundle is looked up as `NAME + suffix`. The TR field list is built first, and its names are used to build the other five.
- **TRG and DTG are the surface state** (value and increment). **FSTAR and DFSTAR are the flux and its slope.** **TRI is the result.**
- **The surface state goes into Turbulence, and the flux and its slope go back to Surface.** TRG and DTG carry Surface's state to Turbulence, while FSTAR and DFSTAR carry Turbulence's flux and its derivative back to Surface.
- **Two-pass coupling.** Pass 1 uses TRG, FSTAR and DFSTAR. Pass 2 uses DTG and DFSTAR to correct FSTAR and TRI.
- **Surface-side exports.** In Surface, `SHAT` is an export, `THAT`, `QHAT`, `UHAT` and `VHAT` are internal state, and `DELxS` are exports. Physics treats them uniformly.

## Observations

- The header comment in the turbulence file (lines 104-112) says TRG and DTG are "Used only by Run2". The code does not match.
  - TRG is used only by Run1, at line 5430.
  - DTG is used only by Run2, at line 6198.
- The `DiffuseLike` default is `dflt_q`, which is Q, not S. The header comment says the default is `'S'`.
- The header says "four attributes" but lists three. The attributes are `FriendlyTo[Comp]`, `WeightedTendency` and `DiffuseLike`.
- For the U and V momentum fields, DTG is always 0 (`DELUS = DELVS = 0`). Run2 therefore does not change the U and V solution for a surface-value change, but the flux is still updated through DFSTAR.

## How `ESMFL_StateGetField` builds the bundles

Defined in `Shared/@MAPL/base/ESMFL_Mod.F90:216-310`. It copies named fields from an ESMF State into an ESMF FieldBundle. Fields not in the State become empty placeholders, and fields that need a different name become renamed references to the same data.

Signature: `ESMFL_StateGetField(State, FieldName(:), Bundle, [FieldAlias(:)], [RC])`
- `State` is the source.
- `FieldName(:)` lists the names to look up in `State`.
- `Bundle` is the destination (INOUT).
- `FieldAlias(:)` optionally gives the name each field takes inside the bundle.

### Per-field steps (lines 245-307)
1. `NameInState = FieldName(I)`. `NameInBundle = FieldAlias(I)` if given, otherwise the same name.
2. Assert that `NameInBundle` is not already in the bundle. Otherwise it fails with "found in bundle".
3. `ESMF_StateGet(itemType=...)`. If the item is not an `ESMF_STATEITEM_FIELD` (this includes a missing name), set `NotInState`. Otherwise fetch the Field.
4. If the field is in the State, call `MAPL_AllocateCoupling(stateField)` (`Base/Base_Base_implementation.F90:39`).
   - If the field is not `COMPLETE` (it has a grid and attributes but no memory), it reads the `DIMS`, `VLOCATION`, `HALOWIDTH`, `PRECISION`, `UNGRIDDED_DIMS` and `DEFAULT_VALUE` attributes. Then `MAPL_FieldAllocCommit` allocates the array and fills it with the default value or 0.
   - This is how a bundle can point at memory for a field the owning component has not yet allocated, for example Surface's import fields behind FSTAR and DFSTAR.
5. `NeedNewField = NotInState .or. (NameInState /= NameInBundle)`.
   - **Not in State:** `ESMF_FieldEmptyCreate(name=NameInBundle)`. This field has a name only, with no grid, array or attributes. Its status is `EMPTY`.
   - **In State, renamed:** `MAPL_FieldCreate(stateField, name=...)` calls `MAPL_FieldCreateRename` (`Base_Base_implementation.F90:1206`). It uses `ESMF_FieldCreate(..., datacopyflag=ESMF_DATACOPY_REFERENCE)` and then `MAPL_FieldCopyAttributes`. The new field has the same grid and the same `ESMF_Array` (shared memory, not a copy) and keeps the attributes.
   - **In State, same name:** the State's own Field object is added directly.
6. `MAPL_FieldBundleAdd(BUNDLE, bundleField)`.

### Mapping for each bundle (`GEOS_PhysicsGridComp.F90:2293-2413`)

| Bundle | Source State | Name in State | Alias in bundle | Result |
|---|---|---|---|---|
| TRI | Physics `EXPORT` | `QVIT` for Q, otherwise `<N>IT` | `<N>IT` | Renamed reference for Q (`QVIT` becomes `QIT`). Otherwise the State's own field. |
| TRG | `GEX(SURF)` | `<N>HAT` | none | The Surface export field itself. |
| DTG | `GEX(SURF)` | `DELSS`, `DELUS`, `DELVS`, `DELQS` | `<N>DEL` | Renamed reference. |
| FSTAR | `GIM(SURF)` | `SH`, `TAUX`, `TAUY`, `EVAP` | `<N>FLX` | Renamed reference to Surface's import field. |
| DFSTAR | `GIM(SURF)` | `DSH`, `DFU`, `DFV`, `DEVAP` | `<N>DFL` | Renamed reference to Surface's import field. |

### Empty (incomplete) fields
- A tracer with no matching Surface field, such as `NAME//HAT` for an arbitrary friendly tracer, gets an `EMPTY` field in the bundle. It counts toward the bundle's field count and name list.
- Nothing ever completes these fields. `MAPL_AllocateCoupling` would fail on one, because it lacks the `DIMS` and other attributes.
- A bundle can therefore hold a mix of complete and empty fields. A tracer can be in TR and have empty companions in TRG, DTG, FSTAR or DFSTAR.
- The header comment says the routine fails when adding a dummy field to an empty bundle (no grid to borrow). I did not see that check enforced in the code. It would only fail later, if something used the field.
- All of this runs once, in Physics `Initialize`, so the wiring is fixed for the run.

## How Turbulence handles empty fields

`ESMFL_BundleGetPointerByName3` (`ESMFL_Mod.F90:741-763`) is the helper behind `ESMFL_BundleGetPointerToData`. It finds the field by name and calls `ESMF_FieldGet(status=...)`. If the status is `COMPLETE` it returns the data pointer. Otherwise it does `NULLIFY(ptr)` and returns success. So an empty placeholder becomes a null pointer, with no error. (I read only the rank-3 variant. The rank-2 one very likely does the same.)

Turbulence then checks `associated()` before use.

**Run1** (`GEOS_TurbulenceGridComp.F90`)
- S (TR): `_ASSERT(associated(S))` at 5440. The quantity must exist.
- SRG (TRG): if associated, `SG => SRG`. Otherwise `allocate(SG(0,0))` (5445-5450), meaning zero flux. It is deallocated at 5650.
- SF (FSTAR): computed only `if(associated(SF))` (5565).
- SOI (TRI): written only `if(associated(SOI))` (5600).
- SDF (DFSTAR): written only `if(associated(SDF))` (5646).

**Run2**
- DSG (DTG): the correction is guarded by `associated(DSG) .and. SCM_SL == 0` at 6232, 6296, 6318 and 6413.
- SOI increment: needs `associated(SOI) .and. associated(DSG)` (6296).
- SF update: needs `associated(SF) .and. associated(DSG)` (6413).

Notes:
- The empty-field check is split across layers. The helper checks the field status, and Turbulence sees only the resulting null pointer.
- "Zero flux" applies only to the Run1 surface boundary value `SG`. For `SF`, `SOI` and `SDF`, the outputs are simply not produced when the pointer is null. Nothing is set to zero.
- Run2 skips the correction entirely when `DSG` is missing.
- A null `SF` for a real tracer is treated as optional. A mis-spelled tracer or Surface field name would therefore give no flux and no error. I could not tell from the code whether this is intended.
- Correction to the Wiring section above: TRI's source is the Physics `EXPORT` state, not Surface. TRG, DTG, FSTAR and DFSTAR come from Surface.
