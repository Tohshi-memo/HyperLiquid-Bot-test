# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T00:07:23.870948+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.017` n `13`; crypto_alt avg `0.2883` n `240`; crypto_major avg `0.3108` n `8`; equity avg `0.0473` n `169`; fx avg `-0.0235` n `6`; index avg `-0.0362` n `27`; metal avg `0.0273` n `21`; unknown avg `3.5532` n `1239`
- 1h: commodity avg `0.009` n `13`; crypto_alt avg `0.8347` n `240`; crypto_major avg `0.5666` n `8`; equity avg `0.1363` n `169`; fx avg `-0.0213` n `6`; index avg `-0.1219` n `27`; metal avg `0.0157` n `21`; unknown avg `3.3699` n `1241`
- 4h: commodity avg `0.0366` n `13`; crypto_alt avg `1.2664` n `240`; crypto_major avg `0.0591` n `8`; equity avg `-0.1021` n `169`; fx avg `0.0273` n `6`; index avg `-0.1443` n `27`; metal avg `0.0086` n `21`; unknown avg `2.9254` n `1203`
- 24h: commodity avg `-0.0216` n `13`; crypto_alt avg `1.6116` n `240`; crypto_major avg `-1.7438` n `8`; equity avg `0.4515` n `169`; fx avg `0.0601` n `6`; index avg `-0.0857` n `27`; metal avg `0.0785` n `21`; unknown avg `252.258` n `1054`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1172`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0928`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0874`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0869`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0791`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0751`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0728`, n `668`, weak_sample_signal
