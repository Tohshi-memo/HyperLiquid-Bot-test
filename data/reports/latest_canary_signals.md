# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T00:52:27.694212+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0144` n `13`; crypto_alt avg `0.0238` n `240`; crypto_major avg `-0.2313` n `8`; equity avg `0.0165` n `212`; fx avg `-0.0007` n `6`; index avg `-0.0045` n `27`; metal avg `-0.0246` n `21`; unknown avg `0.455` n `1505`
- 1h: commodity avg `-0.1236` n `13`; crypto_alt avg `0.0634` n `240`; crypto_major avg `-0.0885` n `8`; equity avg `0.0487` n `212`; fx avg `0.0104` n `6`; index avg `-0.0004` n `27`; metal avg `-0.0182` n `21`; unknown avg `0.6299` n `1393`
- 4h: commodity avg `0.0076` n `13`; crypto_alt avg `0.6136` n `240`; crypto_major avg `0.2391` n `8`; equity avg `0.152` n `212`; fx avg `0.0151` n `6`; index avg `0.0123` n `27`; metal avg `-0.0156` n `21`; unknown avg `0.4472` n `1138`
- 24h: commodity avg `0.8389` n `13`; crypto_alt avg `-1.739` n `240`; crypto_major avg `-1.3947` n `8`; equity avg `-1.2038` n `212`; fx avg `-0.0893` n `6`; index avg `-0.1202` n `27`; metal avg `1.2734` n `21`; unknown avg `0.277` n `1075`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1403`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1362`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1341`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1254`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1129`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1124`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1108`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0918`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0903`, n `668`, weak_sample_signal
