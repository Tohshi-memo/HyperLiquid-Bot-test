# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-09T14:22:38.775705+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `4.53` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0068` n `13`; crypto_alt avg `-0.1315` n `240`; crypto_major avg `-0.2857` n `8`; equity avg `-0.0832` n `169`; fx avg `0.0011` n `6`; index avg `0.0022` n `27`; metal avg `0.0292` n `21`; unknown avg `0.6599` n `1290`
- 1h: commodity avg `0.2326` n `13`; crypto_alt avg `-0.1379` n `240`; crypto_major avg `-0.2468` n `8`; equity avg `0.0815` n `169`; fx avg `0.0191` n `6`; index avg `0.0166` n `27`; metal avg `0.0972` n `21`; unknown avg `1.4965` n `1262`
- 4h: commodity avg `0.2074` n `13`; crypto_alt avg `0.4146` n `240`; crypto_major avg `1.1875` n `8`; equity avg `1.0391` n `169`; fx avg `0.0447` n `6`; index avg `0.0969` n `27`; metal avg `0.1359` n `21`; unknown avg `0.5013` n `1242`
- 24h: commodity avg `-0.0208` n `13`; crypto_alt avg `-0.8501` n `240`; crypto_major avg `2.6066` n `8`; equity avg `-0.2361` n `169`; fx avg `0.1704` n `6`; index avg `0.0161` n `27`; metal avg `0.193` n `21`; unknown avg `4.0042` n `1086`

## Correlations

- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1875`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1424`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1006`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0999`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0953`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0758`, n `668`, weak_sample_signal
