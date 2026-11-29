# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T22:22:27.069852+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.8422` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_crypto_metal_divergence: score `-1.7853` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.014` n `13`; crypto_alt avg `-0.122` n `239`; crypto_major avg `-0.1719` n `8`; equity avg `-0.1171` n `168`; fx avg `-0.0138` n `6`; index avg `-0.0051` n `27`; metal avg `0.007` n `21`; unknown avg `0.2869` n `1249`
- 1h: commodity avg `-0.0337` n `13`; crypto_alt avg `-0.6576` n `239`; crypto_major avg `-0.6897` n `8`; equity avg `-0.3802` n `168`; fx avg `0.025` n `6`; index avg `-0.0198` n `27`; metal avg `-0.0808` n `21`; unknown avg `2.1822` n `1237`
- 4h: commodity avg `-0.029` n `13`; crypto_alt avg `-1.6995` n `239`; crypto_major avg `-1.9039` n `8`; equity avg `-0.7381` n `168`; fx avg `0.0176` n `6`; index avg `-0.0617` n `27`; metal avg `-0.1186` n `20`; unknown avg `171.0916` n `1191`
- 24h: commodity avg `-0.1465` n `13`; crypto_alt avg `-0.4789` n `239`; crypto_major avg `0.1372` n `8`; equity avg `1.0622` n `168`; fx avg `0.0506` n `6`; index avg `0.1412` n `27`; metal avg `-0.0588` n `20`; unknown avg `124.9789` n `1020`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1528`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1489`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1249`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0882`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0688`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0667`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0653`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0651`, n `668`, weak_sample_signal
