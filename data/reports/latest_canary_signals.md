# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T03:22:27.212824+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0008` n `13`; crypto_alt avg `0.0541` n `240`; crypto_major avg `-0.0697` n `8`; equity avg `-0.0327` n `169`; fx avg `0.0159` n `6`; index avg `-0.0077` n `27`; metal avg `0.0395` n `21`; unknown avg `0.0572` n `1281`
- 1h: commodity avg `-0.0397` n `13`; crypto_alt avg `0.4266` n `240`; crypto_major avg `-0.0315` n `8`; equity avg `0.3653` n `169`; fx avg `0.05` n `6`; index avg `0.0301` n `27`; metal avg `0.2708` n `21`; unknown avg `0.3361` n `1265`
- 4h: commodity avg `-0.1439` n `13`; crypto_alt avg `-0.4346` n `240`; crypto_major avg `-0.3179` n `8`; equity avg `-0.1311` n `169`; fx avg `0.1252` n `6`; index avg `-0.099` n `27`; metal avg `0.3094` n `21`; unknown avg `-0.4537` n `1249`
- 24h: commodity avg `-0.4418` n `13`; crypto_alt avg `-3.9525` n `240`; crypto_major avg `-3.4312` n `8`; equity avg `-1.5261` n `169`; fx avg `0.0715` n `6`; index avg `-0.2167` n `27`; metal avg `-0.3781` n `21`; unknown avg `253.1083` n `987`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1622`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1214`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1196`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1091`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1076`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1075`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
