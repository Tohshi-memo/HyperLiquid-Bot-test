# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T08:52:44.422272+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0783` n `13`; crypto_alt avg `0.0895` n `240`; crypto_major avg `0.0475` n `8`; equity avg `0.0538` n `188`; fx avg `0.0079` n `6`; index avg `-0.0019` n `27`; metal avg `0.0026` n `21`; unknown avg `0.8644` n `1292`
- 1h: commodity avg `0.1353` n `13`; crypto_alt avg `1.0018` n `240`; crypto_major avg `0.9715` n `8`; equity avg `-0.0563` n `188`; fx avg `0.0676` n `6`; index avg `-0.0138` n `27`; metal avg `0.0479` n `21`; unknown avg `0.5507` n `1230`
- 4h: commodity avg `0.4193` n `13`; crypto_alt avg `-0.3395` n `240`; crypto_major avg `-0.7473` n `8`; equity avg `-1.206` n `188`; fx avg `0.0567` n `6`; index avg `-0.094` n `27`; metal avg `-0.0511` n `21`; unknown avg `0.5619` n `1210`
- 24h: commodity avg `0.8546` n `13`; crypto_alt avg `-1.6564` n `240`; crypto_major avg `-0.9744` n `8`; equity avg `-3.0403` n `187`; fx avg `0.1247` n `6`; index avg `-0.265` n `27`; metal avg `-0.3901` n `21`; unknown avg `0.2658` n `978`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1263`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1119`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1035`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0788`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0769`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0742`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0724`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0668`, n `668`, weak_sample_signal
