# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T18:37:32.908124+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_index_leads_crypto: score `1.1715` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.067` n `13`; crypto_alt avg `0.1474` n `240`; crypto_major avg `0.1863` n `8`; equity avg `0.0785` n `206`; fx avg `0.0022` n `6`; index avg `0.0028` n `27`; metal avg `0.0269` n `21`; unknown avg `0.7767` n `1511`
- 1h: commodity avg `0.0191` n `13`; crypto_alt avg `-0.5586` n `240`; crypto_major avg `-0.4406` n `8`; equity avg `-0.2033` n `206`; fx avg `0.0009` n `6`; index avg `-0.0342` n `27`; metal avg `0.0508` n `21`; unknown avg `0.086` n `1481`
- 4h: commodity avg `-0.1011` n `13`; crypto_alt avg `-1.3906` n `240`; crypto_major avg `-1.2956` n `8`; equity avg `-0.8889` n `206`; fx avg `-0.0159` n `6`; index avg `-0.1241` n `27`; metal avg `-0.2754` n `21`; unknown avg `7.4342` n `1446`
- 24h: commodity avg `-0.6814` n `13`; crypto_alt avg `1.5619` n `240`; crypto_major avg `0.3732` n `8`; equity avg `-0.9044` n `206`; fx avg `-0.0663` n `6`; index avg `-0.1` n `27`; metal avg `-0.2652` n `21`; unknown avg `1.4307` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1836`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1703`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1346`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1268`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.1044`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1025`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1006`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0954`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `-0.0898`, n `668`, weak_sample_signal
