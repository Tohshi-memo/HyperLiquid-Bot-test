# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T23:22:35.351928+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0089` n `13`; crypto_alt avg `0.0092` n `240`; crypto_major avg `-0.0573` n `8`; equity avg `-0.0091` n `198`; fx avg `0.0043` n `6`; index avg `-0.0041` n `27`; metal avg `0.0049` n `21`; unknown avg `0.0111` n `1368`
- 1h: commodity avg `0.0107` n `13`; crypto_alt avg `0.0328` n `240`; crypto_major avg `-0.1876` n `8`; equity avg `0.0366` n `198`; fx avg `0.006` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0064` n `21`; unknown avg `-0.2429` n `1350`
- 4h: commodity avg `-0.0399` n `13`; crypto_alt avg `0.9487` n `240`; crypto_major avg `1.1251` n `8`; equity avg `0.3073` n `198`; fx avg `-0.0043` n `6`; index avg `0.0097` n `27`; metal avg `0.0132` n `21`; unknown avg `0.6151` n `1186`
- 24h: commodity avg `-0.5519` n `13`; crypto_alt avg `2.0696` n `240`; crypto_major avg `2.3895` n `8`; equity avg `0.2801` n `197`; fx avg `0.074` n `6`; index avg `-0.0721` n `27`; metal avg `0.2373` n `21`; unknown avg `0.0754` n `1093`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1313`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1252`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1027`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0758`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0715`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0589`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
