# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T07:07:39.394517+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0084` n `13`; crypto_alt avg `-0.0203` n `239`; crypto_major avg `-0.0715` n `8`; equity avg `0.082` n `168`; fx avg `0.0082` n `6`; index avg `0.0053` n `27`; metal avg `0.0661` n `21`; unknown avg `159.6698` n `1253`
- 1h: commodity avg `0.0548` n `13`; crypto_alt avg `-0.1734` n `239`; crypto_major avg `-0.2017` n `8`; equity avg `-0.1789` n `168`; fx avg `0.0598` n `6`; index avg `-0.0242` n `27`; metal avg `0.2005` n `21`; unknown avg `0.6499` n `1255`
- 4h: commodity avg `0.3024` n `13`; crypto_alt avg `-0.759` n `239`; crypto_major avg `-0.7351` n `8`; equity avg `-1.5725` n `168`; fx avg `0.0626` n `6`; index avg `-0.1669` n `27`; metal avg `0.2377` n `21`; unknown avg `21.4652` n `1221`
- 24h: commodity avg `-0.2167` n `13`; crypto_alt avg `1.9622` n `239`; crypto_major avg `1.225` n `8`; equity avg `0.8948` n `168`; fx avg `-0.1053` n `6`; index avg `0.0731` n `27`; metal avg `-0.2382` n `21`; unknown avg `53.319` n `1041`

## Correlations

- news_risk_score -> fx_forward_1h_return_pct: corr `0.1037`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0784`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0609`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0573`, n `668`, weak_sample_signal
- news_risk_score -> equity_forward_1h_return_pct: corr `-0.0509`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0509`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0475`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0423`, n `668`, weak_sample_signal
- news_risk_score -> index_forward_1h_return_pct: corr `-0.0409`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0382`, n `668`, weak_sample_signal
