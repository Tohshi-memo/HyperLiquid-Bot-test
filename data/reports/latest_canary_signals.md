# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T15:37:31.484707+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0043` n `13`; crypto_alt avg `-0.1773` n `240`; crypto_major avg `-0.3743` n `8`; equity avg `-0.4121` n `206`; fx avg `0.0155` n `6`; index avg `-0.0612` n `27`; metal avg `-0.1048` n `21`; unknown avg `2.9066` n `1508`
- 1h: commodity avg `-0.0624` n `13`; crypto_alt avg `-0.4948` n `240`; crypto_major avg `-0.6891` n `8`; equity avg `-0.53` n `206`; fx avg `0.0124` n `6`; index avg `-0.0725` n `27`; metal avg `-0.1232` n `21`; unknown avg `5.3497` n `1482`
- 4h: commodity avg `-0.0152` n `13`; crypto_alt avg `-0.4168` n `240`; crypto_major avg `-0.7779` n `8`; equity avg `-0.8967` n `206`; fx avg `0.0593` n `6`; index avg `-0.1029` n `27`; metal avg `0.0821` n `21`; unknown avg `5.2266` n `1464`
- 24h: commodity avg `-0.9868` n `13`; crypto_alt avg `1.8094` n `240`; crypto_major avg `-0.083` n `8`; equity avg `-1.5642` n `206`; fx avg `-0.1686` n `6`; index avg `-0.122` n `27`; metal avg `-0.3053` n `21`; unknown avg `9.9048` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1689`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1558`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1174`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.112`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1087`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0891`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0865`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.083`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.0815`, n `668`, weak_sample_signal
