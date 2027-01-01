# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T11:22:25.004787+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- baseline: score `0` - No elevated canary signal. Continue collecting samples.

## Class Returns

- 15m: commodity avg `0.002` n `13`; crypto_alt avg `0.0614` n `240`; crypto_major avg `-0.1159` n `8`; equity avg `-0.0179` n `212`; fx avg `0.0013` n `6`; index avg `-0.004` n `27`; metal avg `0.0011` n `21`; unknown avg `0.1077` n `1501`
- 1h: commodity avg `0.0001` n `13`; crypto_alt avg `0.3444` n `240`; crypto_major avg `0.0734` n `8`; equity avg `-0.0214` n `212`; fx avg `-0.0041` n `6`; index avg `-0.0013` n `27`; metal avg `0.0142` n `21`; unknown avg `0.4125` n `1483`
- 4h: commodity avg `-0.0419` n `13`; crypto_alt avg `0.5338` n `240`; crypto_major avg `0.771` n `8`; equity avg `-0.0721` n `212`; fx avg `-0.0037` n `6`; index avg `-0.0046` n `27`; metal avg `0.0177` n `21`; unknown avg `1.9481` n `1417`
- 24h: commodity avg `-0.0488` n `13`; crypto_alt avg `-0.7572` n `240`; crypto_major avg `-1.3451` n `8`; equity avg `-0.6443` n `212`; fx avg `-0.0582` n `6`; index avg `-0.0772` n `27`; metal avg `0.1889` n `21`; unknown avg `-0.1171` n `1058`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1322`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1307`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1185`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1173`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.0954`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0942`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0941`, n `668`, weak_sample_signal
