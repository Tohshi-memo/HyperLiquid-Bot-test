# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-24T10:37:30.837873+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0721` n `13`; crypto_alt avg `-0.0401` n `240`; crypto_major avg `0.039` n `8`; equity avg `-0.1104` n `198`; fx avg `0.0062` n `6`; index avg `-0.0126` n `27`; metal avg `-0.0113` n `21`; unknown avg `0.226` n `1362`
- 1h: commodity avg `0.1746` n `13`; crypto_alt avg `-0.018` n `240`; crypto_major avg `-0.1487` n `8`; equity avg `0.0713` n `198`; fx avg `0.0233` n `6`; index avg `0.0084` n `27`; metal avg `-0.01` n `21`; unknown avg `-0.222` n `1350`
- 4h: commodity avg `-0.0086` n `13`; crypto_alt avg `1.0764` n `240`; crypto_major avg `0.8274` n `8`; equity avg `0.3183` n `198`; fx avg `-0.0042` n `6`; index avg `-0.0084` n `27`; metal avg `-0.068` n `21`; unknown avg `6.8889` n `1296`
- 24h: commodity avg `-0.338` n `13`; crypto_alt avg `2.0997` n `240`; crypto_major avg `2.4163` n `8`; equity avg `1.8429` n `197`; fx avg `-0.0309` n `6`; index avg `0.0971` n `27`; metal avg `0.6103` n `21`; unknown avg `24.5555` n `1075`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1301`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.1224`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.1041`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0964`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0926`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0916`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0876`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0825`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.079`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `0.0736`, n `668`, weak_sample_signal
