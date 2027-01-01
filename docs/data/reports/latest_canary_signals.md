# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T12:07:31.024126+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- news_risk_spike: score `70.99` - News risk is high; compare crypto drawdown vs metal/index behavior.

## Class Returns

- 15m: commodity avg `-0.0096` n `13`; crypto_alt avg `0.0148` n `240`; crypto_major avg `0.0316` n `8`; equity avg `0.0088` n `212`; fx avg `-0.0064` n `6`; index avg `0.0038` n `27`; metal avg `-0.0019` n `21`; unknown avg `0.056` n `1463`
- 1h: commodity avg `-0.0061` n `13`; crypto_alt avg `0.1682` n `240`; crypto_major avg `-0.157` n `8`; equity avg `0.0193` n `212`; fx avg `0.0007` n `6`; index avg `0.0042` n `27`; metal avg `-0.0024` n `21`; unknown avg `1.4759` n `1465`
- 4h: commodity avg `-0.0609` n `13`; crypto_alt avg `0.6958` n `240`; crypto_major avg `0.6716` n `8`; equity avg `-0.0252` n `212`; fx avg `-0.0061` n `6`; index avg `0.005` n `27`; metal avg `0.0172` n `21`; unknown avg `1.0604` n `1441`
- 24h: commodity avg `0.0015` n `13`; crypto_alt avg `-0.684` n `240`; crypto_major avg `-1.3876` n `8`; equity avg `-0.4465` n `212`; fx avg `-0.0635` n `6`; index avg `-0.0541` n `27`; metal avg `0.1908` n `21`; unknown avg `0.0649` n `1060`

## Correlations

- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1494`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1336`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1314`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1294`, n `668`, weak_sample_signal
- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1195`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1177`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1155`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.0952`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.094`, n `668`, weak_sample_signal
- risk_on_score -> index_forward_1h_return_pct: corr `-0.093`, n `668`, weak_sample_signal
