# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T03:52:34.337179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.73` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.012` n `13`; crypto_alt avg `0.0451` n `240`; crypto_major avg `-0.0564` n `8`; equity avg `0.0172` n `212`; fx avg `-0.0015` n `6`; index avg `0.0056` n `27`; metal avg `0.0043` n `21`; unknown avg `0.4306` n `1507`
- 1h: commodity avg `0.0009` n `13`; crypto_alt avg `0.0916` n `240`; crypto_major avg `-0.0397` n `8`; equity avg `0.0365` n `212`; fx avg `0.007` n `6`; index avg `0.0073` n `27`; metal avg `-0.0013` n `21`; unknown avg `3.2899` n `1479`
- 4h: commodity avg `-0.1284` n `13`; crypto_alt avg `0.5042` n `240`; crypto_major avg `0.0591` n `8`; equity avg `0.2761` n `212`; fx avg `0.0367` n `6`; index avg `0.028` n `27`; metal avg `-0.0198` n `21`; unknown avg `1.297` n `1387`
- 24h: commodity avg `0.381` n `13`; crypto_alt avg `-2.0531` n `240`; crypto_major avg `-2.3225` n `8`; equity avg `-1.2476` n `212`; fx avg `0.0117` n `6`; index avg `-0.1407` n `27`; metal avg `0.0437` n `21`; unknown avg `0.8337` n `1069`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1486`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1441`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1398`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.133`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1259`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1196`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1186`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1157`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0907`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0899`, n `668`, weak_sample_signal
