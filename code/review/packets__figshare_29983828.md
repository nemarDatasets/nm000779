# Review packet: figshare_29983828

- cid: figshare:29983828 | family: snirf | census format: nirs; nirx; snirf | device: NIRx | licence: CC-BY-4.0 | census hours 0.61 | census participants 22
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_29983828/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids (commit fc1fc6c232)
- dataset config: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/fc1fc6c232/scripts/fnirs_bids/configs/figshare_29983828.json

## Gate report
```json
{
 "id": "figshare_29983828",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 349,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 239,
   "warning:JSON_KEY_RECOMMENDED": 109,
   "warning:EVENTS_TSV_MISSING": 1
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 12,
  "ok": 12,
  "data_exact": 12,
  "n_times_ok": 12,
  "time_equal": 12,
  "mne_ok": 12
 },
 "events": {
  "expected": 164,
  "tsv": 164,
  "src_stim_rows": 164,
  "duplicate_rows": 0,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [],
 "privacy": {
  "n_files": 77,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 77,
 "bytes": 14268030,
 "subjects": 12,
 "hours": 0.61,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 12, 'nirs': 12, 'nirx': 12, 'duplicates_by_fingerprint': 0, 'added_from_listing': 0, 'listing_copies': 0}; selected 12; ok 12; fail 0; subjects 12 (census measured unknown); hours 0.61; subject rules {'map': 12}
- errors: 0
- first and last recordings (of 12):
  - {"bids": "sub-01/nirs/sub-01_task-motorimagery_nirs.snirf", "n_times_src": 1910, "n_times_out": 1910, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 187.761, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-03/nirs/sub-03_task-motorimagery_nirs.snirf", "n_times_src": 1854, "n_times_out": 1854, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 182.256, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-07/nirs/sub-07_task-motorimagery_nirs.snirf", "n_times_src": 1845, "n_times_out": 1845, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 181.371, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-19/nirs/sub-19_task-motorimagery_nirs.snirf", "n_times_src": 1866, "n_times_out": 1866, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 15, "events_tsv": 15, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 183.435, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
  - {"bids": "sub-21/nirs/sub-21_task-motorimagery_nirs.snirf", "n_times_src": 1832, "n_times_out": 1832, "n_ch_src": 40, "data_exact": true, "time_equal": true, "events_src": 0, "events_tsv": 0, "events_from": "snirf_stim", "fs": 10.1725, "duration_s": 180.093, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 0, "kept_tags": 5, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 40}}
- aggregates over recordings: {'data_exact': 12, 'time_equal': 12, 'mne_ok': 12, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 12, 'events_from_snirf_stim': 12}

## Tree (top level + first subject; tree total 77 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-03
- sub-07
- sub-09
- sub-10
- sub-11
- sub-15
- sub-16
- sub-17
- sub-18
- sub-19
- sub-21
- task-motorimagery_events.json
- sub-01/nirs/sub-01_coordsystem.json
- sub-01/nirs/sub-01_task-motorimagery_events.tsv
- sub-01/nirs/sub-01_task-motorimagery_nirs.snirf
- sub-01/nirs/sub-01_task-motorimagery_channels.tsv
- sub-01/nirs/sub-01_task-motorimagery_nirs.json
- sub-01/nirs/sub-01_optodes.tsv

## dataset_description.json
```
{
  "Name": "Left Knee fNIRS MI Dataset",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Gilani, Hammad",
    "Khan, Haroon",
    "Minhas, Hamza Shabbir",
    "Naseer, Noman",
    "Mirtaheri, Peyman"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.29983828.v1",
    "https://figshare.com/articles/dataset/Left_Knee_fNIRS_MI_Dataset/29983828",
    "https://doi.org/10.3389/frobt.2025.1695169"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "fc1fc6c232",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.29983828.v1",
      "URL": "https://figshare.com/articles/dataset/Left_Knee_fNIRS_MI_Dataset/29983828"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.3389/frobt.2025.1695169)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-03
sub-07
sub-09
sub-10
sub-11
sub-15
sub-16
sub-17
sub-18
sub-19
sub-21

```
## participants.json
```
{
  "participant_id": {
    "Description": "BIDS subject label (source code kept when it is a plain code; otherwise replaced by p### to avoid identifying names)"
  }
}

```
## README
```
# Left Knee fNIRS MI Dataset

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

This dataset contains functional near-infrared spectroscopy (fNIRS) signals recorded during motor imagery (MI) tasks of lower limb movements. Data were collected from 22 healthy participants using the NIRSport2 system (NIRx Medical Technologies, Germany) at a sampling frequency of 10.1725 Hz. Each [...]

## Source

- Repository: figshare (figshare:29983828)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.29983828.v1
- URL: https://figshare.com/articles/dataset/Left_Knee_fNIRS_MI_Dataset/29983828
- Creators (repository metadata): Gilani, Hammad; Khan, Haroon; Minhas, Hamza Shabbir; Naseer, Noman; Mirtaheri, Peyman
- Publication year: 2025
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.3389/frobt.2025.1695169 (Open-access fNIRS dataset for motor imagery of lower-limb knee and ankle joint tasks) [paper link (confirmed, repo;title)]

