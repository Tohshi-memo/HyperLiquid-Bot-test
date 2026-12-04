# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-04T15:37:30.836676+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6467` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `0.0219` n `13`; crypto_alt avg `-0.0882` n `240`; crypto_major avg `0.0108` n `8`; equity avg `0.2663` n `169`; fx avg `0.0036` n `6`; index avg `0.0336` n `27`; metal avg `0.0924` n `21`; unknown avg `0.4066` n `1265`
- 1h: commodity avg `-0.1241` n `13`; crypto_alt avg `-0.8849` n `240`; crypto_major avg `-0.848` n `8`; equity avg `-0.9164` n `169`; fx avg `-0.0067` n `6`; index avg `-0.0673` n `27`; metal avg `0.0566` n `21`; unknown avg `408.2198` n `1255`
- 4h: commodity avg `-0.3328` n `13`; crypto_alt avg `-0.8727` n `240`; crypto_major avg `-0.874` n `8`; equity avg `-1.1441` n `169`; fx avg `0.0187` n `6`; index avg `-0.0532` n `27`; metal avg `0.7727` n `21`; unknown avg `0.6688` n `1229`
- 24h: commodity avg `-0.7516` n `13`; crypto_alt avg `-4.5074` n `240`; crypto_major avg `-4.0039` n `8`; equity avg `-3.1071` n `169`; fx avg `-0.0077` n `6`; index avg `-0.3291` n `27`; metal avg `-0.0917` n `21`; unknown avg `154.5872` n `1097`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.119`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0904`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0873`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0862`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0815`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0797`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0677`, n `668`, weak_sample_signal
