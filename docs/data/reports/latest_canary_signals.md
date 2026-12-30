# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T07:37:31.057298+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0441` n `13`; crypto_alt avg `0.4136` n `240`; crypto_major avg `0.0554` n `8`; equity avg `-0.0156` n `206`; fx avg `-0.0012` n `6`; index avg `-0.0017` n `27`; metal avg `-0.0453` n `21`; unknown avg `6.5007` n `1502`
- 1h: commodity avg `0.0368` n `13`; crypto_alt avg `0.46` n `240`; crypto_major avg `-0.1646` n `8`; equity avg `-0.0799` n `206`; fx avg `-0.022` n `6`; index avg `-0.0147` n `27`; metal avg `-0.0882` n `21`; unknown avg `4.1356` n `1474`
- 4h: commodity avg `-0.2949` n `13`; crypto_alt avg `1.6993` n `240`; crypto_major avg `0.7193` n `8`; equity avg `0.2601` n `206`; fx avg `-0.0854` n `6`; index avg `0.0179` n `27`; metal avg `0.1339` n `21`; unknown avg `5.2582` n `1418`
- 24h: commodity avg `-0.8006` n `13`; crypto_alt avg `1.1216` n `240`; crypto_major avg `-1.1243` n `8`; equity avg `-1.3796` n `206`; fx avg `-0.1437` n `6`; index avg `-0.0883` n `27`; metal avg `-0.5104` n `21`; unknown avg `1.4478` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1621`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.15`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.1396`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1317`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1078`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0969`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0867`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0866`, n `668`, weak_sample_signal
