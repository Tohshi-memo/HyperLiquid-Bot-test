# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T12:07:38.500487+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0303` n `13`; crypto_alt avg `-0.0742` n `240`; crypto_major avg `0.058` n `8`; equity avg `-0.1895` n `198`; fx avg `0.0115` n `6`; index avg `-0.0188` n `27`; metal avg `-0.0411` n `21`; unknown avg `-0.1118` n `1338`
- 1h: commodity avg `0.0093` n `13`; crypto_alt avg `0.0587` n `240`; crypto_major avg `0.0972` n `8`; equity avg `0.0549` n `198`; fx avg `0.017` n `6`; index avg `0.0092` n `27`; metal avg `-0.063` n `21`; unknown avg `0.7877` n `1336`
- 4h: commodity avg `0.0481` n `13`; crypto_alt avg `0.4617` n `240`; crypto_major avg `0.1432` n `8`; equity avg `0.2932` n `198`; fx avg `-0.0051` n `6`; index avg `0.0155` n `27`; metal avg `-0.1219` n `21`; unknown avg `257.367` n `1336`
- 24h: commodity avg `-0.3398` n `13`; crypto_alt avg `2.3851` n `240`; crypto_major avg `2.3153` n `8`; equity avg `2.1287` n `197`; fx avg `0.0093` n `6`; index avg `0.1242` n `27`; metal avg `0.539` n `21`; unknown avg `24.5757` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1246`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1218`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1044`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1042`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0984`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.093`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0845`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0834`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0769`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0756`, n `668`, weak_sample_signal
