# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-11-29T04:22:26.878116+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `74.5` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0099` n `13`; crypto_alt avg `-0.0072` n `239`; crypto_major avg `0.0173` n `8`; equity avg `-0.012` n `168`; fx avg `-0.0057` n `6`; index avg `-0.0013` n `27`; metal avg `0.0087` n `20`; unknown avg `1.622` n `1262`
- 1h: commodity avg `0.0018` n `13`; crypto_alt avg `-0.2595` n `239`; crypto_major avg `-0.1377` n `8`; equity avg `0.0474` n `168`; fx avg `-0.0056` n `6`; index avg `0.0017` n `27`; metal avg `0.0056` n `20`; unknown avg `0.909` n `1252`
- 4h: commodity avg `-0.1989` n `13`; crypto_alt avg `-0.2419` n `239`; crypto_major avg `-0.1186` n `8`; equity avg `0.3956` n `168`; fx avg `0.0061` n `6`; index avg `0.0396` n `27`; metal avg `0.0273` n `20`; unknown avg `0.5257` n `1246`
- 24h: commodity avg `0.0948` n `13`; crypto_alt avg `-3.2961` n `239`; crypto_major avg `-1.5561` n `8`; equity avg `0.1672` n `168`; fx avg `0.003` n `6`; index avg `0.0086` n `27`; metal avg `0.0298` n `20`; unknown avg `1.2375` n `1061`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1662`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1495`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `-0.1324`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.0966`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0946`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0771`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0715`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.064`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0575`, n `668`, weak_sample_signal
