## Sample execution logs

```
$ python build_anemoi_zarr.py config.yaml

2026-11-25 19:06:12,552 INFO period 2001-01-01 00:00:00 -> 2001-03-31 00:00:00, 90 dates, step 1 days 00:00:00
2026-11-25 19:06:12,552 INFO grid 141 x 161  lat 5.0000..40.0000  lon 100.0000..140.0000
2026-11-25 19:06:12,552 INFO variables: ['z_500', 'v_850', 'u_850', 't_850', 'q_850', 'swvl1', 'swvl2', 'swvl3', 'tavg']
2026-11-25 19:06:12,616 INFO source 0: /lfs/archive/Reanalysis/ERA5/PRS/day/ (['[qtuvz]/200[1-3]/ERA5_*.nc'])
2026-11-25 19:06:18,374 INFO   ERA5_PRS_q_200101_r1440x721_day.nc: [('q', 850, 'q_850')], 31 steps
2026-11-25 19:06:40,252 INFO   ERA5_PRS_q_200102_r1440x721_day.nc: [('q', 850, 'q_850')], 28 steps
2026-11-25 19:06:55,501 INFO   ERA5_PRS_q_200103_r1440x721_day.nc: [('q', 850, 'q_850')], 31 steps
2026-11-25 19:07:16,624 INFO   ERA5_PRS_t_200101_r1440x721_day.nc: [('t', 850, 't_850')], 31 steps
2026-11-25 19:07:38,800 INFO   ERA5_PRS_t_200102_r1440x721_day.nc: [('t', 850, 't_850')], 28 steps
2026-11-25 19:07:58,095 INFO   ERA5_PRS_t_200103_r1440x721_day.nc: [('t', 850, 't_850')], 31 steps
2026-11-25 19:08:19,892 INFO   ERA5_PRS_u_200101_r1440x721_day.nc: [('u', 850, 'u_850')], 31 steps
2026-11-25 19:08:40,622 INFO   ERA5_PRS_u_200102_r1440x721_day.nc: [('u', 850, 'u_850')], 28 steps
2026-11-25 19:08:54,718 INFO   ERA5_PRS_u_200103_r1440x721_day.nc: [('u', 850, 'u_850')], 31 steps
2026-11-25 19:09:16,820 INFO   ERA5_PRS_v_200101_r1440x721_day.nc: [('v', 850, 'v_850')], 31 steps
2026-11-25 19:09:33,337 INFO   ERA5_PRS_v_200102_r1440x721_day.nc: [('v', 850, 'v_850')], 28 steps
2026-11-25 19:09:48,119 INFO   ERA5_PRS_v_200103_r1440x721_day.nc: [('v', 850, 'v_850')], 31 steps
2026-11-25 19:10:09,754 INFO   ERA5_PRS_z_200101_r1440x721_day.nc: [('z', 500, 'z_500')], 31 steps
2026-11-25 19:10:26,896 INFO   ERA5_PRS_z_200102_r1440x721_day.nc: [('z', 500, 'z_500')], 28 steps
2026-11-25 19:10:41,235 INFO   ERA5_PRS_z_200103_r1440x721_day.nc: [('z', 500, 'z_500')], 31 steps
2026-11-25 19:11:12,991 INFO   z_500        -> z_500        time=mean, all-NaN dates: 0/90
2026-11-25 19:11:14,657 INFO   v_850        -> v_850        time=mean, all-NaN dates: 0/90
2026-11-25 19:11:16,291 INFO   u_850        -> u_850        time=mean, all-NaN dates: 0/90
2026-11-25 19:11:17,944 INFO   t_850        -> t_850        time=mean, all-NaN dates: 0/90
2026-11-25 19:11:19,586 INFO   q_850        -> q_850        time=mean, all-NaN dates: 0/90
2026-11-25 19:11:19,823 INFO source 1: /lfs/archive/Reanalysis/ERA5-Land/soil/ (['ERA5-Land_*.nc'])
2026-11-25 19:11:19,926 INFO   ERA5-Land_SFC_swv_195001-202207_twn.nc: [('swvl1', None, 'swvl1'), ('swvl2', None, 'swvl2'), ('swvl3', None, 'swvl3')], 4 steps
2026-11-25 19:11:20,106 INFO   swvl1        -> swvl1        time=ffill, all-NaN dates: 0/90
2026-11-25 19:11:20,122 INFO   swvl2        -> swvl2        time=ffill, all-NaN dates: 0/90
2026-11-25 19:11:20,136 INFO   swvl3        -> swvl3        time=ffill, all-NaN dates: 0/90
2026-11-25 19:11:20,341 INFO source 2: /lfs/archive/TCCIP_data/grid/day/0.05deg/tavg/v1/ (['tavg.*.nc'])
2026-11-25 19:11:28,494 INFO   tavg.2000.daily.0.05deg-grid.nc: [('temp', None, 'temp')], 1 steps
2026-11-25 19:11:28,741 INFO   tavg.2001.daily.0.05deg-grid.nc: [('temp', None, 'temp')], 91 steps
2026-11-25 19:11:32,808 INFO   temp         -> tavg         time=exact, all-NaN dates: 0/90
2026-11-25 19:11:33,011 INFO computing statistics
/lfs/home/ban/anaconda3/envs/anemoi/lib/python3.14/site-packages/zarr/api/asynchronous.py:260: ZarrUserWarning: Consolidated metadata is currently not part in the Zarr format 3 specification. It may not be supported by other zarr implementations and may change in the future.
  warnings.warn(
2026-11-25 19:11:33,813 INFO written ./anemoi.zarr  data shape (90, 9, 1, 22701)
2026-11-25 19:11:33,814 INFO   z_500        mean= 5.631e+04 std=      1450 min= 4.991e+04 max= 5.779e+04 nans=False
2026-11-25 19:11:33,814 INFO   v_850        mean=   -0.6747 std=     3.968 min=    -17.69 max=     18.53 nans=False
2026-11-25 19:11:33,814 INFO   u_850        mean=     -0.49 std=     6.399 min=    -20.04 max=     27.17 nans=False
2026-11-25 19:11:33,814 INFO   t_850        mean=       283 std=     8.935 min=     246.6 max=     298.1 nans=False
2026-11-25 19:11:33,814 INFO   q_850        mean=   0.00705 std=  0.004125 min= 5.323e-05 max=   0.01547 nans=False
2026-11-25 19:11:33,814 INFO   swvl1        mean=    0.3785 std=   0.04652 min=    0.2242 max=    0.4728 nans=True
2026-11-25 19:11:33,814 INFO   swvl2        mean=    0.3787 std=   0.04668 min=    0.2268 max=    0.4713 nans=True
2026-11-25 19:11:33,814 INFO   swvl3        mean=     0.386 std=   0.04377 min=    0.2799 max=    0.4811 nans=True
2026-11-25 19:11:33,814 INFO   tavg         mean=     15.44 std=     4.743 min=    0.5788 max=     27.64 nans=True
2026-11-25 19:11:39,574 INFO anemoi open_dataset OK: (90, 9, 1, 22701) ['z_500', 'v_850', 'u_850', 't_850', 'q_850', 'swvl1', 'swvl2', 'swvl3', 'tavg'] 1 day, 0:00:00
```

