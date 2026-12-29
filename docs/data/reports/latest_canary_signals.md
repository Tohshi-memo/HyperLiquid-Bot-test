# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-29T03:22:58.625605+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.4` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0051` n `13`; crypto_alt avg `0.2298` n `240`; crypto_major avg `0.2333` n `8`; equity avg `0.1575` n `206`; fx avg `-0.0023` n `6`; index avg `0.0166` n `27`; metal avg `0.0056` n `21`; unknown avg `0.6821` n `1406`
- 1h: commodity avg `0.0689` n `13`; crypto_alt avg `0.678` n `240`; crypto_major avg `0.4387` n `8`; equity avg `0.3783` n `206`; fx avg `0.0161` n `6`; index avg `0.0353` n `27`; metal avg `0.1497` n `21`; unknown avg `4.5441` n `1376`
- 4h: commodity avg `0.3322` n `13`; crypto_alt avg `1.0617` n `240`; crypto_major avg `0.4527` n `8`; equity avg `0.3877` n `206`; fx avg `-0.0306` n `6`; index avg `0.0253` n `27`; metal avg `0.2109` n `21`; unknown avg `0.3357` n `1356`
- 24h: commodity avg `-0.2896` n `13`; crypto_alt avg `0.6648` n `240`; crypto_major avg `0.4472` n `8`; equity avg `0.4779` n `206`; fx avg `0.0144` n `6`; index avg `0.1133` n `27`; metal avg `0.2151` n `21`; unknown avg `205.205` n `942`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1297`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1179`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1134`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.1118`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0993`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0993`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0982`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0911`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
