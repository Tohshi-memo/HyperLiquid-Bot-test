# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-26T14:07:33.025051+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0006` n `13`; crypto_alt avg `-0.0719` n `240`; crypto_major avg `0.0826` n `8`; equity avg `-0.0136` n `198`; fx avg `-0.0035` n `6`; index avg `-0.0035` n `27`; metal avg `0.0011` n `21`; unknown avg `0.1041` n `1358`
- 1h: commodity avg `-0.0111` n `13`; crypto_alt avg `0.0394` n `240`; crypto_major avg `0.1527` n `8`; equity avg `-0.0167` n `198`; fx avg `0.0113` n `6`; index avg `-0.0029` n `27`; metal avg `0.0049` n `21`; unknown avg `1.7702` n `1358`
- 4h: commodity avg `0.0028` n `13`; crypto_alt avg `0.3221` n `240`; crypto_major avg `0.9128` n `8`; equity avg `0.0948` n `198`; fx avg `0.0111` n `6`; index avg `0.0022` n `27`; metal avg `0.0168` n `21`; unknown avg `13.8314` n `1346`
- 24h: commodity avg `-0.1855` n `13`; crypto_alt avg `-0.7389` n `240`; crypto_major avg `-0.9979` n `8`; equity avg `-0.1584` n `198`; fx avg `0.0487` n `6`; index avg `-0.0165` n `27`; metal avg `0.0245` n `21`; unknown avg `163.6802` n `1050`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.1166`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.0924`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0905`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.0864`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `-0.0857`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0807`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.0748`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `-0.0731`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `0.0726`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `0.0663`, n `668`, weak_sample_signal