## Contents of this copy

- Recordings converted: 12 of 12 selected (snirf files in the release); subjects: 12; total duration: 0.61 h.
- fNIRS recording files found by the census, by format: {'snirf': 12, 'nirs': 12, 'nirx': 12}. Only the snirf files were converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'csv': 22, 'hdr': 12, 'wl1': 12, 'mat': 12, 'roh': 12, 'nirs': 12, 'wl2': 12, 'acc': 11, 'tri': 11}. They stay available from the source repository.
- The release also holds processed copies of every acquisition (filtered, z-normalised, 120 channels RAW/dOD/HbO/HbR; file suffix _..._ZNORM_BLZA10); only the raw acquisitions are converted. Subject labels are the release participant numbers (sub<N>.csv), matched by data. 12 of 22 participants have raw SNIRF recordings and are converted; participants 2, 4, 5, 6, 8, 12, 13, 14, 20, 22 exist only as processed header-less CSV tables (no time vector or events) and are not converted.
- Tasks (BIDS task labels): motorimagery.
- Device (census): NIRx.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): Hb concentration (SNIRF processed: HbO HbR RAW dOD); processed (SNIRF 99999); raw CW intensity (Homer .nirs d); raw CW intensity (NIRx .wl1/.wl2); raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 480}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 12 converted subjects. No per-subject demographic table was found in the release, so only participant_id is given.
- Paper text on participants (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The study included 21 healthy participants (12 males and 9 females) with a mean age of 24 ± 2.1 years, along with one male participant (subject 22) who had a ri"
- Paper text on mean age (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The study included 21 healthy participants (12 males and 9 females) with a mean age of 24 ± 2.1 years, along with one male participant (subject 22) who had a ri"
- Paper text on sex split (scope as stated in the paper, which may cover a subgroup or a larger sample than this release): "The study included 21 healthy participants (12 males and 9 females) with a mean age of 24 ± 2.1 years, along with one male participant (subject 22) who had a ri"

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 12 of 12 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (a) MNI / template 3D.

## Events

- 164 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- Condition labels found by the census (in the release files; not necessarily in events.tsv): 0; 1; 2.


```
## sample sub-01/nirs/sub-01_task-motorimagery_nirs.json
```
{
  "TaskName": "motorimagery",
  "SamplingFrequency": 10.1725,
  "NIRSChannelCount": 40,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 8,
  "RecordingDuration": 187.761,
  "RecordingType": "continuous",
  "Manufacturer": "NIRx Medizintechnik GmbH"
}

```
## sample sub-01/nirs/sub-01_task-motorimagery_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D2 760	NIRSCWAMPLITUDE	S1	D2	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D3 760	NIRSCWAMPLITUDE	S2	D3	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D3 760	NIRSCWAMPLITUDE	S3	D3	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D6 760	NIRSCWAMPLITUDE	S5	D6	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S6_D5 760	NIRSCWAMPLITUDE	S6	D5	760.0	n/a	good
S6_D7 760	NIRSCWAMPLITUDE	S6	D7	760.0	n/a	good
S6_D8 760	NIRSCWAMPLITUDE	S6	D8	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S8_D8 760	NIRSCWAMPLITUDE	S8	D8	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D2 850	NIRSCWAMPLITUDE	S1	D2	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D3 850	NIRSCWAMPLITUDE	S2	D3	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D3 850	NIRSCWAMPLITUDE	S3	D3	850.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	850.0	n/a	good
S4_D4 850	NIRSCWAMPLITUDE	S4	D4	850.0	n/a	good
S5_D5 850	NIRSCWAMPLITUDE	S5	D5	
```
## sample sub-01/nirs/sub-01_task-motorimagery_events.tsv
```
onset	duration	trial_type	value
5.505024	10.0	0	1.0
50.528256	10.0	1	1.0
55.54176	10.0	0	1.0
65.470464	10.0	2	1.0
70.483968	10.0	0	1.0
80.510976	10.0	1	1.0
85.52448	10.0	0	1.0
95.453184	10.0	2	1.0
100.466688	10.0	0	1.0
110.493696	10.0	1	1.0
115.5072	10.0	0	1.0
125.534208	10.0	2	1.0
130.547712	10.0	0	1.0
140.476416	10.0	0	1.0
185.499648	10.0	0	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z
S1	source	-39.835	-9.543	89.911
S2	source	-63.1	23.879	52.682
S3	source	-69.286	-48.011	65.668
S4	source	-84.098	-13.846	24.756
S5	source	38.717	-8.599	90.282
S6	source	62.315	24.986	53.08
S7	source	69.044	-46.885	66.427
S8	source	83.687	-11.831	25.487
D1	detector	-35.971	27.644	77.821
D2	detector	-39.429	-48.345	92.764
D3	detector	-70.634	-11.463	63.077
D4	detector	-77.435	19.001	18.879
D5	detector	35.174	28.261	77.967
D6	detector	38.78	-47.709	93.218
D7	detector	69.701	-9.782	63.617
D8	detector	76.997	20.379	19.465

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