## Sample Zarr inspection
```
$ anemoi-datasets inspect ./anemoi.zarr

📦 Path          : ./anemoi.zarr
🔢 Format version: 0.30.0

📅 Date      start: 2001-01-01 00:00
📅 Date      end  : 2001-03-31 00:00
⏰ Frequency  : 1d
🚫 Missing    : 0
🌎 Resolution : 0.25
🌎 Field shape: [141, 161]

📅 Data start : None
📅 Data end   : None

📐 Shape      : 90 × 9 × 1 × 22,701 (70.1 MiB)


                                 Statistics
┏━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━┳━━━━━━━━━━━━┓
┃ Index ┃ Variable ┃      Min ┃      Max ┃     Mean ┃    Stdev ┃ Units      ┃
┡━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━╇━━━━━━━━━━━━┩
│     0 │ z_500    │ 4.99e+04 │ 5.78e+04 │ 5.63e+04 │ 1.45e+03 │ m**2 s**-2 │
│     1 │ v_850    │    -17.7 │     18.5 │   -0.675 │     3.97 │ m s**-1    │
│     2 │ u_850    │      -20 │     27.2 │    -0.49 │      6.4 │ m s**-1    │
│     3 │ t_850    │      247 │      298 │      283 │     8.94 │ K          │
│     4 │ q_850    │ 5.32e-05 │   0.0155 │  0.00705 │  0.00413 │ kg kg**-1  │
│     5 │ swvl1    │    0.224 │    0.473 │    0.379 │   0.0465 │ m**3 m**-3 │
│     6 │ swvl2    │    0.227 │    0.471 │    0.379 │   0.0467 │ m**3 m**-3 │
│     7 │ swvl3    │     0.28 │    0.481 │    0.386 │   0.0438 │ m**3 m**-3 │
│     8 │ tavg     │    0.579 │     27.6 │     15.4 │     4.74 │ degree_C   │
└───────┴──────────┴──────────┴──────────┴──────────┴──────────┴────────────┘

🔋 Dataset ready, last update today at 11:11.
📊 Statistics ready.
```



