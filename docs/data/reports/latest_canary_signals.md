# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T06:37:26.109993+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0382` n `13`; crypto_alt avg `0.1466` n `239`; crypto_major avg `0.1998` n `8`; equity avg `0.1354` n `168`; fx avg `0.0115` n `6`; index avg `0.0217` n `27`; metal avg `-0.0874` n `21`; unknown avg `-0.2039` n `1263`
- 1h: commodity avg `0.0249` n `13`; crypto_alt avg `0.0611` n `239`; crypto_major avg `-0.0045` n `8`; equity avg `0.4524` n `168`; fx avg `-0.0169` n `6`; index avg `0.0545` n `27`; metal avg `0.0414` n `21`; unknown avg `3.4246` n `1241`
- 4h: commodity avg `0.2524` n `13`; crypto_alt avg `0.1809` n `239`; crypto_major avg `0.2502` n `8`; equity avg `1.4225` n `168`; fx avg `-0.0786` n `6`; index avg `0.1705` n `27`; metal avg `0.0443` n `21`; unknown avg `2.2297` n `1225`
- 24h: commodity avg `0.2116` n `13`; crypto_alt avg `1.0644` n `239`; crypto_major avg `1.7442` n `8`; equity avg `2.1431` n `168`; fx avg `-0.1159` n `6`; index avg `0.3101` n `27`; metal avg `0.0184` n `20`; unknown avg `186.2825` n `964`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1451`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1344`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1192`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1156`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0775`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.077`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0741`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0686`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0666`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0627`, n `668`, weak_sample_signal
