# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T14:52:32.772208+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0023` n `13`; crypto_alt avg `-0.0274` n `240`; crypto_major avg `0.0317` n `8`; equity avg `0.0009` n `198`; fx avg `-0.0001` n `6`; index avg `0.0031` n `27`; metal avg `0.0011` n `21`; unknown avg `-0.0059` n `1372`
- 1h: commodity avg `0.0054` n `13`; crypto_alt avg `-0.1114` n `240`; crypto_major avg `0.0363` n `8`; equity avg `-0.0184` n `198`; fx avg `-0.001` n `6`; index avg `-0.005` n `27`; metal avg `0.0033` n `21`; unknown avg `-0.4222` n `1356`
- 4h: commodity avg `-0.0108` n `13`; crypto_alt avg `0.1433` n `240`; crypto_major avg `0.2694` n `8`; equity avg `0.011` n `198`; fx avg `0.0098` n `6`; index avg `-0.0037` n `27`; metal avg `0.014` n `21`; unknown avg `3.3536` n `1342`
- 24h: commodity avg `-0.1612` n `13`; crypto_alt avg `-0.2924` n `240`; crypto_major avg `-0.4497` n `8`; equity avg `0.0242` n `198`; fx avg `0.0392` n `6`; index avg `0.006` n `27`; metal avg `0.0206` n `21`; unknown avg `164.9191` n `1046`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1164`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.092`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0908`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0863`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.086`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0802`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0762`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0744`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0734`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0659`, n `668`, weak_sample_signal
