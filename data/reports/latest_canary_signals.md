# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T19:37:36.452134+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.3182` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0054` n `13`; crypto_alt avg `-0.0915` n `240`; crypto_major avg `0.0157` n `8`; equity avg `-0.1073` n `206`; fx avg `-0.0039` n `6`; index avg `-0.0052` n `27`; metal avg `-0.0397` n `21`; unknown avg `1.6994` n `1482`
- 1h: commodity avg `-0.0626` n `13`; crypto_alt avg `-0.3684` n `240`; crypto_major avg `-0.3379` n `8`; equity avg `-0.2183` n `206`; fx avg `-0.0043` n `6`; index avg `-0.005` n `27`; metal avg `-0.1252` n `21`; unknown avg `10.0772` n `1354`
- 4h: commodity avg `-0.4131` n `13`; crypto_alt avg `-1.0205` n `240`; crypto_major avg `-1.3971` n `8`; equity avg `-1.2506` n `206`; fx avg `-0.135` n `6`; index avg `-0.0789` n `27`; metal avg `-0.3179` n `21`; unknown avg `27.9411` n `1336`
- 24h: commodity avg `-0.3591` n `13`; crypto_alt avg `0.2097` n `240`; crypto_major avg `-1.8903` n `8`; equity avg `-1.0212` n `206`; fx avg `-0.191` n `6`; index avg `-0.0995` n `27`; metal avg `-0.3137` n `21`; unknown avg `1.6109` n `1116`

## Correlations

- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1376`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.136`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1265`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1209`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1184`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1024`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.0899`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0874`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0861`, n `668`, weak_sample_signal
