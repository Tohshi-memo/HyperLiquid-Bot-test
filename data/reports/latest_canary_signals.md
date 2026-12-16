# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-16T01:07:25.487113+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.7468` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7427` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0256` n `13`; crypto_alt avg `-0.0726` n `240`; crypto_major avg `-0.0417` n `8`; equity avg `-0.1761` n `169`; fx avg `0.0068` n `6`; index avg `-0.0128` n `27`; metal avg `-0.0786` n `21`; unknown avg `0.5657` n `1264`
- 1h: commodity avg `0.055` n `13`; crypto_alt avg `0.2708` n `240`; crypto_major avg `0.084` n `8`; equity avg `-0.0685` n `169`; fx avg `0.0617` n `6`; index avg `0.0525` n `27`; metal avg `0.0411` n `21`; unknown avg `2.693` n `1264`
- 4h: commodity avg `0.07` n `13`; crypto_alt avg `-0.6777` n `240`; crypto_major avg `-1.8795` n `8`; equity avg `-1.0033` n `169`; fx avg `0.1189` n `6`; index avg `-0.1327` n `27`; metal avg `-0.1368` n `21`; unknown avg `3.3477` n `1228`
- 24h: commodity avg `-0.093` n `13`; crypto_alt avg `0.0734` n `240`; crypto_major avg `-0.8949` n `8`; equity avg `-1.541` n `169`; fx avg `0.3113` n `6`; index avg `-0.3082` n `27`; metal avg `0.2164` n `21`; unknown avg `44.3991` n `1133`

## Correlations

- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.17`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1577`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.1535`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.142`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1334`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.1243`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1158`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
