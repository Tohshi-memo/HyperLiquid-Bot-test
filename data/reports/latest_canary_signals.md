# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-02T00:07:45.506853+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0058` n `13`; crypto_alt avg `-0.1352` n `240`; crypto_major avg `0.0632` n `8`; equity avg `0.257` n `168`; fx avg `-0.0094` n `6`; index avg `0.0621` n `27`; metal avg `-0.0038` n `21`; unknown avg `0.7459` n `1246`
- 1h: commodity avg `-0.0018` n `13`; crypto_alt avg `-0.2252` n `240`; crypto_major avg `0.0321` n `8`; equity avg `0.3602` n `168`; fx avg `-0.0241` n `6`; index avg `0.0667` n `27`; metal avg `-0.0721` n `21`; unknown avg `161.1537` n `1248`
- 4h: commodity avg `0.0291` n `13`; crypto_alt avg `-1.2046` n `240`; crypto_major avg `-0.7831` n `8`; equity avg `-0.7031` n `168`; fx avg `-0.0179` n `6`; index avg `0.0232` n `27`; metal avg `-0.1735` n `21`; unknown avg `4.8599` n `1192`
- 24h: commodity avg `1.2245` n `13`; crypto_alt avg `0.2291` n `240`; crypto_major avg `0.3886` n `8`; equity avg `1.5951` n `168`; fx avg `0.0732` n `6`; index avg `0.1938` n `27`; metal avg `0.0242` n `21`; unknown avg `1.0225` n `1074`

## Correlations

- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0745`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0742`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0622`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0607`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0547`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0529`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0515`, n `668`, weak_sample_signal
