# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T17:22:29.475034+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.0103` n `13`; crypto_alt avg `0.0228` n `240`; crypto_major avg `0.0791` n `8`; equity avg `0.0082` n `212`; fx avg `0.0007` n `6`; index avg `0.0008` n `27`; metal avg `-0.0201` n `21`; unknown avg `0.8771` n `1503`
- 1h: commodity avg `0.033` n `13`; crypto_alt avg `0.3027` n `240`; crypto_major avg `0.5024` n `8`; equity avg `0.0033` n `212`; fx avg `-0.0005` n `6`; index avg `0.0051` n `27`; metal avg `-0.0188` n `21`; unknown avg `4.9992` n `1483`
- 4h: commodity avg `0.0336` n `13`; crypto_alt avg `0.3681` n `240`; crypto_major avg `0.3031` n `8`; equity avg `-0.0726` n `212`; fx avg `0.0161` n `6`; index avg `-0.0333` n `27`; metal avg `0.002` n `21`; unknown avg `7.1508` n `1463`
- 24h: commodity avg `-0.0109` n `13`; crypto_alt avg `2.7009` n `240`; crypto_major avg `2.0136` n `8`; equity avg `0.5885` n `212`; fx avg `0.0217` n `6`; index avg `0.0437` n `27`; metal avg `-0.0657` n `21`; unknown avg `0.2832` n `1060`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1513`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.143`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.139`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1276`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1257`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.122`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1169`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.0963`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0926`, n `668`, weak_sample_signal
