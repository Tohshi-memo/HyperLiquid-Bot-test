# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T14:52:35.872153+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.9698` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_equity_divergence: score `-1.9025` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.516` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.056` n `13`; crypto_alt avg `-0.4197` n `239`; crypto_major avg `-0.6558` n `8`; equity avg `0.0072` n `168`; fx avg `-0.0125` n `6`; index avg `-0.0302` n `27`; metal avg `-0.0143` n `21`; unknown avg `1.8146` n `1267`
- 1h: commodity avg `-0.0334` n `13`; crypto_alt avg `-0.388` n `239`; crypto_major avg `-0.5735` n `8`; equity avg `1.329` n `168`; fx avg `-0.0386` n `6`; index avg `0.0344` n `27`; metal avg `-0.1406` n `21`; unknown avg `40.2312` n `1261`
- 4h: commodity avg `-0.1518` n `13`; crypto_alt avg `-1.0897` n `239`; crypto_major avg `-1.5479` n `8`; equity avg `0.4219` n `168`; fx avg `-0.1007` n `6`; index avg `-0.0319` n `27`; metal avg `-0.4015` n `21`; unknown avg `89.0724` n `1229`
- 24h: commodity avg `0.0557` n `13`; crypto_alt avg `-0.6295` n `239`; crypto_major avg `-0.9911` n `8`; equity avg `1.7925` n `168`; fx avg `-0.2489` n `6`; index avg `0.1876` n `27`; metal avg `-0.4562` n `20`; unknown avg `11.3433` n `1025`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1315`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1182`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1178`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1002`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0956`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0934`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0877`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0829`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0678`, n `668`, weak_sample_signal
