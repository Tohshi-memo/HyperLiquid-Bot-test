# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T08:22:30.431579+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 1h_index_leads_crypto: score `1.3057` - Index perps are stronger than crypto majors; possible risk-on canary.
- 4h_index_leads_crypto: score `1.0098` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0184` n `13`; crypto_alt avg `-0.934` n `239`; crypto_major avg `-1.1626` n `8`; equity avg `-0.3276` n `168`; fx avg `-0.0019` n `6`; index avg `-0.019` n `27`; metal avg `-0.0398` n `20`; unknown avg `8.8971` n `1258`
- 1h: commodity avg `-0.0321` n `13`; crypto_alt avg `-1.0483` n `239`; crypto_major avg `-1.3379` n `8`; equity avg `-0.4547` n `168`; fx avg `0.0102` n `6`; index avg `-0.0322` n `27`; metal avg `-0.0599` n `20`; unknown avg `4.2576` n `1240`
- 4h: commodity avg `-0.0507` n `13`; crypto_alt avg `-1.3132` n `239`; crypto_major avg `-1.0065` n `8`; equity avg `-0.2131` n `168`; fx avg `0.0093` n `6`; index avg `0.0033` n `27`; metal avg `-0.0676` n `20`; unknown avg `9.2828` n `1206`
- 24h: commodity avg `0.0594` n `13`; crypto_alt avg `-3.1397` n `239`; crypto_major avg `-1.7525` n `8`; equity avg `0.1786` n `168`; fx avg `0.0137` n `6`; index avg `0.0512` n `27`; metal avg `-0.0253` n `20`; unknown avg `332.458` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1566`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.133`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1211`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0743`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0646`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0636`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0603`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0544`, n `668`, weak_sample_signal
