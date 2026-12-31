# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T17:52:52.403920+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `-3.3574` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `-3.0168` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `2.8676` - Index perps are stronger than crypto majors; possible risk-on canary.
- polymarket_volume_spike: score `2.01` - Polymarket crypto volume is unusually high.
- 4h_crypto_equity_divergence: score `-1.6724` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0064` n `13`; crypto_alt avg `0.0537` n `240`; crypto_major avg `-0.0439` n `8`; equity avg `-0.0713` n `212`; fx avg `0.0005` n `6`; index avg `-0.0126` n `27`; metal avg `0.0233` n `21`; unknown avg `0.9823` n `1504`
- 1h: commodity avg `0.1066` n `13`; crypto_alt avg `-0.1723` n `240`; crypto_major avg `-0.0085` n `8`; equity avg `-0.3221` n `212`; fx avg `-0.0052` n `6`; index avg `-0.0623` n `27`; metal avg `-0.021` n `21`; unknown avg `2.679` n `1472`
- 4h: commodity avg `0.3151` n `13`; crypto_alt avg `-2.9302` n `240`; crypto_major avg `-3.0423` n `8`; equity avg `-1.3699` n `212`; fx avg `-0.0328` n `6`; index avg `-0.1747` n `27`; metal avg `-0.0255` n `21`; unknown avg `13.195` n `1460`
- 24h: commodity avg `0.983` n `13`; crypto_alt avg `-0.4305` n `240`; crypto_major avg `1.3266` n `8`; equity avg `-1.4992` n `212`; fx avg `-0.1492` n `6`; index avg `-0.1968` n `27`; metal avg `1.4125` n `21`; unknown avg `2.0824` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1312`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1307`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.129`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.125`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1088`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1083`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1061`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1013`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.0962`, n `668`, weak_sample_signal
