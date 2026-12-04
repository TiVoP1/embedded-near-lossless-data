# data/

Per-image results behind every table and number of the paper, as CSV (UTF-8, one header row). 232 files under
`results/g1/` (12.1 MB), 32 of them with a `.meta.json` provenance sidecar (command, commit of the project repository,
library versions; personal paths removed). The folder name `g1` is the project's name for this line of work.

The table generator never globs this folder: `scripts/g2_registry.py` names every file, the codec and rate points it
keeps, the support (`exact` / `window`), the ladder and so the bounds every (image, rate point) must hold, and the number
of images of a complete run. Every entry is FINAL: a file that is absent or incomplete stops the generator.
`python scripts/g2_registry.py --all` prints the status of every entry.

The exact command that wrote each file is in `scripts/reproduce/evaluations.tsv` (one line per file, the release
layout of paths); the intermediate inputs of the reference summaries are in `scripts/reproduce/intermediate.tsv`.

Also here:
- `checkpoints.csv`: every checkpoint the results come from (see the README, section Checkpoints);
- `datasets.sha256`: SHA-256 of the 24 Kodak and the 41 CLIC 2020 Professional validation images as used
  (`cd datasets && sha256sum -c ../data/datasets.sha256`).

## Ladders: U6, M5 and T5

Bounds (tau, the largest allowed per-pixel error on every RGB sample, 0 = lossless) of the three ladders:
U6 = 32, 16, 8, 4, 2, 0; M5 = 67, 22, 7, 2, 0; T5 = 40, 13, 4, 1, 0.

## File groups (registry configuration)

