# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2027-01-01T02:37:33.531338+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.11` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0107` n `13`; crypto_alt avg `0.0991` n `240`; crypto_major avg `0.0131` n `8`; equity avg `0.0284` n `212`; fx avg `0.008` n `6`; index avg `0.0036` n `27`; metal avg `0.0279` n `21`; unknown avg `0.3167` n `1503`
- 1h: commodity avg `-0.0414` n `13`; crypto_alt avg `0.3151` n `240`; crypto_major avg `0.2253` n `8`; equity avg `0.1178` n `212`; fx avg `0.016` n `6`; index avg `0.012` n `27`; metal avg `0.0349` n `21`; unknown avg `0.6856` n `1479`
- 4h: commodity avg `-0.0078` n `13`; crypto_alt avg `0.063` n `240`; crypto_major avg `-0.4993` n `8`; equity avg `0.1084` n `212`; fx avg `0.0337` n `6`; index avg `0.0042` n `27`; metal avg `-0.0581` n `21`; unknown avg `5.9637` n `1390`
- 24h: commodity avg `0.4901` n `13`; crypto_alt avg `-1.8764` n `240`; crypto_major avg `-1.8797` n `8`; equity avg `-1.1994` n `212`; fx avg `-0.0175` n `6`; index avg `-0.1389` n `27`; metal avg `1.0536` n `21`; unknown avg `0.2266` n `1071`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.1409`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1368`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1354`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1277`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1261`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1162`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.1149`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1142`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0888`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.0878`, n `668`, weak_sample_signal
