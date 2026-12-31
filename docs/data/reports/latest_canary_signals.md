# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-31T19:52:32.111600+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- polymarket_volume_spike: score `2.12` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `0.035` n `13`; crypto_alt avg `-0.0045` n `240`; crypto_major avg `0.0858` n `8`; equity avg `0.1167` n `212`; fx avg `-0.0013` n `6`; index avg `0.0135` n `27`; metal avg `-0.0064` n `21`; unknown avg `0.8087` n `1506`
- 1h: commodity avg `0.0908` n `13`; crypto_alt avg `0.1726` n `240`; crypto_major avg `0.4441` n `8`; equity avg `0.2049` n `212`; fx avg `-0.0005` n `6`; index avg `0.0083` n `27`; metal avg `-0.0198` n `21`; unknown avg `4.0216` n `1476`
- 4h: commodity avg `-0.0439` n `13`; crypto_alt avg `-0.5618` n `240`; crypto_major avg `-0.7987` n `8`; equity avg `-0.2974` n `212`; fx avg `-0.0347` n `6`; index avg `-0.0716` n `27`; metal avg `-0.1566` n `21`; unknown avg `174.8431` n `1458`
- 24h: commodity avg `1.2464` n `13`; crypto_alt avg `0.6604` n `240`; crypto_major avg `2.0316` n `8`; equity avg `-0.9004` n `212`; fx avg `-0.1356` n `6`; index avg `-0.1331` n `27`; metal avg `1.359` n `21`; unknown avg `3.8162` n `1077`

## Correlations

- market_context_score -> crypto_alt_forward_1h_return_pct: corr `-0.15`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `-0.1435`, n `668`, weak_sample_signal
- news_risk_score -> crypto_alt_forward_1h_return_pct: corr `0.1384`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `-0.1372`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `0.1213`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `-0.1158`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `-0.1099`, n `668`, weak_sample_signal
- flow_alert_score -> unknown_forward_1h_return_pct: corr `-0.109`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `-0.1007`, n `668`, weak_sample_signal
