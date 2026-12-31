# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T07:37:39.328633+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0696` n `13`; crypto_alt avg `0.1403` n `240`; crypto_major avg `0.2716` n `8`; equity avg `-0.0348` n `209`; fx avg `-0.0089` n `6`; index avg `0.0039` n `27`; metal avg `-0.0307` n `21`; unknown avg `0.2054` n `1505`
- 1h: commodity avg `-0.0134` n `13`; crypto_alt avg `-0.2823` n `240`; crypto_major avg `-0.2159` n `8`; equity avg `-0.2297` n `209`; fx avg `0.0072` n `6`; index avg `-0.0152` n `27`; metal avg `-0.0202` n `21`; unknown avg `1.7466` n `1472`
- 4h: commodity avg `0.0056` n `13`; crypto_alt avg `-0.0401` n `240`; crypto_major avg `0.184` n `8`; equity avg `-0.5546` n `209`; fx avg `-0.0129` n `6`; index avg `-0.054` n `27`; metal avg `-0.1516` n `21`; unknown avg `2.1523` n `1428`
- 24h: commodity avg `0.335` n `13`; crypto_alt avg `2.5947` n `240`; crypto_major avg `3.6181` n `8`; equity avg `-0.682` n `209`; fx avg `-0.135` n `6`; index avg `-0.1832` n `27`; metal avg `0.8634` n `21`; unknown avg `16.3535` n `1089`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1674`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1615`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1294`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1189`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1188`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `0.1127`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1046`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.1023`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1014`, n `668`, weak_sample_signal
