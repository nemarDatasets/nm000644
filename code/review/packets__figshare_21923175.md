# Review packet: figshare_21923175

- cid: figshare:21923175 | family: snirf | census format: snirf | device: unknown | licence: CC-BY-4.0 | census hours 1.53 | census participants 13
- BIDS tree: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/work/figshare_21923175/bids
- converter snapshot: /voyager/ceph/groups/sdp190/bpinto/fnirs-bids-20261104/code/ef0f536838/scripts/fnirs_bids (commit ef0f536838)
- dataset config: none (template defaults)

## Gate report
```json
{
 "id": "figshare_21923175",
 "validator": {
  "rc": 0,
  "errors": 0,
  "warnings": 391,
  "codes": {
   "warning:SIDECAR_KEY_RECOMMENDED": 273,
   "warning:JSON_KEY_RECOMMENDED": 118
  },
  "schema": "1.2.7",
  "validator": null
 },
 "roundtrip": {
  "n": 13,
  "ok": 13,
  "data_exact": 13,
  "n_times_ok": 13,
  "time_equal": 13,
  "mne_ok": 13
 },
 "events": {
  "expected": 338,
  "tsv": 338,
  "src_stim_rows": 676,
  "duplicate_rows": 338,
  "placeholder_rows": 0,
  "from_source_events_tsv": 0
 },
 "warnings": [
  "task label unknown"
 ],
 "privacy": {
  "n_files": 84,
  "findings": 0,
  "kinds": {},
  "tokens_checked": 0
 },
 "files": 84,
 "bytes": 23769081,
 "subjects": 13,
 "hours": 1.53,
 "verdict": "GATE_OK",
 "reasons": []
}
```
## Conversion report summary
- selected format snirf; formats seen {'snirf': 12, 'duplicates_by_fingerprint': 0, 'added_from_listing': 1, 'listing_copies': 0}; selected 13; ok 13; fail 0; subjects 13 (census measured 12); hours 1.53; subject rules {'census': 13}
- errors: 0
- first and last recordings (of 13):
  - {"bids": "sub-01/nirs/sub-01_task-unknown_nirs.snirf", "n_times_src": 3304, "n_times_out": 3304, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 52, "events_tsv": 26, "events_from": "snirf_stim", "fs": 7.8125, "duration_s": 422.912, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-10/nirs/sub-10_task-unknown_nirs.snirf", "n_times_src": 3264, "n_times_out": 3264, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 52, "events_tsv": 26, "events_from": "snirf_stim", "fs": 7.8125, "duration_s": 417.792, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-11/nirs/sub-11_task-unknown_nirs.snirf", "n_times_src": 3294, "n_times_out": 3294, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 52, "events_tsv": 26, "events_from": "snirf_stim", "fs": 7.8125, "duration_s": 421.632, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-08/nirs/sub-08_task-unknown_nirs.snirf", "n_times_src": 3256, "n_times_out": 3256, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 52, "events_tsv": 26, "events_from": "snirf_stim", "fs": 7.8125, "duration_s": 416.768, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
  - {"bids": "sub-09/nirs/sub-09_task-unknown_nirs.snirf", "n_times_src": 3289, "n_times_out": 3289, "n_ch_src": 44, "data_exact": true, "time_equal": true, "events_src": 52, "events_tsv": 26, "events_from": "snirf_stim", "fs": 7.8125, "duration_s": 420.992, "pos_dim": 3, "mne_ok": true, "edits": {"subject_id": 1, "date": 1, "dropped_tags": 1, "kept_tags": 4, "extra_nirs_blocks": 0, "renamed_block": 0}, "notes": [], "types": {"NIRSCWAMPLITUDE": 44}}
- aggregates over recordings: {'data_exact': 13, 'time_equal': 13, 'mne_ok': 13, 'optodes_differ_from_first_run': 0, 'pos_dim_3': 13, 'events_from_snirf_stim': 13}

## Tree (top level + first subject; tree total 84 files)
- README
- code
- dataset_description.json
- participants.json
- participants.tsv
- sub-01
- sub-02
- sub-03
- sub-04
- sub-05
- sub-07
- sub-08
- sub-09
- sub-10
- sub-11
- sub-12
- sub-13
- sub-14
- task-unknown_events.json
- sub-01/nirs/sub-01_task-unknown_channels.tsv
- sub-01/nirs/sub-01_coordsystem.json
- sub-01/nirs/sub-01_task-unknown_events.tsv
- sub-01/nirs/sub-01_task-unknown_nirs.snirf
- sub-01/nirs/sub-01_task-unknown_nirs.json
- sub-01/nirs/sub-01_optodes.tsv

## dataset_description.json
```
{
  "Name": "fNIRS Recording of Prefrontal Cortex during Turkish Relative Clause Processing",
  "BIDSVersion": "1.10.0",
  "DatasetType": "raw",
  "License": "CC-BY-4.0",
  "Authors": [
    "Mutlu, Murat Can",
    "Canbeyli, Reşit",
    "Saybaşılı, Hale"
  ],
  "ReferencesAndLinks": [
    "https://doi.org/10.6084/m9.figshare.21923175.v1",
    "https://doi.org/10.1111/ejn.15930"
  ],
  "GeneratedBy": [
    {
      "Name": "fnirs_bids converter (ieeg-discovery-agent, scripts/fnirs_bids)",
      "Version": "ef0f536838",
      "CodeURL": "https://github.com/bruAristimunha/ieeg-discovery-agent/tree/fnirs-bids/scripts/fnirs_bids",
      "Description": "Conversion of the public release to BIDS-NIRS for a private NEMAR copy"
    }
  ],
  "SourceDatasets": [
    {
      "DOI": "doi:10.6084/m9.figshare.21923175.v1",
      "URL": "https://doi.org/10.6084/m9.figshare.21923175.v1"
    }
  ],
  "HowToAcknowledge": "Please cite the original data release and the associated paper (doi:10.1111/ejn.15930)."
}

```
## participants.tsv
```
participant_id
sub-01
sub-02
sub-03
sub-04
sub-05
sub-07
sub-08
sub-09
sub-10
sub-11
sub-12
sub-13
sub-14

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
# fNIRS Recording of Prefrontal Cortex during Turkish Relative Clause Processing

Private NEMAR copy of a public fNIRS data release, converted to BIDS-NIRS (BIDS 1.10, SNIRF). It is not for publication by this deposit; please obtain and cite the original release.

## Original description (repository metadata, shortened)

The hemodynamic activity of fourteen subjects was collected via a 22-channel fNIRS system with a sampling rate of 7.8125 Hz while the subjects were performing a relative clause processing task in Turkish. The total stimuli consisted of 24 sentence-and-question pairs. Half of the sentences contained [...]

## Source

- Repository: figshare (figshare:21923175)
- Dataset DOI: https://doi.org/10.6084/m9.figshare.21923175.v1
- URL: https://doi.org/10.6084/m9.figshare.21923175.v1
- Creators (repository metadata): Mutlu, Murat Can; Canbeyli, Reşit; Saybaşılı, Hale
- Publication year: 2023
- Licence stated by the source: CC-BY-4.0 (https://creativecommons.org/licenses/by/4.0/legalcode)
- Associated paper: doi:10.1111/ejn.15930 (Functional near‐infrared spectroscopy shows that object relative clauses are more difficult to process than subject relative clauses in Turkish) [paper link (confirmed, repo;title)]

## Contents of this copy

- Recordings converted: 13 of 13 selected (snirf files in the release); subjects: 13; total duration: 1.53 h.
- fNIRS recording files found by the census, by format: {'snirf': 12, 'added_from_listing': 1}. Only the snirf files were converted.
- 1 snirf files missing from the census inventory (same name and size as another file but different content) were found in the archive listing and converted.
- Other files in the release, not converted (file type: count, from the census inventory): {'ds_store': 14, 'xlsx': 4, 'pdf': 1}. They stay available from the source repository.
- Tasks (BIDS task labels): unknown.
- Wavelengths (census, nm): 760; 850.
- Signal type (census): raw CW intensity (SNIRF dataType 1).
- BIDS channel types in the converted files (channel count over all runs): {'NIRSCWAMPLITUDE': 572}. channels.tsv units are n/a unless the SNIRF file states a dataUnit.

## Participants

- participants.tsv lists the 13 converted subjects. The release has no per-subject demographic table, so only participant_id is given.
- Census value, population: Healthy (source: paper (gold)).

## Conversion

- SNIRF files were copied object by object (signals, time, probe, stimuli and auxiliary groups unchanged). Only /nirs/metaDataTags was rewritten: SubjectID set to the BIDS label, MeasurementDate reduced to year-month-01 (or set to unknown when the tag held no date), and tags outside a technical allow-list (units, manufacturer, model, software version, measurement time of day) dropped.
- Subject labels: plain source codes are kept; other source codes (names, initials, dates in folder names) are replaced by p###. The source-file -> BIDS mapping is kept by the depositor and not included.
- No signal was filtered, resampled, cropped or rescaled. The conversion was checked by re-reading every output SNIRF and comparing samples, time vector and channel list with the source file (all equal), and by counting events independently in the source.
- 13 of 13 converted files open with mne.io.read_raw_snirf (MNE-Python).
- Original files are not included under sourcedata/ in this copy (they keep acquisition dates and source folder names that this copy removes); they remain available from the source repository.

## Optode positions

- Positions stored in the source files were kept as they are (dimensions seen: [3]). The coordinate frame is not stated in the files, so coordsystem.json says Other.
- Census position class: (b) 3D positions, subject/unstated frame.

## Events

- 338 events over all runs, one events.tsv per run with events; trial_type is the stimulus name in the source file.
- 338 stimulus rows repeat another row exactly (the source files carry duplicate stim groups, as Homer3 exports do); each event is listed once in events.tsv. The SNIRF files keep the source stim groups.
- Condition labels found by the census: 1; 10; 11; 12; 13; 14; 15; 2; 3; 4; 5; 6.


```
## sample sub-01/nirs/sub-01_task-unknown_nirs.json
```
{
  "TaskName": "unknown",
  "SamplingFrequency": 7.8125,
  "NIRSChannelCount": 44,
  "NIRSSourceOptodeCount": 8,
  "NIRSDetectorOptodeCount": 7,
  "RecordingDuration": 422.912,
  "RecordingType": "continuous"
}

```
## sample sub-01/nirs/sub-01_task-unknown_channels.tsv
```
name	type	source	detector	wavelength_nominal	units	status
S1_D1 760	NIRSCWAMPLITUDE	S1	D1	760.0	n/a	good
S1_D3 760	NIRSCWAMPLITUDE	S1	D3	760.0	n/a	good
S2_D1 760	NIRSCWAMPLITUDE	S2	D1	760.0	n/a	good
S2_D2 760	NIRSCWAMPLITUDE	S2	D2	760.0	n/a	good
S2_D4 760	NIRSCWAMPLITUDE	S2	D4	760.0	n/a	good
S3_D2 760	NIRSCWAMPLITUDE	S3	D2	760.0	n/a	good
S3_D5 760	NIRSCWAMPLITUDE	S3	D5	760.0	n/a	good
S4_D1 760	NIRSCWAMPLITUDE	S4	D1	760.0	n/a	good
S4_D3 760	NIRSCWAMPLITUDE	S4	D3	760.0	n/a	good
S4_D4 760	NIRSCWAMPLITUDE	S4	D4	760.0	n/a	good
S4_D6 760	NIRSCWAMPLITUDE	S4	D6	760.0	n/a	good
S5_D2 760	NIRSCWAMPLITUDE	S5	D2	760.0	n/a	good
S5_D4 760	NIRSCWAMPLITUDE	S5	D4	760.0	n/a	good
S5_D5 760	NIRSCWAMPLITUDE	S5	D5	760.0	n/a	good
S5_D7 760	NIRSCWAMPLITUDE	S5	D7	760.0	n/a	good
S6_D3 760	NIRSCWAMPLITUDE	S6	D3	760.0	n/a	good
S6_D6 760	NIRSCWAMPLITUDE	S6	D6	760.0	n/a	good
S7_D4 760	NIRSCWAMPLITUDE	S7	D4	760.0	n/a	good
S7_D6 760	NIRSCWAMPLITUDE	S7	D6	760.0	n/a	good
S7_D7 760	NIRSCWAMPLITUDE	S7	D7	760.0	n/a	good
S8_D5 760	NIRSCWAMPLITUDE	S8	D5	760.0	n/a	good
S8_D7 760	NIRSCWAMPLITUDE	S8	D7	760.0	n/a	good
S1_D1 850	NIRSCWAMPLITUDE	S1	D1	850.0	n/a	good
S1_D3 850	NIRSCWAMPLITUDE	S1	D3	850.0	n/a	good
S2_D1 850	NIRSCWAMPLITUDE	S2	D1	850.0	n/a	good
S2_D2 850	NIRSCWAMPLITUDE	S2	D2	850.0	n/a	good
S2_D4 850	NIRSCWAMPLITUDE	S2	D4	850.0	n/a	good
S3_D2 850	NIRSCWAMPLITUDE	S3	D2	850.0	n/a	good
S3_D5 850	NIRSCWAMPLITUDE	S3	D5	850.0	n/a	good
S4_D1 850	NIRSCWAMPLITUDE	S4	D1	850.0	n/a	good
S4_D3 850	NIRSCWAMPLITUDE	S4	D3	
```
## sample sub-01/nirs/sub-01_task-unknown_events.tsv
```
onset	duration	trial_type	value
3.968	10.0	5	1.0
11.392	10.0	5	1.0
18.944	10.0	5	1.0
26.368	10.0	5	1.0
33.92	10.0	12	1.0
67.84	10.0	15	1.0
98.816	10.0	13	1.0
116.352	10.0	9	1.0
133.76	10.0	7	1.0
149.248	10.0	6	1.0
164.864	10.0	8	1.0
180.224	10.0	6	1.0
196.736	10.0	1	1.0
213.248	10.0	9	1.0
230.656	10.0	2	1.0
248.192	10.0	14	1.0
263.68	10.0	3	1.0
278.144	10.0	10	1.0
293.632	10.0	5	1.0
311.168	10.0	15	1.0
327.68	10.0	5	1.0
344.064	10.0	4	1.0
358.528	10.0	10	1.0
373.12	10.0	4	1.0
388.608	10.0	11	1.0
405.12	10.0	3	1.0

```
## sample sub-01/nirs/sub-01_optodes.tsv
```
name	type	x	y	z
S1	source	81.0892	74.4689	212.635
S2	source	133.338	70.5768	231.875
S3	source	180.538	77.4029	210.366
S4	source	104.878	50.4418	208.709
S5	source	164.922	55.9049	206.779
S6	source	81.7035	46.6414	162.722
S7	source	133.006	32.5273	171.567
S8	source	181.173	51.9555	167.535
D1	detector	104.729	69.7942	225.028
D2	detector	159.276	73.8041	224.438
D3	detector	80.6303	59.062	196.79
D4	detector	133.94	48.327	208.216
D5	detector	183.783	67.6318	198.422
D6	detector	104.641	33.9228	172.289
D7	detector	160.864	37.0131	169.212

```
## sample sub-01/nirs/sub-01_coordsystem.json
```
{
  "NIRSCoordinateSystem": "Other",
  "NIRSCoordinateUnits": "mm",
  "NIRSCoordinateSystemDescription": "Optode positions as stored in the source file probe (3-D). The source file does not state the coordinate frame, so it is reported as Other; positions were not transformed or replaced by a template."
}

```
