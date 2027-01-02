# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-02T16:52:27.285505+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.63` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0572` n `13`; crypto_alt avg `-0.0026` n `240`; crypto_major avg `0.089` n `8`; equity avg `0.005` n `212`; fx avg `-0.0012` n `6`; index avg `-0.002` n `27`; metal avg `0.018` n `21`; unknown avg `0.6142` n `1558`
- 1h: commodity avg `-0.3037` n `13`; crypto_alt avg `-0.5684` n `240`; crypto_major avg `-0.5789` n `8`; equity avg `-0.0312` n `212`; fx avg `0.0015` n `6`; index avg `0.0037` n `27`; metal avg `-0.0597` n `21`; unknown avg `7.2205` n `1516`
- 4h: commodity avg `-0.1988` n `13`; crypto_alt avg `-0.5681` n `240`; crypto_major avg `-0.7082` n `8`; equity avg `-0.3882` n `212`; fx avg `-0.0215` n `6`; index avg `-0.0574` n `27`; metal avg `-0.0939` n `21`; unknown avg `4.2342` n `1512`
- 24h: commodity avg `2.7558` n `13`; crypto_alt avg `-5.7601` n `240`; crypto_major avg `-4.9732` n `8`; equity avg `-2.4673` n `212`; fx avg `-0.0624` n `6`; index avg `-0.3431` n `27`; metal avg `-0.2844` n `21`; unknown avg `2.5249` n `1055`

## Correlations

- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.2846`, n `668`, moderate_sample_signal
- risk_on_score -> commodity_forward_1h_return_pct: corr `-0.1905`, n `668`, weak_sample_signal
- market_context_score -> commodity_forward_1h_return_pct: corr `-0.1782`, n `668`, weak_sample_signal
- news_risk_score -> commodity_forward_1h_return_pct: corr `0.1687`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1599`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1487`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1434`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `-0.1181`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1144`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.102`, n `668`, weak_sample_signal
