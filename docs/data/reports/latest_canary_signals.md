# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-22T19:22:55.227788+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0372` n `13`; crypto_alt avg `-0.0495` n `240`; crypto_major avg `0.0638` n `8`; equity avg `-0.059` n `188`; fx avg `0.0046` n `6`; index avg `-0.0133` n `27`; metal avg `-0.0086` n `21`; unknown avg `1.0595` n `1368`
- 1h: commodity avg `-0.0216` n `13`; crypto_alt avg `0.4192` n `240`; crypto_major avg `0.4217` n `8`; equity avg `0.5461` n `188`; fx avg `0.0028` n `6`; index avg `0.0407` n `27`; metal avg `0.0672` n `21`; unknown avg `2.2728` n `1344`
- 4h: commodity avg `-0.0322` n `13`; crypto_alt avg `-0.1011` n `240`; crypto_major avg `0.1668` n `8`; equity avg `-0.4601` n `188`; fx avg `0.0003` n `6`; index avg `-0.0119` n `27`; metal avg `-0.1627` n `21`; unknown avg `0.6667` n `1330`
- 24h: commodity avg `0.8475` n `13`; crypto_alt avg `-0.903` n `240`; crypto_major avg `0.1205` n `8`; equity avg `-2.3816` n `188`; fx avg `0.0791` n `6`; index avg `-0.196` n `27`; metal avg `-0.2791` n `21`; unknown avg `0.4765` n `992`

## Correlations

- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.1286`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1229`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.1199`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0749`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0709`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0685`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0655`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0653`, n `668`, weak_sample_signal
