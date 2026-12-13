# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-13T05:37:22.372733+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `0.1475` n `240`; crypto_major avg `0.0392` n `8`; equity avg `0.0493` n `169`; fx avg `0.0` n `6`; index avg `0.0006` n `27`; metal avg `0.0013` n `21`; unknown avg `-0.0391` n `1276`
- 1h: commodity avg `0.0008` n `13`; crypto_alt avg `0.7963` n `240`; crypto_major avg `0.7329` n `8`; equity avg `0.3355` n `169`; fx avg `0.0057` n `6`; index avg `0.0274` n `27`; metal avg `0.0236` n `21`; unknown avg `0.9373` n `1258`
- 4h: commodity avg `-0.0134` n `13`; crypto_alt avg `0.786` n `240`; crypto_major avg `1.4185` n `8`; equity avg `0.4622` n `169`; fx avg `0.0005` n `6`; index avg `0.0303` n `27`; metal avg `0.0345` n `21`; unknown avg `0.6248` n `1242`
- 24h: commodity avg `0.0792` n `13`; crypto_alt avg `0.7097` n `240`; crypto_major avg `1.3088` n `8`; equity avg `0.6504` n `169`; fx avg `0.0116` n `6`; index avg `0.0348` n `27`; metal avg `0.0347` n `21`; unknown avg `111.5628` n `1089`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1544`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1392`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1101`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1022`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0948`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0885`, n `668`, weak_sample_signal
