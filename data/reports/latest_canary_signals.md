# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T23:52:28.873699+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `4.6545` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `4.4688` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `3.8212` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.67` - Polymarket crypto volume is unusually high.
- 1h_index_leads_crypto: score `1.1429` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0252` n `13`; crypto_alt avg `-0.0625` n `240`; crypto_major avg `-0.1695` n `8`; equity avg `0.0834` n `188`; fx avg `-0.0021` n `6`; index avg `0.0371` n `27`; metal avg `0.0133` n `21`; unknown avg `2.1905` n `1368`
- 1h: commodity avg `0.1392` n `13`; crypto_alt avg `-0.8731` n `240`; crypto_major avg `-1.1318` n `8`; equity avg `-0.1308` n `188`; fx avg `0.0101` n `6`; index avg `0.0111` n `27`; metal avg `0.001` n `21`; unknown avg `0.0575` n `1350`
- 4h: commodity avg `-0.0689` n `13`; crypto_alt avg `3.5848` n `240`; crypto_major avg `4.5856` n `8`; equity avg `0.7644` n `188`; fx avg `-0.013` n `6`; index avg `0.0716` n `27`; metal avg `0.1168` n `21`; unknown avg `9.0705` n `1184`
- 24h: commodity avg `0.6355` n `13`; crypto_alt avg `2.391` n `240`; crypto_major avg `4.2116` n `8`; equity avg `-2.1364` n `188`; fx avg `0.0685` n `6`; index avg `-0.1662` n `27`; metal avg `-0.2131` n `21`; unknown avg `5.2943` n `1022`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.128`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0735`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.0725`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0701`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.069`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0669`, n `668`, weak_sample_signal
