# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T15:22:27.756942+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `-1.6419` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_index_leads_crypto: score `1.5792` - Index perps are stronger than crypto majors; possible risk-on canary.

## Class Returns

- 15m: commodity avg `0.0028` n `13`; crypto_alt avg `-0.0519` n `240`; crypto_major avg `-0.0908` n `8`; equity avg `0.0017` n `198`; fx avg `-0.0013` n `6`; index avg `0.0023` n `27`; metal avg `-0.0004` n `21`; unknown avg `-0.1379` n `1374`
- 1h: commodity avg `0.0038` n `13`; crypto_alt avg `-0.7188` n `240`; crypto_major avg `-0.8416` n `8`; equity avg `-0.1606` n `198`; fx avg `0.0024` n `6`; index avg `-0.0156` n `27`; metal avg `0.0119` n `21`; unknown avg `-0.0065` n `1352`
- 4h: commodity avg `0.2209` n `13`; crypto_alt avg `-1.5139` n `240`; crypto_major avg `-1.6151` n `8`; equity avg `-0.3053` n `198`; fx avg `-0.0239` n `6`; index avg `-0.0359` n `27`; metal avg `0.0268` n `21`; unknown avg `4.0256` n `1338`
- 24h: commodity avg `0.0385` n `13`; crypto_alt avg `-1.0269` n `240`; crypto_major avg `-0.8024` n `8`; equity avg `-0.6678` n `198`; fx avg `-0.0848` n `6`; index avg `-0.1198` n `27`; metal avg `-0.0472` n `21`; unknown avg `3.3977` n `1114`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1078`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0897`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0875`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0827`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0782`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0737`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0732`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `0.0596`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0567`, n `668`, weak_sample_signal
