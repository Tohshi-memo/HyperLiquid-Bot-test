# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-30T16:52:25.446890+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-1.9581` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.3489` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0307` n `13`; crypto_alt avg `-0.355` n `239`; crypto_major avg `-0.2469` n `8`; equity avg `-0.0517` n `168`; fx avg `0.0078` n `6`; index avg `-0.0061` n `27`; metal avg `-0.0143` n `21`; unknown avg `-0.0336` n `1265`
- 1h: commodity avg `-0.2467` n `13`; crypto_alt avg `0.2418` n `239`; crypto_major avg `-0.0867` n `8`; equity avg `0.2032` n `168`; fx avg `-0.0225` n `6`; index avg `-0.0104` n `27`; metal avg `-0.0923` n `21`; unknown avg `0.5381` n `1249`
- 4h: commodity avg `-0.1428` n `13`; crypto_alt avg `-1.0336` n `239`; crypto_major avg `-1.367` n `8`; equity avg `0.5911` n `168`; fx avg `-0.1356` n `6`; index avg `-0.0181` n `27`; metal avg `-0.303` n `21`; unknown avg `4.6742` n `1249`
- 24h: commodity avg `-0.1085` n `13`; crypto_alt avg `-0.9625` n `239`; crypto_major avg `-1.3984` n `8`; equity avg `1.5984` n `168`; fx avg `-0.2898` n `6`; index avg `0.17` n `27`; metal avg `-0.4641` n `20`; unknown avg `9.9497` n `1021`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1079`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.1066`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1009`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.0885`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0824`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0679`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.051`, n `668`, weak_sample_signal
