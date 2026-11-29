# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T09:37:35.411768+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.0975` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0006` n `13`; crypto_alt avg `-0.1584` n `239`; crypto_major avg `-0.1789` n `8`; equity avg `0.0305` n `168`; fx avg `0.005` n `6`; index avg `-0.0014` n `27`; metal avg `-0.0011` n `20`; unknown avg `0.0855` n `1266`
- 1h: commodity avg `-0.005` n `13`; crypto_alt avg `-0.2533` n `239`; crypto_major avg `-0.4135` n `8`; equity avg `-0.1257` n `168`; fx avg `-0.0008` n `6`; index avg `-0.0148` n `27`; metal avg `-0.0118` n `20`; unknown avg `0.5886` n `1260`
- 4h: commodity avg `-0.0628` n `13`; crypto_alt avg `-1.0231` n `239`; crypto_major avg `-1.1253` n `8`; equity avg `-0.3118` n `168`; fx avg `0.0056` n `6`; index avg `-0.0278` n `27`; metal avg `-0.0844` n `20`; unknown avg `1.3707` n `1200`
- 24h: commodity avg `0.0704` n `13`; crypto_alt avg `-2.7643` n `239`; crypto_major avg `-1.594` n `8`; equity avg `0.1727` n `168`; fx avg `0.0051` n `6`; index avg `0.0389` n `27`; metal avg `-0.0443` n `20`; unknown avg `697.3607` n `1077`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1505`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1232`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1049`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0916`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0777`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0612`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0579`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0561`, n `668`, weak_sample_signal
