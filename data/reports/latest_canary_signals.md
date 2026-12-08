# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-08T03:22:42.355251+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_equity_divergence: score `-2.1181` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 4h_index_leads_crypto: score `1.3032` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `-0.0186` n `13`; crypto_alt avg `0.0768` n `240`; crypto_major avg `0.3058` n `8`; equity avg `-0.2469` n `169`; fx avg `0.0177` n `6`; index avg `-0.0447` n `27`; metal avg `-0.0086` n `21`; unknown avg `0.7514` n `1268`
- 1h: commodity avg `0.0368` n `13`; crypto_alt avg `-0.1838` n `240`; crypto_major avg `-0.2371` n `8`; equity avg `0.2266` n `169`; fx avg `0.0474` n `6`; index avg `0.0133` n `27`; metal avg `-0.0211` n `21`; unknown avg `-0.4155` n `1260`
- 4h: commodity avg `-0.004` n `13`; crypto_alt avg `-0.053` n `240`; crypto_major avg `-1.2262` n `8`; equity avg `0.8919` n `169`; fx avg `0.0589` n `6`; index avg `0.077` n `27`; metal avg `0.0079` n `21`; unknown avg `168.3553` n `1246`
- 24h: commodity avg `-1.1002` n `13`; crypto_alt avg `0.0605` n `240`; crypto_major avg `-2.1773` n `8`; equity avg `1.6979` n `169`; fx avg `0.0462` n `6`; index avg `-0.0939` n `27`; metal avg `-0.2166` n `21`; unknown avg `176.9404` n `1004`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.146`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1276`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1214`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.111`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.104`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0947`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.0945`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0904`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.086`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0859`, n `668`, weak_sample_signal
