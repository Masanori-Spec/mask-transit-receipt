# MaskTransitReceipt

[配布ZIPをダウンロード](./MaskTransitReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**Audit and preserve selected effective binary band masks when delivering a GeoTIFF.** MIT · Python 3.10+ with GDAL 3.9+ bindings · offline · no input modification.

日本語（配布ZIP内: `README.ja.md`）

## Problem

A GeoTIFF can retain the same sample values while the pixels GDAL treats as valid change. An external raster.tif.msk may be lost in file delivery; nodata may reappear as the effective mask, or formerly invalid pixels become valid. A shared internal mask cannot independently represent different desired patterns for different bands. The installed GDAL 3.10.3 GTiff driver also prioritizes an internal mask over an external .msk even when its file list includes that sidecar.

MaskTransitReceipt compares before and candidate rasters with identical pixel samples, dimensions, grid, band types and color interpretations. Selected bands receive the old effective masks; unselected bands keep the candidate effective masks. It tries explicitly permitted delivery representations and reopens the result to verify it. The protected object is the **GDAL effective binary mask from GetMaskBand**, not mask provenance or every consumer's rendering/transparency behavior. It does not resample, edit nodata definitions, or alter alpha samples.

## Run

Use Python with the GDAL bindings (on the tested machine, /usr/bin/python3).

    python3 masktransit.py inspect examples/lost-different-sidecar/before/raster.tif --mask examples/lost-different-sidecar/before/raster.tif.msk
    python3 masktransit.py plan examples/lost-different-sidecar/before/raster.tif examples/lost-different-sidecar/candidate/raster.tif examples/lost-different-sidecar/policy.json --before-mask examples/lost-different-sidecar/before/raster.tif.msk --output-dir delivered > receipt.json

Supply every external .msk explicitly with --mask, --before-mask or --candidate-mask. Its basename must be its TIFF basename plus ".msk". The tool copies only named inputs into an isolated temporary directory with conventional basenames and opens GTiff only. Omitted mask means "TIFF alone", even if a sidecar is adjacent to the original. Use inspect both ways to compare. PAM is disabled for the process; .aux.xml, .ovr, world files and other sidecars are not included. Results do not characterize an original application relying on omitted companions.

    {"bands":[1,3],"mode":"auto"}

The unique 1-based band positions explicitly identify masks to restore (at least one). Before and candidate must match exact samples for **all** bands and grid/type/color identity. Candidate metadata may differ from before (e.g. nodata), but is preserved as checked on output.

## Finite delivery modes

The target mask on each selected band is the before mask, and on each nonselected band the candidate mask.

1. Every mode first tries base-only: copy the candidate TIFF bytes exactly without external sidecar. If the actual effective masks match the target, delivery is sufficient. Different target band masks can be representable if the unchanged base's nodata-derived masks already match.
2. In auto or single, try internal-shared only if all target mask bytes are identical. On a new candidate copy, create or update the GTiff internal dataset mask, then reopen and check exact effective masks, sample bytes, grid and queried metadata. An internal shared mask cannot restore different patterns for different bands. The TIFF container bytes may change.
3. In auto or sidecar, try existing-sidecar unchanged if it meets the target, then new-sidecar with RFC15 mask flags if necessary. Use one shared mask if all desired patterns are equal, otherwise one mask band per raster band. The TIFF base is copied byte-for-byte. The pair and its base alone are reopened; sidecar loss is quantified. If internal masking overrides the new sidecar, this failure is checked rather than assumed away.

Auto prefers a single file when exact. Single refuses a required sidecar. Sidecar permits a sidecar but forbids changing the candidate base TIFF bytes. No synthesis of new nodata values, editing sample/alpha data, arbitrary TIFF rewrite or conversion to another format is attempted. Feasibility is exact over these documented alternatives, not a proof about every possible TIFF rewrite.

## Output

- Exit 0: inspected or ready. Optional new delivery directory is created.
- Exit 2: before/candidate sample or grid mismatch, or no permitted exact delivery. No output directory.
- Exit 1: unsupported/invalid TIFF, sidecar, policy, GDAL binding/operation or file issue. Diagnostic on stderr.

Plan without --output-dir first. It runs native GDAL on temporary copies and verifies candidate attempts. The optional output directory must be new. On ordinary write failure the utility attempts to remove only its own partial files/directory; interruption can leave a partial directory. Compare the manifest file count and SHA-256/length before use. Use a new shell-redirection path as well.

Delivery names are raster.tif and, if required, raster.tif.msk. Keep exact basenames together. manifest.json lists the representation and required file SHA-256/size. The JSON receipt contains source and candidate file hashes, grid and checked metadata digests, per-band sample and mask digests, flags, valid/invalid counts, candidate and base-only transitions, attempt/hold reasons, output file digests, and sidecar-loss transitions. No actual samples, coordinates or text metadata are printed.

Valid_to_invalid is the number changing from valid to invalid, and invalid_to_valid the reverse. For sidecar_loss, direction is from the correct delivered output to reading the base alone. Loss can cause both kinds of errors. Mask flags can change while effective binary mask bytes remain identical.

## Supported boundary

- Local classic TIFF/GeoTIFF via GTiff (suffix .tif/.tiff) and explicitly supplied matching classic TIFF .msk. GDAL bindings 3.9+, tested 3.10.3.
- 1–4 bands, Byte/UInt16/Int16, 1–2048 pixels per axis and max 1,048,576 pixels. Exact native-type sample bytes. Undefined/gray/red/green/blue/alpha color interpretations. Effective masks must contain only 0/255; fractional alpha weights are refused. Explicit external mask must have matching dimensions, byte bands, one band with all INTERNAL_MASK_FLAGS_i=2 or matching band count with all flags=0, no partial definitions, binary masks.
- Exact grid includes data types, color interpretations, geotransform and projection WKT string (equivalent CRS string differences may be held). Candidate metadata equality covers default/image-structure domains, band nodata, scale, offset, unit, description and checked band metadata. Nonfinite/out-of-range nodata and nonfinite scale/offset refused. Cached STATISTICS_* values, GCP, subdatasets, overviews, COG layout, color tables, categories/RAT, unrecognized metadata domains and unexpected companion files refused.
- Input base 32 MiB, mask 16 MiB, policy 16 KiB. Symlink inputs, BigTIFF, remote/virtual data, non-GTiff drivers, resampling and unmodeled sidecars outside scope. Actual fixture tests use uncompressed/Deflate classic TIFF.
- Base-only and sidecar modes preserve original candidate base bytes exactly. Internal-shared preserves decoded sample bytes, grid and checked GDAL metadata by reopening, not necessarily original TIFF container/encoding/unknown private tags. No universal TIFF editing, sanitization, or cross-consumer guarantee.

## Primary sources and difference

- GDAL RFC 15 Band Masks, mask flags and external .msk: https://gdal.org/en/stable/development/rfc/rfc15_nodatabitmask.html
- GDAL GTiff driver, internal masks and GDAL_TIFF_INTERNAL_MASK: https://gdal.org/en/stable/drivers/raster/gtiff.html
- GDALRasterBand API (GetMaskBand, GetMaskFlags, CreateMaskBand): https://gdal.org/en/stable/doxygen/classGDALRasterBand.html
- GDAL RFC 58, sidecar loss can expose nodata: https://gdal.org/en/stable/development/rfc/rfc58_removing_dataset_nodata_value.html
- gdal_translate can select mask bands: https://gdal.org/en/stable/programs/gdal_translate.html

GDAL already reads/writes and extracts masks. MaskTransitReceipt combines old/candidate identity, explicit per-band selection, testing base-only delivery, shared internal versus per-band sidecar feasibility, nonselected effective-mask preservation and actual reopened output plus sidecar-loss exposure. It differs from PackedMeasureReceipt (netCDF packed measures, scale and nodata) by protecting GeoTIFF effective mask delivery/topology. No patentability or market uniqueness claim.

## Verification

    /usr/bin/python3 -B tests/oracle.py
    /usr/bin/python3 -B tests/guards.py

Native fixture writer and application use installed bindings. Independent expected masks are calculated from synthetic declared sample values and mask sources rather than the application. Actual gdal_translate exports mask and sample ENVI bands; raw results are checked against independent expectations. Native gdalinfo also observes rasters. This is independent logic and CLI entry, not a different TIFF decoder from GDAL.

Recorded Python 3.13.5 / GDAL 3.10.3:
- 75 contracts, 208 bands, 155 selected band positions; 54 ready, 21 held (2 grid/sample mismatches, 19 no exact permitted delivery).
- 306 actual mask extractions / 851 band reads, 204 actual sample extractions / 25,515 sample bytes, 75 gdalinfo reads.
- 128 selected band drift observations, 819 valid-to-invalid and 561 invalid-to-valid desired corrections across comparisons. 43 differing target-mask collections. Ten cases where despite an incompatible external sidecar being present the internal mask won.
- 144 output bands / 5,040 mask pixels exact; 113 selected and 31 nonselected bands preserved under their contract. 36 byte-identical base outputs. 9 base-only, 18 internal-shared, 1 existing-sidecar, 26 new-sidecar. Across 27 sidecar deliveries, losing the sidecar would cause 437 invalid-to-valid and 119 valid-to-invalid pixels.
- 29 real plan CLI and 29 inspect CLI calls. 21 input, 10 sidecar, 17 policy refusals, 8 boundary checks, 54 real CLI calls. 20 examples generated through the real CLI.
- Primary Python 3.12.16 lacks GDAL bindings. Missing-binding diagnostic tested; not a second native runtime.

No production raster, different GDAL release/driver, map-renderer behavior, actual semantic correctness of user masks, performance or market demand was tested. See verification/.
