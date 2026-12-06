# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T10:37:27.518947+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `1.7659` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0089` n `13`; crypto_alt avg `-0.089` n `240`; crypto_major avg `-0.1657` n `8`; equity avg `0.0306` n `169`; fx avg `-0.0143` n `6`; index avg `0.0049` n `27`; metal avg `-0.0091` n `21`; unknown avg `0.3988` n `1269`
- 1h: commodity avg `0.002` n `13`; crypto_alt avg `0.5534` n `240`; crypto_major avg `0.776` n `8`; equity avg `0.2073` n `169`; fx avg `-0.0191` n `6`; index avg `0.0147` n `27`; metal avg `-0.0069` n `21`; unknown avg `52.9555` n `1195`
- 4h: commodity avg `0.0009` n `13`; crypto_alt avg `2.0268` n `240`; crypto_major avg `1.7962` n `8`; equity avg `0.3759` n `169`; fx avg `-0.0195` n `6`; index avg `0.024` n `27`; metal avg `0.0303` n `21`; unknown avg `54.6585` n `1159`
- 24h: commodity avg `0.0366` n `13`; crypto_alt avg `1.9444` n `240`; crypto_major avg `1.7039` n `8`; equity avg `0.4287` n `169`; fx avg `0.0559` n `6`; index avg `-0.0464` n `27`; metal avg `-0.0017` n `21`; unknown avg `249.829` n `1051`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1388`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1114`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.1105`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0982`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0972`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0948`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0705`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0703`, n `668`, weak_sample_signal
