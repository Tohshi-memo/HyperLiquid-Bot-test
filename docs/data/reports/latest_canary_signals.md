# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T10:07:27.196917+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0087` n `13`; crypto_alt avg `0.0837` n `240`; crypto_major avg `0.1159` n `8`; equity avg `-0.0037` n `212`; fx avg `0.0008` n `6`; index avg `-0.0017` n `27`; metal avg `0.0016` n `21`; unknown avg `0.2478` n `1479`
- 1h: commodity avg `-0.0454` n `13`; crypto_alt avg `0.2545` n `240`; crypto_major avg `0.4598` n `8`; equity avg `-0.0403` n `212`; fx avg `0.0013` n `6`; index avg `0.0032` n `27`; metal avg `-0.0057` n `21`; unknown avg `0.9749` n `1481`
- 4h: commodity avg `-0.0364` n `13`; crypto_alt avg `0.6983` n `240`; crypto_major avg `0.861` n `8`; equity avg `-0.0316` n `212`; fx avg `-0.0027` n `6`; index avg `-0.0024` n `27`; metal avg `0.0106` n `21`; unknown avg `1.0699` n `1413`
- 24h: commodity avg `0.0309` n `13`; crypto_alt avg `-1.3251` n `240`; crypto_major avg `-1.0348` n `8`; equity avg `-0.7186` n `212`; fx avg `-0.0941` n `6`; index avg `-0.0784` n `27`; metal avg `0.0619` n `21`; unknown avg `-0.0191` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1506`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1331`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1326`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1303`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.13`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1273`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1155`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1075`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.1017`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0941`, n `668`, weak_sample_signal
