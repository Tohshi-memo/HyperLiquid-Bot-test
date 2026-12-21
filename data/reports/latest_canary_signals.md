# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T09:52:34.912487+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0299` n `13`; crypto_alt avg `0.0574` n `240`; crypto_major avg `0.0584` n `8`; equity avg `-0.0636` n `170`; fx avg `0.0021` n `6`; index avg `0.0083` n `27`; metal avg `0.0453` n `21`; unknown avg `1.056` n `1285`
- 1h: commodity avg `0.0063` n `13`; crypto_alt avg `-0.1915` n `240`; crypto_major avg `0.0822` n `8`; equity avg `0.2171` n `170`; fx avg `0.0151` n `6`; index avg `0.0298` n `27`; metal avg `0.0763` n `21`; unknown avg `-0.2708` n `1271`
- 4h: commodity avg `-0.1871` n `13`; crypto_alt avg `-1.0644` n `240`; crypto_major avg `-0.8638` n `8`; equity avg `0.2496` n `170`; fx avg `-0.0064` n `6`; index avg `0.0244` n `27`; metal avg `-0.1291` n `21`; unknown avg `-0.3008` n `1029`
- 24h: commodity avg `-0.212` n `13`; crypto_alt avg `-2.8116` n `240`; crypto_major avg `-2.0923` n `8`; equity avg `1.3422` n `170`; fx avg `-0.1227` n `6`; index avg `0.1182` n `27`; metal avg `0.006` n `21`; unknown avg `0.8748` n `883`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1163`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0864`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0678`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0661`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0637`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0616`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.057`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0563`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `-0.0556`, n `668`, weak_sample_signal
