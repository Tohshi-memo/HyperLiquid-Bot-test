# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-25T23:22:32.677184+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0153` n `13`; crypto_alt avg `0.0323` n `240`; crypto_major avg `-0.203` n `8`; equity avg `-0.0084` n `198`; fx avg `0.001` n `6`; index avg `0.0053` n `27`; metal avg `-0.006` n `21`; unknown avg `120.6201` n `1338`
- 1h: commodity avg `-0.0745` n `13`; crypto_alt avg `-0.1361` n `240`; crypto_major avg `-0.3947` n `8`; equity avg `-0.022` n `198`; fx avg `0.0212` n `6`; index avg `0.0011` n `27`; metal avg `-0.0086` n `21`; unknown avg `128.7124` n `1320`
- 4h: commodity avg `-0.0135` n `13`; crypto_alt avg `0.5362` n `240`; crypto_major avg `0.6984` n `8`; equity avg `0.0832` n `198`; fx avg `0.0315` n `6`; index avg `0.0134` n `27`; metal avg `0.0064` n `21`; unknown avg `159.9167` n `1160`
- 24h: commodity avg `0.0681` n `13`; crypto_alt avg `0.082` n `240`; crypto_major avg `0.8436` n `8`; equity avg `-0.3258` n `198`; fx avg `-0.0101` n `6`; index avg `-0.0447` n `27`; metal avg `0.0823` n `21`; unknown avg `169.0251` n `1090`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0819`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0813`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0803`, n `668`, weak_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.0801`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.0776`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0772`, n `668`, weak_sample_signal
- market_context_score -> index_forward_1h_return_pct: corr `0.0676`, n `668`, weak_sample_signal