| Configuration | Files | What | Read by |
|---|---|---|---|
| OWN-T5, OWN-M5 | `{kodak,clic}_p06_t5_c4_ctx4.csv`, `{kodak,clic}_p06_m5_ctx.csv` | the T5 and M5 ladders tuned to our ELIC base l0180 (context rungs) | Tables I, IV, V, VI; S-7 |
| UNI-M5, UNI-T5 | `{kodak,clic}_p06_multi_m5_c7_long_<base>.csv`, `{kodak,clic}_p06_multi_t5_c13_long_<base>.csv` (Kodak: nine bases each; CLIC: mbt2018-mean, HPCM-Large, DCAE, JPEG XL) | the final universal models, one model over every frozen base | Tables II, III, V; S-2; Fig. 1 |
| U6 | `{kodak,clic}_ladder_multi_xs_<base>.csv` (exact support), `{kodak,clic}_ladder_multi_<base>.csv` (window support) | the multi-base U6 ladder with and without the state coder | Tables II, III; S-3 |
| ONE-SHOT | `kodak_layer_v2_<base>.csv` | the one-shot guarantee layer of the companion paper (one file per bound, not embedded) | Table III; S-1 |
| ABL (multi-base) | `{kodak,clic}_p06_multi_<arm>_<base>.csv`, `kodak_ladder_multi_{m5,t5}_<base>.csv`, `clic_ladder_multi_m5_<base>.csv` | paired arms (control / context, nesting fine-tunes) over the four paired bases (+ our ELIC on Kodak) | Table IV |
| ABL (one base) | `{kodak,clic}_p06_<arm>.csv`, `{kodak,clic}_ladder_{m5,t5}_elic-l0180[_nosa].csv`, `kodak_p06_multi_{m5,t5}_ctx_ours-elic.csv` | arms over our ELIC l0180: context, second seed, branch width, state inputs, tuned against universal | Table IV; S-4, S-7 |
| ABL (frozen base) | `kodak_ladder_{frozen_v2,v2,total_v2}.csv`, `kodak_hetero_mbt_*.csv`, `kodak_light_{bb,wb}_elic6.csv`, `kodak_elic_prefix_adapter_l0483.csv` | why the base stays frozen: joint training, a base that knows the ladder, white-box inputs, a prefix adapter | S-1 |
| ABL (nesting, no fine-tuning) | `recon/ladder_structure_summary_kodak_mbt.csv` | summary of a probe over mbt2018-mean q4 and q8: the U6 network applied without fine-tuning to other ladders, M5 and T5 among them, per rate point, ladder, support and bound, with the Delta against U6 with the state coder | Table IV text (macros `\abZeroNest*`) |
| OWN-LIGHT | `{kodak,clic}_p06_light_*.csv`, `{kodak,clic}_p06_multi_light_m5_*.csv` | light ladders (32 channels, 2 blocks, one mixture component) | Table VI; S-4 |
| REF | `recon/kodak_*`, `recon/clic_simulcast_jls{,_nested}.csv`, `recon/clic2020pro_classical_ladder_summary.csv`, `dcc2027/kodak_jxl_lossless_libjxl012.csv` | references: DLPR on Kodak (authors' code, our harness), JPEG-LS NEAR, classical embedded ladders, JPEG 2000 / JPEG XL single streams, JPEG XL lossless | Tables I, II, V, VI; S-6 |
| REF (DLPR on CLIC) | `recon/clic_dlpr_harness.csv`, `recon/clic_dlpr_ll_harness.csv` | DLPR on all 41 CLIC 2020 Pro images, authors' code through our harness on the CPU: the near-lossless model at tau = 1, 2, 4 and the lossless model | Table V; S-6 |
| integer route | `p06_int_price_{m5,t5c4}_kodak.csv`, `p06_int_xproc_*`, `kodak_elic_int_price_l0180.csv`, `kodak_stream_*_l0180_*` | integer twins of the ladders and of the ELIC base, whole streams, fresh-process decodes | Tables I, VI |
| decode timing | `kodak_decode_timing_main.csv` | clean CPU decode time on an idle machine, kodim01, 05, 13, 23, 4 threads (JPEG-LS: one): our full and light T5 / M5 streams on the float and the integer route, DLPR at tau = 2, JPEG-LS NEAR, JPEG 2000 | Table VI; S-5 |
| example | `paper_g1_2_example.csv` | Fig. 1: kodim11 through the universal M5 model over HPCM-Large q2, every prefix decoded on the CPU | Fig. 1, macros `\eg*` |

`<base>` is the file tag of a frozen base codec: `hpcm-large`, `hpcm-base`, `dcae`, `cca`, `mbt2018-mean`, `ours-elic`,
`avif-s2`, `HELDOUT_jxl`, `HELDOUT_vtm` (`HELDOUT_cheng2020-anchor` in the U6 window files). Bases and rate points:
`BASES` in `scripts/g2_registry.py`.

## Columns of the main schemas

- Ladder evaluations (`pixellite.g1.eval_ladder`): `dataset, image, codec, param, k, tau, prefix_bytes, prefix_bpp,
  base_bpp, stage_bpp, psnr, linf, enc_dec_s, oneshot_bpp, support`. One row per (image, rate point, prefix k); k = 0
  is the base alone (tau written as 255). `prefix_bytes` are the bytes of the real embedded stream up to stage k, and
  every prefix was decoded from those bytes with `linf <= tau` checked. Files of the one-base runs add CPU decode time
  and `macs_px` columns. The four oldest files (`kodak_ladder_{frozen_v2,v2,total_v2}.csv`, mbt2018-mean q4) have no
  `codec` / `param` column.
- One-shot layer (`pixellite.g1.eval_layer`): `dataset, image, codec, param, bpp_base, tau, bpp_res, bpp_total, psnr,
  linf, enc_dec_s`.
- Streams (`pixellite.g1.eval_stream`): one row per (image, g*, prefix): `route` (float / int), `hash`, `g_star`,
  `kind` (preview / handover / certified), `bytes, bpp, psnr, msssim, lpips, dists, linf, hash_ok, status`.
- Integer price (`scripts/g1/int_route_price.py`): `image, route, support, k, tau, stage_bytes, stage_bpp, enc_s,
  threads, device, ctx`; fresh-process decodes (`p06_int_xproc_*`): `tables_equal, x_hat_equal, linf, dec_s`.
- DLPR harness (`scripts/g1/recon/dlpr_harness.py`): bytes in the authors' accounting, in our decodable container
  and as their pickle; `psnr, msssim, lpips_alex, dists, linf` of the decoded image; `tau_cond` is the bound the
  released model was conditioned on (clamped to 5 above tau = 5). The lossless model (`dlpr_harness_ll.py`, tau = 0)
  writes the same columns, with `lpips_alex` and `dists` empty; its `*_lossy` columns are not meaningful.
- Decode timing (`scripts/g1/main_m4_decode_timing.py`): `system, config, route, image, H, W, target, tau, bytes, bpp,
  t_med_s, t_min_s, t_max_s, reps, threads, status, linf, bound_ok, clean, platform, note`. One row per (system,
  configuration, route, image, target): `g1s` (our streams; targets the handover and every certified bound), `dlpr`,
  `jpegls`, `j2k`. Times in seconds over the recorded decodes in one fresh process (`threads`: 4, JPEG-LS 1); `clean`
  = 1 marks a run on an idle machine.
- Classical ladders (`scripts/g1/recon/classical_ladder.py`): `variant` (sim-jls = one JPEG-LS NEAR file per bound on
  the original; mjls, best, os-qjxl, ... = embedded classical ladders), `stage_bytes, prefix_bytes, base_bytes,
  prefix_bpp, psnr, linf, ilv` (JPEG-LS interleave mode).
