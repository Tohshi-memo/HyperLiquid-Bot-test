# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-21T00:52:47.587997+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6669` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.3343` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0424` n `13`; crypto_alt avg `-0.2468` n `240`; crypto_major avg `-0.3335` n `8`; equity avg `-0.2313` n `170`; fx avg `-0.0125` n `6`; index avg `-0.0176` n `27`; metal avg `-0.0397` n `21`; unknown avg `1.2175` n `1287`
- 1h: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.5471` n `240`; crypto_major avg `-0.7239` n `8`; equity avg `-0.5421` n `170`; fx avg `-0.0499` n `6`; index avg `-0.0639` n `27`; metal avg `0.0683` n `21`; unknown avg `0.679` n `1251`
- 4h: commodity avg `-0.0774` n `13`; crypto_alt avg `-1.287` n `240`; crypto_major avg `-1.3765` n `8`; equity avg `-0.4044` n `170`; fx avg `-0.0829` n `6`; index avg `-0.0422` n `27`; metal avg `0.2904` n `21`; unknown avg `222.7096` n `1087`
- 24h: commodity avg `-0.1092` n `13`; crypto_alt avg `-2.8533` n `240`; crypto_major avg `-1.8179` n `8`; equity avg `-0.6312` n `170`; fx avg `-0.088` n `6`; index avg `-0.0419` n `27`; metal avg `0.2907` n `21`; unknown avg `1.0657` n `1000`

## Correlations

- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1062`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0832`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0828`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0765`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0736`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0718`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0704`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.068`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.065`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0591`, n `668`, weak_sample_signal
