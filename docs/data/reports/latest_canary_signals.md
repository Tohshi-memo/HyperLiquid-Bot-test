# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T05:22:27.885004+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.006` n `13`; crypto_alt avg `0.203` n `240`; crypto_major avg `0.2` n `8`; equity avg `0.0801` n `169`; fx avg `0.0` n `6`; index avg `0.003` n `27`; metal avg `0.0108` n `21`; unknown avg `-0.0288` n `1269`
- 1h: commodity avg `-0.0139` n `13`; crypto_alt avg `-0.2024` n `240`; crypto_major avg `-0.4327` n `8`; equity avg `-0.1335` n `169`; fx avg `0.0043` n `6`; index avg `-0.0158` n `27`; metal avg `0.0123` n `21`; unknown avg `18.7048` n `1257`
- 4h: commodity avg `0.0539` n `13`; crypto_alt avg `-0.0006` n `240`; crypto_major avg `1.2776` n `8`; equity avg `-0.0641` n `169`; fx avg `0.0189` n `6`; index avg `0.0145` n `27`; metal avg `0.0135` n `21`; unknown avg `5.4014` n `1237`
- 24h: commodity avg `0.0776` n `13`; crypto_alt avg `-1.0363` n `240`; crypto_major avg `-0.7608` n `8`; equity avg `-0.1353` n `169`; fx avg `0.055` n `6`; index avg `-0.0833` n `27`; metal avg `-0.0207` n `21`; unknown avg `252.7552` n `1040`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1267`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0968`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0931`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0796`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0741`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0694`, n `668`, weak_sample_signal
