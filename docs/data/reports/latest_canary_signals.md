# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T08:07:32.598387+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0248` n `13`; crypto_alt avg `-0.1126` n `239`; crypto_major avg `-0.0352` n `8`; equity avg `0.1236` n `168`; fx avg `0.0247` n `6`; index avg `0.012` n `27`; metal avg `-0.0202` n `21`; unknown avg `5.5291` n `1237`
- 1h: commodity avg `-0.0412` n `13`; crypto_alt avg `0.0517` n `239`; crypto_major avg `0.1307` n `8`; equity avg `0.2603` n `168`; fx avg `0.0393` n `6`; index avg `0.0293` n `27`; metal avg `-0.0019` n `21`; unknown avg `165.1124` n `1245`
- 4h: commodity avg `0.0755` n `13`; crypto_alt avg `-0.572` n `239`; crypto_major avg `-0.5744` n `8`; equity avg `-0.5201` n `168`; fx avg `0.0928` n `6`; index avg `-0.0554` n `27`; metal avg `0.1347` n `21`; unknown avg `1.5083` n `1217`
- 24h: commodity avg `-0.1298` n `13`; crypto_alt avg `2.1248` n `239`; crypto_major avg `1.5894` n `8`; equity avg `1.2623` n `168`; fx avg `-0.0182` n `6`; index avg `0.09` n `27`; metal avg `-0.2044` n `21`; unknown avg `47.956` n `1043`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1073`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0797`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0634`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0581`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0468`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0442`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0405`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0389`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0383`, n `668`, weak_sample_signal
