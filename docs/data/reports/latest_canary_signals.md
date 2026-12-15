# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-15T06:22:27.182382+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.8328` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_crypto_metal_divergence: score `-1.6056` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3477` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0164` n `13`; crypto_alt avg `-0.1654` n `240`; crypto_major avg `-0.0708` n `8`; equity avg `0.0152` n `169`; fx avg `0.0182` n `6`; index avg `-0.0066` n `27`; metal avg `-0.0199` n `21`; unknown avg `-0.0938` n `1276`
- 1h: commodity avg `0.013` n `13`; crypto_alt avg `-0.5442` n `240`; crypto_major avg `-0.4479` n `8`; equity avg `0.1612` n `169`; fx avg `0.018` n `6`; index avg `0.0156` n `27`; metal avg `-0.0349` n `21`; unknown avg `-0.0353` n `1237`
- 4h: commodity avg `0.1794` n `13`; crypto_alt avg `-0.3806` n `240`; crypto_major avg `-1.3029` n `8`; equity avg `0.5299` n `169`; fx avg `0.1307` n `6`; index avg `0.0448` n `27`; metal avg `0.3027` n `21`; unknown avg `0.5323` n `1211`
- 24h: commodity avg `-0.4017` n `13`; crypto_alt avg `-5.1606` n `240`; crypto_major avg `-5.1812` n `8`; equity avg `-1.2827` n `169`; fx avg `0.1308` n `6`; index avg `-0.1783` n `27`; metal avg `-0.2718` n `21`; unknown avg `259.8577` n `967`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1567`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1383`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1304`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.124`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.117`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1139`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1088`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.108`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.103`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0994`, n `668`, weak_sample_signal
