# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-30T16:37:31.266187+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.05` n `13`; crypto_alt avg `0.1382` n `240`; crypto_major avg `0.1087` n `8`; equity avg `0.0063` n `206`; fx avg `-0.0076` n `6`; index avg `0.0003` n `27`; metal avg `-0.0311` n `21`; unknown avg `152.841` n `1491`
- 1h: commodity avg `-0.1016` n `13`; crypto_alt avg `-0.0838` n `240`; crypto_major avg `0.0277` n `8`; equity avg `-0.1781` n `206`; fx avg `-0.0224` n `6`; index avg `-0.0207` n `27`; metal avg `-0.1472` n `21`; unknown avg `165.4559` n `1444`
- 4h: commodity avg `-0.376` n `13`; crypto_alt avg `-0.2851` n `240`; crypto_major avg `-0.4205` n `8`; equity avg `-1.2` n `206`; fx avg `0.0112` n `6`; index avg `-0.1544` n `27`; metal avg `0.0257` n `21`; unknown avg `160.0974` n `1446`
- 24h: commodity avg `-0.9128` n `13`; crypto_alt avg `1.8296` n `240`; crypto_major avg `0.0262` n `8`; equity avg `-1.3239` n `206`; fx avg `-0.0995` n `6`; index avg `-0.1202` n `27`; metal avg `-0.3806` n `21`; unknown avg `0.9782` n `1070`

## Correlations

- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1723`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1595`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.121`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1166`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.1115`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1061`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.087`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.0814`, n `668`, weak_sample_signal
