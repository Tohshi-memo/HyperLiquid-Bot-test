# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-07T17:52:47.994502+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `-0.0761` n `13`; crypto_alt avg `0.338` n `240`; crypto_major avg `0.2933` n `8`; equity avg `0.1869` n `169`; fx avg `0.0027` n `6`; index avg `0.013` n `27`; metal avg `0.0412` n `21`; unknown avg `0.3092` n `1272`
- 1h: commodity avg `-0.1493` n `13`; crypto_alt avg `0.1103` n `240`; crypto_major avg `0.1259` n `8`; equity avg `-0.2087` n `169`; fx avg `0.0008` n `6`; index avg `-0.0339` n `27`; metal avg `-0.0237` n `21`; unknown avg `7.9612` n `1254`
- 4h: commodity avg `-0.5008` n `13`; crypto_alt avg `-0.0236` n `240`; crypto_major avg `-0.0208` n `8`; equity avg `-0.8518` n `169`; fx avg `-0.0033` n `6`; index avg `-0.0648` n `27`; metal avg `-0.1876` n `21`; unknown avg `209.3234` n `1244`
- 24h: commodity avg `-0.6931` n `13`; crypto_alt avg `0.2187` n `240`; crypto_major avg `-0.5441` n `8`; equity avg `-3.8285` n `169`; fx avg `-0.0709` n `6`; index avg `-0.3294` n `27`; metal avg `-0.5264` n `21`; unknown avg `48.5151` n `1029`

## Correlations

- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.126`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- polymarket_volume_24h -> metal_forward_1h_return_pct: corr `-0.1177`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `-0.1167`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1046`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0981`, n `668`, weak_sample_signal
- market_context_score -> unknown_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0857`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0823`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0817`, n `668`, weak_sample_signal
