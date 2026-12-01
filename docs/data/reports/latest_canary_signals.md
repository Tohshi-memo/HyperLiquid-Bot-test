# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-01T23:52:47.312218+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0219` n `13`; crypto_alt avg `-0.0682` n `240`; crypto_major avg `0.0043` n `8`; equity avg `-0.1815` n `168`; fx avg `-0.012` n `6`; index avg `-0.01` n `27`; metal avg `-0.0419` n `21`; unknown avg `-0.0161` n `1266`
- 1h: commodity avg `-0.0329` n `13`; crypto_alt avg `0.0937` n `240`; crypto_major avg `0.2657` n `8`; equity avg `0.3318` n `168`; fx avg `-0.0124` n `6`; index avg `0.031` n `27`; metal avg `-0.0646` n `21`; unknown avg `258.9193` n `1244`
- 4h: commodity avg `0.0201` n `13`; crypto_alt avg `-1.1225` n `240`; crypto_major avg `-1.0134` n `8`; equity avg `-1.0824` n `168`; fx avg `-0.0196` n `6`; index avg `-0.0409` n `27`; metal avg `-0.1667` n `21`; unknown avg `4.013` n `1194`
- 24h: commodity avg `1.24` n `13`; crypto_alt avg `0.1787` n `240`; crypto_major avg `0.154` n `8`; equity avg `1.4339` n `168`; fx avg `0.0781` n `6`; index avg `0.1854` n `27`; metal avg `-0.0077` n `21`; unknown avg `2.6962` n `1072`

## Correlations

- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `0.0746`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0694`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0626`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0608`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0589`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0538`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0534`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.0525`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0517`, n `668`, weak_sample_signal
